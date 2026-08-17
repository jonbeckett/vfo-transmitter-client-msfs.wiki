# VirtualFlight.Online Transmitter (MSFS)

A lightweight Windows Forms client that reads live aircraft data from **Microsoft Flight Simulator** via SimConnect and transmits periodic position updates to the **VirtualFlight.Online** network.

The application samples the user's aircraft state once per second, displays it in a simple UI, and sends the snapshot to a configurable HTTP endpoint — typically the VirtualFlight.Online transmitter service, but it can be pointed at any compatible endpoint.

> Current version: **1.0.4** · See the [Changelog](Changelog) for release history.

## Key features

- Connects to MSFS 2020/2024 using the `SimConnect` API and samples aircraft state once per second.
- Displays aircraft type, position, altitude, heading, airspeed, groundspeed, landing rate and transponder code.
- Sends non-blocking HTTP GET transmissions using a single shared `HttpClient` (no socket exhaustion under load).
- Stores multiple server profiles as JSON in application settings, with a selectable default profile.
- Optional auto-connect on startup and automatic reconnection.
- Guards against SimConnect crashes and network failures so the app keeps running if MSFS exits or the connection drops.

## Documentation

| Page | Description |
|---|---|
| [Installation](Installation) | System requirements, installer, and manual build instructions. |
| [Configuration](Configuration) | Server profiles, settings reference, and where settings are stored. |
| [Using the Transmitter](Using-the-Transmitter) | Walkthrough of the UI, menus, and the connect/transmit workflow. |
| [Architecture](Architecture) | How the app talks to SimConnect and the VFO server, internally. |
| [Troubleshooting & FAQ](Troubleshooting) | Fixes for common connection and transmission problems. |
| [Building & Contributing](Building-and-Contributing) | Building from source, project layout, and how to contribute. |
| [Changelog](Changelog) | Release history. |

## Quick start

1. Install the app — see [Installation](Installation).
2. Launch MSFS and the Transmitter.
3. Fill in your **Callsign**, **Pilot Name**, and **Group** (required before you can connect).
4. Click **Connect**, or enable **Auto Connect** from the File menu so it connects automatically on startup.

Once connected, the Transmitter requests a fresh data snapshot from the simulator every second and sends it to your configured server.

## Links

- Website: [virtualflight.online](https://virtualflight.online)
- Discord: [Join the server](https://bit.ly/virtualflightonlinediscordserver)
- Forums: [forums.virtualflight.online](https://forums.virtualflight.online)
- Newsletter: [virtualflightonline.substack.com](https://virtualflightonline.substack.com/)
- Facebook group: [VirtualFlight.Online](https://www.facebook.com/groups/virtualflight.online)
- Patreon: [patreon.com/virtualflightonline](https://patreon.com/virtualflightonline)
- Source code: [GitHub repository](https://github.com/jonbeckett/vfo-transmitter-client-msfs)
