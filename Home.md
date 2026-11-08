# fbx, une CLI pour ta Freebox

An unofficial, full-coverage command line into a Freebox OS router's panel API. The web panel is just a JavaScript client over a REST API, and `fbx` is the missing terminal client for that dialect.

## Quickstart

```sh
fbx version        # reachability check, no login needed
fbx login          # panel-dialect auth (1Password or --stdin)
fbx wan            # live WAN state and rates
fbx tldr           # ten more copy-pasteable examples
```

## Command pages

- [[accounts]]: profiles, groups, notification targets
- [[airmedia]]: config, receivers, cast
- [[auth]]: sessions, permissions, app tokens
- [[connection]]: WAN state, xdsl/lte, ipv6, ddns, logs, rrd graphs
- [[contacts]]: entries, numbers/emails/addresses, groups, vCard
- [[core]]: version, login, logout, the `fbx api` escape hatch
- [[downloads]]: task queue, trackers, peers, files, blacklist, rss
- [[fs]]: ls, cp/mv/rm, extract/archive, share links, binary get/put
- [[fw]]: incoming, port redir, dmz, upnp, netshare, ftp, tftp, parental
- [[lan]]: config, devices, hosts, wol, routes, dhcp, switch, freeplug
- [[phone]]: hardware, sip, dect, paging, call log
- [[storage]]: disks, partitions, raid, fsck, internal storage
- [[system]]: health, reboot/shutdown, standby, lcd, ledstrip, sfp
- [[tv]]: channels, bouquets, epg, pvr, dvb
- [[vpn]]: servers, ip pool, users, live connections, vpn client
- [[wifi]]: state/config, ap, bss, stations, mlo, mac-filter, wps

Synthetic examples only: every page is generated from the endpoint records and the response models in docs/api/, never from a live box.
