# Ocean buoy communications subsystem

The communications subsystem of a low-cost drifting buoy designed to monitor the Benguela Current System. When a vessel comes within radio range during a retrieval pass, the buoy sends its stored sensor records over an nRF24L01+ link to an ESP32 on board. From there, a Python server pushes them into a Firebase Realtime Database, and a React dashboard shows every buoy on a live map. Operator commands (offload, ping, reset) travel back to the buoy along the same path.

This was a UCT EEE4113F design project (Group 17), supervised by Dr Stephen Paine, for Dr Emma Rocke's research sensors. I designed and built the communications subsystem. My teammates handled the other subsystems:

- Otsile Diale (firmware)
- Karabo Makgoba (power)
- [Pontsho Mbizo](https://github.com/PontshoMbizo) (mechanical, including the hull shown below)

<p align="center">
  <a href="docs/images/buoy.jpg"><img src="docs/images/buoy.jpg" alt="The buoy prototype" width="240"></a>
</p>

Live dashboard: [denjiuct.github.io/EEE4113F_Comms](https://denjiuct.github.io/EEE4113F_Comms/)

## How it works

```mermaid
flowchart LR
    B["Buoy ESP32<br/>+ nRF24L01+"] -->|"32-byte records<br/>2.4 GHz, 1 Mbps"| V["Vessel ESP32<br/>+ nRF24L01+"]
    V -->|"USB serial"| T["tcp_server.py<br/>(port 5555)"]
    T -->|"HTTPS"| F[("Firebase RTDB<br/>fleet/ · commands/<br/>offload_status/<br/>nrf_contacts/ · iridium_log/")]
    F -->|"WebSocket listener"| D["React dashboard<br/>Fleet Map + Vessel Connect"]
    D -.->|"commands/pending"| F
    F -.-> T
    T -.->|"framed command"| V
    V -.->|"radio.write()"| B
```

- **Air link.** The nRF24L01+ runs at 1 Mbps with 16-bit CRC, hardware auto-acknowledge and fixed 32-byte payloads, using the TMRh20 RF24 library. Each buoy's pipe address is derived from its ID, so several buoys can share a channel.
- **Offload.** The vessel ESP32 passes each packet over USB serial to `tcp_server.py`. The server decodes it against the firmware's `packet.h` layout and writes it to `fleet/{buoy_id}` and `offload_status/`.
- **Commands.** The dashboard writes to `commands/pending`. The server is listening on that node, frames each command into 32 bytes and sends it to the vessel ESP32, which transmits it to the buoy.
- **Dashboard.** The Fleet Map is a Leaflet map with a marker per buoy, the latest 13-field reading and an Iridium message console. Vessel Connect has four screens: Discover (an animated radar of nearby buoys), Configure, Command, and Offload (live timeline, throughput and packet count).

## Design choices

| Decision | Why |
|---|---|
| nRF24L01+ over LoRa or BLE | The gateway is on a vessel within tens of metres, not a distant shore station. At R45 per node, the nRF24 gives on-chip RSSI and hardware ACKs that make link testing easy. LoRa is the better choice if a fixed shore station is used. BLE isn't designed for over-water links. |
| 1 Mbps, not 2 Mbps | Better link budget at the lower data rate. |
| 32-byte fixed payload | Fits six sensor channels, GPS, IDs and a sequence number, with two spare fields. |
| Firebase Realtime Database over self-hosted PostgreSQL | Built-in change listeners meet the 2 s dashboard target with no push server to build or maintain, and the free tier is enough at this scale. |
| Firebase as the command bus | Reuses the dashboard's existing authentication and transport. Commands are stored and visible in the Firebase console, and the dashboard works from any device. |
| Flask test harness (`buoy_server.py`) | Tests the cloud pipeline and dashboard with `curl`, no buoy hardware needed. |

## Findings

| Test | Result |
|---|---|
| Link budget (Friis: 0 dBm Tx, 2 dBi antennas, −85 dBm sensitivity, 6 dB margin) | About 70 m line-of-sight in free space |
| Link budget, worst case (antenna 4 dBi lower inside the radome) | About 18 m |
| Radio link, 100 packets each at 10, 20 and 30 m line-of-sight (UCT rugby fields) | Packet loss below 1 % at 30 m. RSSI fell with distance as predicted. Pass |
| Offload of 1000 CRC-tagged packets, repeated 3 times with the USB link cycled | Zero dropped records, zero CRC failures, above 20 records/s, recovers after USB disruption. Pass |
| Firebase → dashboard latency | Below 2 s (95th percentile). Pass |
| Dashboard fields and Vessel Connect screens | All 13 fields correct, all four screens working. Pass |

### Limits of these results

- Range was tested on land, not over water. Reflections off the sea surface and wave motion will reduce the margin.
- The antenna inside the sealed radome wasn't measured. The worst-case link budget (18 m) falls below the 30 m target.
- Only one buoy was tested, so multi-buoy addressing is unverified.
- Iridium logging works on the cloud side, but the satellite modem wasn't integrated into the firmware.
- The subsystems were verified separately and not yet integrated into one powered buoy.

## Recommendations

1. Measure the antenna pattern inside the deployed radome.
2. Test several buoys at once to verify the ID-derived pipe addressing.
3. Finish the Iridium path once the modem firmware is integrated.
4. Integrate all subsystems in one powered assembly, then test over water.
5. Switch to LoRa if the design moves to a fixed shore station.

## Repository layout

<!-- TODO: adjust to match your actual folders -->

| Path | Holds |
|---|---|
| `firmware/` | Buoy and vessel ESP32 radio code (RF24) |
| `server/tcp_server.py` | Vessel offload server and command forwarder |
| `server/buoy_server.py` | Flask test harness (port 5000) |
| `dashboard/` | React app (`screens.jsx`, `radar.jsx`, `icons.jsx`, `firebase_init.js`, `firebase_commands.js`) |
| `docs/images/` | Photos and figures |

## Try it without hardware

```bash
cd server
pip install flask firebase-admin
export GOOGLE_APPLICATION_CREDENTIALS=path/to/your-service-account.json
python buoy_server.py

# In another terminal, push a fake reading and watch the dashboard update
curl -X POST http://localhost:5000/<endpoint> \
  -H "Content-Type: application/json" \
  -d '{"buoy_id": "BY-G17", "lat": -33.9249, "lng": 18.4241}'   # TODO: real endpoint name
```

> The Firebase service-account key is not committed. Create your own project and key.

## Licence

Code is released under the MIT licence. See [LICENSE](LICENSE).
