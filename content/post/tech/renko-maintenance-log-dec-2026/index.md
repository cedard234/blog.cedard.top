---
title: Renko Maintenance Log - Dec 20-21st 2026
slug: renko-maintenance-log-dec-2026
date: 2026-12-20T21:30:00-08:00
description: Hearn retires, Yukari takes over, and the status page finally lives at home
draft: false
categories:
    - tech
tags:
    - renko
    - NAS
    - cloudflare
---

## Introduction
Another weekend, another maintenance log. If you missed the [last one]({{< relref "post/tech/renko-maintenance-log" >}}), Renko is my home NAS, and Hearn was the little DigitalOcean VPS that sat in front of it as a reverse proxy.

The hardware didn't change at all this time, but pretty much everything *around* Renko did. Hearn is retired and its job moved to a new VM called **Yukari** on Oracle Cloud, the status page moved off UptimeRobot to a self-hosted Uptime Kuma, and I finally did some Cloudflare/DNS housekeeping that I had been putting off for way too long.

(Also, Renko is on Fedora 45 now. I said I'd do 44 "this upcoming weekend" back in April, and well, it did happen eventually.)

## Why does Renko even need a VPS?
The way Renko reaches the internet is pretty cursed, so let me explain that first:

```text
internet ──► VPS ──(frp tunnel)──► renko
                                     │
renko ──► satori (my OpenWrt router) ──► building NAT (not mine) ──► internet
```

Renko sits behind **double NAT**, first my own OpenWrt router (satori) and then the building's router, which I have zero control over, and on top of that there's no public IPv6. Port forwarding and UPnP on satori don't help at all because the building NAT just eats everything, so the only thing that works is a relay: Renko dials *out* to a VPS with [frp](https://github.com/fatedier/frp), and the VPS forwards public traffic back down that tunnel. That VPS used to be Hearn.

## Hearn -> Yukari
{{< side-image src="https://images.blog.cedard.top/post/tech/renko-maintenance-log-dec-2026/yukari.jpg" width="35%" caption="Artwork by [やづき](https://www.pixiv.net/artworks/73739463)" >}}
Hearn was a DigitalOcean droplet in San Jose. It worked fine, but I was paying for a box whose only job was to forward packets, while Oracle Cloud's Always Free tier gives you an Ampere ARM VM that is honestly overkill for this. Yukari is an A1.Flex with 2 OCPU, 12 GB of RAM and a 128 GB block volume, running Ubuntu 26.04, also in San Jose, and it costs nothing as long as I stay within the free limits.

The migration itself was pretty boring, which is exactly what you want from a migration. I set up `frps` on Yukari and opened the same ports in both firewalls (Oracle has *two* layers here, the VCN security list in the console and iptables on the host itself, and forgetting one of them is a classic), then ran a second `frpc` on Renko pointing at Yukari so both relays worked at the same time. After that I flipped DNS so that `renko.cedard.top` and `*.renko.cedard.top` are now CNAMEs to `yukari.cedard.top` (DNS only, not proxied), waited for it to settle, and turned Hearn's services off. Since both relays ran in parallel during the switch, there was no downtime at all. The Renko side of things now looks roughly like this (token MANUALLY REDACTED, obviously):
{{< /side-image >}}

```toml
# /etc/frp/frpc-yukari.toml (simplified)
serverAddr = "yukari.cedard.top"
auth.token = "MANUALLY REDACTED"

[[proxies]]
name = "https"
type = "tcp"
localIP = "127.0.0.1"
localPort = 443
remotePort = 443

# ... and the same for 80 and a few other ports
```

There was one frp gotcha that got me: if you restart `frpc`, `frps` may still be holding on to the old session and reject the new one with "proxy already exists" until its heartbeat times out, so you have to wait for `frps` to log "control is closed" and then restart `frpc` once more, after which it comes up fine.

Hearn is now powered off and about to be destroyed. It was funny to learn that DigitalOcean **still bills a powered-off droplet in full**, so "I'll just turn it off for now" doesn't actually save anything, and you might as well snapshot it and destroy it.

## Status page redo
The old [status page](https://status.cedard.top) was UptimeRobot, put on my own domain through a Cloudflare Worker. It worked, but I had very little control over it and the free tier's check interval is meh. Now it's [Uptime Kuma](https://github.com/louislam/uptime-kuma) v2 running in Docker on Yukari, and instead of going through frp, a Cloudflare Tunnel publishes `status.cedard.top` straight to the Kuma container, so the VM doesn't need yet another open port.

It watches **Renko** itself plus Spliit, Navidrome, Emby, Immich, Kavita and the radio, each checked through its public URL, which means if the frp tunnel breaks they all go red (which is exactly the point). It also watches my two bots, Parsee (Discord) and cedar_the_misleading (Telegram), as well as **Yukari** itself and the status page tunnel.

### Push monitors
The bots don't have a URL to poke, and "is Renko alive" is more reliable when Renko says so itself, so these are **push** monitors: Renko reports in every minute, and if Kuma doesn't hear from it, the monitor goes down. My favorite part is that the push goes over SSH to Yukari and hits Kuma on localhost, so it doesn't depend on Cloudflare or public DNS at all:

```bash
#!/bin/bash
# /usr/local/bin/kuma-push.sh, run every minute from /etc/cron.d/kuma-push
. /etc/kuma-push.env   # push tokens live here, not in the script
enc(){ python3 -I -c 'import sys,urllib.parse;print(urllib.parse.quote(sys.argv[1]))' "$1"; }
cmds=()
add(){ cmds+=("curl -fsS -o /dev/null --max-time 10 'http://127.0.0.1:3001/api/push/$1?status=$2&msg=$(enc "$3")'"); }
add "$TOKEN_RENKO" up "load $(cut -d' ' -f1-3 /proc/loadavg)"
svc(){ if systemctl is-active -q "$2"; then add "$1" up "$2 active"; else add "$1" down "$2 $(systemctl is-active "$2")"; fi; }
svc "$TOKEN_PARSEE" parsee_discord_bot
svc "$TOKEN_CEDAR" cedar_the_misleading
IFS=';'; ssh -o BatchMode=yes -o ConnectTimeout=10 yukari "${cmds[*]}"
```

All the pushes get batched into a single SSH call, so it's one connection a minute instead of three.

### Maintenance window and alerts
Last time I had a cron job blindly rebooting Renko every week, and that's gone now. Updates are handled by `dnf5-automatic`, which runs Mondays at 2 AM (plus up to an hour of random delay), applies updates, and only reboots when an update actually needs it:

```ini
# dnf5-automatic
[commands]
upgrade_type = default
apply_updates = yes
reboot = when-needed
```

To match that, Kuma has a weekly maintenance window on **Mondays 2:00–3:30 AM Pacific**, so a reboot doesn't count as an outage. Alerts go out by email from `status@cedard.top` through [Resend](https://resend.com) whenever something goes down or recovers, except during maintenance, and Kuma keeps 180 days of history.

## Cloudflare housekeeping
While I was in the Cloudflare dashboard anyway, I deleted the `koishi` record, which was pointing at an old Oracle VM that had already been terminated, and removed the UptimeRobot Worker route for `status` now that it's a tunnel. I also added DMARC (`p=none` for now, just collecting reports) and set up Cloudflare Email Routing, so `admin@cedard.top` now forwards to my personal inbox, which means if you need to reach me about any of my services, that's the address to use (Resend still sends the status alerts from its own subdomain, so it isn't affected). Finally I turned on Always Use HTTPS, set the minimum TLS version to 1.2, and switched the SSL mode to Full (strict).

The apex `cedard.top` itself still doesn't go anywhere useful, so that's on the TODO list, and it should probably just redirect to this blog.

---
That's it for this round. If you are using any of my services, the [status page](https://status.cedard.top) is the first place to check, and the [infrastructure page]({{< relref "page/infrastructure" >}}) has the up-to-date list.

As for the name, Renko's bestie Maribel Hearn has a long-running fan theory attached to her that she eventually becomes **Yukari Yakumo**, the youkai of boundaries, so when Hearn retired, its successor kind of had to be Yukari :)
