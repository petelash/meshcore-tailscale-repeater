# Changelog

## v1.19-tsr.0.1

First release under the name **MeshCore Tailscale Repeater** (previously "MeshCore Tailscale Bridge", v1.18.0.x).

- Based on MeshCore repeater **v1.19.0**.
- **Fix: bridge losing its connection after some time.** The DERP relay connection could die
  silently (NAT timeout, WiFi glitch) while the node still thought it was connected, and after
  three failed reconnects it was never retried until a reboot. Now: reconnect when nothing has
  arrived from the relay for 150 s, and keep retrying every 15 s.
- Fix: a peer that changed its key (reinstall, re-login) kept a stale entry with the same
  tailnet IP, so packets went to the old key.
- DERP home region Frankfurt instead of Dallas (lower latency when traffic is relayed).
- Fix: with MeshCore 1.19 the XIAO did not start without a USB host (charger, power bank).
- New: firmware updates from GitHub Releases: `ota check`, `ota update`, `ota status`
  (USB or remote admin) and buttons on the status page. Only images signed with the project
  key are accepted; a new version that does not reach WiFi within 2 minutes is rolled back.
- New: web flasher with install, update (keeps settings) and full setup over USB.
- New setup AP name: `MeshCore-TS-Repeater-XXXX` (password `password`).

Includes everything from the v1.18.0.x line:
- bridge packets sent from the network thread (they were lost when sent from the main loop),
- per-peer handshake retrigger, bridge keeps sending while the control connection reconnects,
- WiFi power save off, packets sent three times, WiFi signal (dBm), `txfail` and `dup` in
  `get tailscale.status`,
- monotonic WireGuard handshake timestamps (fast reconnect after a reboot),
- RX queue between the network task and the mesh, DERP TLS session freed on bridge restart,
- WiFi portal changes only what you enter, opens by itself, dark theme.
