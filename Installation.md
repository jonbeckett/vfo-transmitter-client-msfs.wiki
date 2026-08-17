# Installation

## Requirements

- Microsoft Windows
- [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472) (or later)
- Microsoft Flight Simulator (2020 or 2024) with the SimConnect component available

> The application references the `Microsoft.FlightSimulator.SimConnect` assembly. SimConnect is normally installed automatically with MSFS, but if you built MSFS from the SDK or use a custom install you may need to install the SimConnect SDK component separately.

## Option A — Installer (recommended)

1. Download the latest `transmitter_<version>.exe` installer from the project's [Releases](https://github.com/jonbeckett/vfo-transmitter-client-msfs/releases) page.
2. Run the installer and follow the prompts.
   - The installer can optionally create a desktop shortcut.
   - By default it installs to `Program Files\Transmitter` for the current user; you can choose to install for all users if you run it elevated.
3. Launch **Transmitter** from the Start Menu or desktop shortcut.

The installer is built with [Inno Setup](https://jrsoftware.org/isinfo.php) — see [installer/installer.iss](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/installer/installer.iss) for the packaging script.

## Option B — Build from source

If you want to build the client yourself, see [Building & Contributing](Building-and-Contributing) for full instructions. In short:

1. Open `VirtualFlightOnlineTransmitter.sln` in Visual Studio.
2. Restore NuGet packages (see `packages.config`).
3. Build in `Release` configuration, targeting .NET Framework 4.7.2.
4. Run the resulting `Transmitter.exe` from `bin\Release`.

## First run

On first launch the app pre-fills a **default** server profile pointing at the VirtualFlight.Online transmitter endpoint. Before you can connect you must:

1. Set your **Callsign**, **Pilot Name**, and **Group** — the app will not connect while these hold their placeholder values (`Callsign`, `Pilot Name`, etc.) or are blank.
2. Optionally review the server URL and PIN under [Configuration](Configuration).

Once configured, see [Using the Transmitter](Using-the-Transmitter) for how to connect and monitor transmissions.
