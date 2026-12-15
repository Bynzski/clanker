# Changelog

All notable changes to Clanker Grid are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.13.1] - 2026-12-15

This release includes a Linux x64 AppImage only. No Windows build was produced for this tag.

### Changed

- Building from source now requires Node.js 22.22.2 or newer on 22.x, 24.15 or newer on 24.x, or 26+ for native module builds.

### Security

- Updated cross-spawn to address Windows batch command injection and tar to address archive extraction vulnerabilities in build tooling.

## [0.13.0] - 2026-10-31

### Added

- **Checkout dev-server settings (#143)** — save non-secret environment variables for a checkout's dev command without editing project files or starting the server. Stop the server before changing its settings; port selection remains project-controlled.
- **Browser address search (#220)** — search Google from the address bar, with explicit Search/Open actions and better-ranked local and website history suggestions. Search text is sent only when submitted.
- **Assistant session refresh (#218)** — reconnect to the same Hermes Bot Chat from its surface without starting a new conversation.
- **Observed worktree attachment (#211)** — confirm Attach and browse for an eligible Git-listed worktree reported by an agent, opening its Files and Source Control without moving or rebinding the agent.
- **Workspace pages and presentation (#89, #151)** — use up to nine pages per workspace, move panes between them, minimize/restore live panes, and open independent Browser panes. Saved page preferences never recreate ended processes or Browser sessions.
- **Unified New Agent launch (#166)** — choose Terminal or a supported harness, default to the project checkout, or explicitly select/create a validated linked worktree. Source Control can also create a worktree without launching a session.
- **Settings and Source Control management (#154)** — dedicated Settings destinations for appearance, layout, shortcuts, harnesses, accounts, Assistants, Git preferences, authentication and SSH targets. Source Control exposes Changes, History, Overview, Branches, Worktrees, Stashes, Remotes and Merge, with checkout-aware diff review, staging and commits.
- **Hermes Assistant profile details (#157)** — read-only capabilities, scheduled routines and recent runs, with roster visibility controls. Clanker does not schedule or operate Hermes jobs.
- **Native Hermes Assistant appearance (#182, #183)** — display existing PNG/JPEG avatars and edit Bot title/tagline with native revision checks while preserving profile identity and other metadata. Avatar replacement and SSH discovery remain deferred.
- **Hermes scheduled-task visibility (#182, #184)** — inspect named-profile and default-profile tasks separately, including paused tasks and recorded results. Unverified execution ownership is withheld; scheduler health remains Unknown and no scheduling controls are added.
- **Terminal image drops (#169)** — pass quoted paths for dropped local image files to ready local terminal/Assistant input without submitting the command; remote and unsupported drops are refused.
- **Development attention diagnostics (#152, #164, #179)** — bounded, redacted field logs and renderer receipt/presentation evidence, default-on for development builds. This is observational telemetry, not a claim that missing attention updates or actual pixel presentation have been fixed.

### Changed

- **Linux-only release artifact** — `0.13.0` ships as a Linux x64 AppImage. No Windows binary is produced for this tag; Windows remains best-effort supported with compatibility tests in Ubuntu CI.
- **Upgrade behavior** — saved workspace identities reopen, but live terminals, agents, Browser views and editor buffers are not restored after quitting. New Agent replaces the previous launch controls; saved recipe definitions remain stored while recipe execution is disabled.
- **Sidebar Files sizing (#226)** — drag the divider above Files, or use its keyboard controls, to adjust the vertical split while keeping workspace navigation accessible.
- **Agent and checkout workflow (#166)** — replace toolbar harness pills and the separate isolated-agent picker with New Agent; keep Git inventory authoritative and checkout contexts as scoped execution grants rather than worktree ownership.
- **Usage (#149, #161)** — move access to the status bar, share eligible local cached readings with Assistants, and offer compact quota/reset display with account-email masking.
- **Workspace switching and refresh (#176)** — narrow activation subscriptions, retain checkout-scoped snapshots, load Source Control resources on demand, coalesce equivalent session discovery and bound SSH refresh. Progressive startup restoration is only an assessment, not a shipped change.
- **App-owned dialogs (#168, #171)** — replace browser-native prompts and confirmations with shared styled dialogs.
- **Launch recipes (#89)** — temporarily disable their UI and execution/mutation routes while preserving saved recipe data unchanged.
- **Git and VCS feedback (#145, #154, #167)** — improve checkout-scoped operations, removal/occupancy protections, and the distinction between confirmed provider results and missing or stale results.

### Fixed

- **Renderer crash recovery (#197, #217)** — offer a Reload window prompt after abnormal renderer loss and log the failure in production. Reload restores saved workspace identities, not live terminals or unsaved editor buffers. The underlying native crash remains under investigation; local crash capture is available for diagnosis.
- **Conversation history refresh (#200)** — preserve the open dropdown and usable results while history refreshes.
- **OpenCode 2.x session attention (#189)** — follow the native TUI's verified selected root after `/new` and session switches, preserving permission/question waits and interruption tracking without letting unrelated server sessions claim the terminal.
- **Hermes owned-service shutdown (#187)** — wait for confirmed child exit after TERM/KILL, retain unverified cleanup ownership, block replacement until cleanup succeeds, and offer cleanup Retry even when Assistants are disabled. App quit drains all resource cleanups before reporting failures and exiting. Adopted/Desktop-owned backends are never stopped; native descendant cleanup remains separate investigation work.
- **OpenCode 2.x CLI compatibility (#189)** — report unsupported local startup-model, TUI-fork and AI-commit requests before execution instead of sending invalid flags, silently resuming a fork, or weakening commit isolation. Ordinary launch/resume and legacy 1.x behavior remain available; SSH compatibility is unchanged.
- **Explorer context menus (#207)** — keep file actions visible above native Browser panes, restoring Browser visibility when the menu closes.
- **Local Browser document links (#205)** — follow relative and file links within the local workspace, including links requesting a new window, while blocking remote pages and redirects from accessing local files. Keep the address bar in sync with local navigation.
- **New Agent checkout labels (#203)** — show the project checkout’s current branch and folder, identify the source of a new branch, and distinguish checking out an existing branch in a new worktree.
- **Hermes appearance and task refresh (#182, #184)** — coordinate explicit refresh, preserve valid concurrent task reads during cosmetic saves, reject stale profile/connection results and redact known credentials/private profile homes before truncating display metadata.
- **Agent-attention state handling (#152, #162)** — harden acknowledgements, foreground/native-session correlation and provisional Stop handoffs. Native hook gaps and intermittent missing updates remain under investigation.
- **Checkout and session safety (#147, #159, #166)** — protect in-use checkouts against unsafe cleanup, refuse unregistered observed directories as launch authority, and validate repository initialization and worktree adoption.
- **VCS credentials and CI summaries (#145, #165, #173)** — fail closed on invalid decrypted credentials and do not represent unknown PR/review/CI results as success.
- **Production dead-code gate (#175)** — require valid Fallow baseline identities and reject stale exemptions.

### Removed

- **Checkout relocation via MCP (#166)** — retire agent-requested checkout create/complete lifecycle tools and the automated session-relocation chain. The opt-in authenticated Clanker MCP bridge remains read-only workspace context; normal Git tools and native history/resume are unchanged.
- **Obsolete checkout launch surfaces (#166)** — retire the sidebar worktree inventory, old isolated-agent picker and separate harness pills in favor of New Agent and Source Control.

### Security

- **Runtime and dependency updates** — upgrade Electron to 43.8.6 and update body-parser, undici and zod to resolve high-severity dependency findings, including compromised-certificate mitigation. No audit exceptions or packaging-tool downgrades.
- **Build tooling (#222)** — update Vite to 8.1.6 to address development-server/editor middleware advisories and restore the dependency audit's high/critical gate without exceptions.

## [0.12.0] - 2026-10-08

### Added

- **Status-bar Usage widget** — optionally pin harness quota chips showing remaining capacity and a coarse reset countdown. The widget prefers the five-hour window when available, otherwise the weekly window.

### Changed

- **Quieter sidebar and Usage controls** — dev-server rows use compact status icons and actions, with details in tooltips and the failure dialog. Usage now opens from the bottom-right status bar instead of the toolbar.
- **Linux-only release artifact** — `0.12.0` ships as a Linux x64 AppImage. No Windows binary is produced for this tag; Windows remains best-effort supported with compatibility tests in Ubuntu CI.

### Fixed

- **AI-assisted commit messages** — generation covers the final working tree, including bounded untracked-file content, respects the selected managed account and model, and uses completed native responses rather than reasoning traces or partial output. Concurrent requests, closed workspaces and shutdown are handled safely; commit-message bodies are preserved.
- **Dev-server lifecycle and cleanup** — stopping, closing a workspace and quitting verify process-group termination even when npm exits before its children. Incomplete cleanup remains owned and blocks checkout removal or replacement launches. Unexpected exits retain diagnostics, busy-port failures identify the conflict without stopping unrelated processes, and server readiness is separate from process startup.
- **Directory suggestions** — choosing a local or SSH folder keeps suggestions closed until further interaction, so another Enter opens the chosen folder instead of selecting a child.

## [0.11.0] - 2026-10-08

### Added

- **Hermes Assistants** — optionally connect to a local `hermes serve` backend and open your named Hermes profiles as persistent Assistant surfaces with their canonical Bot Chat and an independent embedded Browser. Clanker can optionally start the local Hermes service when needed; the ordinary Hermes launcher in the toolbar is unchanged and does not need any of this. The feature is hidden when the Hermes CLI is not installed.
- **Clanker MCP bridge (opt-in)** — let Claude, Codex, OpenCode and Pi agents launched locally read workspace context (`clanker_context`) over an authenticated, loopback-only connection. Enable **Clanker bridge (MCP)** per harness in Settings → Harness Defaults. It is off by default, never edits project or user MCP configuration, and is revoked when the terminal exits. Pi receives context only; other harnesses and SSH workspaces are not supported.
- **Agent-requested isolated checkouts** — with the Clanker bridge on (and agent attention enabled), a Claude, Codex or OpenCode agent can ask Clanker to move its own conversation into a new isolated worktree and, when its work is merged, back to the main checkout. Clanker resumes the same conversation in the new checkout, moves the pane over, and only then removes the old worktree (and, if asked, deletes the branch when Git considers it merged); the agent never runs `git worktree remove` itself. Claude is moved immediately; Codex and OpenCode finish their turn first and are then resumed in the new checkout (OpenCode through its own native session-move). OpenCode chat history is now read from inside the workspace, so conversations that live in a worktree are found. Both are told to use these tools instead of their own worktree features. Outcomes, including anything left in place, are shown in the status bar.
- **Isolated agents in one workspace** — **New isolated agent** launches a harness into a new branch, an existing branch without a checkout, or an existing linked worktree. Agents show their checkout branch, unused attached checkouts remain available, and Git's Worktrees section manages removal, confirmed unlock, and pruning of missing records without deleting branches.
- **Local checkout dev servers** — run a detected npm/pnpm/yarn/bun `dev` script from an agent's sidebar row, independently for each checkout, without adding a terminal pane. Servers survive conversation closure and stop when their workspace or app closes. Missing dependencies offer confirmed **Install…** in a visible checkout-bound shell; installation never starts the server automatically. Failed servers expose a diagnostics dialog with **Copy for agent**.
- **Markdown preview** — switch Markdown editor tabs between **Edit** and **Preview**, including unsaved text, tables, task lists and code blocks. Relative file links stay inside the tab's checkout; external HTTP(S) links open safely. Raw HTML is disabled and images are placeholders, not automatic file or network requests.
- **App notifications** — workspace-labelled notifications and recent history keep errors and outcomes available after a toast disappears. With Browser visible, a compact notification chip sits above the native page instead of being hidden behind it.

### Changed

- **Workspace-only opening and restart** — the normal shell opens immediately; **Open Workspace** chooses a local or SSH folder and adds an empty workspace, without the old launcher's harness/model or terminal-count selection. The previously open workspace set, order and active selection are revalidated on restart. **Upgrade change:** ordinary pane layouts and Notes visibility are no longer restored; terminals, Browser views and editor tabs do not restart. Notes content is retained, and recipes still explicitly launch work and apply saved layouts.
- **Assistants without a workspace** — enabled named Hermes Assistants are reachable from the normal sidebar or Tabs strip even with no workspaces open. Their terminal and Browser remain independent of workspace tools and directories.
- **Compact workspace controls** — agent and Assistant rows are quieter, with inline dev-server controls. Open Workspace supports typed local paths, directory suggestions, folder browsing and starting-directory preferences alongside the SSH chooser.
- **Pane names** — terminals receive randomly selected Grateful Dead-inspired names from a larger pool, unique within each workspace.
- **Linux-only release artifact** — `0.11.0` ships as a Linux x64 AppImage. No Windows binary is produced for this tag; Windows remains best-effort supported with compatibility tests in Ubuntu CI.

### Fixed

- **Checkout-aware files** — Explorer follows the focused terminal's registered checkout or a focused editor tab's pinned checkout. Editor tabs keep their own root for save/reload, identical relative filenames in different checkouts stay distinct, and dirty buffers survive checkout removal with an unavailable notice. SSH refresh monitors the focused checkout without treating connection failures as deletion.
- **Agent location and external worktree changes** — branch labels follow native reported location where available. Refresh and lifecycle/focus checks reconcile worktrees changed outside Clanker; removed checkouts are labelled and unused stale contexts are retired safely.
- **Chat history freshness** — reopening history refreshes native metadata immediately. A failed provider no longer hides other providers' conversations; warnings remain visible and failed refreshes preserve the last useful list. Resume/fork reverify native identity and checkout routing instead of trusting display metadata.
- **Terminal startup and resume sizing** — new and resumed terminals start with measured pane dimensions and preserve ordered startup output, reducing clipped or incorrectly sized harness interfaces.
- **Accidental app closure** — closing or quitting asks for confirmation while terminals, account sign-in or a Clanker-owned Hermes backend are live; keeping Clanker open leaves that work running. A standalone checkout dev server does not currently trigger that confirmation.
- **Agent attention recovery** — status is restored from main-owned snapshots across renderer changes, with failures and interruptions distinct from completed turns. Pi reports native foreground dialog waits and uses its final settled outcome, rather than intermediate events, to classify completion.
- **Isolated-checkout handoff and cleanup** — Codex identity is recovered from native session starts; checkout transitions recheck conversation, turn and workspace authority across async work. Cleanup can preserve ignored-only contents without treating tracked or untracked changes as safe to discard. No provider enables same-turn live relocation.
- **Isolated-agent conversations in chat history** — conversations held by agents launched into a worktree now appear in the workspace's chat history (local and SSH), labelled with their branch (or `branch · removed` once the checkout is gone). Resuming one launches into that worktree's checkout context (adopting it first when needed). If the worktree was removed, Claude, Codex and Oh My Pi resume in the main checkout and say so; Pi, OpenCode and Antigravity can only continue in their original directory, so Clanker offers to recreate the worktree from its branch (after confirmation) or explains why it cannot. Directories that were never this repository's worktrees stay out of history.
- **Windows harness PTY safety** — local harness terminals and resumed sessions now resolve their final command through the bounded Windows PTY planner instead of constructing raw `cmd.exe /c` invocations, so unusual paths and arguments can no longer be misinterpreted by the shell.

## [0.10.0] - 2026-10-03

### Added

- **Automatic SSH browser previews** — discover workspace-owned remote HTTP/HTTPS services, allocate desktop loopback forwards automatically, and open a single unambiguous service in the embedded Browser. Multiple services and manual forwarding are available from a compact Browser control.
- **Harness usage** — a Usage button in the toolbar shows subscription quota windows, remaining capacity and reset times for Codex, Claude, Oh My Pi, Hermes and Antigravity in the active local or SSH workspace, using the harness's own CLI and sign-in. Choose which providers appear with **Show in Usage** in Settings → Harness Defaults.
- **Harness accounts** — optionally add managed Codex and Claude accounts in Settings → Harness Defaults, pick which one future launches use, and see each account's usage. Resume and fork keep using the account that owns the conversation. Without added accounts nothing changes, and accounts are local-only for now (SSH workspaces report them as unavailable).
- **Customizable keyboard shortcuts** — Settings → Keyboard shortcuts… lets you rebind, unbind and reset commands, with conflict detection. New defaults include Open Settings (`Cmd/Ctrl+,`), Toggle Explorer (`Cmd/Ctrl+B`) and browser tab shortcuts (`Cmd/Ctrl+L/T/W/R`, `Ctrl+Tab`). Each surface handles only its own commands, so application shortcuts never take keys from a focused terminal or browser page.
- **Terminal zoom** — zoom follows focus: `Cmd/Ctrl` `+`/`-`/`0` and `Ctrl`+wheel resize the focused terminal's font, the focused browser tab, or the whole app.
- **Remote harness models** — when opening an SSH workspace, the launcher asks the host for its own model list for Codex, OpenCode, Pi, OMP and Antigravity and shows a picker (with Use harness default first) when the host returns a real catalog; otherwise the host default applies.
- **Annotation handoff to SSH agents** — Send to agent in Browser annotation now works for eligible remote agent terminals in the matching workspace.

### Changed

- **Sidebar navigation by default** — new installs list workspaces in the sidebar; Tabs remains available under Settings → Appearance. In sidebar mode the workspace toolbar docks into the title bar instead of taking its own row.
- **Collapsible workspace rail** — drag the sidebar edge narrow (or use Collapse sidebar) to shrink it to an icon rail that shows each workspace's mark followed by its agents' harness icons with live attention dots; drag the edge or use Expand sidebar to open it again at its previous width.
- **Files pinned to the bottom of the sidebar** — WORKSPACES fills the sidebar; FILES sits collapsed at the bottom and grows upward (to half the sidebar) when opened. Browser and Notes are icon toggles on the right of the toolbar.
- **Remote folder chooser** — browsing SSH directories now works like a desktop file chooser: back/up/home, clickable breadcrumbs with a typed location (`~` supported, Ctrl+L), places, single-click to select and double-click to open, and a footer showing the folder that will be chosen.
- **Compact, unified interface** — the toolbar groups new-terminal launchers and Git; a shared type scale, control heights and dialog header/footer now apply across dialogs, menus, the Git menu, Settings, the launcher and the file explorer. Enabled primary buttons are visually distinct from disabled ones, and destructive row actions stay quiet until hovered.
- **Chat History and Usage open instantly** — a few seconds after a local workspace has finished opening, and only when the app is idle, its conversation history and usage are read once in the background (SSH workspaces are never probed in the background). Opening either panel shows those results immediately and refreshes them quietly; opening a workspace is never slowed down.
- **Agent attention shows only what needs you** — idle agents show nothing instead of an "Unknown" icon, working agents show a spinner, questions stay yellow until answered, and a finished turn is green only until you focus that agent.
- **Quieter focus and account rows** — text fields show focus as a tinted border with a faint halo instead of a thick outline ring, and harness accounts in Settings are compact lines with a small Add account action instead of boxed rows.
- **Startup splash** — the window opens immediately on the app logo, in your saved theme, instead of staying blank while the interface loads.
- **Shared shadows, sizes and borderless inline actions** — menus, dropdowns and dialogs use the shared elevation shadows; browser controls, model pickers and the launcher's target picker sit on the shared control heights; close, edit, star and clear buttons in tabs, pane headers and list rows are borderless icons (the terminal pane's close matches the editor and notes panes).
- **Workspace tabs** — Tabs mode shows workspaces as compact chips centred in the title bar, with an accent underline on the active one and borderless close, rename and new-workspace buttons.
- **Theme previews** — Settings → Appearance shows each theme as a miniature preview painted with its real colours, and workspace navigation is a Tabs/Sidebar toggle.
- **Conversation History replaces Workspace Tasks** — Chat History now contains only harness-native conversations. The durable per-launch task records introduced in `0.6.0` no longer exist: local and SSH harness launches and native resumes write no application-level task state, and any `taskSessions` data persisted by earlier builds is deleted once at startup. Resuming an old conversation is unchanged — open Chat History, expand a harness, and select the conversation.
- **Fit All Panes** — now keeps your pane arrangement and only rebalances split sizes instead of rebuilding the layout, and its default shortcut moved from `Cmd/Ctrl+Shift+F` to `Cmd/Ctrl+Alt+F` (rebindable).
- **Browser returns where it was** — hiding and re-showing the Browser puts it back in its previous place in the layout for the rest of the session; otherwise it opens at the right edge. The toolbar's Browser button is the only show/hide control.
- **Clearer SSH connection errors** — when OpenSSH itself fails, Clanker names the cause (authentication, host key, DNS, refused, unreachable, timeout, lost connection) instead of showing raw output, and the launcher's remote-home lookup has a Retry that keeps your typed path.
- **Linux-only release artifact** — `0.10.0` ships as a Linux x64 AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

### Fixed

- **Keyboard focus outlines** — sidebar rows, workspace tabs, rail items, window controls and folder-chooser rows now show their own compact focus outline; a global rule had been overriding them with a large offset ring that overlapped neighbouring rows.
- **Usage lists only installed harnesses** — harnesses missing from the workspace's environment are hidden from Usage (and never probed) instead of being listed as "Not installed in this environment".
- **Git menu stays on screen** — the Git menu opens from the toolbar's start and is kept inside the window, so it no longer runs off the left edge when few launchers are shown or the sidebar is collapsed.
- **Open Workspace in the collapsed rail** — the add button sits directly under the open workspaces instead of at the bottom of the rail.
- **Window dragging from the toolbar** — in sidebar mode the empty stretch of the docked toolbar drags the window again; previously only the brand area did.
- **SSH preview recovery and isolation** — development servers can stop and restart without recreating healthy SSH tunnels. Private SSH workspace Browser sessions prevent loopback cookies and storage from leaking between unrelated remote workspaces.
- **Agent attention accuracy** — status now follows each harness's native lifecycle: permission requests show as needing input until resolved, subagent, child-session, background and stale events are ignored, a Claude turn that ends on an API error shows as settled, and an interrupted Codex turn clears without a completion alert. Out-of-order hook events can no longer leave a pane stuck on Needs input, and resuming a conversation keeps its attention state. Codex attention now uses Codex's native hooks, which Codex may ask you to review once (`/hooks`).
- **Selected harness kept during discovery** — a workspace's chosen harness is no longer cleared while harness discovery for its environment is still loading or fails; it is only reset after a successful discovery shows it is unavailable.

## [0.9.0] - 2026-10-01

### Added

- **Application appearance themes** — choose Dark, Light, or Slate in Settings; the selected theme applies to the interface, terminals, editors, and diffs and is restored at startup.

### Changed

- **Workspace launcher** — unified local and SSH workspace selection, with searchable location and model pickers and clearer launch readiness for worktrees.
- **Application branding** — refreshed the app icon, title bar, and launcher identity.
- **Linux-only release artifact** — `0.9.0` ships as a Linux x64 AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

### Fixed

- **Workspace launch plans** — keyboard shortcuts preserve mixed harness and terminal selections when opening a workspace.
- **Worktree launch readiness** — worktree management remains available without a terminal selection, while creating or opening a worktree clearly requires a ready terminal launch.

## [0.8.0] - 2026-09-30

### Added

- **SSH workspace roots** — configure a default directory per SSH target, with canonical-path resolution and automatic fallback when it is unavailable.
- **Remote file monitoring** — Explorer and clean editor tabs refresh from bounded, batched SSH polling; unsaved buffers are preserved and flagged when remote files change.
- **Remote worktrees** — discover, open, create, and inspect linked checkouts from an open SSH repository. Clean, inactive checkouts without submodules can be removed with a preserved recovery copy while keeping their branch.
- **Remote Agent Attention** — opt in to native lifecycle badges for SSH Codex, Claude, OpenCode, Pi, OMP, Antigravity, and Hermes launches using terminal-scoped host credentials.
- **SSH browser previews** — forward an explicit remote IPv4 loopback port into the workspace Browser, with connection checks, error reporting, and cleanup on stop or workspace/app closure.
- **Remote session history and recovery** — discover and resume Codex, Claude, OpenCode, Pi, OMP, and Antigravity conversations on the owning host. Saved tasks verify known sessions and associate new conversations only when launch evidence identifies a unique owner; supported native forks create new tasks.
- **Workspace tab reordering** — drag tabs or use Alt+Shift+Left/Right on a focused tab; the chosen order is retained when workspaces reopen.

### Changed

- **SSH workspace context** — workspace tabs and the status bar show the remote environment, and launch failures display their error details.
- **Linux-only release artifact** — `0.8.0` ships as a Linux x64 AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

### Fixed

- **Browser selection** — delayed tab creation, navigation, and bounds updates respect newer tab selections and workspace switches without bringing a background page into view.
- **SSH resource cleanup** — renderer loss and app shutdown retire remote terminals, file polling, previews, and attention launch files; shutdown waits for started resource cleanup.
- **Remote worktree recovery** — pending removal reservations survive restarts and protect equivalent SSH aliases until host completion is verified. Damaged recovery state preserves its evidence and blocks remote opens and worktree operations while allowing the app to start.
- **Workspace tab controls** — dragging rename or close icons no longer starts a tab reorder.

## [0.7.0] - 2026-09-29

### Added

- **SSH remote workspaces** — first-class environment and canonical-path identity, remote terminals, Explorer, Git, and harness discovery through system OpenSSH. Local and remote workspaces with the same path can coexist.
- **SSH workspace directory chooser** — browse remote directories before opening a workspace, create new folders directly from the picker dialog, and use home/workspaces defaults and remote path suggestions.

### Changed

- **Linux-only release artifact** — `0.7.0` ships as a Linux AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

### Fixed

- **Workspace notes and layouts** — local and SSH workspaces sharing a path now retain separate layouts, note content, and notes visibility; existing path-only local settings remain readable.
- **Remote task shutdown** — tasks from SSH workspaces become unavailable with a clear recovery explanation instead of appearing resumable.

## [0.6.0] - 2026-09-28

### Added

- **Workspace launch recipes** — capture workspace layouts, terminals, shell commands, harness sessions, and browser URLs into reusable recipes, with command previews before execution.
- **Task session recovery** — restore and resume interrupted agent task sessions across app restarts using native harness CLI resume mechanisms without replaying prompts.
- **Debug mode DevTools** — open detached DevTools automatically when launched with `--debug` or `CLANKER_DEBUG=1`, and toggle DevTools with `Ctrl+Shift+I` or `F12`.

### Changed

- **One-click terminal launch** — each terminal or harness button in the header now opens that terminal directly; the separate **New Terminal** button has been removed.
- **Workspace gate controls** — configure default harness models and flags directly from the workspace launcher gate.
- **Workspace performance** — faster session history discovery, concurrency limits for session file scans, and optimized file explorer rendering.
- **Linux-only release artifact** — `0.6.0` ships as a Linux AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

### Fixed

- **Git status polling** — serialized polling ensures background status queries from a previous workspace do not overwrite status after switching workspaces.

## [0.5.0] - 2026-09-28

### Added

- **Antigravity harness** — launch Antigravity sessions with harness discovery and keyboard selection.

### Fixed

- **Hermes YOLO mode** — applying `--yolo` through harness Extra Flags now enables the approval bypass in the Hermes TUI backend.
- **Browser visibility after opening a workspace** — closing the workspace launcher now releases its browser overlay from the workspace that opened it, so returning to that workspace restores the native browser view.

### Changed

- **Linux-only release artifact** — `0.5.0` ships as a Linux AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

## [0.4.0] - 2026-09-27

### Added

- **Oh My Pi harness** — launch Oh My Pi sessions, discover models, resume chat history, track agent attention, and use AI-assisted commit messages.
- **Hermes harness** — launch Hermes sessions and discover available models.

### Fixed

- **Chat history titles** — disambiguate duplicate titles so sessions remain distinguishable.

### Changed

- **Linux-only release artifact** — `0.4.0` ships as a Linux AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

## [0.3.0] - 2026-09-26

### Added

- **Task worktrees** — create and open linked Git worktrees from the workspace launcher. Closed worktrees can be removed with checks for local files and a path-and-branch confirmation.
- **Agent attention** — opt in per harness to show turn and input status on named terminal panes and workspace tabs, with a shortcut button to jump to a pane needing attention.
- **Annotation handoff** — review a browser element annotation and send it to an eligible live agent pane, or copy the message.
- **Reorderable browser tabs** — switch pages from a tab strip and rearrange tabs by dragging or keyboard.

### Changed

- **Workspace identity** — tabs and the status bar show clearer project and checkout context; worktree selection verifies the repository and avoids generated worktree containers.
- **Explorer layout** — Explorer is a resizable left sidebar, separate from movable panes. Saved layouts containing an Explorer pane are migrated.
- **Workspace memory use** — the active workspace and two recent inactive workspaces keep mounted renderer surfaces; older inactive surfaces are recreated when selected, while terminal sessions continue.
- **Linux-only release artifact** — `0.3.0` ships as a Linux AppImage. No Windows binary is produced for this release; Windows remains covered by CI validation.

### Fixed

- **Browser tab switching** — delayed bounds updates no longer bring the previous native page back into view after a switch.

### Security

- **Dependency audit cleanup** — updated Electron and dependencies so `npm audit --audit-level=high` reports zero vulnerabilities.

## [0.2.5] - 2026-07-21

### Added

- **First-class pane docking** — terminals, Browser, Editor, and Notes can be moved to workspace edges or split beside a specific pane, with center-drop swapping and an exact destination preview. Explorer remains a separate left sidebar.
- **Layout undo and persistence** — pane moves and splitter resizing can be undone, while layout topology and split ratios are restored per workspace path across app launches.

### Changed

- **Larger pane drag surfaces** — pane headers now provide a generous, consistent drag target while preserving interactive controls.
- **Linux-only release artifact** — `0.2.5` is released as a Linux AppImage. Windows remains covered by the shared validation workflow, but no Windows binary is produced for this patch release.

### Fixed

- **Browser alignment while zoomed** — native browser bounds now account for renderer zoom independently from monitor scaling, keeping embedded content aligned with its placeholder.
- **Explorer layout consistency** — legacy workspace restoration, state resets, and layout normalization preserve Explorer visibility without orphaned or missing leaves.
- **Persisted utility-pane layouts** — reopening a workspace regenerates runtime state for saved Browser, Explorer, Editor, and Notes leaves instead of destructively collapsing their topology.
- **Splitter undo rendering** — restoring a saved split ratio now updates mounted panel groups without generating phantom undo entries.
- **Windows layout keys** — workspace paths with equivalent casing map to the same persisted-layout key on Windows.

### Security

- **Dependency audit cleanup** — refreshed vulnerable transitive dependencies so `npm audit --audit-level=high` reports zero vulnerabilities.

## [0.2.4] - 2026-07-17

### Added

- **GPU diagnostic** — added `npm run diagnose:gpu` to report Electron/Chromium GPU feature status and verify WebGL 1 and WebGL 2 context creation inside a sandboxed `WebContentsView`.
- **Clickable terminal links** — HTTP(S) URLs in terminal output open in a new in-app browser tab, while file references contained within the active workspace open directly in the editor.

### Changed

- **Linux-only release artifacts** — `0.2.4` is released as a Linux AppImage. Windows targets remain configured and covered by the shared validation workflow, but Windows binaries are not produced for this patch release.

### Fixed

- **Browser WebGL and hardware acceleration** — removed the legacy global hardware-acceleration disablement and redundant `--disable-gpu` switch so embedded browser tabs can use WebGL, WebGPU, GPU compositing, and accelerated rendering when supported by Chromium.

## [0.2.3] - 2026-07-03

### Added

- **Explorer typing filter** — a filter input above the file tree narrows the visible entries by name as the user types. Matching is case-insensitive and substring-based; ancestor directories of matches stay visible, and a collapsed directory with a matching descendant is force-expanded for the duration of the filter without mutating the persistent expansion state. Empty filter restores the original view; a non-matching filter shows "No matches". Press `/` while the tree is focused to jump to the filter; press `Escape` inside the filter to clear (or blur when already empty). The filter only sees entries currently loaded into the tree (consistent with the explorer's lazy loading) — unloaded subdirectories are not crawled. Resolves #3.
- **Local notes pane** — added a workspace-scoped Notes pane that can be toggled from the header, dragged into the pane layout, and persisted locally by workspace path.
- **Harness visibility controls** — harness defaults now include a visibility toggle. Harnesses remain visible by default, and hidden harnesses are removed from the top bar and workspace gate without disabling previous-chat resume for installed harnesses.

### Changed

- **Linux-only release artifacts** — `0.2.3` is prepared as a Linux AppImage release. Windows build targets remain configured and tested on a best-effort basis, but Windows artifacts are not produced for this patch release.

### Fixed

- **Folder picker directory creation on KDE/Linux** — native workspace/base-directory pickers now allow creating a new directory from the picker dialog where the platform file chooser supports it.
- **New terminal focus** — newly created or activated terminal panes now focus xterm directly once the runtime is ready, so mouse and keyboard input work without an extra click.
- **Harness PATH precedence** — harness command discovery and spawning now prefer user CLI bin paths before system PATH entries, matching common npm/global CLI installs.
- **Previous-chat availability** — previous chat discovery now returns only sessions whose harness command is currently available, and session invocation rejects stale sessions if the harness has been removed.
- **Explorer file/folder creation in empty directories** — clicking "New File" or "New Folder" on an empty workspace silently failed because `FileTree` returned the "No files" placeholder before the inline create input could render. The early-return now defers to an in-progress root-level create so the input appears and the IPC fires. Resolves #34.
- **Silent failures on explorer file operations** — `fileCreate`, `fileDelete`, and `fileRename` failures other than `FILE_IN_USE` previously only logged to the console. All failures now surface via `window.alert` with the underlying error message so the user knows the action did not complete.
- **Create-in-collapsed-folder edge** — selecting a previously-loaded but currently-collapsed subdirectory and clicking "New File" used to silently fail because the create input only renders inside expanded directories. `startCreating` now auto-expands the parent before opening the input.

### Removed

- **Fastfetch launch-screen setting** — removed the unused fastfetch setting and related IPC/test plumbing.

### Security

- **Dependency audit cleanup** — refreshed vulnerable transitive dependencies so `npm audit --audit-level=high` reports zero vulnerabilities.

## [0.2.2] - 2026-05-13

### Changed

- **Codex model discovery uses CLI** — replaced the `~/.codex/config.toml` read + hardcoded fallback list with a call to `codex debug models`, which returns a live JSON catalog from the running binary. Only models with `visibility: "list"` are surfaced. Results are cached with the existing 1-hour TTL; discovery failure returns an empty list rather than stale hardcoded data.
- **Claude model selector replaced with free-text input** — the Claude harness has no model-listing command, so the dropdown (which previously showed four hardcoded model IDs) has been replaced with a plain text input. Users can type any model identifier accepted by the CLI (e.g. `claude-sonnet-4-6`, `opus`).
- **Harness flags replaced with free-text input** — the per-harness boolean toggle (yolo / pure / dangerously-skip) has been replaced with a free-text "Extra flags" field. Any flags the CLI accepts can be entered. Codex and Claude show their conventional flags as placeholder text (`--yolo` and `--dangerously-skip-permissions` respectively). The `--pure` mode for OpenCode is removed; users who want it can type it manually. Existing stored flag strings carry forward without migration.

### Fixed

- **Validation pipeline restored** — updated stale IPC/settings tests, removed a jsdom form-submission warning in the git branch form, refreshed vulnerable transitive lockfile entries, and aligned workspace-tab tests with the intentionally count-free tab UI so `npm run validate` passes cleanly.
- **Browser local-file navigation** — the browser address bar now preserves explicit `file://` URLs and converts absolute POSIX/Windows file paths into file URLs instead of incorrectly prefixing them with `https://`. The main-process navigation pipeline now allows local files only for trusted app-initiated navigation while keeping web-initiated navigation and external-open handling restricted to safe remote protocols. Resolves #33.

### Removed

- **`MODEL_DISCOVERY_FALLBACKS` entries for codex and claude** — codex now discovers models from the CLI; claude intentionally returns no models. The hardcoded fallback lists for both harnesses are gone.
- **`harnessFlags` toggle abstraction** — `harnessFlagsFromToggle`, `harnessToggleFromFlags`, and `HARNESS_FLAG_MAP` have been removed. The `harnessFlags` module now only exports `HARNESS_FLAGS_PLACEHOLDER` for placeholder hint text.

## [0.2.1] - 2026-04-30

All 30 commits since v0.2.0 have been included. Notable changes include major decomposition of Header and BrowserPanel into focused modules, annotation controller refactoring, Windows CI test hardening, and removal of the pane-locking feature set.

### Added

- **HarnessDefaultsSection component** — extracted settings UI for managing per-harness model defaults and command flags into its own component.
- **BrowserUrlInput component** — extracted URL bar rendering and autocomplete into its own component, replacing inline JSX in BrowserPanel.
- **useBrowserBoundsLifecycle hook** — extracted browser WebContentsView bounds management into its own hook.
- **useBrowserPanelActions hook** — extracted browser toolbar actions (back, forward, reload, zoom) into its own hook.
- **useBrowserUrlAutocomplete hook** — extracted URL history autocomplete logic into its own hook.
- **useDropdownBehavior hook** — extracted dropdown open/close state and keyboard handling into its own hook.
- **useHeaderSettings hook** — extracted settings panel state and logic from Header into its own hook.
- **annotationCaptureParser module** — extracted annotation capture parsing from the controller into a focused module with its own unit tests.
- **annotationMarkdownFormatter module** — extracted annotation markdown formatting from the controller into a focused module with its own unit tests.
- **explorerActionHandlers module** — extracted file-explorer action handlers (create, rename, delete, move) into a dedicated module.
- **contractTestFactory for VCS providers** — shared test factory reducing 600+ lines of duplication across GitHub, GitLab, and Bitbucket contract tests.
- **`.fallowrc.json`** — fallow configuration teaching it about the Electron architecture: Vite entry points (`main.tsx`, `index.html`), the renderer ambient declaration `electron.d.ts`, and `shared/types/credentials.ts` (whose IPC types are only consumed via the ambient declaration). An override turns off `unresolved-imports` for `electron.d.ts` since fallow can't resolve relative imports out of `.d.ts` files. Drops unresolved-import noise from 45 to 0 and unused-file noise from 5 to 2 (both genuine). Resolves #8.

### Changed

- **Header decomposed** — extracted settings state logic and dropdown UI into `HeaderRightControls.tsx`, `HarnessDefaultsSection.tsx`, `useDropdownBehavior.ts`, and `useHeaderSettings.ts`. Header surface complexity reduced by ~600 lines with behavior preserved.
- **BrowserPanel decomposed** — extracted URL autocomplete, toolbar actions, and bounds lifecycle into focused modules (`BrowserUrlInput.tsx`, `useBrowserBoundsLifecycle.ts`, `useBrowserPanelActions.ts`, `useBrowserUrlAutocomplete.ts`). BrowserPanel surface complexity reduced by ~450 lines with behavior preserved.
- **FileExplorer decomposed** — extracted action handlers into `explorerActionHandlers.ts` and TreeNode render helpers from `FileTree.tsx`. Keyboard action mapping refined.
- **GitRemotesSection decomposed** — extracted list rendering and form-input helpers into focused sub-modules.
- **WorkspaceGate keyboard actions mapped** — keyboard shortcuts in the workspace gate are now properly wired to their handlers.
- **Session history discovery refactored** — `discoverCodexSessions` and `discoverPiSessionFile` decomposed into focused helpers while preserving behavior.
- **Annotation runtime refactored** — `inferElementRoleInContext` decomposed; region/tag mapping and collection classification extracted into helper functions.
- **Annotation controller refactored** — capture parsing and markdown formatting moved to dedicated modules (`annotationCaptureParser.ts`, `annotationMarkdownFormatter.ts`), reducing controller complexity.
- **Drag-handle context extracted to its own module** — moved `DragHandleContext` and the `useDragHandle` hook out of `DynamicPaneLayout.tsx` into `dragHandleContext.ts`. Pane components and the file explorer now import the hook from the new module instead of from `DynamicPaneLayout`, breaking three circular import edges (`DynamicPaneLayout` ↔ `BrowserPanel` / `EditorPane` / `TerminalPane`). Pure refactor, no behavior change. Resolves #9.
- **`validateWorkspaceConsistency` decomposed** — split the 130-line invariant checker into five focused sub-validators (workspace, terminal, layout, browser, editor) along its existing `[W*][T*][L*][B*][E*]` section markers. The public function is now an 8-line orchestrator that concatenates their results. Cyclomatic complexity drops from 59 to ≤19 per sub-validator (largest is the layout block); behavior is identical and all 136 existing tests pass unchanged. Resolves #10.
- **Pane insertion fallback** — layout insertion now falls back to the largest leaf by area (without lock gating) when there is no active terminal target.

### Fixed

- **Windows CI test cleanup hardened** — git service tests on `windows-latest` no longer fail with `EBUSY` handle-lock errors during temp-directory teardown after `@vscode/git` operations hold locks on `.git/index.lock`. Tests now use retry loops with exponential backoff for the final `fs.rm` call and skip the lock file removal step on Windows. Resolves #3.

### Removed

- **Unused VCS selector hooks** — deleted `usePat`, `useSshKey`, `useCredentialsLoading`, `useCredentialsError`, and `useProviderContext` from `vcsStore.ts`. These were one-line Zustand selectors written speculatively with full test coverage but never consumed — the only renderer using vcsStore (`CredentialSettings`) calls `useVcsStore` directly. Also dropped the matching `describe('selectors')` block (10 tests). Continuing #11.
- **Unused renderer path-normalizer re-export and workspace-scope hook export** — deleted the `toPosixPath`/`toNativePath` re-export from `src/renderer/lib/pathUtils.ts` (no renderer code imported it; main and tests import directly from `shared/pathNormalize`). Dropped `export` on `useScopedWorkspaceId` in `WorkspaceScope.tsx` — only its sibling `useScopedWorkspace` calls it. Continuing #11.
- **Unused exports in workspace store helpers** — dropped the `export` keyword on `generateBrowserTabId`, `sanitizeBrowserPane`, and `withWorkspaceLifecycle` (still used internally by their modules), and deleted `syncBrowserUrlFromActiveTab` and `getActiveBrowserTab` outright (no callers anywhere). Also removed `getEdgeGaps` from the `workspaceStore` re-export surface — its tests already import it directly from `workspaceLayout`.
- **Remaining unused production exports** — dropped `export` on `evictCachedTerminal` and `isTerminalDisposed` in `TerminalPane.tsx` (internal-only), `HARNESS_FLAG_MAP` in `harnessFlags.ts` (internal-only), and `HARNESS_SVG_ICONS` in `harnessOptions.ts` (internal-only). Deleted dead-code `endSwitch` and `terminalReattach` debug helpers from `workspaceSwitchDebug.ts` along with their orphaned module-level variables and doc entries — zero callers anywhere. Unused production exports now at 0. Resolves #11.
- **Debug console statements** — removed 25 `console.log`, `console.debug`, and `console.info` statements from the annotation module, session history discovery, and IPC handlers that were development/debug leftovers. Resolves #5.
- **Pane locking feature** — removed `locked` pane state, lock toggles/icons in terminal/browser/editor panes, and lock-based insertion guards. This also resolves issue #4 where lock controls were non-functional.
- **Bring-to-front actions** — removed `bringPaneIntoView`, `bringBrowserIntoView`, and `bringEditorIntoView` store actions and corresponding UI controls.
- **`canAddPane` gating** — removed lock-based add-pane gating from header and file explorer terminal creation paths.
- **Unused test helper exports** — deleted 27 unused exports across 5 test infrastructure files. In `gitTestHelpers.ts`, removed 13 dead-code functions (`getCurrentBranch`, `getBranches`, `branchExists`, `createBranch`, `switchBranch`, `deleteBranch`, `getStatus`, `stash`, `listStashes`, `applyStash`, `dropStash`, `createConflict`, `abortMerge`) and inlined the `getStatus` call in `getWorkingTreeFiles`. In `tempPaths.ts`, deleted 5 unused path helpers (`testWorkspace`, `testClankerGridDir`, `testPiSessionsDir`, `testSshKey`, `testPath`). In `httpContractHelpers.ts`, deleted 5 response factory functions (`jsonResponse`, `rateLimitResponse`, `emptyResponse`, `malformedJsonResponse`, `serverErrorResponse`). Dropped `export` on `createElectronApiMock` (electron.ts, internal-only), `createBrowserTabFixture`, `createBrowserPaneFixture`, `createPaneFixture` (fixtures.ts, internal-only). Resolves #12.

## [0.2.0] - 2026-04-29

First release with native Windows support alongside Linux. The Linux AppImage build remains supported and unchanged for end users.

### Added

- **Windows builds** — unsigned NSIS installer and portable executable produced via `electron-builder`, alongside the existing Linux AppImage. Targets Windows 10 1809+ on x64.
- **Cross-platform shell defaults** — `powershell.exe` is the default session shell on Windows; `bash`/`$SHELL` remains the default elsewhere.
- **Cross-platform harness launch** — npm-installed CLI tools (`.cmd` shims) on Windows are spawned through `cmd.exe /c` so harnesses like Codex, Claude, OpenCode, and Pi launch reliably.
- **Reserved-name validation** — file/folder creation rejects Windows-reserved names (`CON`, `NUL`, `COM1–9`, `LPT1–9`, etc.), trailing dots/spaces, and illegal characters before they reach the filesystem. Enforced on every platform.
- **Trash on delete** — file and folder deletion routes through the OS recycle bin (`shell.trashItem`) where supported, falling back to permanent delete with a clear error otherwise.
- **Line-ending preservation** — files originally saved as CRLF stay CRLF on save; LF stays LF. No silent line-ending rewrites.
- **UNC and drive-letter workspaces** — workspace paths accept `\\server\share\...` and `C:\...` inputs; backslashes are normalized at the boundary.
- **UNC watcher polling** — explorer file watching automatically uses polling on UNC workspaces. Force polling anywhere by setting `CLANKER_GRID_WATCHER_POLLING=1`.
- **`docs/windows.md`** — Windows reference doc covering Git for Windows, long-path support, line endings, SSH lookup, app-data location, and watcher behavior.
- **Windows CI** — `windows-latest` is part of the validate matrix and required for merges.

### Changed

- **IPC paths are POSIX-canonical** — paths crossing the main↔renderer boundary use forward slashes; main converts to native `path.sep` on entry and back to POSIX on return. Renderer code no longer needs to handle backslashes.
- **Case-insensitive path keying on Windows** — explorer git-status, watcher maps, and editor-watch owner keys treat `Foo.txt` and `foo.txt` as the same path on Windows while preserving display casing.
- **Cross-drive rename fallback** — moving a file across drives on Windows (`EXDEV`) now falls back to copy + remove instead of failing.
- **File-in-use errors are user-facing** — rename/delete operations that fail because a file is held open (`EBUSY`/`EPERM`) surface a `FILE_IN_USE` prompt instead of a generic permission error. Editor file handles release before mutation and re-acquire on failure.
- **SSH permissions on Windows** — Windows now relies on inherited NTFS ACLs under `%USERPROFILE%\.ssh` for SSH keys; POSIX `chmod` calls are no-ops and are skipped on Windows. Behavior on Linux/macOS is unchanged.
- **Atomic-save handling** — explorer watcher tunes `awaitWriteFinish` per platform and collapses unlink+add bursts into a single change event so the editor and explorer don't flicker on save.

### Fixed

- PowerShell terminals no longer fail to start because of a stray `bash`-only `-i` flag.
- Workspace gate accepts native Windows paths in autocomplete and submit.
- Trailing-slash normalization no longer corrupts native Windows paths in the open-directory dialog.
- File explorer no longer creates duplicate keys when `listDirectory` returns backslash-separated entries on Windows.
- `node-pty.kill()` no longer surfaces a SIGTERM warning on Windows; kill calls are wrapped and fall back to `TerminateProcess`.

### Known limitations

- **Unsigned installer.** Windows SmartScreen will display "Windows protected your PC" on first run. Choose **More info → Run anyway** to continue. Code signing is planned for a follow-up release.
- **macOS** is not produced or tested in this release.
- **ARM64 Windows** is not produced; x64 only.
- **WSL** is not a supported target — WSL users should run the Linux AppImage.

## [0.1.0] - 2026-04-27

Initial public release.

### Added

- **Workspace tabs** — multi-workspace UI with per-workspace working directory and pane layout.
- **Workspace gate** — startup picker for working directory and initial layout / harness with single-key shortcuts.
- **Terminal grid** — multiple xterm.js terminal panes in flexible split layouts, backed by node-pty.
- **Terminal clipboard** — `Ctrl+Shift+C` to copy, mouse-selection auto-copy, paste via IPC bridge.
- **AI harness launchers** — start Claude, Codex, OpenCode, or Pi directly inside a terminal pane.
- **Harness catalog** — auto-detection of installed harnesses and their available models.
- **Harness defaults** — per-harness model selection, command flags, and favourites.
- **Session history** — resume past harness sessions from a searchable chat history dropdown.
- **Git tools** — branches, stash, merge, history, and remotes, all from inside the app.
- **AI-assisted commits** — generate commit messages from the commit dialog.
- **Diff viewer** — side-by-side diffs using CodeMirror MergeView.
- **VCS provider integration** — PR status, CI checks, and quick links for GitHub, GitLab, and Bitbucket.
- **Embedded browser panel** — browser tab alongside terminals, with zoom and DevTools controls.
- **Browser annotation** — select page elements to capture structured descriptions for AI agents.
- **Editor pane** — CodeMirror editor with syntax highlighting and tabbed buffers.
- **External change detection** — file watcher prompts to reload edited files when changed on disk.
- **File explorer** — tree view with context menu for create, rename, and delete operations.
- **Credential management** — SSH key generation and encrypted personal-access-token storage.
- **Linux AppImage build** — distributable produced via electron-builder.

### Known limitations

- macOS and Windows packaging targets are configured but not produced or tested in this release.

[Unreleased]: https://github.com/Bynzski/clanker/compare/v0.13.1...HEAD
[0.13.1]: https://github.com/Bynzski/clanker/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/Bynzski/clanker/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/Bynzski/clanker/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/Bynzski/clanker/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/Bynzski/clanker/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/Bynzski/clanker/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/Bynzski/clanker/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/Bynzski/clanker/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/Bynzski/clanker/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/Bynzski/clanker/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Bynzski/clanker/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Bynzski/clanker/compare/v0.2.5...v0.3.0
[0.2.5]: https://github.com/Bynzski/clanker/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/Bynzski/clanker/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/Bynzski/clanker/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/Bynzski/clanker/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/Bynzski/clanker/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Bynzski/clanker/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Bynzski/clanker/releases/tag/v0.1.0
