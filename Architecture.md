# Architecture

## Overview

The Transmitter is a small WinForms application built around three collaborating classes:

| Class | Responsibility |
|---|---|
| [`SimConnectClient`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/SimConnectClient.cs) | Wraps the native SimConnect API; requests and decodes aircraft data. |
| [`HttpTransmitter`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/HttpTransmitter.cs) | Builds the transmit URL and performs the HTTP GET to the server. |
| [`frmMain`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/frmMain.cs) | WinForms UI; owns the timers and wires the two classes together. |

Supporting data types:

- [`PlaneData`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/PlaneData.cs) — POCO carrying one decoded aircraft snapshot.
- [`Server`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/Server.cs) — serialisable server profile (see [Configuration](Configuration)).

## Data flow

```mermaid
sequenceDiagram
    participant Timer as tmrTransmit (1s)
    participant Form as frmMain
    participant Sim as SimConnectClient
    participant MSFS as MSFS / SimConnect
    participant Http as HttpTransmitter
    participant Server as VFO Server

    Timer->>Form: Tick
    Form->>Sim: RequestData()
    Sim->>MSFS: RequestDataOnSimObjectType
    MSFS-->>Sim: WM_USER_SIMCONNECT message
    Sim->>Sim: HandleWindowMessage() dispatches SimConnect callback
    Sim-->>Form: DataReceived(PlaneData)
    Form->>Form: Update UI (position, speed, heading, etc.)
    Form->>Http: TransmitAsync(data, notes, version)
    Http->>Server: HTTP GET ?Callsign=...&Latitude=...
    Server-->>Http: 200 OK / error
    Http-->>Form: status string (round-trip ms or error)
    Form->>Form: Update status bar
```

## SimConnect integration

- SimConnect communicates asynchronously via Win32 window messages. `frmMain` overrides `WndProc` and forwards any message with id `WM_USER_SIMCONNECT` (`0x0402`) to `SimConnectClient.HandleWindowMessage()`, which causes SimConnect to dispatch pending callbacks on the UI thread.
- All simulator variables are registered as `SIMCONNECT_DATATYPE.FLOAT64` and marshalled into a single `PlaneInfoResponse` struct (`Pack = 1`, field order must exactly match the order variables were added with `AddToDataDefinition`).
- Each call to `RequestData()` results in exactly one `DataReceived` event, driven by a per-second timer (`tmrTransmit`) in `frmMain`.
- The transponder code is received from SimConnect as a raw BCO16 (binary-coded octal) value and decoded into a 4-digit squawk code (e.g. `1200`).
- Groundspeed is received in metres/second and converted to knots (`× 1.94384449`) before being exposed on `PlaneData`.

## Robustness

Recent versions (1.0.4+) harden the app against two failure modes:

1. **Simulator exits unexpectedly.** `WndProc` wraps `HandleWindowMessage()` in a `try/catch`; any exception triggers a clean `Disconnect()` and a UI status update instead of crashing the process. `SimConnectClient.Disconnect()` itself swallows exceptions from unsubscribing handlers or disposing the SimConnect object, since these can throw if the connection is already dead.
2. **Network / server failures.** `HttpTransmitter.BuildUrl()` reads all settings and data fields defensively (null-coalescing to empty strings or `"0"`), so a missing setting or a `null` `PlaneData` can never throw during URL construction. `TransmitAsync()` catches all exceptions and returns them as a short status string for display rather than letting them propagate.

## HTTP transmission

- A single `static readonly HttpClient` (5 second timeout) is shared for the lifetime of the process — the Microsoft-recommended pattern to avoid socket exhaustion from creating a new `HttpClient` per request.
- Requests are simple `HTTP GET`s with all pilot/aircraft data encoded as query string parameters (see [`HttpTransmitter.BuildUrl`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/HttpTransmitter.cs)). String values are URL-encoded; numeric values are formatted using an invariant `en-US` culture so a `.` is always used as the decimal separator, regardless of the host machine's regional settings.
- `frmMain` guards against overlapping transmissions with an `_isTransmitting` flag — if a request is still in flight when the next 1-second tick fires, that tick's transmission is skipped.

## Project layout

```
frmMain.cs / frmMain.Designer.cs   WinForms UI and main application logic
SimConnectClient.cs                 SimConnect wrapper — connect, request, decode
HttpTransmitter.cs                  Builds query URL and performs HTTP GET
PlaneData.cs                        POCO carrying a single snapshot
Server.cs                           Serialisable server profile class
Program.cs                          Application entry point
installer/installer.iss             Inno Setup packaging script
```
