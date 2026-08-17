# Building & Contributing

## Prerequisites

- Visual Studio 2019 or later (with .NET desktop development workload)
- .NET Framework 4.7.2 targeting pack
- The `Microsoft.FlightSimulator.SimConnect` assembly (from the MSFS SDK) available to the build — see the project's assembly references if NuGet restore doesn't pull it in automatically.

## Building

1. Clone the repository:
   ```
   git clone https://github.com/jonbeckett/vfo-transmitter-client-msfs.git
   ```
2. Open `VirtualFlightOnlineTransmitter.sln` in Visual Studio.
3. Restore NuGet packages (`packages.config`).
4. Build in `Debug` or `Release` configuration — the project targets .NET Framework 4.7.2.
5. Run `Transmitter.exe` from `bin\Debug` or `bin\Release`.

## Building the installer

The installer is built separately with [Inno Setup](https://jrsoftware.org/isinfo.php):

1. Build the project in `Release` configuration first (the script pulls files from `..\bin\Release`).
2. Open `installer/installer.iss` in the Inno Setup Compiler (or run `iscc installer/installer.iss` from the command line).
3. The compiled installer is written to the repository root as `transmitter_<version>.exe`.

## Project layout

| File | Purpose |
|---|---|
| `frmMain.cs` / `frmMain.Designer.cs` | WinForms UI and main application logic |
| `SimConnectClient.cs` | SimConnect wrapper — connect, request, decode simulator data |
| `HttpTransmitter.cs` | Builds the transmit URL and performs HTTP GET requests |
| `PlaneData.cs` | POCO carrying a single aircraft data snapshot |
| `Server.cs` | Serialisable server profile class |
| `Program.cs` | Application entry point |
| `Properties/Settings.settings` | Application settings schema and defaults |
| `installer/installer.iss` | Inno Setup packaging script |

See [Architecture](Architecture) for how these pieces fit together.

## Extending the app

Some useful extension points if you want to contribute:

- **Server management UI** — add/remove/edit multiple server profiles from the UI (the settings model already supports an array of profiles; only the management UI is missing).
- **More SimConnect variables** — add new SimVars to `SimConnectClient` by appending an `AddToDataDefinition` call and a matching field on `PlaneInfoResponse`, keeping field order in sync between the two.
- **Sampling frequency** — adjust the `tmrTransmit` interval in the designer if you need finer- or coarser-grained updates.
- **Richer transmit protocol** — migrate from a query-string HTTP GET to an authenticated HTTPS POST if your server needs it.
- **Error logging** — add file or Event Log logging for caught exceptions (currently they're only surfaced in the UI status bar).
- **Retry/backoff** — add a retry policy for transient HTTP failures instead of simply skipping the tick.

## Versioning

The assembly version is bumped in `Properties/AssemblyInfo.cs` (and mirrored in `installer/installer.iss`'s `MyAppVersion`) for each release, alongside a new entry in [`CHANGELOG.md`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/CHANGELOG.md).

## Contributing

1. Fork the repository and create a feature branch.
2. Make your changes, keeping to the existing code style (see other classes for XML doc comment conventions).
3. Test manually against a running instance of MSFS.
4. Update `CHANGELOG.md` and this wiki if your change affects behaviour, settings, or the UI.
5. Open a pull request describing the change and how you tested it.

For bug reports or feature requests, [open an issue](https://github.com/jonbeckett/vfo-transmitter-client-msfs/issues).
