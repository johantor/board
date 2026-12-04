# board — Claude Code notes

This repository is the `board` Claude Code plugin: the plugin lives in `plugin/`. The
`johantor` marketplace lives in [johantor/plugins](https://github.com/johantor/plugins).

**Start with [AGENTS.md](AGENTS.md)**: the contributor guide (layout, validating, releasing,
conventions). It is the single source of truth for working in this repo. This file holds how
Claude works here, then the code map. **Keep it accurate: a PR that changes anything stated here
updates this file in the same commit.**

## Communication style

Use ASD-STE-100 (Simplified Technical English) when you speak to the operator: short sentences,
the active voice, one instruction per sentence, and the same word for the same thing each time.
This applies to what you say to the operator, not to what you write into the repository.

## Engineering rules

Every change follows
[`engineering-principles`](.github/skills/engineering-principles/SKILL.md). Read it before you
write code, and re-read your diff against it before you finish. Before you open a PR or push to
one, run the `board-review` skill on the diff and fix its Blocking and Warning findings first.

## Brevity

- **Replies**: the result first, then what the operator must decide. Under 150 words unless the
  operator asks for more.
- **Code comments**: explain *why*, in one or two lines. A longer rationale lives once, here or in
  `AGENTS.md`, and the comment points there.
- **Docs and PR bodies**: facts, not history. Before you add a paragraph, cut one.
- **Fixes**: prefer removing code to adding a parser. If a second review round finds new edge
  cases of the mechanism you already patched, stop and ask the operator: redesign, or accept the
  gap and list it in the README's *Known gaps*.

## Developing with crew

The repo carries a crew configuration in [.claude/crew.md](.claude/crew.md), so `/crew:feature`
and `claude --agent crew:lead` work here: `lead` plans and delegates each step to a worker
subagent that edits files in this working tree. It is ordinary in-repo development, not remote
execution. With the crew hooks loaded, reads and writes go through `Read`, `Edit` and `Write`,
not the shell, and nothing is pushed until the operator runs `/crew:pr`.

## Map

Paths in *Map* and *Gotchas* are relative to `plugin/`, the directory users install.

- `hooks/title.sh` — the title hook, on `SessionStart` and `UserPromptSubmit`, synchronous
  (`timeout: 5`), since Claude Code ignores `sessionTitle` from an async hook. It starts Node
  only when `<board dir>/titles/<session_id>` exists: a bash glob, with no fork, when no title
  waits at all, else a regex for `session_id` (about 4 ms). A title for a session that never
  prompts again would otherwise start Node on every prompt.
  `server/title.mjs` (`takeTitle()`) prints the `sessionTitle` output and deletes the file;
  `SessionStart` applies it only on `startup`, `resume` and `fork`, so a compact leaves it waiting.
- `hooks/decide.sh` — the decide hook, on `PermissionRequest` beside `capture.sh`, synchronous
  (`timeout: 600`). `server/decide.mjs` (`wait()`) returns at once when no board answers
  `isBoard`, else writes `decisions/<name>.wait` and polls every 300 ms for
  `decisions/<name>`, which `POST /api/decide` writes; `<name>` is `decisionName()`
  (`<sid>.<asker>.<call>`, `-` for the session), so two askers of one call never share it. A real session showed that Claude
  Code keeps the terminal prompt open while the hook runs and applies the first answer, but
  leaves the hook running after a terminal answer: so `wait()` tails the log and stops on the
  call's `PostToolUse(Failure)` from the same asker, a turn end, or its subagent's stop
  (`answered()`). The same
  call asked again starts a new hook that overwrites `.wait`; the older one sees it is not the
  owner and stops, so it never takes the newer prompt's answer.
- `hooks/capture.sh` — the capture hook, wired on 12 events in `hooks/hooks.json`, async on all but
  `PermissionRequest` and `SessionEnd` (synchronous, `timeout: 5`: the first lands before its
  tool runs, the second before the process exits; `capture.test.sh` asserts the split). A Bash
  wrapper, so shellcheck covers the entry point; it runs `node server/capture.mjs` and always exits 0.
- `server/capture.mjs` — `distill()` turns a hook payload into one record (`v`, `ts`, `e`,
  `sid`, plus per-event fields); `null` drops events the board ignores, such as a
  `permission_prompt` notification (PermissionRequest reports it). Strings are clipped so a line stays under 4 KiB: appends from
  several sessions then do not interleave; a PermissionRequest's `input` (the command, else the
  input as JSON) is cut verbatim, never whitespace-folded, at 700 characters (4 KiB at four bytes each, with the rest) and lands in the card's `open` entry with its `call`, which
  marks the prompts the page shows Allow and Deny for. A `TERMINAL_ONLY` tool (`AskUserQuestion`,
  `ExitPlanMode`) gets `terminal` instead of `input`: an allow carries no answer, so `decide.mjs`
  returns no decision for it. `gitInfo()` reads `.git/HEAD` as a file, no fork,
  and only a plain file of this user's (`readSmall`): a planted FIFO would block the read.
- `server/reduce.mjs` — `apply(board, record)` is the fold. Record kinds: hook events, `History`
  (backfill; fills gaps, never overrides a hook), `BoardArchive` and `BoardRename` (written by
  the server). A `BoardRename` title stays `pendingTitle` until a record carries it back: events
  with the old title are in flight until the title hook runs.
  A card keeps the session's own `turn` (`working`/`yourTurn`/`closed`, activity `doing`) apart
  from its `open` questions, keyed by who asked (`''` the session, `!error` a failed turn, else
  a subagent's `aid`) and by tool call: `capture.mjs` writes `call`, a hash of tool name and
  input, on PermissionRequest and PostToolUse(Failure), since PermissionRequest has no
  `tool_use_id`. `derive()` shows `needs` while any question is open, else `working` while a
  subagent runs after the turn ended (background agents), else the turn, so one
  answer never hides another. A PostToolUse closes only its own call's question; SubagentStop
  closes all of that subagent's; `PreToolUse` answers nothing (see Gotchas); an `idle_prompt`
  notification ends a turn that had no `Stop` (Esc, a denied prompt).
- `server/history.mjs` — reads the head and tail 256 KiB of each transcript, and only a file
  whose mtime and size changed since the last scan. The format is undocumented: every field is
  optional, a bad line is skipped.
- `server/paths.mjs` — the fixed paths, and `isMain()`, which compares real paths: a symlinked
  install otherwise never runs its main.
- `server/board.mjs` — the HTTP server, `createTail()` (byte offset, 4 MiB chunks, holds a
  partial line, replays when the file shrinks or its inode changes), `--port 0` for the tests,
  `--detach` (checks the port, spawns itself detached, waits for `/api/health`). Host allow-list
  against DNS rebinding. Session data needs the token in `<board dir>/token` (0600, created
  once), sent as `X-Board-Token`, or as `?t=` on `/api/stream` only (EventSource sets no
  header); never a cookie, which reaches every port on 127.0.0.1. The page takes `?t=` once into
  localStorage (origin-scoped, so per port). `isBoard` sends a nonce and checks the HMAC
  `/api/health` returns, so the token never goes to a squatter on the port. `POST /api/archive`, `/api/rename` and
  `/api/decide` need JSON, no foreign `Origin`, and a known session id that matches `SID_RE`
  (`paths.mjs`), so a hand-off file name (`writeHandoff()`: temp file, then rename) has no
  separator. `/api/decide` also needs the asker's call open on the card with an `input` and
  the `ts` the page showed (a retry of the same call is a new prompt), a waiting hook (its
  `.wait` file: a click stored for nobody could approve a later identical call), and no answer
  yet: the first answer stands. `/api/stream` opens with a full `state` event and then sends changed `cards`; the
  page loads from the stream alone, so no push falls between a snapshot and the subscribe.
- `server/public/` — the page. `columns.mjs` (the time rules, `STALE_MS`, `GONE_MS`, and
  `byRecency`: age group, then session start, so busy cards keep their place) and
  `resume.mjs` (the copied command, single-quoted) are imported by the page and the tests. The
  CSP is `default-src 'self'`: no inline script or style, so `theme.js` is a file, loaded
  before paint, and the icons are an inline SVG sprite in `index.html` that `icon()` uses: Phosphor
  regular paths (MIT, `THIRD-PARTY-NOTICES.md`), so a new icon is copied from `@phosphor-icons/core`.
  `manifest.webmanifest` and `icon.svg` (Phosphor `kanban`) make the page installable as an app;
  `start_url` is `/`, since the page keeps the token in localStorage.
  The footer shows `version` from the `state` event: the running server's, read from
  `plugin.json` at start, so an old detached server shows its own.
  `api.mjs` holds the page's server calls (the token, the stream, one `post()` per action), so a
  new action is one line there.
  The palette and fonts follow the crew site, `docs/style.css` in `johantor/crew`. `app.mjs` rebuilds a card only when its content changes and puts focus back on
  the same button (`data-action`): a push arrives every second while a session works.
- `commands/open.md` — `/board:open`, runs `board.mjs --detach --open`.
- `commands/autostart.md` — `/board:autostart on|off`, runs `board.mjs --autostart`, which
  writes or removes `<board dir>/autostart`. While that file exists, `capture.mjs` spawns
  `board.mjs` detached on `SessionStart`: the hook's one fork, opt-in and once per session. The
  child exits when a board already answers. Never written to Claude Code's settings.
- `tests/capture.test.sh` — the hook end to end, then `node --test tests/*.test.mjs` (reducer,
  columns, history, tail, server). Node is required; a missing one fails the suite.

## Gotchas

- The log path is fixed (`~/.claude/board`, `CLAUDE_BOARD_DIR`), not `CLAUDE_PLUGIN_DATA`: a
  server started from a terminal must find the file the hooks write.
- Async hooks append out of order. A `PreToolUse` and the `PermissionRequest` of the same call
  are milliseconds apart and land inverted often (a review measured up to 25 of 60), so no
  transition may depend on their order: that is why `PreToolUse` never leaves `needs`. Order
  that matters is bought with a foreground hook, not inferred: `PermissionRequest` is
  synchronous, so it always precedes its `PostToolUse`, and `SessionEnd` is synchronous and
  final (`ended`) until a new `SessionStart`, so a late async `Stop` cannot reopen the card.
- A subagent counts as running until its `SubagentStop`. If that event never lands, the card
  stays in Working; the `stale?` badge marks it after `STALE_MS`, and `SessionEnd` closes it.
- The page and the API still say `archive` (`/api/archive`, `BoardArchive`, `.archived`); only
  the labels say Hide. Renaming the record would orphan the hides in existing logs.
