# BigBox Hybrid Pro — Klipper

This repo is the living backup for an E3D BigBox Hybrid Pro. It originally ran Marlin 1.1.0-RC6, and now runs Klipper on a RUMBA board.

See [printer_data/config/docs/](printer_data/config/docs) for the hardware spec sheet and the ongoing upgrade plan. Everything, docs included, lives under [`printer_data/config/`](printer_data/config). [Klipper-Backup](https://klipperbackup.xyz/) mirrors `~/printer_data/config` into on every automated backup — and it means the docs are editable straight from Mainsail's file browser alongside the rest of the config.

## Machine at a glance

|---|---|
|---|---|
| Model | E3D BigBox Hybrid Pro |
| Board | RUMBA (ATmega2560) |
| Firmware | Klipper (was Marlin 1.1.0-RC6) |
| Nozzle | E3D V6, 0.6mm |
| Host | Rapsberry Pi 3 |
| Host OS | Debian Lite 32bit |

## Firmware
Had to update pyserial for the default 250000 baud rate to work
`~/klippy-env/bin/pip install -U pyserial`

`e3d-big-box.config` is the `make menuconfig` config used to build the AVR
firmware. "Enable extra low-level configuration options" was turned on
to set the hotend fan pin at start (`PH5`) as a safety measure, so the fan
is forced on at MCU startup even before Klipper connects.

## Crash logs

The Pi keeps its system logs across reboots (set up 2026-12-17, after it died mid-print).

- Stored in: `/var/log/journal` (binary, so read with `journalctl`, not `cat`)
- Config: `/etc/systemd/journald.conf.d/99-persistent.conf`
- Klipper and Moonraker logs: `~/printer_data/logs`

After a crash, see the Pi's last moments:

```bash
sudo journalctl -b -1 -n 150 --no-pager
```

To set it up again after a reflash:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d /var/log/journal
printf '[Journal]\nStorage=persistent\nSystemMaxUse=200M\n' | sudo tee /etc/systemd/journald.conf.d/99-persistent.conf
sudo systemctl restart systemd-journald
sudo journalctl --flush
```

## Status

Actively maintained alongside the physical printer. Treat anything here as a personal reference rather than a guide, and always cross-check against your own hardware before copying config values directly.

## License

[MIT](printer_data/config/LICENSE)

## Credits

- [Klipper](https://www.klipper3d.org/) / [Moonraker](https://moonraker.readthedocs.io/) / [Mainsail](https://docs.mainsail.xyz/) / [Fluidd](https://docs.fluidd.xyz/)
- [Klipper-Backup](https://klipperbackup.xyz/) for automated backups
