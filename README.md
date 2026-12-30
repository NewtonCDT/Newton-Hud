# Newton-Hud

Lightweight retro-style Linux desktop system monitor powered by Conky.

Developed by Newton Labs.

## English

Newton-Hud is a minimalist desktop system monitor designed
to display real-time system information with low resource usage
and a classic terminal-inspired appearance.

### Features

- System clock and date
- Hostname and kernel information
- Boot time and uptime
- CPU, RAM and disk usage
- System load average
- Last recorded shell command
- Active TCP connections
- Top CPU and RAM processes

### Installation

```bash
sudo apt update
sudo apt install conky-all git fonts-dejavu-core

git clone https://github.com/NewtonCDT/Newton-Hud.git
cd Newton-Hud

conky -c "$PWD/profiles/asus.conf"
```

### Compatibility

- Debian 12: tested on ASUS TUF.
- Ubuntu 24.04: validation pending.
- X11: supported.
- Wayland: validation pending.

The original profile may require adjustments depending on
screen resolution and desktop environment.

## Español

Newton-Hud es un monitor de escritorio minimalista para Linux,
diseñado para visualizar información del sistema en tiempo real,
con bajo consumo de recursos y una estética de terminal clásica.

### Instalación

```bash
sudo apt update
sudo apt install conky-all git fonts-dejavu-core

git clone https://github.com/NewtonCDT/Newton-Hud.git
cd Newton-Hud

conky -c "$PWD/profiles/asus.conf"
```

### Estado del proyecto

- v0.1.0: respaldo de la configuración original de mayo de 2025.
- Correcciones visuales y perfiles adicionales en desarrollo.
- Instalador automático pendiente.

### Privacy / Privacidad

The HUD displays local system information, including the last
recorded shell command. Review sensitive information before
sharing screenshots.

## License

MIT License.

## Author

Newton Labs SpA — Chile

https://newtonlabs.cl

https://github.com/NewtonCDT
