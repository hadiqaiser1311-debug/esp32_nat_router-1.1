# NetGuard: ad blocking, parental controls and client protection

Everything is off by default. Configure at `http://192.168.4.1/guard` or with the `guard` serial/SSH command.

## Quick start

```text
guard on ads
guard on trackers
guard on malware
guard on doh
guard on dot
guard check doubleclick.net
```

Encrypted DNS blocking covers common providers, not every provider. Reconnect clients or wait for DNS caches to expire after enabling blocking.

## Important limits

- DNS blocking cannot reliably block ads served from the same domain as content, including YouTube video ads and many social-feed ads.
- Built-in lists contain about 130 ad, tracker and miner domains. Imported lists are limited to 1,000 domains.
- Scheduling requires a valid SNTP clock and configured timezone.
- Timed pauses, snooze, statistics and quota usage reset on reboot; settings persist.
- MAC-based rules can be evaded by MAC randomization.
- Device-to-device traffic switched directly by the Wi-Fi driver is not filtered.
- Set a web password; otherwise anyone on the network may change settings.

## Feature commands

| Feature | Command |
|---|---|
| Ads, trackers, malware | `guard on ads`, `guard on trackers`, `guard on malware` |
| Social/video/gaming blocking | `guard on social`, `guard on video`, `guard on gaming` |
| Custom block / allow | `guard block <domain>`, `guard unblock <domain>`, `guard allow <domain>` |
| Import blocklist | Web page: Import blocklist (up to 1,000 domains) |
| Keyword / TLD blocking | `guard keyword add <word>`, `guard tld add zip` |
| DNS mode | `guard mode zero` or `guard mode nxdomain` |
| Local DNS | `guard dns add nas.home 192.168.4.50` |
| DNS security | `guard on rebind`, `guard on dot`, `guard on doh`, `guard dnslock 9.9.9.9` |
| Snooze / device bypass | `guard snooze 10`, `guard bypass <mac> on` |
| Stats and logs | `guard stats`, `guard top`, `guard log`, `guard clients`, `guard events` |
| Pause / schedule | `guard pause <mac> [min]`, `guard schedule <mac> 22:00 06:00` |
| Speed / quota | `guard limit <mac> 2000`, `guard quota <mac> 500` |
| Isolation / admin lock | `guard on isolate`, `guard admin <mac> on`, `guard on adminlock` |
| Network protections | `guard on antispoof`, `guard on arpguard`, `guard on roguedhcp`, `guard on portscan` |
| Protocol blocks | `guard on noipv6`, `guard on noquic`, `guard on nosmtp`, `guard on notelnet`, `guard on nosmb`, `guard on notorrent`, `guard on novpn` |
| Wake-on-LAN | `guard wol <mac>` |
| Web dashboard / API | `/guard`, `/api/guard-stats` |

All commands start with `guard`.

## Tests

```sh
test/host/run.sh
test/qemu/run.sh
```

The host suite documents 138 engine tests with AddressSanitizer, UBSan and fuzzing; the QEMU suite exercises device code, storage, packets and the web page.
