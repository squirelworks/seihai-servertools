# Architecture

How `seihai-servertools` is put together and where new work goes. Read
`AGENTS.md` (the rules) first, then this, then `docs/NEXT.md`.

## Saved lab and setup configuration

Lab start builds its plan in memory and reads the selected world's existing
configuration. There is no separate lab settings file or common schema version.

- **Legacy gserver** uses `<world>/servers/<name>/config/serveroptions.txt`.
  The setup editor handles case-insensitive `key=value` settings and preserves
  unknown keys, comments, and blank lines when updating managed settings.
  See [go-public setup](design/go-public.md#the-settings-it-changes) for the
  settings managed by the wizard.
- **Rust gserver** uses `<rust-world>/config/server.txt`. The lab reader takes
  `bind`, `port`, and `listserver` from `key=value` lines, with inline
  `#` comments. Missing values default to `127.0.0.1`, `14802`, and an empty
  listserver value, respectively. The capacity editor changes the matching
  setting and preserves unrelated lines.
- **Listserver** uses `<world>/seihai-listserver.toml`. The lab reader takes
  typed settings from valid TOML and uses a best-effort line scan for malformed
  files. Its defaults include bind `127.0.0.1`, registration port `14900`,
  `max_connections = 256`, and `silent_list_after_ms = 0`. These are reader
  defaults. The host wizard writes its own selected settings, including client
  ports whose suggested defaults are `14921`, `14922`, and `14923`.
  For valid TOML, setup edits preserve comments, order, and unknown keys.

These formats belong to their respective servers. The format number in
`check --json` describes checker output and does not version these files.

## Crates

```
tools/<tool>                one crate and one program per tool (seihai-lab,
                            seihai-check, seihai-gpak, ... seihai-servertools-gui):
                            parses its command line, calls the cores, prints.
                            Each builds, tests and runs on its own
                            (tools/README.md has the rules)
crates/seihai-servertools   the all-in-one program: `seihai-servertools <tool>`
                            hands the rest to that tool's `run`
crates/app                  servertools-app: the egui window, one page per tool
   │            │
crates/setup-core           lab start, process runner, serveroptions.txt,
   │                        listserver TOML, profiles, safety checks, network
crates/lat-core             LAT: remote file link, levels, ganis, NPCs, world check
   │
seihai-core                 squirelworks/seihai-core, tag v0.0.16: level/gmap/gani
                            parsers, GS1, protocol, framing
seihai-draw                 squirelworks/seihai-core, same tag: tile and gani
                            RGBA. The level document is still the client's
                            offline editor, not a library
seihai-rc                   squirelworks/seihai-rc, pinned commit: RC session
                            and the file link (list, get, put)

tools/suite-stress          seihai-suite-stress: its own binary, not part of the
                            window. Starts the server suite on loopback, drives
                            bot clients through seihai-core, writes a report
                            (docs/lab/suite-stress.md)
```

Rules for the layers:

- `setup-core` and `lat-core` have no UI and no printing. They return values
  and errors; tests call them directly.
- The tools in `tools/` (command line) are the only place that prints,
  reads the environment or sets exit codes. A tool never depends on another
  tool; what two tools share goes into a core crate (`lat_core::files`
  holds the file index and loaders `level`, `gmap` and `gani` share).
- `app` holds UI state only. Long work (starting servers, a live RC link)
  runs on a worker thread and talks to the page through channels, so the
  window never blocks.
- The window is the `gui` feature of the binary (on by default).
  `--no-default-features` builds a command-line-only binary for headless
  servers, and the core crates never depend on egui.

## Code shared with Seihai

The rule: one copy of every parser and every drawing routine, used here
through a pinned git commit (`[workspace.dependencies]` in `Cargo.toml`). A
tag is preferred when one contains the crate. The parsers are in
`seihai-core`, which has its own repo (`squirelworks/seihai-core`); the
drawing is `seihai-draw`, in the same repo and tagged with it, so one tag
pins both and the types match what `seihai-draw` paints. `seihai-rc` has no
tag, so it is pinned to a commit that pins the same `seihai-core` tag as
this workspace (one core in the build: `cargo tree -d | grep seihai-core`
prints nothing). Bump all three together. Do not follow a branch.

| What | Where today | Used here through |
|---|---|---|
| Level (`.nw`, `.graal`), gmap, gani, object set, tile types parsers | `seihai-core` | `seihai-core` tag `v0.0.16` |
| GS1 parser and engine, protocol framing, version profiles | `seihai-core` | `seihai-core` (the world check uses the GS1 parser; the NPC editor will too) |
| Tile and one gani frame, into an RGBA buffer | `seihai-draw` (seihai-core repo) | `seihai-draw` tag `v0.0.16` |
| Level editor document (line-preserving edit and save, objects, NPC pane) | `tools/level-editor` (a binary tool) | **not yet**: the LAT editor writes `GLEVNW01` text from the parsed level |
| RC session and file link (list, get, put) | `seihai-rc` | `seihai-rc` commit `98ae031` (core `v0.0.16`) |

Do not depend on `seihai-mae`: it pulls in the game window and sound. The
client's offline level editor stays in the Seihai repo.

Bumping a tag is its own PR here, with `cargo test` and the lab checks.

## setup-core

`capacity` previews an explicit fork (`maxplayers` in `serveroptions.txt`) or
Rust (`max_players` in `config/server.txt`) player limit. It reuses the existing
line-preserving config representation, with the selected reader's key-case
rules, and the common backup/atomic-write/undo helpers. The CLI is
`setup capacity --kind fork|rust --max-players N` (or `--undo`). It does not
edit listserver TOML or start/restart a service.

| Module | What | State |
|---|---|---|
| `folder` | `ListserverConfig` (the listserver's TOML: preview host / lab, findings incl. a missing accounts file, save, undo) and `ServerFolder`: open, `profile`, `status_findings`, `preview_public` / `preview_lab` (`Preview` with diff and findings), `save` (refuses blocked), `undo`. The command line and the window both use it | working |
| `layout` | `setup new`: the `Plan` (`layout.toml`), `check` (names, links, ports taken twice or busy), `render` (listserver TOML, gserver `server.txt`, start/stop scripts, README), `write` (the folder, staff accounts through `seihai-gserver account` and `seihai-listserver add-account`, random passwords and NPC-server tokens) | working |
| `lab` | Lab world layout, finding `gs2emu` and `seihai-listserver`, the start `Plan` | working |
| `lab_run` | `LabRun`: the same `Plan` on a worker thread for the window's Lab page, a `Status` per frame, stop together | working |
| `capacity` | Gserver player limit: fork `maxplayers` / Rust `max_players`, preview, save, undo | working |
| `browse` | The folder picker's listing: subfolders, and whether a folder looks like a world | working |
| `run` | `ProcessSpec`, `start`, `Group` (wait, stop together: SIGTERM then kill), `tail` | working |
| `config::options_txt` | `serveroptions.txt`, every line kept; `get`, `set` (in place, change comment), `diff`, `render` | working |
| `config::backup` | `save` (dated backup, temp + rename), `backups`, `undo` (undoable) | working |
| `stamp` | UTC `Stamp` for backup names and change comments, no dependency | working |
| `config::listserver_toml` | `ListserverLab::scan` for the lab start; `ListserverToml` editor (toml_edit), `HostAnswers`, `apply_host`, `listserver_back_to_lab` | working |
| `profile` | `Profile`, key tables, `detect`, `back_to_lab` (localhost last), `apply_public` (`PublicAnswers`), `staff_with` | working |
| `checks` | `check_gserver(options, target)` (refused combinations + safety check), `check_server_folder` (lab accounts, default account), `check_listserver`, `may_save` | working |
| `lights` | `Lights::read(console, public)`: listening on, listserver, reachable (always unknown) | working |
| `net` | `test_connection` (one TCP connect to a typed address), `interfaces` (this machine's addresses, `if-addrs`); opt-in UPnP planned | partly |

### The one-step lab start

`lab::plan(&LabOptions)` looks at the world folder and returns a `Plan`
(listserver spec, one spec per gserver, notes) without starting anything.
The command line prints it (`lab plan`) or starts it (`lab start`):

1. Start the listserver; wait until `127.0.0.1:<gserver_port>` accepts (5 s).
   The wait opens and closes one TCP link, which the listserver logs as a
   gserver that sent no `REGISTERV3`; that line is expected.
2. Start each gserver (`gs2emu --server <name>`, working folder = world).
3. After 2 s, any process that already stopped is reported with the end of
   its console, and the rest are stopped.
4. Wait for Ctrl+C (the `ctrlc` crate), then `Group::stop_all`: SIGTERM on
   Unix, a hard stop on Windows, then a kill after 5 s.

When the Rust `seihai-gserver` can run a world, `LabOptions` gets a gserver
kind (fork or Rust) and `plan` builds its arguments; nothing else changes.
The window's Lab page runs the same `Plan` on a worker thread
(`setup_core::lab_run::LabRun`): the same start order, a `Status` the page
reads each frame (phase, each process and how it ended, a log), the tail of
each console, and Stop. Dropping the run (closing the window) stops the
servers.

## lat-core

| Module | What | State |
|---|---|---|
| `remote` | `RemoteFiles` (list, get, put), `LocalFolder`, `RcFiles` over `seihai-rc`, `safe_relative` | working |
| `level` | `LevelDoc`: open, `set_tile`, `encode` (`GLEVNW01` text), `paint` via `seihai-draw` | editing |
| `gani` | `GaniDoc`: open, `set_sprite_frame`, `encode`, `paint` via `seihai-draw` | editing |
| `preview` | RGBA buffer, stand-in tile colours and a stand-in sprite picture | working |
| `npc` | `check_script`: GS1 check of level NPC scripts and the images and sounds they name. NPC-server objects wait for `seihai-rc` stage 5 | level NPCs working |
| `check` | `check_world`: parse errors, missing link targets, gmap holes, missing images and sounds, NPC script warnings; `--client-reach` image, gani, gmap, level-format, script-era and tile inventory (issue #38) | working |
| `diff` | Line diff for the editors' review before an upload | working |
| `gpak` | `.gpak` / encrypted `.gpake` resource packages: pack, unpack, `gpakkeys.txt` | working |
| `code_cache` | `GWEBL001` level caches and `GRESCR01` script caches (`code show|crc|dump|pack`) | working |

Every editor reads and writes through `RemoteFiles`, so the same editor works
on a local folder and on a live server (`RcFiles`). The directory reply is
names only, so a listing does not say which names are folders.

## app (the window)

`App` has a side bar of `Tab`s and one module per page in `src/pages/`.
Today: Lab (shows the plan, starts and stops it, console tails), Server
setup (the Join a listserver wizard, Back to lab, undo, Start and check,
and the Host a listserver half), World check (runs the checker), Level
editor and Gani editor (open, edit, preview the RGBA buffer, review the
diff, upload), and NPC editor (level NPCs: edit, GS1 check, upload).
Shared pieces: `link` (folder or RC login), `review` (diff and refused
upload), `addrs` (Listen on pick list), `picker` (Browse... folder picker). Each page calls the core crates;
a page never parses a file itself.

## Command line

Each command is a tool in `tools/<tool>/src/lib.rs` (`pub fn run` and
`USAGE`), with a `src/main.rs` that makes it its own program;
`crates/seihai-servertools/src/main.rs` only dispatches to them.
`tools/code` is `code show|crc|dump|pack`; `tools/gpak` is `gpak
pack|unpack`; `tools/lab` is `lab start|plan`; `tools/setup` is the setup
wizard as prompts (`status`, `public`, `lab`, `undo`, `start`, `test-connection`,
`hq-password`, `capacity`, `host-listserver`, `listserver-lab`,
`listserver-undo`). Prompts go
through a small `Io` (input, output, `--yes`) so tests drive the wizard by
piping answers to the binary (`tools/setup/tests/setup.rs`). Each parser
is hand-written in its tool, like the other stack repos. When `setup` grows its subcommands, switching to `clap`
(MIT/Apache) is fine; keep the documented option names.

Passwords (RC logins for the LAT tools, listserver accounts) only ever come
from an environment variable or a prompt, never from the command line.

## Testing

- Unit tests next to the code; integration tests in each crate's `tests/`.
- `setup-core/tests/run_group.rs` uses the system shell (`sh`, `cmd`) as a
  stand-in server so process handling is tested on all three OSes.
- `tools/<tool>/tests/` runs that tool's own program;
  `crates/seihai-servertools/tests/workflows.rs` runs the all-in-one program
  and the flows that use more than one tool.
- Loopback lab runs (real `seihai-listserver`, the fork's `gs2emu` or a
  stand-in) are written up in `docs/lab/`. Only `127.0.0.1`.

## CI and releases

`.github/workflows/ci.yml`: fmt, clippy (`-D warnings`), test on Linux,
Windows and macOS, plus a command-line-only build, and on Linux every tool
built and tested on its own (`scripts/ci/each-tool.sh`). `.github/workflows/release.yml`:
on a `v*` tag, four targets (Linux x86_64, Windows x86_64, macOS x86_64 and
aarch64), each archive with the binary, `README.md`, the licences and
`scripts/lab/`. No tag without Squirrel's go-ahead.
