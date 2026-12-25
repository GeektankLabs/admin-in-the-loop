# Admin in the Loop — current feature guide (v0.9.38)

**AI assists, Admin decides.** This guide describes the development snapshot
on the `geco91/main` fork, based on application commit
[`7ea62dc`](https://github.com/geco91/admin-in-the-loop/commit/7ea62dce6e501163d937cf7447ee9b2fecdb3338).
The contribution was merged into upstream in [PR #2](https://github.com/GeektankLabs/admin-in-the-loop/pull/2). It is not a new tagged release.
The older v0.9.23 tag does not contain later improvements. For the main introduction and German technical operating reference see the [README](../README.md),
[operations and MCP reference](../tests/Local_Integration_README.md), and
[versioned changelog](../CHANGELOG.md). Historical test reports and images
describe their own version, not a fresh native-platform acceptance.

## What the operator does

1. Start the controller. Connect an authenticated bridge, configure its tunnel
   if needed, and deliberately bind the intended AI chat. The three states
   (bridge, tunnel, chat) are distinct. A green tunnel alone cannot prove
   the intended chat has the tools.
2. Select terminal or clipboard mode. The clipboard is available without a
   shell; opening a local terminal changes the default for **new** work.
3. Review the exact command proposal, optionally edit it and inspect local
   review findings. Explicitly approve transfer to the terminal or copy to
   the clipboard. Clipboard copy does not execute a command. An edit or
   recipient/mode change creates a new review, not a reused approval.
4. Review the selected terminal output or clipboard content separately,
   including any sensitive strings, and explicitly share it with the AI.
   The AI can retrieve only deliberately shared text, not the live terminal.
5. The operator can review later output again. If it is necessary to retry an
   earlier MCP proposal, use **Load last command** while the original is valid,
   with a fresh review and its separate approval. This replaces the local
   review and waives the previous open return; it does not automatically
   resend a command, restore approval, or prove what was executed.

## Feature coverage

| Area / versions | Current behaviour and limits |
|---|---|
| Review UI, v0.9.6–0.9.16, v0.9.23/25 | Independent command-review and output-review selections on the sides, central code/output with findings, exact-byte inspection, mouse context menus, optional pinned sh-guard v0.1.10 (command analysis only, off by default), visible reason when Review is disabled, compact layout without redundant title row, orange pending proposal while a command review is active. Findings are advisory, not a security guarantee. [Review UI](REVIEW_LAYOUT.md), [sh-guard](SH_GUARD.md). |
| Locale, v0.9.25 | German and English UI; system locale sets default, saved System/German/English preference takes effect on next start. Command text, IDs and approvals do not get translated. |
| Clipboard, v0.9.19–22 | Reviewed clipboard source and target work without the terminal. Source/target switch together; an explicit change of mode invalidates prior review approval, while shell-start defaults do not retarget an existing review. Clipboard text is bounded to 64 KiB and subject to normal message limits and character validation. No binary/file transfer, automatic final Return, or implicit send. A clipboard return is unbound by default and does not close an existing terminal return. |
| Terminal, v0.9.17/36/38 | Up/down arrow history up to 1000 entries in shell memory; no persistent history import/write, no history expansion. Shell gets the OS account HOME and paths to user programs after system paths. Load last command uses only the last confirmed MCP take, within its bridge binding and expiry; requires an available destination and no busy take/send. Independent fresh approval remains required. It discards the staged handoff/open return. |
| Explicit update, v0.9.15 | Local CLI `update [GITHUB_USER [BRANCH]]` validates syntax and matching app/bridge version before atomic file replacement, saves `.bak`, does not execute fetched code, does not update settings or restart daemons. Upstream is the default source; specify the fork each time. This is HTTPS trust in the chosen repository, not a signature verification. |
| Connection setup and tunnel, v0.9.11/18/20/24/37 | GUI starts before recovery. Local, Qubes or remote HTTPS paths; reuse saved pairing, TLS pin, tunnel configuration. Confirmed controller contact checks the bridge-owned tunnel; bounded recovery of an eligible client, no rescan/start simply from status GET; ongoing health check rather than stale green indication. Successful official-client health may omit HTTP status. Show a numbered retry and actionable error; expired chat-code can be renewed once after confirmed recovery. User must deliberately share a new code. [Connection guide](CONNECTION_UX.md). |
| Qubes recovery, v0.9.26–28 | Bounded retries for interrupted, positively identified owned forwarders, verified process identity and dual-stack socket ownership, one session-only alternative local port for an eligible port conflict. Preserves destination Qube/remote port, saved URL, HTTP host, TLS identity/pin, pairing and chat binding. Unknown ownership, foreign listeners and pin/auth errors fail closed. No process takeover, no dom0 policy edits, no auto-start of a stopped external bridge. |
| Shared output, v0.9.29–30 | Current general MCP fetch exposes only the newest share while pending, exact output/submission ID fetch can return older still-pending shares. Text is removed from SQLite once the bridge writes its answer; metadata survives to normal expiry, preserving idempotent upload/status. A detected write failure allows another retrieval; if a fully written reply is lost downstream, a human must share again. Event ACK acknowledges notification only. Explicit output ACK remains a compatibility operation; v0.9.29's read-and-ACK flow is historical. |
| AI orchestration | Six documented MCP tools (proposal, status, approved output, compatible ACK, preferences, withdrawal). Accepted/taken/sent are not command completion. Human can edit; output is not an authoritative command boundary or exit code. The AI has no approval or direct terminal/file-access tool. See [orchestrator skill](../skill/SKILL.md). |

## Upgrade and rollback

Close the local controller, update the copy of the Python file from a trusted
source, confirm `--version`, and restart it. For separate controller and bridge
installations, update **both** and restart them individually; reuse the existing
settings/state directory and verify the pin. Do not assume the bridge was updated just because the controller displays v0.9.38.

```bash
python3 admin_in_the_loop.py update geco91
python3 admin_in_the_loop.py --version
```

The previous file is `admin_in_the_loop.py.bak`; with the app stopped it can
be restored as a file-level rollback. Back up state separately if needed:
the updater does not perform general state rollback. Explicit branch selection
can change the version; a default downgrade is refused. No CLI update is
triggered by a proposal. See the [download and update instructions](../README.md#herunterladen-und-ausprobieren).

## Safety and verification scope

This is a development MVP, not a certified tool for critical infrastructure.
The human controls two separate approvals. A shell command can read/delete
files or send secrets; optional static review is not exhaustive and there is
no automatic secret or output-content redaction. In the same OS identity,
process separation is not strong filesystem isolation. For sensitive systems
use properly isolated bridge/tunnel identity or a separate Qube/gateway.
The supplied chat code is a bearer binding (24-hour expiry), not a provider-
authenticated identifier for a specific AI chat. Treat codes, TLS pairing
credentials and runtime keys as different secrets. A consumed output is removed
from the live database record, not guaranteed erased from storage/backup/provider
copies. A lost response is not proof of no side effects.

To exercise the existing suites locally on Unix with the documented runtime
dependencies:

```bash
python3 admin_in_the_loop.py --version
python3 admin_in_the_loop.py --self-test
python3 tests/test_connected_mvp.py
python3 tests/test_local_setup.py
python3 tests/test_connection_recovery.py
python3 tests/test_chat_binding_review_fixes.py
# Tk/XFCE and virtual X display required:
LC_ALL=de_DE.UTF-8 xvfb-run -a -s '-screen 0 1920x1080x24' python3 tests/gui_smoke_test.py
```

Additional risk/GUI/transport suite files are in [tests](../tests/).
See the [operating guide's test section](../tests/Local_Integration_README.md#tests-und-historischer-abnahmestand)
for optional real tunnel-binary tests and historical reports.
The real hosted ChatGPT/OpenAI round trip, native Qubes and macOS desktop
acceptance, and the optional provider/tunnel-binary checkpoints are not
established by local simulations, screenshots, or a headless test run.
No new runtime change is required by this documentation update.
