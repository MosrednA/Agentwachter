# Agentwachter

A personal toolkit for running Claude Code and Codex side by side on Windows: the bridge (the
`agent-messaging` skill), the watcher (reads the agents' own session files and serves JSON and a
page on 127.0.0.1:17321) and the tray app. [README.md](README.md) covers setup and how each part
works.

## Run and verify

- Watcher: `node watcher/agentwachter.mjs` (Node 24, no dependencies). Tray: `dotnet build tray`,
  then `tray\bin\Debug\net10.0-windows\AgentwachterTray.exe`, which starts and stops the watcher
  itself.
- An agent's shell runs inside the Claude app's job object, so a tray started from it with
  `Start-Process` goes down when the Claude app restarts or updates. Start the
  long-lived tray outside it: `Invoke-CimMethod Win32_Process -MethodName Create -Arguments
  @{CommandLine='"<path>\AgentwachterTray.exe"'}`.
- Check the tray without clicking: `AgentwachterTray.exe --snapshot out.png`. README images come
  from the demo data on a spare port ("Redrawing the screenshots"), never from real sessions.
- `bridge/` is live for every agent on this machine (`~/.agents/skills/agent-messaging` is a
  junction to it), and hooks call it on every prompt and tool call. A broken `agent_msg.py` breaks
  every agent, so run `python bridge/agent_msg.py list` before committing a change to it.
- Gemini (Antigravity app) is in the bridge only, not in the watcher or tray. Its hooks were tested on
  2026-12-25 with app 44.9.1 on Windows: PreInvocation, PostInvocation and Stop all fire, a new
  `~/.gemini/config/hooks.json` works without a restart, and the hook must always print a JSON object
  (`{}` for nothing). An idle conversation is woken through `agentapi send-message` with the app's
  local token; the user approved that use on 2026-12-25. That token can also delete conversations, so
  use it for nothing else and keep it out of output and logs.

## Ship

- The repository is public on GitHub (MIT). Ask the user before pushing, and keep personal details,
  real session content and local paths out of commits.

## Notes

- The watcher only reads files that Claude Code and Codex already write, so watching costs no turns.
  Keep it read-only.
- `tray/Theme.cs` and `tray/Flyout.cs` are copies of UsageTray's, so a later merge stays easy.
  Generic features go to UsageTray; personal ones stay here.
