# Admin in the Loop

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="doc/assets/branding/admin-in-the-loop-lockup-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="doc/assets/branding/admin-in-the-loop-lockup-light.png">
  <img src="doc/assets/branding/admin-in-the-loop-lockup-light.png" alt="Admin in the Loop" width="600">
</picture>

**AI assists, Admin decides.**

Admin in the Loop connects AI-proposed commands with a human-operated terminal.
The operator reviews and approves the exact command text before it is sent to
the terminal. Selected output is reviewed separately and shared with the AI
only after a second explicit approval. The terminal remains independently
usable by the operator.

![Admin in the Loop command review in the three-column interface](doc/assets/review-sides/code.png)

*Screenshot of the actual Linux Tk application, illustrating the review layout
in v0.9.14. The example command was analyzed, not executed; no external AI was
connected. The newer UI supports both English and German and has additional
controls. See [review layout](doc/REVIEW_LAYOUT.md) for more examples.*

## Current development version

**v0.9.38** is the current documented development version of the application
and embedded bridge. The changes from the fork were merged into the upstream
project in [PR #2](https://github.com/GeektankLabs/admin-in-the-loop/pull/2).
This is a development snapshot, not a new tagged release.

- **Reviewed command and output workflow:** independent review selections,
  optional sh-guard command analysis, character/byte inspection and editing.
  Every transfer requires a separate explicit approval.
- **Clipboard mode:** review, edit and explicitly copy AI proposals without
  opening a terminal; review and deliberately share clipboard output.
  Terminal and clipboard are separate destinations, not automatic execution.
- **Load last command:** create a fresh review from the original text of the
  last acknowledged MCP proposal from the same unexpired bridge binding.
  Available only while no take/send is in flight and the chosen destination
  is ready. This replaces the local review, discards a parked stage and waives
  the open return. A new approval is mandatory; it is not automatic retry or
  persistent history.
- **Connection recovery:** the main window appears before bridge recovery.
  Reuse saved credentials and TLS pins, with visible progress and actionable
  failures. Owned Qubes forwarders use bounded retries, recognize dual-stack
  listeners and can use one session-only alternative local port for an eligible
  conflict; foreign listeners are never taken over or terminated.
- **Output retrieval:** the MCP bridge serves the latest shared output while
  pending, or a particular still-pending item by ID. After successful response
  writing the text is removed from the database, while status metadata lives
  until normal expiry. Detected write failures allow a retry; a response lost
  after writing requires the operator to share again.
- **Terminal and UI:** in-memory Bash history, OS-account HOME and user program
  paths after the system paths; English/German based on locale or a stored
  preference. A second pending proposal is orange, never silently substituted.

The [current feature guide](doc/CURRENT_FEATURES.md) explains the complete
feature set, upgrade workflow, limits and tests. The
[versioned changelog](CHANGELOG.md) preserves earlier development history.

<a id="herunterladen-und-ausprobieren"></a>

## Download and try it

**Current v0.9.38 program snapshot:**
[Download the Python file from the pinned upstream commit](https://raw.githubusercontent.com/GeektankLabs/admin-in-the-loop/7ea62dce6e501163d937cf7447ee9b2fecdb3338/admin_in_the_loop.py) ·
[Download upstream main as a ZIP](https://github.com/GeektankLabs/admin-in-the-loop/archive/refs/heads/main.zip).

The Python file contains the controller, GUI, PTY helper and separate
headless bridge mode. The repository ZIP also contains tests and documentation.
Download into a dedicated, empty directory, then check the version:

```bash
curl --fail --location --proto '=https' --tlsv1.2 \
  https://raw.githubusercontent.com/GeektankLabs/admin-in-the-loop/7ea62dce6e501163d937cf7447ee9b2fecdb3338/admin_in_the_loop.py \
  --output admin_in_the_loop.py
python3 admin_in_the_loop.py --version
# Admin in the Loop 0.9.38
python3 admin_in_the_loop.py
```

The older [v0.9.23 fork tag](https://github.com/geco91/admin-in-the-loop/tree/v0.9.23)
remains available ([Python file](https://raw.githubusercontent.com/geco91/admin-in-the-loop/refs/tags/v0.9.23/admin_in_the_loop.py),
[ZIP](https://github.com/geco91/admin-in-the-loop/archive/refs/tags/v0.9.23.zip)),
but lacks the subsequent features. The pinned program commit and the moving
main branch are distinct.

Python ≥ 3.11, Tkinter and a system terminal are required; remote TLS also uses
`cryptography`. See [requirements](#requirements).

<a id="einfach-aktualisieren"></a>

## Update an existing installation

Close the app, then run one of these commands from the directory containing the
downloaded file:

```bash
# Original repository, main
python3 admin_in_the_loop.py update

# Fork, main
python3 admin_in_the_loop.py update geco91

# Explicit development branch of the fork
python3 admin_in_the_loop.py update geco91 feature/my-branch
```

`--update` is equivalent to `update`. The default is always
`GeektankLabs/admin-in-the-loop` and `main`; the selected source is not stored,
so specify the fork each time you want to use it.

The updater checks Python syntax and matching application/bridge versions
without executing the download, atomically replaces only the application file
and retains the previous file as `admin_in_the_loop.py.bak`. Identical content
is not rewritten. Existing settings, pairings and installed review tools are
not overwritten. Restart the controller and any separately running bridge
yourself; update both copies when deployed in different Qubes.

Without an explicit branch, a downgrade is refused. Specifying a branch can
deliberately select an older version; the backup permits a file-level rollback.
This is not a signature check or security review of the source. It trusts
the selected GitHub account and branch over HTTPS. Review local changes before
updating; use the normal Git workflow for a source checkout.
See the [original updater notes](doc/RELEASE_V0.9.15.md).

## Operator workflow

### Review commands and output

The left panel controls output review and the right panel command review;
the center displays code/output and relevant review-result tabs. The operator
can examine exact bytes, edit content, and decide whether to share or transfer
it. Editing or changing destinations invalidates the previous review approval.
The optional static sh-guard reviewer is disabled by default; enabling it is
an explicit, stored preference. It supports the pinned v0.1.10 external binary
but does not guarantee safety. [Review layout](doc/REVIEW_LAYOUT.md) ·
[sh-guard setup](doc/SH_GUARD.md).

### Clipboard versus terminal

Without an open terminal, the app defaults to **Clipboard** for proposals and
output. A proposal can still be taken into review, edited and explicitly copied.
Once a terminal connects, the defaults for new work are **Terminal** and
**Last command**; disconnecting restores the clipboard default. An existing
clipboard review is not silently retargeted.

Selecting the clipboard output area also sets the proposal destination to
clipboard, even if a terminal is open. Copying is explicit, never sends a
final Return or executes the command. An explicit mode change during an open
command creates a new review, invalidating the old approval; mode selection is
disabled during take or delivery. Selecting a terminal line range or Last
command returns to terminal mode.

Output review reads the current clipboard text only on the explicit review
action; the operator reviews and approves it separately before sending it to the
AI. It is normally unbound from the last command, so an open terminal return
remains open. Without a previously approved terminal command, Last command
explains that no command-bound output exists; use a line range for manual output.

Unicode text up to 64 KiB is accepted within the message-size limits; unsupported
control characters, including tabs, are rejected. Under Qubes the text first
has to reach the clipboard of the app Qube. Images and files are not included.
See [clipboard mode details](doc/RELEASE_V0.9.22.md).

### When Review is disabled

The status indicates the actual reason. In terminal mode a local terminal must
be connected; clipboard mode works without one. A take/send operation or an
active command review blocks another take. Another pending proposal appears
orange, not as a replacement. Approve or discard the active command, or
deliberately leave an output review before taking a new proposal. Opening a
terminal or review never executes the proposed command.

### Terminal history

Use Up/Down in the shell to recall previous commands; Enter is required to
execute the edited line. Manual and approved commands share Bash history,
limited to 1,000 entries in memory per shell. No persistent history file is
read or written; new terminals start empty. Consecutive duplicates and lines
with leading spaces are excluded, and Bash history expansion is disabled.
The shell uses HOME from the actual OS account and includes
`~/.local/bin` and `~/bin` after `/usr/bin` and `/bin`.

### Recover the bridge and tunnel

After an authenticated controller contact, the bridge checks its configured
tunnel in the background. A healthy own client continues running. A recoverable
failure may be restarted with the saved configuration, with at most one restart
per 30 seconds; credential/permission errors and provider throttling do not
trigger a restart. No fresh pairing or runtime-key entry is needed for routine
recovery. The controller monitors the tunnel after the initial success; a
successful provider contact must be within 90 seconds and a fresh error-free
status is needed. A ready tunnel is not proof of tools loaded in the intended
AI chat.

Qubes recovery additionally uses at most two retries for eligible interrupted
owned forwarders, tracks a concrete error code and shows retry progress. One
free alternative local port may be tried for an eligible collision; it is
session-only, preserves the target Qube/bridge port, HTTP host, TLS identity
and pin, and never modifies a foreign listener. Uncertain ownership, pin and
authentication errors fail closed. A completely stopped app or external bridge
requires a deliberate restart.

An expired chat code may be renewed once after confirmed recovery. The operator
must deliberately share the new code with the intended chat. The
[connection guide](doc/CONNECTION_UX.md) illustrates the five setup steps;
its screenshots represent the documented historical UI.

## Security model

- **Two independent approvals:** exact command into the terminal and selected
  output back to the AI. A received proposal does not mean it ran.
- **Bound review:** approvals bind a specific snapshot, terminal destination
  and bridge context. Editing or changing a connection invalidates old
  approvals, which are not restored on restart.
- **Limited AI access:** the bridge provides MCP tools for proposals, status,
  approved output, preferences and withdrawal. No direct shell, files, raw
  terminal reads or approval action is exposed to the AI.
- **No automatic command replay:** uncertain command delivery never results in
  an automatic retry. An identical approved output upload may be retried only
  within the original binding and validity limits.
- **No security guarantee from reviews:** commands can read or destroy files
  and send data. The optional analyzer is advisory. Automatic secret redaction
  and a content/privacy scan of output are not integrated. Output intervals
  are not verified command boundaries or exit codes.

Processes with the same OS identity are not a strong file-isolation boundary.
Use a properly isolated bridge on sensitive systems. The human-shared chat
code is a bearer binding, not a cryptographically attested provider chat ID.
Pairing codes, chat codes and tunnel credentials are separate secrets.
See the [security model and operating limits](tests/Local_Integration_README.md#sicherheitsmodell-und-präzisierte-grenzen).

## Terminal lifecycle: detach versus exit

The controller and system terminal are separate. Closing the controller
detaches output capture only; a still-running shell and its commands remain
manually usable, and that terminal is not subsequently recaptured. Opening a
terminal again starts a new helper and terminal.

Closing the terminal sends SIGHUP to the helper; it tries to terminate the
shell and current foreground process group in stages (SIGHUP, SIGTERM, SIGKILL).
Processes that deliberately detached themselves (e.g. nohup/setsid/disown)
may continue. Shell exit or EOF ends the helper. If the controller remains
open, it shows Terminal disconnected without asserting the exact cause.

<a id="voraussetzungen"></a>

## Requirements

| Component | Requirements |
|---|---|
| Local controller | Unix, Python ≥ 3.11, Bash, Tkinter, graphical session |
| Linux terminal | `xfce4-terminal` with native copy/paste context menu |
| macOS terminal | Terminal.app and `/usr/bin/osascript`, Automation permission if needed. Native acceptance is not established. |
| Local / remote bridge | Python standard library |
| Remote pairing / TLS | `cryptography` in the relevant Python installation |
| OpenAI tunnel | Separate official client with your own tunnel/runtime configuration |

Python dependencies are not automatically installed. The local tunnel setup
can locate or install the separate supported client; its prerequisites and
limitations are covered in the operating guide.

## Start from a source checkout

The only Python application entry point is
[`admin_in_the_loop.py`](admin_in_the_loop.py).
On Debian-based desktop systems, for example:

```bash
sudo apt install python3 python3-tk xfce4-terminal
python3 admin_in_the_loop.py
# Remote pairing / TLS also requires:
sudo apt install python3-cryptography
```

The default starts the GUI; `--gui` is equivalent. `--bridge` starts just the
headless bridge, as described in the [operating guide](tests/Local_Integration_README.md).
Open the separate terminal with the GUI. A local trial without AI demonstrates
the two approval paths. Under Qubes run the controller in the intended app Qube.
These package commands are not a claim of native Debian or macOS acceptance.

## Connect AI / Secure MCP Tunnel

The [local bridge and tunnel setup](tests/Local_Integration_README.md#lokale-bridge-und-openai-tunnel)
explains tunnel ID, restricted runtime key, local setup, client installation,
chat binding and an actual round-trip check. For another host or Qube use the
[remote bridge / gateway guide](tests/Local_Integration_README.md#remote-bridge--gateway).
Bridge and tunnel are separate processes; the official tunnel client is not
bundled into the Python application.

## Documentation and tests

- [Current feature guide (English)](doc/CURRENT_FEATURES.md)
- [Operations, interfaces and test commands](tests/Local_Integration_README.md) (German technical reference)
- [Connection setup and screenshots](doc/CONNECTION_UX.md)
- [Review layout examples](doc/REVIEW_LAYOUT.md)
- [Optional sh-guard analyzer](doc/SH_GUARD.md)
- [AI orchestration skill (English)](skill/SKILL.md) — workflow guidance, not a security boundary
- [Changelog](CHANGELOG.md)
- [Historical concept v0.7](doc/Admin-in-the-Loop_Konzept_V0.7.md) ·
  [implementation status](IMPLEMENTATION_STATUS.md) ·
  [MVP 0.8 test report](tests/MVP_0.8_TEST_REPORT.md) ·
  [historical v0.0.1 release preparation](doc/RELEASE_V0.0.1.md)
- [Branding assets](doc/assets/branding/README.md)

The project remains a development MVP, not suitable for claims of certified
critical-infrastructure safety. Local and simulated tests exercise numerous
approval, transport and recovery cases. Native Qubes/macOS/Debian desktop
acceptance, real hosted ChatGPT/OpenAI round trips and optional official
tunnel-binary checkpoints are distinct evidence; old screenshots and reports
do not establish those checks for this version. The Mac preview is not
integrated. The historical status and concept documents are not current
parallel task lists.

```bash
python3 admin_in_the_loop.py --self-test
python3 tests/test_connected_mvp.py
python3 tests/test_local_setup.py
python3 tests/test_connection_recovery.py
python3 tests/test_chat_binding_review_fixes.py
```

GUI checks require Tk and a suitable display; see the linked operating guide
for commands and environment requirements.

## License

[MIT License](LICENSE), copyright © 2026 Geektank Labs.
