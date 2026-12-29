**[Join Echo's Falcon Works Discord](https://discord.com/invite/Rv9mefpuxU)**

# F-16C Digital Altimeter for the PoBIT F-16V

A mod for DCS World. It makes the digital altimeter of the PoBIT F-16V look and work closer to the real one.

<img width="1920" height="1080" alt="DCS 2026-12-29 13-29-19_1" src="https://github.com/user-attachments/assets/d1055762-8b52-49d2-bd0d-6e9429e00f4a" />

## What it changes

| | Original | With this mod |
|---|---|---|
| **Altitude** | every foot, `05 633` | steps of 10 ft, `5 630` |
| **Zeros in front** | yes | no |
| **HUD** | can differ from the HUD | same number as on the HUD |
| **STBY (PNEU)** | digits freeze | digits keep measuring and stay lit |
| **Pressure** | IN.HG only | IN.HG or MB |
| **Shade** | barely visible | amber, matched to photos |
| **Digits** | white | yellow with a subtle glow, white in STBY |

## Download

Get the zip from the **Releases** section on the right. "Source code" does not contain the mod.

## Requirements

- PoBIT F-16V with the **Digital Altimeter** selected in its installer
- OvGME or another mod manager

## Installation

1. Close DCS and extract the zip.
2. Copy the contents of `1 - Saved Games DCS` to `C:\Users\<name>\Saved Games\DCS`.
3. Move `F-16C Altimeter Amber Filter for PoBIT` from `2 - OvGME` to your OvGME mods folder and enable it. The OvGME root is your DCS World folder.

Part 1 makes the digits, part 2 is the amber shade.

**Update:** close DCS and replace both parts with the new ones. Disable the OvGME part before you replace it.

## How to use

| Action | Control |
|---|---|
| Switch IN.HG / MB | left click the baro knob, or the IN HG/MB text above it |
| Set the pressure | mouse wheel on the baro knob, works in both units |
| NORM / STBY | mode lever on the right |
| Light at night | PRIMARY INST PNL knob |

## Good to know

- In STBY the altitude can differ from the HUD. It is a separate, pneumatic measurement.
- When the HUD shows no altitude or the radar altitude, the altimeter uses its own reading.
- The pointer belongs to the PoBIT model and is not changed. It stops in STBY, and it can be slightly off the digits in a fast climb or descent.
- Disable the OvGME part before you update PoBIT.
- Servers with an integrity check may refuse the OvGME part.
- For flight simulation only.

## Uninstall

1. Close DCS and disable the mod in OvGME.
2. Delete `Saved Games\DCS\Mods\tech\F-16C Digital Altimeter 10 ft`.

## Credits

- **PoBIT F-16V:** PoBIT team. The digits and the shade are based on the textures and materials of the PoBIT digital altimeter.
- **DCS F-16C:** Eagle Dynamics
- **Mod:** Line Jet

Unofficial add-on, not affiliated with Eagle Dynamics or the PoBIT team.
