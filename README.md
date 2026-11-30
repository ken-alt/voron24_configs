# Voron 2.4 350mm — Klipper Config

## Hardware

| Component | Detail |
|---|---|
| Frame | Voron 2.4 350mm |
| Main MCU | BigTreeTech SKR 1.4 (LPC1768), `[mcu]` |
| Z MCU | BigTreeTech SKR 1.4 (LPC1768), `[mcu z]` (second board) |
| Toolhead MCU | LDO Nitehawk-36 Rev C (RP2040, USB), `[mcu nhk]` |
| Toolhead | A4T on a Vitalii3D XOL/A4T CNC carriage mount |
| Extruder | WW-BMG (Dual Sensor body), LDO 36STH20-1004AHG motor |
| Hotend | E3D Revo High Flow 60W, 0.4mm nozzle |
| Probe | Beacon RevH, contact homing (`beacon.cfg`) |
| Accelerometers | Nitehawk onboard ADXL345 (used by `[resonance_tester]`) and Beacon RevH accelerometer |
| XY Motors | OMC 17HS19-2004S1 (24V via TMC2209) |
| Z Motors | OMC 17HS19-2004S1 (24V via TMC2209) |
| All Drivers | TMC2209 UART |
| Bed | 350mm PEI flex plate, SSR mains heater |
| Display | KlipperScreen touchscreen |
| LEDs | A4T toolhead LEDs (`sb_leds`, 3 x RGBW), 31-LED strip on the main SKR (`mains`), klipper-led_effect |
| Filters | Single Nevermore fan |
| Bed fans | Rear 5015 bed fans (Feday mount) |
| Filament sensor | BTT filament motion sensor on the frame |
| Camera | Raspberry Pi HQ camera (IMX477) via crowsnest |

## Key IDs

| Item | Value |
|---|---|
| Main MCU serial | `/dev/serial/by-id/usb-Klipper_lpc1768_1A90000CE3A448AF620C3E5DC32000F5-if00` |
| Z MCU serial | `/dev/serial/by-id/usb-Klipper_lpc1768_1290FF01809C48AFCD1F3A5DC12000F5-if00` |
| Nitehawk serial | `/dev/serial/by-id/usb-Klipper_rp2040_3434343339138C2D-if00` |
| Beacon serial | `/dev/serial/by-id/usb-Beacon_Beacon_RevH_F2E9E3A14E5737374D202020FF062026-if00` |
| IP address | 192.168.1.38 |
| Hostname | voron24.local |

## Software

- Klipper + Moonraker + Mainsail
- KlipperScreen
- Beacon (beacon_klipper)
- Klippain ShakeTune
- Wobblescope (browser-based resonance testing, `http://voron24.local/wobblescope/`)
- TMC Autotune (klipper_tmc_autotune)
- klipper-led_effect
- crowsnest
- Spoolman (filament tracking, server at 192.168.1.175:7912)

## Tuning

Live values are in the config files, not repeated here, so they can't go stale:

- Input shaper and max accel: `[input_shaper]` and `[printer]` in `printer.cfg`
- PID: the SAVE_CONFIG block at the end of `printer.cfg`
- Pressure advance, flow ratio and shrinkage: the OrcaSlicer filament profiles
  (https://github.com/ken-alt/orcaslicer_profiles). Klipper runs `pressure_advance: 0`.

## Config File Map

| File | Purpose |
|---|---|
| `printer.cfg` | Main config: MCUs, kinematics, steppers, input shaper, TMC autotune, bed mesh, QGL, SAVE_CONFIG |
| `common_macros.cfg` | Macros shared with the Trident: PRINT_START, PRINT_END, ZERO_TOUCH_PREP, SMART_MESH, health checks |
| `macros.cfg` | V2.4-only macros: `_TOOLHEAD_VARS`, SMART_QGL, Nevermore and bed fans, AUTO_MODE, pause/resume/cancel hooks |
| `nitehawk.cfg` | Nitehawk-36 MCU, onboard ADXL345, `[resonance_tester]` |
| `extruder.cfg` | Extruder, hotend thermistor and extruder TMC2209 (Nitehawk pins) |
| `beacon.cfg` | Beacon probe: offsets, contact homing, accelerometer axes map |
| `fans.cfg` | Part fan, hotend fan, controller fan, Nevermore, bed fans |
| `heaters.cfg` | Heated bed and `verify_heater` settings |
| `thermistor.cfg` | Chamber, Nitehawk MCU and Raspberry Pi temperature sensors |
| `stealthburner_leds.cfg` | A4T toolhead LED definition and status helper macros |
| `led.cfg` | `mains` LED strip, color macros and klipper-led_effect animations |
| `filament_runout.cfg` | BTT filament motion sensor |
| `config_backup.cfg` | `BACKUP_CFG` macro that runs `autocommit.sh` |
| `autocommit.sh` | Commits and pushes this folder to GitHub; PRINT_END runs it after every print |
| `moonraker.conf` | Moonraker server, update manager, Spoolman |
| `KlipperScreen.conf` | KlipperScreen display settings |
| `crowsnest.conf` | Camera stream |
| `wobblescope.toml` | Wobblescope settings (never put a Moonraker API key here: this repo is public) |
| `mainsail.cfg` | Symlink to Mainsail's managed client config; don't edit |

## Recovery

If rebuilding from scratch:
1. Flash Klipper to both SKR 1.4 boards (LPC1768 100 MHz, 16KiB bootloader, USB) by SD card as `firmware.bin`
2. Flash Klipper to the Nitehawk-36 (RP2040, no bootloader, USB)
3. Install KIAUH, then Klipper, Moonraker, Mainsail, KlipperScreen and crowsnest
4. Install beacon_klipper, ShakeTune, Wobblescope, TMC autotune and led_effect with their install scripts
5. Clone this repo to `~/printer_data/config/`
6. Check the serial IDs above against `/dev/serial/by-id/`
7. Run PID calibration, Beacon calibration, QGL, input shaper and PA calibration

## Notes

- Two SKR 1.4 boards: `mcu` for XY/extruder, `z` for the Z steppers and bed heater
- AUTO_MODE adjusts acceleration from the print footprint
- SMART_QGL skips QUAD_GANTRY_LEVEL if it already ran this session
- SMART_MESH runs a full Beacon bed mesh every print on this printer (`mesh_full` in `_TOOLHEAD_VARS`)

## Related Repos

- OrcaSlicer profiles: https://github.com/ken-alt/orcaslicer_profiles
- Voron Trident config: https://github.com/ken-alt/trident_klipper_config
