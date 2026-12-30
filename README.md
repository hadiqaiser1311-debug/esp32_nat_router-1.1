# NetGuard ESP32 NAT Router

This repository packages the supplied ESP32 NAT Router firmware archive, NetGuard documentation and a browser-based USB installer.

## Web installer

After the GitHub Pages workflow succeeds, open:

`https://hadiqaiser1311-debug.github.io/esp32_nat_router-1.1/`

Choose the exact board variant and flash from Chrome or Edge on desktop. The installer uses ESP Web Tools and the manifests included in the firmware archive.

## Supported firmware variants

- ESP32 / ESP32-C3 / ESP32-C5 / ESP32-C6 / ESP32-S3 Wi-Fi uplink
- WT32-ETH01 Ethernet uplink
- Olimex ESP32-POE-ISO Ethernet / PoE

The supplied archive does not include ESP8266 firmware. Do not select an ESP8266 board.

## Repository contents

- `esp32_nat_router_netguard.zip`: original supplied firmware/source archive
- `NETGUARD.md`: NetGuard feature guide and operational limitations
- `index.html`: installer page
- `.github/workflows/pages.yml`: extracts firmware assets and deploys the installer to GitHub Pages

The workflow extracts the archive into the Pages artifact so the manifest-relative firmware binary paths resolve without committing duplicate multi-megabyte binaries.

## Safety and limitations

Flashing erases existing firmware and may erase configuration. Use a data-capable USB cable, close other serial tools, select the correct board and keep USB connected until completion. Firmware flashing has not been validated on every physical board; verify board-specific behavior before relying on it.
