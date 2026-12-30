# Secure Offline LoRa Rescue Communication

An SOS button that works with no cell signal. Press it, and a pocket LoRa radio sends its GPS position to a rescue team's receiver. The message is encrypted, checked for tampering, limited to registered radios and protected against replay. No internet, no towers.

**[See the exhibit: Signal Without Towers ↗](https://kuristo-lora.kuristo-site.workers.dev)**. A one-page field manual: how an SOS gets from button to rescuer, the four attacks it stops, the range test and the hardware.

| Sender ready | SOS pressed | Sent | Receiver ready | SOS received |
|---|---|---|---|---|
| ![Sender ready](docs/photos/1-sender-ready.png) | ![SOS pressed](docs/photos/2-sos-pressed.png) | ![Sent OK](docs/photos/3-sent-ok.png) | ![Receiver ready](docs/photos/4-receiver-ready.png) | ![SOS received, coordinates blurred](docs/photos/5-sos-received.png) |

Built as a final-year project in 2026.

## How it works

```
 SENDER (T-Beam)                                          RECEIVER (Heltec V3)
 ┌──────────────────────────┐        433 MHz LoRa        ┌──────────────────────────────┐
 │ button → GPS fix         │      SF7 · 125 kHz · CR5   │ 1. plaintext?    → reject     │
 │ build payload            │  ───────────────────────▶  │ 2. decrypt + length check     │
 │ add checksum             │      AES-128 ciphertext    │ 3. checksum ok?  → reject     │
 │ AES-128 encrypt          │                            │ 4. node listed?  → reject     │
 │ transmit, show on OLED   │                            │ 5. counter new?  → reject     │
 └──────────────────────────┘                            │ → show SOS + map link         │
                                                         └──────────────────────────────┘
```

### Packet format

Plaintext before encryption, padded with zeros to a multiple of 16 bytes:

```
[len: 2 bytes] Lat=<lat>;Lon=<lon> NODEID=001 PKT=<counter> TS=<ms since boot> CRC=<hex>
```

| Field | Purpose |
|---|---|
| `len` | How many decrypted bytes are message and how many are padding |
| `Lat`, `Lon` | Position to 6 decimal places, or the fallback when there's no fix |
| `NODEID` | Which radio is calling. Checked against the receiver's allow-list |
| `PKT` | Counter that goes up with every SOS. Anything not higher than the last accepted value is a replay |
| `TS` | Sender uptime in ms, used for delay tests (see limitations) |
| `CRC` | One-byte checksum over everything before it |

## Hardware

| Role | Board | Radio | Notes |
|---|---|---|---|
| Sender | LILYGO TTGO T-Beam v1.2 | SX1276 | NEO-6M GPS, SOS button on GPIO 38, 0.96" OLED |
| Receiver | Heltec WiFi LoRa 32 V3 | SX1262 | Built-in OLED |
| Attacker (test rig) | LILYGO TTGO T-Beam v1.2 | SX1276 | Click to pick a test, hold to run it |

Power for the tests came from an 18650 Li-ion cell (4,800 mAh). Pin maps are in [`docs/diagrams`](docs/diagrams).

## Build and flash

1. Install [Arduino IDE 2](https://www.arduino.cc/en/software) and the ESP32 board package. Use **T-Beam** for the sender and attacker, and **Heltec WiFi LoRa 32 (V3)** for the receiver.
2. Install the libraries from the Library Manager:
   - `RadioLib`
   - `AESLib`
   - `TinyGPSPlus` (sender only)
   - `Adafruit SSD1306` and `Adafruit GFX`
3. **Set your own key.** All three sketches ship with the demo key `00 01 … 0F` in `aesKey[16]`. Change it to the same random 16 bytes in every sketch you flash.
4. Optionally, set `FALLBACK_LAT` / `FALLBACK_LON` in the sender to a base location for indoor demos. They default to 0,0.
5. Flash `Sender/sender_final`, `Receiver/heltec_final` and, if you want to run the attacks, `Attacker/attack`.
6. Open the receiver's serial monitor at 115200 baud and press the sender's button.

The radio settings must match on every board: 433.0 MHz, 125 kHz bandwidth, SF7, CR 4/5, sync word `0x12`. Check what's legal for your region before you transmit.

## Security tests

The attacker board runs four tests. Here is what the receiver should do:

| Test | What the attacker sends | Receiver response |
|---|---|---|
| CRC test 1 | Valid packet with one ciphertext byte flipped | Rejected (`Bad length`, `No CRC field` or `CRC FAIL`) |
| CRC test 2 | Valid encryption, wrong checksum value | `CRC FAIL`, rejected |
| Unauthorised access | Plaintext packet from node 999 | `UNAUTHORIZED`, rejected |
| Replay | Correctly encrypted packet with `PKT=1`, sent again | `REPLAY`, rejected |

An eavesdropper sees only ciphertext such as `6D 9A 24 51 2E FF 88 A4 …`.

## Results

These are measured with the hardware above.

**Range, semi-urban riverfront.** The path ran through trees, concrete footbridges and stone columns.

| Distance | Delivered | Avg RSSI | Avg SNR |
|---|---|---|---|
| 100 m | 3/3 | −81 dBm | 11.75 dB |
| 200 m | 3/3 | −96 dBm | 4.50 dB |
| 300 m | 3/3 | −106 dBm | −2.83 dB |
| 400 m | 3/3 | −111 dBm | −5.83 dB |
| 500 m | 3/3 | −114 dBm | −7.00 dB |
| 600 m | 2/3 | −117.5 dBm | −8.25 dB |
| 700 m | 1/3 | −120 dBm | −9.25 dB |

On an open field, all packets were delivered at every distance tested (0–100 m), from −50 dBm down to −94 dBm.

**Other results:**
- **Latency:** 246–253 ms (mean 250 ms) over 5 packets.
- **Reliability:** 10 of 10 packets delivered at 20 m.
- **Power cost of security:**

| Mode | Before | After | Change |
|---|---|---|---|
| Sender, idle (GPS on) | 45.2 mA | 45.4 mA | +0.48% |
| Sender, transmitting | 92.1 mA | 108.4 mA | +17.7% |
| Receiver, listening | 38.5 mA | 38.6 mA | +0.21% |
| Receiver, alerting | 48.2 mA | 56.9 mA | +18.1% |

On a 4,800 mAh cell the estimated sender runtime is 105.7 h with security on, against 106.2 h without. That's well past the 72-hour search-and-rescue window.

## Known limitations

This is a version-one prototype. It shows the idea works, but it is not ready to protect real people yet.

- **The checksum is not a MAC.** `CRC` is a 1-byte XOR. It catches accidental corruption, but an attacker who can change a packet can recompute it. Next step: authenticated encryption (AES-GCM / ChaCha20-Poly1305) or an HMAC.
- **Shared static key, zero IV.** Every node uses one hard-coded key, and the IV is all zeros, so identical plaintexts encrypt identically. Next step: a key per node kept out of source code, and a fresh nonce on every packet.
- **The replay counter lives in RAM, and there's only one for all nodes.** After a receiver reboot, old packets are accepted again. After a sender reboot, the sender is rejected until its counter passes the old value. Next step: a counter per node, saved in NVS.
- **Delay measurement assumes shared clocks.** `TS` is the sender's `millis()`, and the receiver subtracts it from its own. The result is only meaningful when both boards start together. Otherwise it shows the gap between their boot times, as in the 17,200 ms in photo 5.
- **The diagrams are ahead of the code.** The architecture diagram shows 915 MHz, CRC-16 and a counter in NVS. The firmware uses 433 MHz, a 1-byte XOR and a counter in RAM.

## Repository layout

```
Sender/sender_final/     T-Beam SOS node
Receiver/heltec_final/   Heltec V3 receiver with all checks and test counters
Attacker/attack/         T-Beam test rig: tamper, rogue node, replay
docs/photos/             OLED photos of a full SOS run
docs/diagrams/           architecture, use/misuse cases, board pin maps
```

## Diagrams

![System architecture](docs/diagrams/architecture.png)

![Use and misuse cases](docs/diagrams/use-misuse.png)

## License

[MIT](LICENSE)
