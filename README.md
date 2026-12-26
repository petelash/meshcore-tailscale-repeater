# MeshCore Tailscale Repeater

**Hrvatski** · [English](#english)

## 📘 Upute (PDF) · Guide (PDF)

| 🇭🇷 Hrvatski | 🇬🇧 English |
|:---:|:---:|
| **[⬇️ Preuzmi upute (PDF)](https://github.com/petelash/meshcore-tailscale-repeater/raw/main/docs/MeshCore-Tailscale-Repeater_upute_HR.pdf)** | **[⬇️ Download the guide (PDF)](https://github.com/petelash/meshcore-tailscale-repeater/raw/main/docs/MeshCore-Tailscale-Repeater_guide_EN.pdf)** |
| Što je Tailscale most, Tailscale ključ, flashanje, postavljanje, provjera | What the Tailscale bridge is, the Tailscale key, flashing, setup, checking it works |

> ### 👉 [Web flasher: instalacija, nadogradnja i postavke](https://petelash.github.io/meshcore-tailscale-repeater/)
> https://petelash.github.io/meshcore-tailscale-repeater/ (Chrome ili Edge na računalu)

Firmware za MeshCore **repeater** na **Seeed XIAO ESP32-S3 + Wio-SX1262** ili **LilyGO T3-S3 v1.3 (SX1262, OLED)** s ugrađenim
**Tailscale VPN-om**. Dva ili više takvih repeatera, svaki na svom WiFi-ju s internetom,
povezuju udaljene Meshcore mreže u jednu: što jedan čuje na jednoj strani MeshCore mreže,
drugi ponovi na svojoj strani. Bez Raspberry Pi-ja, računala, otvaranja portova i javne IP adrese.

## Značajke
- MeshCore repeater (osnova **v1.19.0**) s Tailscale mostom
- Mreže s različitim radio postavkama (npr. SF7 i SF8) postaju jedna mreža
- Tailscale u samom čvoru: izravna veza ili DERP relej (Frankfurt), automatsko ponovno spajanje
- Samooporavak: ako Tailscale ili WiFi dulje ne rade, repeater ih sam ponovno pokrene, a po potrebi i sebe
- Svaki paket preko interneta ide tri puta (0 / 0,5 / 1,5 s), duplikate druga strana odbaci
- WiFi portal (HR/EN): pri prvom pokretanju ili tipkom na Wio modulu
- Status stranica na lokalnoj adresi čvora: WiFi i signal, Tailscale, peerovi, brojači, nadogradnja
- Nadogradnja:
  - s ovog repoa: naredba `ota update` (i daljinski iz MeshCore aplikacije) ili gumb na status stranici
  - samo **potpisani** firmware; povratak na staru verziju ako se nova ne spoji na WiFi u 2 minute
- Web flasher s postavkama preko USB-a (WiFi, Tailscale, tajni ključ mosta, naziv, lozinke, lokacija, radio)

## 👉 Web flasher
### [**petelash.github.io/meshcore-tailscale-repeater**](https://petelash.github.io/meshcore-tailscale-repeater/)

Chrome ili Edge na računalu, uređaj spojen USB-om:
- **Instaliraj**: prva instalacija (briše uređaj)
- **Nadogradi (zadrži postavke)**: nova verzija preko USB-a, ništa se ne briše
- **Postavke preko USB-a**: potpuno podešavanje repeatera izravno iz preglednika

## Ručno flashanje (esptool)
| Datoteka | Adresa | Kada |
|---|---|---|
| `..._XiaoS3WIO_merged.bin` | `0x0` | nova ploča (uz `erase_flash`) |
| `..._XiaoS3WIO_ota.bin` | `0x10000` | nadogradnja, postavke ostaju |

## Naredbe (USB serijska konzola 115200 ili admin konzola u aplikaciji)
| Naredba | Što radi |
|---|---|
| `get tailscale.status` | WiFi i signal, internet, Tailscale, IP, peerovi, brojači mosta |
| `ota check` / `ota update` / `ota status` | provjera i instalacija nove verzije s GitHuba |
| `set wifi.portal` | otvara WiFi portal (isto kao tipka na Wio modulu) |
| `set bridge.enabled on\|off` | uključuje ili isključuje most |
| `diag` | razlog zadnjeg restarta, vrijeme rada, memorija |

Izvorni kod nije javan; ovaj repozitorij sadrži izdanja (binarne datoteke), web flasher i upute.

---

## English

Firmware for a MeshCore **repeater** on the **Seeed XIAO ESP32-S3 + Wio-SX1262** or the **LilyGO T3-S3 v1.3 (SX1262, OLED)** with
**Tailscale** built in. Two or more of these repeaters, each on its own WiFi with internet
access, join distant MeshCore networks into one: whatever one hears on its side of the MeshCore
network, the other repeats on its side. No Raspberry Pi, no computer, no port forwarding, no public IP.

### Features
- MeshCore repeater (based on **v1.19.0**) with a Tailscale bridge
- Meshes with different radio settings (e.g. SF7 and SF8) become one mesh
- Tailscale on the node itself: direct path or DERP relay (Frankfurt), automatic reconnect
- Self-recovery: if Tailscale or WiFi stay down, the repeater restarts them, and itself if needed
- Every packet goes over the internet three times (0 / 0.5 / 1.5 s); the far side drops duplicates
- WiFi setup portal (HR/EN): on first start or with the button on the Wio module
- Status page on the node's LAN address: WiFi and signal, Tailscale, peers, counters, updates
- Updates:
  - from this repository: `ota update` command (also remotely from the MeshCore app) or the status page button
  - **signed** firmware only; rolls back if the new version does not reach WiFi within 2 minutes
- Web flasher with settings over USB (WiFi, Tailscale, bridge secret, name, passwords, location, radio)

### Web flasher
**[petelash.github.io/meshcore-tailscale-repeater](https://petelash.github.io/meshcore-tailscale-repeater/)** (Chrome or Edge on a computer):
**Install** (erases the device), **Update (keep settings)** (erases nothing), **Settings over USB**.

### Manual flashing (esptool)
`..._XiaoS3WIO_merged.bin` at `0x0` for a new board (with `erase_flash`);
`..._XiaoS3WIO_ota.bin` at `0x10000` to update and keep the settings.

The source code is not public; this repository holds the releases (binaries), the web flasher and the guides.

Unofficial project, not affiliated with MeshCore or Tailscale Inc. · © 2026 Marinko Vrbanić · MeshCore Hrvatska · MIT licence
