---
title: "Infrastructure"
slug: "infrastructure"
date: 2026-06-20 15:47:23
menu:
    main:
        name: Infrastructure
        weight: 6
        params:
            icon: server
---

I own the domain [cedard.top](https://cedard.top), so all of my services live on its subdomains.

## VPS

[yukari.cedard.top](https://yukari.cedard.top) is an Oracle Cloud ARM VM (Always Free A1.Flex, 2 OCPU, 12 GB RAM, Ubuntu 26.04) in San Jose.
It is the public entry point for Renko: Renko sits behind double NAT with no public IPv6, so it tunnels its traffic out to Yukari over [frp](https://github.com/fatedier/frp).
Yukari also hosts the [status page](https://status.cedard.top/).

~~hearn.cedard.top is a DigitalOcean VPS in San Jose, used solely as a reverse proxy.~~
Hearn was retired in December 2026, replaced by Yukari.

## NAS — "Renko"

| Component | Spec |
|---|---|
| Motherboard | Supermicro X11SSH-F ([build & maintenance notes]({{< relref "post/tech/renko-maintenance-log" >}})) |
| CPU | Intel Xeon E3-1280 v5 (4C/8T) |
| Memory | 64 GB DDR4 |
| Storage | 1 TB NVMe (system) + 4 × 4 TB HDD in ZFS RAID-Z1 |
| OS | Fedora 45 Server |

Renko installs updates automatically during a weekly maintenance window, Mondays 2:00–3:30 AM Pacific Time; services may be briefly down then.

> [!CAUTION]
>
> You can probably tell the reason why I name my homerunning NAS "Renko" and the VPS as "Hearn" if you have some Hifuu knowledge. 
>
> ![](https://images.blog.cedard.top/page/infrastructure/hifuu.jpg)
> Artwork by [しろし](https://www.pixiv.net/en/artworks/56978386)

## Services

| Service | Link | What it is |
|---|---|---|
| Immich | [immich.renko.cedard.top](https://immich.renko.cedard.top) | Photo library |
| Emby | [emby.renko.cedard.top](https://emby.renko.cedard.top) | Movies & TV |
| Navidrome | [navidrome.renko.cedard.top](https://navidrome.renko.cedard.top) | Music streaming |
| Kavita | [kavita.renko.cedard.top](https://kavita.renko.cedard.top) | Books & manga |
| Spliit | [spliit.renko.cedard.top](https://spliit.renko.cedard.top) | Shared expense splitting |
| Radio | [radio.renko.cedard.top](https://radio.renko.cedard.top) | Internet radio (stations below) |
| cedar_the_misleading | [@cedar_234_bot](https://t.me/cedar_234_bot) | Telegram bot |
| Parsee | — | Discord bot |

I host these internet radio stations since I'm terrible at picking which album to play when driving:

| Station | What's on it |
|---|---|
| [Cedar's Classical](https://radio.renko.cedard.top/classical) | My own taste of classical music |
| [Original Touhou Hifuu](https://radio.renko.cedard.top/touhou) | All original Touhou Hifuu CDs by the only ZUN |
| [凋叶棕](https://radio.renko.cedard.top/diaoyezong) | From my fav musician [RD-Sound](https://en.touhouwiki.net/wiki/%E5%87%8B%E5%8F%B6%E6%A3%95) and vocalist [めらみぽっぷ](https://remywiki.com/Meramipop) |
| [TAMusic](https://radio.renko.cedard.top/tamusic) | A more classical [circle](https://touhoudb.com/Ar/850/albums) arranging Touhou music |

All of the above is monitored by a self-hosted [Uptime Kuma](https://github.com/louislam/uptime-kuma) on Yukari: see [status.cedard.top](https://status.cedard.top/).

## Contact

If you would like to use any of my services, or want to report an issue, reach me on [Telegram](https://t.me/cedar_234) or by email at [admin@cedard.top](mailto:admin@cedard.top).