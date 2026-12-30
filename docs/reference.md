# Reference

`stcli --help` and `/help` inside the TUI show the same.

## Command line

```
stcli [options] [target ...]
stcli login | logout | version | update
```

| Target | Description |
| --- | --- |
| `user@host[:port]` | SSH. `host` can be an alias from `~/.ssh/config` or a bracketed IPv6 literal. |
| `ssh://user@host[:port]?jump=HOSTS` | SSH through jump hosts, comma-separated `[user@]host[:port]`. This is what `-J` writes, and the session keeps it, so a resume goes through the same jump hosts. |
| `ssh://user@host[:port]?identity=PATH` | SSH offering this private key first. This is what `-i` writes, with the path made absolute; combine with `jump=` as `?jump=HOSTS&identity=PATH`. |
| `k8s://namespace/pod` | A shell inside a pod through the Kubernetes API. Options: `?context=`, `?container=`, `?shell=`. |
| `snmp://host[:port]` | Read-only SNMP v2c. Options: `?v=3` for SNMPv3, `?user=`, `?timeout=` in seconds (default 2), `?retries=` (default 1). See [SNMP](#snmp). |

Every target dials into one session. With none, the TUI opens one unbound
session. The session is created when its first device connects or its first
message is sent, so stcli closed untouched leaves no session behind. One stcli
runs one session; run another stcli for a second.

| Command / flag | Description |
| --- | --- |
| `login` / `logout` | Sign in through the browser; revoke and clear the local store. |
| `version` | Release version, git sha, and any update waiting for a restart. |
| `update` | Install the latest release now. |
| `--resume [ID]` | Resume a session by id or unique prefix, or pick from a list, and reconnect to its device. Takes no target. |
| `--backend URL` | Backend base URL. Default `https://cli.supertrace.ai`. |
| `--theme NAME` | `auto`, `dark`, `light` or `mono`. |
| `--read-only` | Refuse commands known to change a device, file edits and NetBox changes. An unrecognized command still asks, and MCP tools ask as always. Same as `read_only` in `config.json`. |
| `--paranoid` | Ask before everything the agent does, including commands known to be read-only, NetBox reads, SNMP queries, read-only MCP tools and stcli's own tools. Turn trust and "remember as read-only" are not offered. Commands you type with `!` run as usual. Same as `paranoid` in `config.json`. |
| `-J HOSTS` | Reach each SSH target through these jump hosts, as `ssh -J`. Each host is looked up in `~/.ssh/config`, and the list replaces the target's own `ProxyJump`. With no target, the default for every SSH device this run dials. Not with a pod target. |
| `-i KEY` | Offer this private key to each SSH target before the ones from `~/.ssh/config`, as `ssh -i`. With no target, the default key for every SSH device this run dials. Not with a pod target. |
| `--debug` | Error detail in the TUI, plus `stcli-debug.log` in the state directory. |

## Environment

| Variable | Description |
| --- | --- |
| `STCLI_TOKEN` | Bearer token instead of the credential store. CI and lab backends. |
| `STCLI_DEBUG` / `STCLI_THEME` | Same as the flags. `GLAMOUR_STYLE` is honored too. |
| `NO_COLOR` | Set to anything to make the `auto` theme `mono`. An explicit theme still wins. |
| `STCLI_NO_AUTO_UPDATE` | Set to anything to stop background updates. |
| `STCLI_NO_CRASH_REPORTS` | Set to anything to turn crash reports off; stcli then never saves or offers one. |
| `DO_NOT_TRACK` | Set to anything to turn off crash reports, launch reports and connection reports. |
| `STCLI_SSH_PASSWORD` | Answer SSH password prompts with this value. Lab use only; passphrases still prompt. |
| `STCLI_SKIP_SSH_CONFIG` | Set to anything to ignore `~/.ssh/config`. |
| `XDG_CONFIG_HOME` | Moves `~/.config/stcli` when set to an absolute path. |
| `XDG_STATE_HOME` | Moves the state directory, `~/.local/state/stcli` (`%LOCALAPPDATA%\stcli` on Windows), when set to an absolute path. It holds the debug log and the full output of long commands, and is safe to delete while stcli is not running. |

## Slash commands

| Command | Alias | Description |
| --- | --- | --- |
| `/connect [target]` | `/c` | Dial target into this session; without one, redial. |
| `/add <target>` | | Add a device to this session. Up to 8 open at once; closed devices do not count. |
| `/new [target]` | `/n` | Start a fresh session with no devices, then dial target. |
| `/clear` | | Start a fresh conversation, keeping this session's devices. |
| `/disconnect [label]` | | Close one device. |
| `/sessions [n\|id]` | | List past sessions and resume one. |
| `/upload <path>` | | Send a file with your next message. See [Uploads](#uploads). |
| `/mcp [list\|add\|login\|remove]` | | Manage MCP servers. See [MCP servers](#mcp-servers). |
| `/netbox [connect\|disconnect]` | | Show, connect or disconnect NetBox. See [NetBox](#netbox). |
| `/skills` | | List your saved skills: `enter` shows one, `d` deletes it after a `y`. |
| `/usage` | `/credits` | Credits remaining, your spend and input / output tokens over the last 30 days, and links to top up and to the usage page. |
| `/copy` | | Copy the agent's last reply as markdown. |
| `/config [key=value]` | | Open the settings dialog, or change one setting. See [Settings](#settings). |
| `/feedback <message>` | | Send feedback about stcli to the team, with your stcli version and session. |
| `/demo [skip\|stop]` | | A guided, read-only tour of a network lab. See below. |
| `/help` | `/h`, `/?` | Commands and keys. |
| `/quit` | `/q`, `/exit` | Leave. |

`/connect`, `/add` and `/new` take `-J HOSTS` and `-i KEY` before the target, as
the flags do: `/connect -i key.pem ubuntu@203.0.113.7`. The same works when you ask
the agent to connect. Either one overrides the session default from a bare `-J`
or `-i`, and `-J none` skips the default jump hosts.

`/connect` and `/add` also take `--read-only` (or `--readonly`, `-r`), before or
after the target, to open just that device read-only: `/connect --read-only
admin@10.0.0.1`. Asking the agent to connect read-only does the same. Commands
known to change that device are refused, unrecognized ones still ask, and the
status bar marks it `read-only`. Resuming or redialing keeps it read-only. To
allow changes on a device open read-only, `/disconnect` it and connect again.
File edits and NetBox changes are not tied to a device; `stcli --read-only`
covers those for the whole session.

`tab` completes the word at the cursor: slash commands and their arguments (SSH
hosts, device labels, settings and their values, file paths). After `!` it
completes the device's own command words on Nokia SR Linux, SONiC, Cisco IOS-XE
and IOS-XR, Fortinet FortiOS, MikroTik RouterOS and NVIDIA Cumulus Linux, and
shows the value a command expects after the cursor.

`!cmd` runs the rest of the line verbatim on the device, with no agent turn.
With several devices in the session, name one: `!<label> cmd`. The command and
its output join the transcript. A `!` typed while the agent's own command is
running is refused; `esc` the turn first.

A device command's output past 64 KiB is cut on screen. Its full output, up to
64 MiB and with secrets redacted, is saved to a file in the state directory.
The agent gets the file's path and the first 2 KB, and reads or searches the
rest without asking; a local command that only reads saved output, such as a
`grep` or `tail` pipeline, runs without asking too. Saved output is deleted
after 30 days.

`/demo` walks through a network lab in 14 steps. Supertrace hosts the lab and
stcli reaches it through a jump host, so there is nothing to set up. It says
what it will do and starts on `y`; `n` or `esc` leaves demo mode. Each step
suggests its line in the empty input: `tab` takes it, `/demo skip` moves on,
`/demo stop` ends the tour. A line of your own is sent as usual and the tour
waits. While it runs the session is read-only, as with `--read-only`, except
that the last step can save a file. Your own `ssh` reaches the lab devices with
`-F ~/.config/stcli/demo/ssh_config`.

## SNMP

`stcli snmp://10.0.0.1`, or the same target with `/connect` or `/add`, opens a
device over SNMP. The agent reads it with gets and walks, which run without
asking like other reads; nothing is written over SNMP.

stcli asks for the credentials when you connect: the community for v2c, or for
v3 (`snmp://10.0.0.1?v=3`) the user, the authentication protocol (SHA, SHA-256,
SHA-512 or MD5) and the privacy protocol (AES, AES-256 or DES) with their
passphrases. A target that carries a credential is refused. Credentials are
kept in memory only, are hidden from the agent, and a later SNMP connection
offers to reuse them.

## Settings

`/config` opens a dialog of the settings that take one of a few values. `up` /
`down` move, `space` or `enter` steps the highlighted setting to its next value
and saves it at once, and `esc` closes the dialog and says what changed.

`/config key=value` changes one setting without the dialog, for example
`/config ui.copy_on_select=off`. The `ui.` prefix may be left off, and `true` /
`false` stand for `on` / `off`.

| Setting | Values | Takes effect |
| --- | --- | --- |
| `ui.mouse` | `on`, `off` | At once |
| `ui.copy_on_select` | `on`, `off` | At once |
| `ui.theme` | `auto`, `dark`, `light`, `mono` | At once |
| `ui.syntax` | `on`, `off` | At once |
| `ui.high_contrast`, `ui.reduced_motion` | `off`, `on` | At once |
| `ui.ascii`, `ui.screen_reader` | `off`, `on` | When stcli restarts |
| `suggestions` | `on`, `off` | At once |
| `auto_update` | `on`, `off` | When stcli restarts |
| `crash_reports` | `ask`, `always`, `off` | When stcli restarts |
| `telemetry` | `on`, `off` | When stcli restarts |

Changes are saved to `config.json`, next to whatever else it holds. Key
bindings, colors, command rules and MCP servers are not in `/config`;
edit them in the file as [configuration.md](configuration.md) describes. A
change you make to the file by hand takes effect when stcli restarts.

A theme set this way replaces `--theme` and `STCLI_THEME` until stcli exits.
`auto` goes back to the light or dark background stcli started with: the
terminal is only asked at startup.

### Asking the agent

You can also ask the agent, for example "how do I stop a selection from
copying?" or "turn copy on select off". It has two tools for this:

- **Help** describes the stcli you are running: its commands, its keys as you
  have bound them, and the settings above with their values. It runs without
  asking you and reads nothing else from your settings file.
- **Set a setting** changes one of the settings above. It opens the usual
  approval dialog every time, and it cannot change anything `/config` does not
  list.

## Uploads

Drop files onto the terminal, or type `/upload <path>`, to send them with your
next message. Each file shows in the input where you dropped it, as
`[Image #1]` or `[devices.xlsx]`, and stays in the text you send, so you can
write "compare [Image #1] with [devices.xlsx]". `ctrl+v` attaches an image from
the clipboard, and so does `cmd+v` in Warp and iTerm2. A long paste shows as
`[Pasted text #1 +5 lines]` and is sent in full; one over 64 KB goes as a file.
`backspace` right after a placeholder removes it and cancels its upload. Files
you sent come back when you resume the session.

| Kind | Extensions |
| --- | --- |
| Images | `png`, `jpg`, `jpeg`, `webp`, `gif` |
| Documents | `pdf` |
| Spreadsheets | `xlsx`, `csv` |
| Text | `txt`, `log`, `conf`, `cfg`, `json`, `yaml`, `yml` |

A file can be up to 20 MB, a PDF up to 10 MB and 100 pages, and a message can
carry up to 10 files. A session takes at most 20 files and 20 MB in all. Save
`.xls` sheets as `.xlsx` and export HEIC photos as JPEG first. File contents
are sent as they are: they are not redacted.

## MCP servers

Connect your own MCP servers and the agent can call their tools.

| Command | Description |
| --- | --- |
| `/mcp` | Print the three forms. |
| `/mcp list` | Each server with its URL, status and tool count. Status is `connected (N tools)`, `needs sign-in` or `failed: <reason>`. |
| `/mcp add <name> <url> [--header <Key>[: <value>]]…` | Save the server to `config.json` and connect. |
| `/mcp login <name>` | Sign in to the server again. |
| `/mcp remove <name>` | Disconnect and forget the server and its sign-in. |

A header named without a value is asked for with a masked prompt, so the value
never appears on screen or in history. A value given inline works too.

Names are lowercase letters, digits and hyphens, up to 32 characters; `stcli`
is taken by stcli's own tools. Servers
must be reachable over HTTP(S) (the MCP streamable HTTP transport). stdio
servers are not supported yet.

A server added without an `Authorization` header that asks for one is signed
in to in your browser: `enter` opens the link and `ctrl+y` copies it. When stcli
runs over SSH and the browser is on your own machine, the browser fails to
load the `127.0.0.1` address it lands on after you allow: paste that address
into the dialog. Tokens are kept in `~/.config/stcli/mcp-credentials.json` and
refreshed as needed. stcli never opens a browser at startup: a lapsed sign-in
shows `needs sign-in` in `/mcp list`, and `/mcp login <name>` signs in again.

Each tool reaches the agent as `mcp__<server>__<tool>`. Every call opens an
approval dialog with the server, the tool, its description and the arguments;
nothing runs until you press `y` or `enter`. At most 92 tools in total are
advertised to the agent.

Changes take effect at once when the agent is idle, or when its current turn
ends.

## NetBox

Connect your NetBox and the agent can read it and propose changes.

| Command | Description |
| --- | --- |
| `/netbox` | Show the NetBox URL and whether it is connected. |
| `/netbox connect [url] [--save] [--insecure]` | Ask for the API token with a masked prompt, check it, and connect. Without a URL, the saved one or a prompt. `--insecure` skips TLS certificate verification. |
| `/netbox disconnect` | Disconnect and remove NetBox from `config.json`. |

The URL is saved to `config.json`; the token stays in memory unless you pass
`--save`. Reads run without asking. Ask the agent to disconnect NetBox and it
does what `/netbox disconnect` does, after you approve. A change arrives as one changeset: stcli
looks up the objects it touches, a dialog shows the creates, updates and
deletes, and nothing is written until you press `y`.

If your NetBox uses a self-signed certificate or one from an internal CA that
this machine does not trust, connecting fails and says so. Trusting the CA on
this machine is the better fix. Otherwise, `/netbox connect --insecure` (https
URLs only) skips certificate verification and saves that choice with the URL; connecting to a
URL typed without `--insecure` verifies again. With verification off, anyone
who can intercept the connection can read your API token, so the token prompt
and `/netbox` show "certificate not verified" while it is on.

## Keys

Defaults; every name is rebindable in `config.json`, see
[configuration.md](configuration.md).

| Key | Action |
| --- | --- |
| `enter` | Send. During a turn, steer it: the agent reads the message at its next step, once the command it is waiting on returns or it finishes its answer, and carries on with it. A message with attachments waits for the turn to end. |
| `alt+enter`, `ctrl+j` | Newline. On Windows use `ctrl+j`: Windows Terminal and the classic console take `alt+enter` for fullscreen. |
| `ctrl+enter` | Interrupt the running turn and send now. Needs a terminal that reports modified keys (kitty, Ghostty, WezTerm, iTerm2); elsewhere it acts like `enter`. |
| `esc` | Interrupt the turn; cancel a dialog. |
| `tab` | On an empty input showing a suggestion, take it, as `right` does; see [Suggested next message](#suggested-next-message). Otherwise complete the word at the cursor; see [Slash commands](#slash-commands). In a configuration-block dialog, switch between the Config and Diff tabs; `up` / `down` and `pgup` / `pgdown` scroll it. |
| `up` / `down`, `ctrl+p` / `ctrl+n` | Input history, from the input's first or last line. `up` or `ctrl+p` on an empty input pulls back the last message still waiting to be sent. On Android with the mouse off, `up` / `down` on an empty input scroll instead, since Termux sends swipes as arrow keys. |
| `alt+up` / `alt+down` | Select the previous / next command block (`option` on a Mac). |
| `ctrl+e` | Expand or collapse the selected block, or the newest long block when none is selected. With the mouse on, clicking the `ctrl+e to expand` or `ctrl+e to collapse` note under a block does the same. |
| `ctrl+o` | Expand every long block, or collapse them all once all are expanded. |
| `ctrl+y` | Copy the mouse selection while one is on screen; otherwise the selected block, or the most recent one: the command and its full output. |
| `ctrl+t` | Turn mouse reporting off or on, so the terminal can select text itself. |
| `pgup` / `pgdown` | Scroll. |
| `ctrl+l` / `ctrl+end` | Jump to the latest output. While you are scrolled back, the line above the input says so, and with the mouse on, clicking it jumps too. Sending a message also jumps. |
| `ctrl+c` twice | Quit. While a mouse selection is on screen, `ctrl+c` copies it instead. |
| `ctrl+d` twice | Quit, on an empty input. |

Dragging over the transcript selects text and copies it on release; a double
click takes a word and a triple click a row. `ctrl+c` copies the selection
again and releases it, and so does `cmd+c` in a terminal that passes it on;
your terminal's own copy shortcut does not see the selection. To select
without copying, set [`copy_on_select`](configuration.md) to `false`: the line
above the input then says `ctrl+c to copy`. Over SSH the copy relies on your
terminal accepting OSC 52. Under tmux, stcli hands the text to tmux, which keeps
it as a paste buffer and passes it on to your terminal with its default
settings. Any other tmux between stcli and your terminal, such as one on your
own machine with stcli over SSH inside it, needs `set-clipboard on`, which lets
any program in tmux set your clipboard. Where the copy is not
accepted, press `ctrl+t` and select with the terminal or with tmux.

A GitHub Codespace opened in the browser does not accept the copy. There the
line above the input reads `copy may fail in codespace · ctrl+t for native
select`: press `ctrl+t`, select with the terminal and copy with its own
shortcut. A Codespace opened in desktop VS Code shows the same line and may
copy anyway.

### Suggested next message

After a reply, stcli may suggest a message you might send next. It shows dim in
the empty input with `(tab to accept)`; `tab` or `right` takes it as a draft to
edit or send, and typing hides it. `/config suggestions=off` turns suggestions
off.
