# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

**tiktop** is a console-based network traffic monitor (similar to `iftop`) for MikroTik routers. It connects to a MikroTik device via the RouterOS API, runs `/tool/torch` to stream live traffic data, and renders a real-time top-talkers view in the terminal.

## Build & Run

This is a C# `net10.0` console application (SDK-style project). TikLink needs C# 14, the default for `net10.0`; building needs the **.NET 10 SDK or newer**:

```
dotnet build
dotnet run --project tiktop -- --host 192.168.1.1 --user admin
```

Set `CI=true` to build against the NuGet package (see below). Single-file publish commands are in `README.md`.

NuGet restore happens automatically. The `tik4net` package (v5.1.0-alpha2) provides the RouterOS API client. Since tik4net 4.0 the O/R mapper ships inside the `tik4net` package — do **not** add a separate `tik4net.objects` / `tik4net.entities` reference. Local dev builds (`CI` unset) use a `ProjectReference` to the tik4net source tree instead; the CI build (`CI=true`) uses the NuGet package.

## Architecture

Data flows in one direction: MikroTik → DataStack → DataSnapshot → Visualiser.

- **`MikrotikWrapper`** — Opens an API-SSL (default, port 8729) or plain API (8728) connection to the router and streams `/tool/torch`. Each response row is passed to a callback as a `ToolTorch` entity.

- **`ConnectionConfig` / `ProfileManager`** — CLI-arg parsing, interactive prompts and saved connection profiles. Passwords are encrypted with DPAPI on Windows, AES-GCM elsewhere.

- **`DataStack`** — The core accumulator. Torch responses arrive tagged with a `.section` index (one section ≈ one second). `DataStack` groups rows by section into `DataStackSection` objects, keeping a rolling cache of the last 50 sections. A section is "finalized" when its aggregate total-traffic row arrives (the row without `src-address`).

- **`DataStackSection`** — One time-slice. Holds per-connection `DataStackSectionIp` entries keyed by `src:port-dst:port`. Finalized by `AddTotalTraffic()`.

- **`DataSnapshot`** — Immutable value struct produced by `DataStack.CreateSnapshot()` every second (on a `Timer`). Contains actual/peak TX+RX, three moving-window averages (short=2s, medium=10s, long=40s), and the top-N IP rows.

- **`DataSnapshotIpRow`** — Per-connection row in a snapshot, holding the latest `DataStackSectionIp` plus short/medium/long window arrays for bar-graph rendering.

- **`Visualiser`** — Renders to the console using cursor positioning (no screen-clear flicker). Layout: header (scale markers), per-IP rows (top talkers), footer (TX/RX/Total with averages). `NrOfItems` is calculated dynamically from `Console.WindowHeight`.

- **`Helpers/FormatHelper`** — `FormatTraffic()` converts bytes to human-readable (b/Kb/Mb/Gb/Tb). `SafePrefix()` is a string extension for safe truncation.

- **`Helpers/AnsiHelper`** — ANSI escape codes for `ConsoleColor` foreground/background.

- **`Helpers/DnsCache`** — Async reverse-DNS cache; returns null until a hostname is resolved, so callers display the IP.

## Key details

- Router credentials are no longer hardcoded — all connection params are handled via CLI args, interactive prompts, and saved profiles.
- The monitored interface is selected interactively or via `--interface`.
- `DataStackSection` uses `IsFinalized` as a signal; only finalized sections are included in snapshots or averages.
- **API-SSL certificates:** RouterOS presents a self-signed cert. tik4net 4.0 rejects invalid certs by default (and `AllowInvalidCertificate` now applies to API-SSL, not just REST), so both connection sites (`MikrotikWrapper` ctor, `ConnectionConfig.FetchInterfaces`) build a `TikConnectionSetup { AllowInvalidCertificate = true }` instead of the bare `ConnectionFactory.OpenConnection` overload.
- **Torch monitor (tik4net 5.0):** live streaming uses `connection.Link.Tool.Torch.MonitorAsync(options, onRow, token)`, which returns a `Task`. `MikrotikWrapper` keeps a `CancellationTokenSource` + the task; the error callback is an `OnlyOnFaulted` continuation (a router error or lost connection faults the task; a cancel or a close does not), and `Dispose` cancels and waits up to 2 s. A row callback that throws ends the monitor, so `DataStack.AddRow` must not throw.
- **Entity fields (tik4net 5.0):** mapped entity properties are `TikField<T?>` (tracks absent/present/unparsed). Read strings via `.Value` (null when absent), numbers/bools via `.GetValueOrDefault()` (absent reads 0/false — same meaning as 4.x). Don't compare fields through `object.Equals` or `ToString()`. Timeouts are `TimeSpan`; a zero or negative connection timeout throws (use `Timeout.InfiniteTimeSpan`).
- **Passwords (tik4net 5.0):** `TikConnectionSetup`'s constructor reads `plain:`/`dpapi:` prefixes and refuses `env:`/`file:`. tiktop passwords are user input, so both connection sites pass `TikPassword.Plain(pass)`.
- **TikLink (tik4net 5.1):** menu reads go through `connection.Link` (`using tik4net.Link;`): `Link.Ip.Address.LoadList(a => a.Interface == iface)`, `Link.Interface.LoadAll(i => i.Name, i => i.DefaultName)` (only those fields are read; `.id` always). The torch filters are `ToolTorchOptions`; `Port`, `SrcAddress` and `DstAddress` must be set, because RouterOS 6 splits rows by flow only when they are sent.
- **Torch ports (tik4net 5.1):** `ToolTorch.SrcPort`/`DstPort` are `TikField<TikServicePort?>`, null on a flow without ports (icmp). Use `.Value?.Number`; the text may be `443 (https)`, which `FormatHelper.FormatPort` does not recognise.
- **TX/RX direction:** MikroTik torch reports TX/RX from the *interface's* perspective. On a WAN interface TX = upload (correct), but on a LAN interface TX = router→LAN client = download (inverted). The `x` key toggles `DataStack.SwapDirection`, which inverts TX/RX for flows where `src` is the local side. The setting is saved to the profile so it persists per router+interface combination.
