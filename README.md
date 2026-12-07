# OFS2X | Offshore crew muster and drill assurance

![An OSV crew checks into a muster station and rescue boat. The console shows staffing shortages, an expired certificate denial and the final drill audit.](assets/demo.gif)

[![Build](https://github.com/brunnojob/ofs2x-offshore-operations/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/brunnojob/ofs2x-offshore-operations/actions/workflows/release.yml) [![Release](https://img.shields.io/github/v/release/brunnojob/ofs2x-offshore-operations)](https://github.com/brunnojob/ofs2x-offshore-operations/releases/latest) [![License](https://img.shields.io/github/license/brunnojob/ofs2x-offshore-operations)](LICENSE) [![Language](https://img.shields.io/github/languages/top/brunnojob/ofs2x-offshore-operations?label=language)](https://github.com/brunnojob/ofs2x-offshore-operations)

Audit offshore muster readiness with vessel-specific crew eligibility, certificate checks, station staffing and timed drill replays. [Open the project site](https://brunnojob.github.io/ofs2x-offshore-operations/)

## Quick Start (Zero Install — 1 Command)

**Linux / macOS (x64 or arm64)**

```sh
curl -fsSL https://raw.githubusercontent.com/brunnojob/ofs2x-offshore-operations/main/run.sh | sh
```

**Windows (x64 PowerShell)**

```powershell
irm https://raw.githubusercontent.com/brunnojob/ofs2x-offshore-operations/main/run.ps1 | iex
```

Each launcher downloads the platform archive and its SHA-256 checksum, executes in a temporary directory and removes the directory on exit. Linux builds are static. Windows builds statically link the compiler runtime and use Windows system DLLs. macOS builds use the system libraries shipped with macOS.

## Offshore and E&I use cases

- Check muster-station staffing and certificate eligibility during offshore emergency drills.
- Replay crew assignments and export audit evidence for drill debriefs.

The replay uses synthetic records and illustrative thresholds for training and diagnostics.

## CLI reference

| Argument | Behavior |
| --- | --- |
| --demo | Replay the built-in offshore scenario with timed, color-coded terminal output. |
| --demo --fast | Run the same scenario without replay delays. |
| --help | Print command usage. |
| No flags | Read commands or records from stdin. The download launcher defaults to demo mode. |

Run the binary with no flags and send drill commands on stdin. Type help in the interactive console or replay examples/muster-drill.txt.

On Linux or macOS, replay your own input through the published binary in one command.

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/brunnojob/ofs2x-offshore-operations/main/run.sh)" -- --stdin < input.txt
```

## Architecture

A C++20 command parser invokes the synchronized Operations domain. The domain tracks crew, certificate expiry, vessel assignments and station deficits. A repository interface records ordered events. The bundled console uses the in-memory implementation.

## Build from source

```sh
make all test
./build/offshore < examples/muster-drill.txt
```

## Project notes

A native C++20 command-line engine for offshore crew management, emergency station staffing and timed safety drills. Its domain model enforces vessel-specific eligibility, certificate requirements and auditable attendance.

## Reference dashboard video

This recording shows the reference offshore dashboard. The implementation in this repository is a native C++20 CLI.

[![Watch the reference dashboard](evidence/preview.jpg)](https://github.com/brunnojob/ofs2x-offshore-operations/blob/main/evidence/demo.mp4)

[Download the MP4](https://github.com/brunnojob/ofs2x-offshore-operations/raw/refs/heads/main/evidence/demo.mp4)

[Watch the second reference dashboard recording](evidence/ofspro-2.mp4)

The original recording is stored in `evidence/demo.mp4`; its checksum is recorded in [evidence/provenance.json](evidence/provenance.json).

## Features

- Crew registration, activation and vessel assignment.
- Station rules with staffing minimums and required certificates.
- Certificate expiry checks against Unix timestamps.
- Vessel isolation and prevention of simultaneous station assignments.
- Idempotent attendance, station occupancy and staffing shortages.
- Monotonic drill duration and prevention of completed drill ID reuse.
- Ordered audit events with an extensible repository interface.
- Mutex-protected operations and an independently synchronized memory repository.
- Input validation, structured status reporting and native regression tests.

## Requirements

A C++20 compiler (GCC 12+ recommended), GNU Make and a compatible host environment. Python 3 is required for the CLI regression tests.

## Replay a drill fixture in GitHub Actions

On a Linux runner with GCC 12 or later, run the Action after checkout. Replace the reference with a reviewed commit SHA and supply a fictional [scenario file](examples/muster-drill.txt) from your repository.

```yaml
- uses: brunnojob/ofs2x-offshore-operations@<commit-sha>
  id: drill
  with:
    scenario: examples/muster-drill.txt
- name: Check expected staffing
  env:
    TRANSCRIPT: ${{ steps.drill.outputs.transcript }}
  run: grep -Fx 'muster 2/2 shortage=0' "$TRANSCRIPT"
```

The Action runs the fixture through the CLI and supplies the transcript path for your assertions. Check expected decisions in the transcript. An eligibility denial is a normal simulation outcome. Use fictional records for published examples.

## Build and test

```sh
make all test
./build/offshore
```

## Example session

```text
crew alice vessel-1 1 BST 2000000000
crew bob vessel-1 1 BST 2000000000
station muster 2 BST
start drill-1 vessel-1
check-in alice muster 1800000000
status
check-in bob muster 1800000000
status
finish
audit
quit
```

After the first check-in, `status` prints:

```text
active
muster 1/2 shortage=1
```

After the second check-in, it prints `muster 2/2 shortage=0`. The duration printed by `finish` depends on elapsed time.

Use `help` to print the command syntax. Blank lines are ignored. Unexpected arguments are rejected before the command runs. Errors go to stderr; the CLI continues processing input and exits with status 1 if any command failed or an input read error occurred. An eligibility denial is a normal decision and does not set the error exit status.

| Command | Purpose |
| --- | --- |
| `crew ID VESSEL ENABLED [CERT EXPIRY]...` | Register or update crew. |
| `station ID MINIMUM [CERT]...` | Configure station requirements. |
| `start ID VESSEL` | Start a vessel drill. |
| `check-in CREW STATION UNIX_SECONDS` | Validate and register attendance. |
| `status` | Print headcounts and shortages. |
| `finish` | Finish the drill and report elapsed time. |
| `audit` | Display sequential audit events. |
| `help` | Show command usage. |
| `quit` | Close the program. |

Configuration is locked during active drills. Certificate expiry values must be greater than the non-negative check-in timestamp.

## Project structure

```text
include/operations.hpp     Domain model and audit repository contract
src/main.cpp               Command-line application
tests/test.cpp             Domain regression suite
tests/cli_test.py          CLI regression suite
docs/persistence.md        Persistence design notes
evidence/demo.mp4          Original demonstration
evidence/preview.jpg       Video cover image
.github/workflows/ci.yml   Native CI checks
Makefile                   Build and tests
```

## Architecture

The operations core is separate from the terminal interface. It stores crew, station rules and the active drill in memory. `Repository` defines audit event storage; `MemoryRepository` is its default adapter. Audit events are appended before operational state changes. An adapter must append completely or throw without side effects. This implementation does not provide transactional atomicity between audit storage and in-memory state: a later allocation failure can leave an event without a completed state change.

This is an in-memory implementation. It does not restore state across application restarts, connect to a maritime authority or verify externally issued credentials. For durable storage requirements, see [persistence design](docs/persistence.md).

## Credits

Developed by **Brunno** — [brunnodev.store](https://brunnodev.store).

Released under the [MIT License](LICENSE).
