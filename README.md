<div align="center">
  <img src="assets/readme-banner.svg" alt="GolangPScan — concurrent TCP port scanner in Go" width="100%"/>

  *A fast, concurrent TCP connect port scanner written in pure Go — zero dependencies, pure worker-pool pattern.*

  <p>
    <img src="https://img.shields.io/badge/Go-1.21-06B6D4?style=flat-square&logo=go&logoColor=white&labelColor=0D0D12" alt="Go 1.21"/>
    <img src="https://img.shields.io/badge/Dependencies-0-06B6D4?style=flat-square&labelColor=0D0D12" alt="Zero dependencies"/>
    <img src="https://img.shields.io/github/v/release/StaiLee/GolangPScan?style=flat-square&color=06B6D4&labelColor=0D0D12" alt="Latest release"/>
    <img src="https://img.shields.io/github/actions/workflow/status/StaiLee/GolangPScan/ci.yml?branch=main&style=flat-square&label=CI&color=06B6D4&labelColor=0D0D12" alt="CI workflow"/>
    <img src="https://img.shields.io/badge/License-MIT-06B6D4?style=flat-square&labelColor=0D0D12" alt="MIT License"/>
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#features">Features</a> ·
    <a href="#architecture--pipeline">Pipeline</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#configuration">Configuration</a> ·
    <a href="#project-layout">Layout</a> ·
    <a href="#roadmap">Roadmap</a> ·
    <a href="#security--ethics">Security</a>
  </p>
</div>

## Overview

**GolangPScan** is a lightweight TCP connect port scanner built in a single, readable file (`main.go`, ~100 lines) using **only the Go standard library**.

It is a clean, practical reference implementation of Go's **worker-pool pattern** applied to network scanning: goroutines pull ports from a buffered channel, attempt a `net.Dial("tcp", ...)` connection, and report successes over a shared `results` channel. A `sync.WaitGroup` coordinates worker shutdown, results are sorted numerically, and open ports are printed to standard output.

Everything that would normally come from command-line flags is currently a **compile-time constant in `main.go`** — you edit three values before building or running. There is no CLI parser, no config file, and no external dependency to install.

## Features

| Feature | Details (verified in `main.go`) |
| :--- | :--- |
| **Concurrent worker pool** | Spawns `numWorkers = 100` goroutines consuming from a single shared channel |
| **Flexible port expressions** | `parsePorts` accepts single ports, comma lists and inclusive ranges (`22`, `22,80,443`, `1-1024`, `22,8000-8010`) |
| **TCP connect scanning** | Uses `net.Dial("tcp", host:port)` — a successful connection marks the port as open |
| **Clean channel lifecycle** | Dedicated feeder goroutine closes `ports`; closer goroutine waits on `wg` then closes `results` |
| **Sorted, minimal output** | Open ports collected in memory, sorted with `sort.Ints`, printed as `<port> open` |
| **Zero dependencies** | Imports only `fmt`, `net`, `sort`, `strconv`, `strings`, `sync` |
| **Multi-platform releases** | GitHub Actions cross-compiles static binaries (`CGO_ENABLED=0`) for Linux, Windows and macOS |

## Architecture / Pipeline

<div align="center">
  <img src="assets/readme-pipeline.svg" alt="GolangPScan pipeline — parsePorts, buffered ports channel, 100 TCP workers, results channel and sorted output" width="100%"/>
</div>

The program is built around three functions and two channels:

1. **Parse (`parsePorts`)** — splits `portsToScan` on commas. Tokens containing `-` are split into start and end bounds parsed with `strconv.Atoi` and expanded inclusively; other tokens are parsed directly as integers. Any conversion error aborts before scanning with `Error parsing ports: <err>`.
2. **Fan-out (`ports` channel)** — `main` starts the 100 workers first, then parses the port expression. A feeder goroutine pushes each parsed port into `ports` (`make(chan int, numWorkers)`, buffer of 100) and calls `close(ports)` when done.
3. **Probe (`worker`)** — each worker loops over `p := range ports`, formats the address with `fmt.Sprintf("test.com:%d", p)`, and calls `net.Dial("tcp", address)`. On success it closes the connection immediately and sends `p` to `results`; on error it sends the sentinel value `0`. Every worker runs `defer wg.Done()`.
4. **Synchronize & collect (`results` channel)** — `results` is unbuffered (`make(chan int)`), so workers hand off results directly to `main`. A separate goroutine blocks on `wg.Wait()` and closes `results` once all workers exit. `main` ranges over `results`, keeps values where `port != 0`, sorts them and prints them.

## Installation

### Option 1 — Prebuilt binary (recommended)

Download the latest release from [Releases](https://github.com/StaiLee/GolangPScan/releases/latest) (current release: `v1.0.0`).

Release assets follow the pattern `GolangPScan_<tag>_<os>_<arch>`:

| Platform | Architecture | Asset suffix |
| :--- | :--- | :--- |
| Linux | amd64 / arm64 | `_linux_amd64` / `_linux_arm64` |
| Windows | amd64 | `_windows_amd64.exe` |
| macOS | Intel / Apple Silicon | `_darwin_amd64` / `_darwin_arm64` |

On Linux/macOS, make the binary executable after downloading:

```bash
chmod +x GolangPScan_v1.0.0_linux_amd64
```

> **Important:** prebuilt binaries are compiled with the repository's default constants (`test.com` on ports `1-1024`). To scan a specific target, edit `main.go` as shown below and build your own binary.

### Option 2 — Build from source

Requires **Go 1.21+** (declared in `go.mod`).

```bash
git clone https://github.com/StaiLee/GolangPScan.git
cd GolangPScan
# Edit target host, portsToScan and numWorkers in main.go first (see Configuration)
go build -o golangpscan .
```

Or run directly without producing a binary:

```bash
go run .
```

## Configuration

There are **no CLI flags or environment variables yet**. Configuration lives directly in `main.go`:

- Inside `main()`:

  ```go
  const numWorkers = 100
  const portsToScan = "1-1024" // Change this to specify the ports to scan
  ```

- Inside `worker()`:

  ```go
  address := fmt.Sprintf("test.com:%d", p) // change this to the target address
  ```

Replace `"test.com"` with an IP address or DNS hostname (or refactor it into a shared constant), set `portsToScan` (for example `"22,80,443"` or `"1-65535"`), and adjust `numWorkers` to control concurrency.

Examples of how `parsePorts` expands `portsToScan` values:

| `portsToScan` value | Ports sent to the pool |
| :--- | :--- |
| `"443"` | `443` |
| `"22,80,443"` | `22, 80, 443` |
| `"20-25"` | `20, 21, 22, 23, 24, 25` (inclusive bounds) |
| `"22,8000-8002"` | `22, 8000, 8001, 8002` |
| `"http,80"` | Error — `strconv.Atoi("http")` fails, nothing is scanned |

### Technical limits to be aware of

- **Full TCP handshake:** `net.Dial("tcp", ...)` completes a standard connect scan. It is reliable and requires no raw sockets or root privileges, but it is noisier and slower on filtered ports than SYN scanning.
- **No explicit timeout:** `net.Dial` relies on the operating system's default TCP connect timeout, so filtered/dropped ports can hold workers for a while. There is no rate limiter.
- **Minimal input validation:** `parsePorts` does not check that ports fall within `1–65535`; non-numeric tokens return an error, while reversed ranges (e.g. `100-50`) simply produce no ports.
- **No output formatting or service fingerprinting:** output is plain `<port> open` lines on stdout — no JSON, banner grabbing or service detection yet.

## Project Layout

```text
.
├── .github/
│   └── workflows/
│       ├── ci.yml          # Build · Vet · Test on push/PR to main
│       └── release.yml     # Cross-platform static builds on v* tags
├── assets/
│   ├── banner.svg          # Original static banner (kept untouched)
│   ├── readme-banner.svg   # Animated hero banner used in this README
│   └── readme-pipeline.svg # Animated architecture diagram
├── .gitignore
├── go.mod                  # Module golangpscan · Go 1.21
├── LICENSE                 # MIT License
├── main.go                 # Entire scanner: main, worker, parsePorts
├── README.md
└── SECURITY.md             # Private vulnerability reporting policy
```

### CI & Releases

- **CI** (`.github/workflows/ci.yml`): runs `go build -v ./...`, `go vet ./...` and `go test -v ./...` on every push and pull request targeting `main`. The repository does not currently contain `*_test.go` files.
- **Release** (`.github/workflows/release.yml`): triggered by pushing a tag matching `v*`. Builds five targets with `CGO_ENABLED=0` and `-ldflags="-s -w"`, then publishes the artifacts and auto-generated release notes via `softprops/action-gh-release@v2`.

<details>
<summary>Original project banner</summary>
<br/>
<img src="./assets/banner.svg" alt="Original GolangPScan banner" width="100%"/>
</details>

## Roadmap

Planned items from the original roadmap (not yet implemented in `main.go`):

- [ ] CLI flags (`-host`, `-ports`, `-workers`) instead of source constants
- [ ] Connection timeout / rate limiting
- [ ] Service/banner grabbing
- [ ] JSON output

## Security & Ethics

**GolangPScan is for educational use and authorized testing only.** Only scan hosts, IP ranges and networks that you own or have explicit permission to test — unauthorized port scanning may violate local laws or acceptable-use policies.

Found a vulnerability in GolangPScan itself? Do not open a public issue: follow the private reporting process in [`SECURITY.md`](SECURITY.md).

## License

Released under the **MIT License** — see [`LICENSE`](LICENSE).

---

<div align="center">
  <sub><b>StaiLee</b> · GolangPScan — pure Go concurrency, one channel at a time.</sub>
</div>
