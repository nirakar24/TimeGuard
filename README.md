# TimeGuard

A command-line tool for awkward time problems: time zones, clock changes, leap seconds and log timestamps that run backwards. It runs on Windows, macOS and Linux.

```console
$ timeguard convert "2025-09-04 14:00" --from Asia/Kolkata --to America/New_York
2025-09-04T14:00:00+05:30 (Asia/Kolkata) -> 2025-09-04T04:30:00-04:00 (America/New_York)
```

## Install

Every download is on the [releases page](https://github.com/nirakar24/TimeGuard/releases). Or use the commands below.

**Linux and macOS**

```bash
VER=0.1.7
OS=$(uname -s | tr '[:upper:]' '[:lower:]')
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
curl -LO "https://github.com/nirakar24/TimeGuard/releases/download/v${VER}/timeguard_${VER}_${OS}_${ARCH}.tar.gz"
tar -xzf "timeguard_${VER}_${OS}_${ARCH}.tar.gz" timeguard
sudo install -m 0755 timeguard /usr/local/bin/timeguard
timeguard version
```

**Windows (PowerShell)**

```powershell
$ver = '0.1.7'
Invoke-WebRequest "https://github.com/nirakar24/TimeGuard/releases/download/v$ver/timeguard_${ver}_windows_amd64.zip" -OutFile timeguard.zip
Expand-Archive timeguard.zip -DestinationPath "$HOME\timeguard" -Force
& "$HOME\timeguard\timeguard.exe" version
```

Add `$HOME\timeguard` to your PATH to run it from anywhere.

**Debian, Ubuntu, Fedora**: the releases page also has `.deb` and `.rpm` packages.

**With Go 1.22 or later**

```bash
go install github.com/nirakar24/timeguard@latest
```

To check a download, put `checksums.txt` from the same release beside it and run `sha256sum -c --ignore-missing checksums.txt`.

## Commands

| Command | What it does | Example |
|---|---|---|
| `convert` | Converts a local time from one place to another | `timeguard convert "2025-09-04 14:00" --from Asia/Kolkata --to America/New_York` |
| `dst-check` | Warns about a clock change near a time | `timeguard dst-check "2025-03-30 02:00" --zone Europe/Berlin` |
| `leap-check` | Says whether a UTC second is a real leap second | `timeguard leap-check 2016-12-31T23:59:60Z` |
| `smear` | Simulates a 24-hour, Google-style leap smear | `timeguard smear 2016-12-31 --method google` |
| `now` | Shows the time, offset and daylight saving state in a place | `timeguard now --zone Australia/Adelaide` |
| `validate-logs` | Finds timestamp problems in a log file | `timeguard validate-logs ./server.log` |

Places are [IANA time zone names](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), such as `Europe/Berlin`. A fixed offset like `+01:00` is only right for part of the year, but a place knows when its clocks change.

### What `validate-logs` looks for

- **parse-error**: the timestamp isn't valid RFC 3339.
- **time-regression**: the time jumps back by more than five minutes.
- **missing-timezone-context**: the line has no `TZ=` or `zone=` label to say where the time is from.

Add `--json` for a summary that other tools can read.

## Known limits

`dst-check` compares the clock half an hour before and after the time you give it. That can miss a clock change or label it wrongly. For example, it calls 02:30 on 30 March 2025 in Berlin stable, although the clocks skipped that time. Working it out exactly is the next thing to fix.

## Development

```bash
go build -o timeguard .
go test ./...
```

Reusable logic is in `internal/timeutil`, and the commands are in `cmd`. Known leap seconds are listed in `internal/timeutil/leapdata.json`. Releases are built for every platform with GoReleaser.

## License

MIT
