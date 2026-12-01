# Garage Remote WiFi

An open hardware board that puts a rolling-code garage door remote on your WiFi network.

An ESP32-C3 "presses the buttons" of the HCS301 KeeLoq encoder taken from your existing remote, and a 433.92 MHz transmitter on the board sends the code to the door. The board is powered straight from a 230 VAC outlet, smart-plug style, so it can stay plugged in permanently.

> **Status: revision 0.1, not yet manufactured or tested.** The schematic and layout are complete, but no board has been built. Treat everything here as unverified until this notice is removed.

<p align="center">
  <img src="img/back.jpg" alt="3D render of the top of the board: ESP32-C3 module, HCS301, 433.92 MHz transmitter and SMA connector" width="45%">
  <img src="img/front.jpg" alt="3D render of the bottom of the board: HLK-5M05 power module, common-mode choke, varistor and X2 capacitor" width="45%">
</p>
<p align="center"><em>Top: ESP32-C3, HCS301 and transmitter. Bottom: mains input and power module.</em></p>

## Why reuse the HCS301?

KeeLoq remotes send a different code on every press, generated from a secret key stored inside the encoder chip. That key cannot be read out, so the remote cannot simply be copied.

This project sidesteps the problem: you desolder the HCS301 from a remote that is already paired with your door and solder it onto this board. It keeps its key and its pairing, and the receiver sees the same remote as before. Nothing is cloned or cracked, and it only works with a remote you already own.

## How it works

```
230 VAC ── fuse, varistor, X2 cap, ── HLK-5M05 ── 5 V ──┬── HCS301 ── 433.92 MHz ── SMA antenna
           common-mode choke          (isolated)        │     ▲        transmitter
                                                        │     │ S0 / S1 / S2
                                                        └── 3.3 V LDO ── ESP32-C3 ── WiFi
```

- **Supply.** A Hi-Link HLK-5M05 isolated module turns mains into 5 V. An AP2112K-3.3 regulator makes 3.3 V for the ESP32.
- **Control.** ESP32-C3 GPIOs IO4, IO5 and IO6 drive the HCS301 button inputs S0, S1 and S2. The HCS301 runs at 5 V; its input threshold (2 V) is low enough for 3.3 V logic.
- **Radio.** The HCS301 data output keys a single-transistor oscillator stabilised by a 433.92 MHz SAW resonator, followed by a matching network and an SMA connector for an external antenna.
- **Programming.** A Tag-Connect TC2030 footprint carries UART plus RTS/DTR for auto-reset. A diode lets the programming adapter power the board, so you can flash it with mains unplugged.

## Hardware

| | |
|---|---|
| MCU | ESP32-C3-WROOM-02-N4 |
| Encoder | Microchip HCS301 (SOIC-8), taken from your own remote |
| Transmitter | 433.92 MHz, SAW resonator (ASR433.92E-T) + MMBTH10 |
| Antenna | External, SMA |
| Power | 230 VAC via HLK-5M05 (5 V, 5 W, isolated) |
| Mains protection | 0.5 A fuse, 10D471K varistor, 100 nF X2 capacitor, 10 mH common-mode choke |
| Board | Round, 62 mm diameter, 2 layers, three M2.5 mounting holes |
| Indicators | Status LED, TX LED |

The power module and the tall mains through-hole parts are on the bottom of the board; everything else is on top. Passives are 0603 where possible.

Design rules in [garage-remote.kicad_dru](garage-remote-wifi-cad/garage-remote.kicad_dru) enforce at least 6 mm of clearance and creepage between mains and low-voltage copper, and 2 mm / 2.5 mm between line and neutral.

## Safety

**This board connects directly to mains. Mains voltage can kill.**

- Everything on the mains side of the HLK-5M05 is live at 230 VAC. The module is the only isolation barrier.
- Never connect the programmer, a USB cable, or a probe while the board is plugged into mains. Flash it from the programming adapter with mains disconnected.
- Do not power the board outside an enclosure that fully covers the mains side.
- This design has not been tested or certified against any safety or EMC standard. Build and use it at your own risk, and only if you are competent to work with mains.

### Radio

Transmitting on 433.92 MHz is licence-exempt in most of Europe within power and duty-cycle limits, but the rules differ by country. The RF component values are starting points: the oscillator needs tuning, and output power and harmonics should be measured at the SMA connector before use. Complying with your local regulations is your responsibility.

## Building one

1. Order the board with the files in [garage-remote-wifi-cad/production/](garage-remote-wifi-cad/production/): `garage-remote.zip` holds the Gerbers and drill files, and `bom.csv` and `positions.csv` are in JLCPCB assembly format with LCSC part numbers. To change the design, open [garage-remote.kicad_pro](garage-remote-wifi-cad/garage-remote.kicad_pro) in **KiCad 10**.
2. Have the board assembled, or assemble it yourself, **without U3**.
3. Desolder the HCS301 from your working remote and solder it at U3.
4. With mains disconnected, flash the ESP32-C3 through the TC2030 port.
5. Tune the transmitter (L2 / C13) to 433.92 MHz and check the output at the SMA connector.
6. Fit the board in an enclosure before plugging it in.

Solder jumper JP1 (`PROG`) is open by default. Leave it open: it isolates the HCS301 programming pin from the ESP32, so firmware cannot overwrite the stored key.

## Repository layout

```
img/                           Board renders
garage-remote-wifi-cad/
├── garage-remote.kicad_pro    KiCad project
├── garage-remote.kicad_sch    Schematic
├── garage-remote.kicad_pcb    PCB layout
├── garage-remote.kicad_dru    Custom design rules (mains clearances)
├── garage-remote.kicad_sym    Project symbol library
├── garage-remote.pretty/      Project footprint library (parts not in the KiCad stock libraries)
├── garage-remote.3dshapes/    3D models for those parts and the antenna
├── production/                Gerbers, BOM and placement files for ordering
└── sym-lib-table, fp-lib-table
```

The project is self-contained: every symbol, footprint and 3D model that is not in the KiCad stock libraries is in this repository. The `fp-lib-table` entries for the stock libraries use the macOS install path (`/Applications/KiCad/...`); on other systems KiCad falls back to your global library table, and the footprints are embedded in the board file either way.

## Roadmap

- [ ] Order and bring up revision 0.1
- [ ] Replace Q1 (MMBTH10 is obsolete) with an active part
- [ ] Firmware for the ESP32-C3
- [ ] Plug-in enclosure that sits directly on the outlet

## Contributing

Issues and pull requests are welcome, especially design review of the mains section and the RF stage. Please keep the files in KiCad 10 format.

## License

This hardware design is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, modify, manufacture and distribute it, including commercially, provided you keep the copyright and licence notices. It comes with no warranty.

The footprints and 3D models in `garage-remote.pretty/` and `garage-remote.3dshapes/` were generated from EasyEDA/LCSC component data with [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py) and remain subject to their original terms.
