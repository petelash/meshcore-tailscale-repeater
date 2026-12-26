# Changelog

## v1.19-tsr.0.3

- **New board: LilyGO T3-S3 v1.3 (SX1262, OLED).** Same repeater and bridge, plus a status
  screen: repeater name, WiFi network and IP, Tailscale state, peer count and IP, and the
  bridge secret. A short press on BOOT turns the screen on; it turns itself off after
  2 minutes (OLED wear). Holding BOOT for 3 s opens the setup portal. 4 MB flash layout
  with two OTA slots. The web flasher now asks which board you have.
- **Clock sync over NTP.** Once WiFi is up the repeater sets its clock from the internet and
  re-syncs every hour, so advert and message times are right without `clock sync`.

## v1.19-tsr.0.2

Reliability fixes, shared with MeshCore Tailscale Companion v1.19-tsc.0.8.

- **Fix: rare crash and reboot under Tailscale traffic.** MicroLink called the WireGuard
  driver from its own task while the network thread was sending through it at the same
  time. All WireGuard calls now run on the network thread.
- **Fix: larger messages from the Tailscale control server were lost** (anything over ~4 KB:
  peer lists, new keys, new addresses). After one was lost the rest of that connection was
  unreliable too, so the repeater could miss that another bridge changed its key or address.
- **The repeater now notices a dead control-server connection** and reconnects. Before, it
  could stay "connected" to a connection that had silently died and get no peer updates.
- **WiFi:** every new WiFi address (also after a very short drop) reconnects Tailscale at
  once; while WiFi is down the repeater retries the connection itself every 30 s.
- **Self-recovery:** if Tailscale does not work for 3 minutes although WiFi is up, the
  repeater restarts Tailscale; after 10 minutes (or 20 minutes without WiFi) it restarts
  itself. Repeated restarts double the wait, up to 60 minutes. Never during a firmware
  update or while the setup portal is open.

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
