# USB to RS-422 / RS-485 / DMX512 Isolated Interface

Compact USB-to-differential serial converter supporting **RS-422**, **RS-485**, and **DMX512**, featuring **~0,8 kV galvanic isolation** between the USB host and the bus side.

![PCB Render](rs422.png)

## Features
- **Protocols:** RS-485 (half-duplex), RS-422 (full-duplex), and DMX512
- **Isolation:** ~1 kV galvanic isolation (data + isolated DC-DC bus power)
- **Bus Protection:** TVS transient suppression / ESD protection on differential lines *(edit if applicable)*
- **Termination & Biasing:** On-board 120 Ω termination resistor *(edit if jumper-selectable)*
- **Design Tool:** KiCad 10

## Hardware Overview
- **USB Interface:** `[e.g., USB-C / USB-B + FT232RL / CP2102N]`
- **Digital Isolator / Isolated Transceiver:** `[e.g., ISO3080 / ADuM1201 + MAX485]`
- **Isolated Power:** `[e.g., B0505S-1WR3 5V-to-5V isolated DC-DC converter]`

## Pinout / Terminal Connections

| Pin / Terminal | Signal | Description |
| :--- | :--- | :--- |
| `1` | `GND_ISO` | Isolated bus ground reference |
| `2` | `A / D-` | Inverting data line (`-`) |
| `3` | `B / D+` | Non-inverting data line (`+`) |
| `4` | `Y / Z` | *(Optional — remove row if 3-pin RS-485/DMX only)* |

*(Note: Verify A/B polarity against your target equipment—DMX512 XLR-3/XLR-5 uses Pin 1 = GND, Pin 2 = Data-, Pin 3 = Data+.)*

## Repository Structure
- `rs422.kicad_pro` / `.kicad_sch` / `.kicad_pcb` — KiCad 10 project, schematic, and PCB layout files
- `production/` — Gerber files, drill files, BOM (`bom.csv`), and pick-and-place (`positions.csv`)
- `bom/ibom.html` — Interactive HTML BOM for hand assembly
- `rs422.pdf` / `rs422.svg` / `rs422.png` — Schematic/board exports

## License
This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.