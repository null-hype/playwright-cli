# Upstream change: headless dashboard on a port + annotate routing

This documents the source-level (`.ts`) changes for an upstream PR to
[`microsoft/playwright`](https://github.com/microsoft/playwright). This repo
ships the same behavior as a prototype via `patch-package` (see
`patches/playwright-core+*.patch`), which edits the **compiled bundle**
(`coreBundle.js`) and the cli-client `program.js`. The edits below are the
equivalent changes against the real TypeScript sources.

Motivation:

1. **Serve the dashboard headless on a port.** Today
   `openDashboardApp`'s `options.port !== undefined` branch starts the HTTP
   server but **skips `acquireSingleton` and `startApp`**, so a port-mode daemon
   serves the UI yet never installs the unix-socket connection handler — it
   cannot receive `kill`/`reveal`/`annotate` requests from CLI clients. We want
   one long-running daemon that serves the dashboard on a URL *and* owns the
   singleton socket, with no Chromium window.
2. **Route `show --annotate` to the running dashboard.** The cli-client annotate
   branch calls `runInSession(...)`, which opens a *second*, separate dashboard
   (`openDashboardForContext` → its own window). Instead, dial the already-running
   daemon's socket so the human reviews in the dashboard they already have open.

No new protocol/tokens/HTTP endpoint — the existing unix socket
(`dashboardSocketPath()`) is sufficient because everything is co-located.

---

## Change A — `packages/playwright-core/src/tools/dashboard/dashboardApp.ts`

### A1. Add `serveDashboardHeadless` (after `innerOpenDashboardApp`)

```typescript
async function serveDashboardHeadless(options: DashboardOptions): Promise<{ page: api.Page | undefined; server: DashboardServer }> {
  const server = await startDashboardServer(new RegistrySessionProvider(), options);
  void server.reveal(options).catch(() => {});
  return { page: undefined, server };
}
```

### A2. `startApp`: accept an opener, return the state, don't block the pid ack on reveal

```typescript
async function startApp(
  server: net.Server,
  options: DashboardOptions,
  open: (options: DashboardOptions) => Promise<{ page: api.Page | undefined; server: DashboardServer }> = innerOpenDashboardApp,
) {
  const statePromise = open(options);             // was: innerOpenDashboardApp(options)
  server.on('connection', socket => {
    // ...unchanged annotate / kill branches...
      } else {
        try {
          await page?.bringToFront();
          void dashboard.reveal(parsed).catch(() => {});   // was: await dashboard.reveal(parsed)
          socket.end(JSON.stringify({ pid: process.pid }) + '\n');
        } catch (e) {
          socket.end(e);
        }
      }
    });
  });
  return await statePromise;                       // was: await statePromise;
}
```

> **Why the reveal must be fire-and-forget here.** `reveal()` awaits
> `connectionLanded`, which only resolves once a dashboard web client connects.
> In windowed mode the launched browser connects instantly; in a *headless* port
> daemon nobody is connected at startup, so awaiting `reveal` would block the
> singleton handshake's `pid` ack indefinitely (every `show`/`list` against the
> daemon would hang). The reveal still happens once a client connects.

### A3. `openDashboardApp`: delete the port short-circuit; unify both modes

Remove:

```typescript
  if (options.port !== undefined) {
    const server = await startDashboardServer(new RegistrySessionProvider(), options);
    void server.reveal(options).catch(() => {});
    console.log(`Listening on ${server.url}`);
    await new Promise(f => process.stdout.write('', f));
    selfDestructOnParentGone();
    return;
  }
```

Replace the `try { await startApp(server, options); ... }` block with:

```typescript
  try {
    const headless = options.port !== undefined;
    const open = headless ? serveDashboardHeadless : innerOpenDashboardApp;
    const state = await startApp(server, options, open);
    if (headless) {
      console.log(`Listening on ${state.server.url}`);
      console.log(`Waiting for dashboard connection`);
      console.log(`Dashboard is running pid=${process.pid}`);
    } else {
      stopSelfDestruct();
      console.log(`Dashboard is running pid=${process.pid}`);
    }
  } catch (error) {
    console.log(error);
    gracefullyProcessExitDoNotHang(1);
  }
```

Notes:
- The port daemon now goes through `acquireSingleton`, so it owns the singleton
  socket (start it first at boot so it wins; a windowed daemon that wins first
  would make a later `show --port` a "loser" that never binds the port).
- `selfDestruct` is intentionally **kept active** in headless/port mode (matching
  the old port behavior — the foreground daemon dies with its parent) and
  **stopped** in windowed mode (the background CLI later destroys the daemon's
  stdin; window-close handles exit).
- The `Dashboard is running pid=` line stays — the cli-client scrapes it.

---

## Change B — `packages/playwright-core/src/tools/cli-client/program.ts`

In `case 'show':`, replace the annotate branch:

```typescript
  if (args.annotate) {
    const entry = registry.entry(clientInfo, sessionName);
    if (!entry)
      output.errorBrowserNotOpenForTool(sessionName);
    args.raw = true;
    const text = await runInSession(entry, clientInfo, args, output);   // ← the detour
    output.toolResult(text);
    return;
  }
```

with a spawn of the daemon in annotate-client mode (reusing `daemonScript`):

```typescript
  if (args.annotate) {
    const entry = registry.entry(clientInfo, sessionName);
    if (!entry)
      output.errorBrowserNotOpenForTool(sessionName);
    const annotateArgs = [
      daemonScript,
      `--annotate`,
      `--workspaceDir=${clientInfo.workspaceDir ?? ''}`,
      `--sessionName=${sessionName}`,
    ];
    const annotateChild = spawn(process.execPath, annotateArgs, {
      stdio: ['pipe', 'pipe', 'ignore'],
    });
    const text = await new Promise<string>((resolve, reject) => {
      let outLog = '';
      annotateChild.stdout!.on('data', data => {
        outLog += data.toString();
      });
      annotateChild.once('exit', () => resolve(outLog.trim()));
      annotateChild.once('error', reject);
    });
    output.toolResult(text);
    return;
  }
```

`openDashboardApp` checks `annotate` before `port`, so `--annotate` runs
`runAnnotateClient`, which writes `{ annotate, sessionName, workspaceDir }` to the
daemon socket and prints the result. The daemon's connection handler reveals that
session and runs `triggerAnnotate`. The annotate engine itself is unchanged. (No
`--pageId` needed: with only `sessionName`, the daemon's `reveal` calls
`revealSession(sessionName, workspaceDir)`.)

---

## Behavioral notes carried from the prototype

- The first annotate **blocks until a human is looking**: `triggerAnnotate`
  awaits `connectionLanded`. This is correct (no annotation with nobody watching);
  the new `Waiting for dashboard connection` log makes the blocked state legible.
  Keep a browser tab open on the URL.
- One global socket (`makeSocketPath('dashboard','app')`) — exactly one dashboard,
  owned by whoever wins `acquireSingleton`.
- The port daemon is a long-running service; annotate calls are ephemeral clients
  that spawn, dial the socket, block on the human, return on stdout, exit.

## Verified (prototype)

- `show --port=0` (headless) prints `Listening on <url>` + `Dashboard is running
  pid=` and serves HTTP (302 → `/index.html?ws=...`).
- A second `show` returns the **same** daemon pid (singleton ownership; no second
  dashboard).
- `show --annotate` spawns `dashboardApp.js --annotate --sessionName=...` (the
  socket client), connects to the single daemon (no second HTTP server), and
  blocks awaiting the human draw — instead of the old `runInSession` detour.
