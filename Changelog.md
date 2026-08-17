# Changelog

This page summarizes releases. The canonical, always up-to-date changelog lives in the repository at [`CHANGELOG.md`](https://github.com/jonbeckett/vfo-transmitter-client-msfs/blob/main/CHANGELOG.md).

## [1.0.4] — 2026-05-02

### Changed
- Improved robustness when the simulator shuts down or the network is unreliable:
  - Guard SimConnect message dispatch to prevent application crashes when MSFS exits unexpectedly.
  - Harden `SimConnectClient.Disconnect()` to safely unsubscribe handlers and dispose the client.
  - Make `HttpTransmitter.BuildUrl()` defensive against missing settings and null data.
  - Make `frmMain.HandleDataReceived()` defensive (null checks, UI-thread marshaling, catch unexpected exceptions).
- Updated `README.md` with robustness notes and changelog entry.
- Bumped assembly version to `1.0.4.0`.

See [Architecture](Architecture) for details on these robustness changes.

## [1.0.3]

- Previous release (assembly version `1.0.3.0`).

## Unreleased / planned

- Minimal error logging (file or Event Log) for caught exceptions.
- Retry/backoff policy for transient HTTP failures.

See [Building & Contributing](Building-and-Contributing#extending-the-app) for more ideas on where to contribute.
