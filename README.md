# stcli

Operate network equipment in plain English, from your terminal, over your own
SSH session. Ask a question, approve the commands, read the answer.

![stcli finds why a Junos BGP peer is down, explains it, then stages the fix and shows the device diff for approval](docs/assets/stcli.png)

A backend agent turns intent into commands for the connected platform. stcli
runs them locally, shows every one, and stops for a human before anything
changes.

## Safety

- **Every write the agent proposes asks.** Commands are classified on your machine from rule
  tables built into the binary. Read-only runs; anything else waits for `y`.
  Destructive commands need a typed confirmation. There is no "always allow".
- **The model never decides.** The agent's own opinion of a command is shown
  but does not reach the gate. Unknown commands are treated as writes.
- **Credentials stay local.** SSH keys, agents and passwords never leave your
  machine. The backend sees command output, not secrets.
- **Old gear just connects.** Strong SSH crypto is always tried first; obsolete
  algorithms are used only when a device offers nothing else, and stcli tells
  you which ones it negotiated. See [Old gear](docs/configuration.md#old-gear).
- **Read-only when you want it.** `stcli --read-only` refuses every command
  known to change a device, plus file edits and NetBox changes. An unrecognized
  command still asks, every time. `/connect --read-only host` does the same for
  one device.
- **Or ask about everything.** `stcli --paranoid` asks before everything the
  agent does, reads included.
- **Crash reports ask first and carry no personal data.** When stcli crashes it
  restarts into the same session and asks in a dialog before sending a report;
  a crash it cannot recover from is offered on the next launch. A report holds
  the stack trace, the Go runtime's own error message, the version, OS and
  architecture; never a hostname, command, device output or credential. Set
  `crash_reports` to `off`, or `STCLI_NO_CRASH_REPORTS=1` or `DO_NOT_TRACK=1`,
  to turn them off; `always` sends without asking.
- **Launch and connection reports carry no personal data either.** stcli
  reports each launch, signed in or not, and when the link to the agent drops,
  why: the cause, timings and retry count. Turn both off with `telemetry` set to
  `off`, or `DO_NOT_TRACK=1`.

![Junos login config with password hashes redacted before the agent sees it](docs/assets/redaction.png)

## Supported platforms

stcli classifies commands on a rule table written for each platform below.
Anything else still connects and runs under the strictest table.

| Platform                | Multi-line changes                       |
| ----------------------- | ---------------------------------------- |
| Juniper Junos           | Staged on the device, reviewed as a diff |
| Arista EOS              | Staged on the device, reviewed as a diff |
| Nokia SR Linux          | Staged on the device, reviewed as a diff |
| Cisco IOS-XR            | Staged on the device, reviewed as a diff |
| Cisco IOS-XE            | One approved batch                       |
| Cisco NX-OS             | One approved batch                       |
| Cisco ASA               | One approved batch                       |
| Ciena SAOS 10           | One approved batch                       |
| SONiC                   | One approved batch                       |
| Fortinet FortiOS        | One approved batch                       |
| MikroTik RouterOS 7.21+ | One approved batch                       |
| NVIDIA Cumulus Linux    | One approved batch                       |
| Ruckus FastIron (ICX)   | One approved batch                       |
| Iskratel MSAN (Lumia)   | One approved batch                       |
| Linux                   | One approved batch                       |

Both kinds of change are described under [Approvals](#approvals). Missing
yours? [Open an issue](https://github.com/super-trace/stcli-releases/issues/new/choose)
with the vendor and OS version.

## Install

macOS, Linux, WSL, or Android in [Termux](https://termux.dev):

```sh
curl -fsSL https://raw.githubusercontent.com/super-trace/stcli-releases/main/install.sh | sh
```

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/super-trace/stcli-releases/main/install.ps1 | iex
```

Installs to `~/.stcli/bin` (`%USERPROFILE%\.stcli\bin` on Windows) without
administrator rights and adds it to `PATH`. Re-run to upgrade; stcli also
updates itself in the background unless `STCLI_NO_AUTO_UPDATE=1` is set or it
was installed elsewhere with `STCLI_INSTALL_DIR`.
`stcli version` prints what you have.

Or with Homebrew, on macOS or Linux:

```sh
brew install super-trace/tap/stcli
```

`brew upgrade stcli` picks up new releases; a Homebrew install does not update
itself.

Before opening, stcli checks the backend's protocol version. When the backend
has moved to a newer major version, stcli installs the matching release first
and asks you to run the command again. If it cannot update itself (installed
with Homebrew, or auto-update is off through `STCLI_NO_AUTO_UPDATE` or
`auto_update: false`), it says how to update and exits. Minor differences never
need an update.

Needs a real terminal, SSH reach to your devices, and HTTPS to
`cli.supertrace.ai`. stcli draws in a window of any size. An approval or other
dialog needs at least 70 columns by 13 rows: in a smaller window it is replaced
by a notice, and only `esc`, which declines it, or `ctrl+c` works until the
window grows, so no key can approve something you cannot see. Pinning a version or directory, offline verification,
and Android setup are in [docs/install.md](docs/install.md).

## First run

```sh
stcli                 # sign in, open the TUI with no device
stcli admin@10.0.0.1  # sign in, then SSH to the device
```

The first launch prints a sign-in URL, offers to open a browser, and polls
until you confirm. Over SSH or on a headless machine, paste the URL into any
browser. Device authentication works the way `ssh` does: ssh-agent, `~/.ssh`
keys, keyboard-interactive, or a password prompt. Passwords are never stored.

Then type what you want. With no device connected, name one ("connect to
admin@10.0.0.1") and the agent asks to connect.

## Usage

```
stcli [options] [target ...]
stcli login | logout | version | update
```

| Target | Description |
| --- | --- |
| `user@host[:port]` | SSH. `host` can be an alias from `~/.ssh/config`. |
| `ssh://user@host?jump=bastion` | SSH through a jump host. `stcli -J bastion user@host` writes it. |
| `ssh://user@host?identity=/path/key.pem` | SSH with a key that is not in `~/.ssh/config` or the agent. `stcli -i key.pem user@host` writes it. |
| `k8s://namespace/pod` | A shell inside a pod through the Kubernetes API. |
| `snmp://host` | Read-only SNMP, v2c or v3. See [SNMP](docs/reference.md#snmp). |

Every target dials into one session; run another stcli for a second session.
`--resume` brings back a past session on the device it was on. Flags,
environment variables, every slash command and every key are in
[docs/reference.md](docs/reference.md); `stcli --help` lists flags and
environment variables, `/help` the commands and keys.

| In the TUI | Description |
| --- | --- |
| `/connect <target>` | Dial a device into this session. |
| `/new`, `/clear` | `/new` starts a fresh session with no devices; `/clear` starts a fresh conversation and keeps them. |
| `/sessions` | List past sessions and resume one. |
| `!show bgp summary` | Run a command yourself, no agent turn. `!edge1 cmd` with several devices. |
| `/upload <path>` | Send a file with your next message. Dropping a file onto the terminal or `ctrl+v` on an image does the same. |
| `esc` | Interrupt the turn. `ctrl+c` twice quits. |

## Approvals

| Class | What happens |
| --- | --- |
| read-only | Runs immediately. |
| needs approval | `y` runs once, `n` denies. |
| unknown | Same, plus `r` to remember it as read-only in `config.json`, or `t` to run it and let further unrecognized read-like commands run unasked until the turn ends. A command that writes files (`>`, `tee`, `rm`…), uses `sudo`, a package manager or the network still asks. |
| destructive | Type the confirmation phrase shown, then `enter`. |

In any dialog, `a` asks the agent about the command instead of running it.

![A destructive command waits for its confirmation phrase to be typed](docs/assets/destructive.png)

On Linux, SONiC and Cumulus, `sudo -l` and `sudo` running a fixed-form read
(`ls`, `ss`, `iptables -S`, `sshd -T`, `passwd -S`, `crontab -l`, or the
switch's own `show`) count as read-only; other `sudo` commands, `sudo cat` and
`sudo grep` included, ask.

An unanswered prompt times out after at most five minutes and the agent is told the
command did not run. A `!` command skips the dialog, but a destructive one
still asks for the phrase. Reading, listing or editing a file on your machine,
or running a local command, opens its own dialog. On Windows a local command
runs in PowerShell, and destructive cmdlets such as `Remove-Item -Recurse` or
`Format-Volume` ask for the phrase too.

On platforms configured line by line, such as SONiC, Fortinet FortiOS or a Linux
host, a change of several commands arrives as one batch: a single dialog shows
its purpose and every command, `y` runs them in order and `n` runs none. A
batch of only reads runs without asking. Each command shows its class and
purpose as it runs. The batch stops at the first command that fails, `esc`
stops it after the running command finishes, and a batch holding a destructive
command is refused: that command must come alone and ask for its phrase.

![A FortiOS change of several commands in one batch dialog](docs/assets/batch.png)

A configuration change of more than one line arrives as one block, not one
command at a time. stcli stages it in the device's own configuration session,
then opens a dialog with the block on a Config tab and the device's diff on a
Diff tab: `tab` switches, `y` commits, `n` aborts the session so nothing lands.
A block holds configuration statements only; a line that would commit, save or
run a command on its own is refused before anything is sent. On Arista EOS,
Cisco IOS-XR, Junos and Nokia SR Linux; other platforms use a batch.

## Configuration

`~/.config/stcli/config.json` holds per-host SSH opt-ins, your own
allow/ask/deny command rules, MCP servers, NetBox, key bindings, theme, colors
and accessibility settings, read-only and paranoid defaults, and the update,
crash-report, telemetry and suggestion switches. `~/.ssh/config` is honored
for a documented subset. Both are in [docs/configuration.md](docs/configuration.md).

## Tricks

- **Several devices, one conversation.** `stcli core1 core2` dials both into
  one session; `/add edge1` joins another so the agent can compare across them.
  Up to 8 open at once; the agent closes each device when it is done with it,
  so a session can work through more. When the session already holds a device,
  the agent asks before it connects another: `enter` connects, `esc` declines.
- **One bastion, many devices.** `stcli -J bastion` with no device makes it the
  jump host for every device the session dials; `/connect -J none host` skips it.
  Devices behind the same jump host share one login to it, so its password or
  one-time code is asked once.
- **Tab completes.** Slash commands, hosts, settings, paths, and after `!` the
  device's own commands. After a reply, `tab` on an empty input takes the
  suggested next message.
- **Show, don't type.** Send a screenshot, a device list spreadsheet or a vendor
  PDF with your question; see [Uploads](docs/reference.md#uploads).
- **Keep typing.** Messages sent during a turn queue up; `ctrl+enter`
  interrupts the turn and sends now.
- **Resume by prefix.** `stcli --resume 7f3a` is enough when the prefix is
  unique; `/sessions 3` resumes the third in the list.
- **Teach it your platform.** Press `r` on unknown commands; `config.json`
  accumulates an `allow` list tuned to your gear.
- **Deny the dangerous.** A `deny` rule refuses a command from the agent and
  from `!` alike, with no dialog.
- **Bring your tools.** `/mcp add` connects your MCP servers, with browser
  sign-in; every tool call asks. `/netbox connect` lets the agent read NetBox
  and propose changesets you approve.
- **Take the tour.** `/demo` walks through a hosted lab, read-only, with nothing
  to set up.

![Two Arista switches in one conversation, compared side by side](docs/assets/multi-device.png)

## Releases and verification

Releases are tagged by UTC date, `vYYYY.MM.DD`, with `.2`, `.3` for further
releases that day. Each ships seven archives, `checksums.txt` and its
signature `checksums.txt.sig`, `provenance.json`, which records the source commit and toolchain, and
`THIRD_PARTY_NOTICES.md`, the licenses of the open-source modules linked in.
The releases page is the changelog.

| Platform | Package | Signing |
| --- | --- | --- |
| macOS | universal, Intel and Apple Silicon | ad-hoc signed, not notarized |
| Linux, WSL | amd64, arm64, armv7 (32-bit: Raspberry Pi 2 or later) | unsigned |
| Windows | amd64, arm64 | unsigned; SmartScreen may warn on first run |
| Android (Termux) | arm64 | unsigned |

The installer verifies the SHA-256 before replacing anything. `checksums.txt`
is signed with the key in [SECURITY.md](SECURITY.md#release-signing), and stcli
updates itself only to releases that verify against it. To check a download by
hand, see [Verify a download](docs/install.md#verify-a-download).

## Uninstall

```sh
rm "$HOME/.stcli/bin/stcli"
```

```powershell
Remove-Item "$env:USERPROFILE\.stcli\bin\stcli.exe"
```

If you chose a different directory with `STCLI_INSTALL_DIR`, remove `stcli`
there instead. Drop the `PATH` entry the installer added. A Homebrew install
goes with `brew uninstall stcli`. `rm -r
~/.config/stcli` (`$XDG_CONFIG_HOME/stcli` when that variable is set) removes
credentials and the config file, and `rm -r ~/.local/state/stcli`
(`$XDG_STATE_HOME/stcli`, or `%LOCALAPPDATA%\stcli` on Windows) removes the
debug log, saved command output and unsent reports.

## License

stcli is proprietary software. Use is subject to the
[Supertrace Terms of Service](https://supertrace.ai/legal/terms), including
[Section 19 (stcli software)](https://supertrace.ai/legal/terms#19-stcli-software);
see [LICENSE.md](LICENSE.md). The open-source components it links are listed
with their licenses in each release.

## Support

Questions, account, or billing: email [hello@supertrace.ai](mailto:hello@supertrace.ai).

Problems with installation, packages, or the tool itself: open an issue in
this repository. Run with `--debug` and attach `stcli-debug.log` from
`~/.local/state/stcli` (`%LOCALAPPDATA%\stcli` on Windows), with hostnames,
addresses, and secrets redacted.

Security issues, such as a state-changing command that ran without asking:
[report them privately](https://github.com/super-trace/stcli-releases/security/advisories/new),
not as an issue.
