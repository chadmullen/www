---
title: "I Pointed Claude at My Homelab. Here's What Changed."
date: 2026-12-07
draft: false
summary: "A few days of evenings with Claude Code, three Raspberry Pis and a UniFi network: what it actually found, what it fixed, how I kept it on a leash, and where it got things wrong."
tags: ["Homelab", "Claude Code", "UniFi", "Raspberry Pi", "DNS", "Pi-hole"]
---

My homelab is pretty typical. A UniFi gateway and switches, a handful of access points, three Raspberry Pi 5s running Docker, Pi-hole on all three, Home Assistant, Grafana and friends for monitoring, and around 80 IoT devices that I mostly let do whatever they want. It worked. It had also been built up over a couple of years of "I'll clean that up later," and later never came.

So I tried something. I opened Claude Code in a terminal on my Mac, gave it SSH to the Pis and a view-only account on the UniFi controller, and asked it to review everything. Not fix anything. Just tell me what it saw.

That turned into a few days of actual work, spread over evenings and a couple of weekends. This post is the honest version of what came out of it.

## What it found on day one

The first pass was read-only: config files, logs, `systemctl`, `docker inspect`, the UniFi API. What came back was a prioritized review document, and a few things on it were uncomfortable.

One of the Pis had a fan that wasn't being detected. It was sitting at 70 °C and had been thermally throttling, and that was the box running my entire monitoring stack. I had no idea.

Caddy's admin API was listening on every interface with no authentication. Anyone on my LAN could have rewritten my reverse proxy config.

Two of the three Pis were running their root filesystem off SD cards, which is the classic way a Pi dies.

And then the long tail: Kubernetes boot flags from an old k3s experiment, Wi-Fi and Bluetooth enabled on servers that use Ethernet (about 2,200 driver errors a week on one host), duplicate lines in `config.txt`, a native Pi-hole install left behind after I moved to containers, a container that had been dead for who knows how long, and a monitoring stack that was excluded from updates but never pinned, so it simply never updated.

None of this was exotic. That's the point. It's the stuff you'd find if you sat down and audited every host line by line, which nobody does at home.

## What changed

### Security

Beyond the Caddy fix, the bigger wins were on the network side.

My guest Wi-Fi was on the same network as my laptops. I knew that, in the way you know your car needs an oil change. It's now on its own VLAN where guests get internet and filtered DNS and nothing else: no UniFi pages, no IoT, no servers, no other guests. We verified it from a phone on the guest network rather than trusting the config.

IoT devices can no longer reach public DNS servers or the gateway's management ports. Before adding the block rule, Claude pulled 24 hours of flow logs to confirm nothing would break. A few Google devices hardcode `8.8.8.8`, so those get quietly redirected to Pi-hole instead.

The public sites (my recipe site, and a family calendar) moved to a separate Pi in its own DMZ network, so a problem there can't walk into the rest of the house.

Upstream DNS now goes out encrypted over TLS, so my ISP can't read my DNS queries anymore. DNSSEC validation is on. The choice of upstreams wasn't a guess either. It came from months of latency history already sitting in Uptime Kuma.

There's also a small read-only script that reviews the last day of UniFi traffic flows for anything odd: high-risk flows, IPS hits, inbound traffic, anything the DMZ host talks to that it shouldn't. It prints findings and changes nothing.

### Patching

Updates were the most "why didn't I do this already" part. OS packages and Docker now patch themselves through unattended-upgrades, and each host reboots at a different time so they're never all down together. Same idea for containers: Watchtower runs at staggered times per host. Before, there was a real chance all three Pi-holes restarted at the same moment and the whole house lost DNS.

### Availability and reliability

All three Pis now run root on NVMe, migrated one at a time so DNS stayed up throughout.

DNS got a front end. An old Pi 4 was rebuilt as a small load balancer (dnsdist) in front of the three Pi-holes. It health-checks them, round-robins queries, and passes the real client IP through, so Pi-hole still knows which device asked for what. That box was built entirely from an Ansible playbook in git. If its SD card dies, I flash a new one and run the playbook.

We tested failover instead of assuming it. The first test took about 35 seconds to drop a stopped Pi-hole. After tuning the health check window, it was 15.

The most satisfying fix was one I'd never have found on my own. About 1.5 to 2.5% of DNS lookups were failing for big names like Microsoft, Netflix, Apple and Amazon. The cause: unbound was trying IPv6, and the Pis have no IPv6 route. One config line. The 200 worst-offending names went from 14 to 184 failures each to zero.

There's now a second Uptime Kuma that watches the first, a backup ring between the Pis that's been restore-tested, and Grafana dashboards generated from a script instead of hand-built. The backup monitoring caught its own bug on day two: the backup job was pinging a URL that sat behind a login page, so the pings never counted. It alerted, and it was fixed that night.

### Naming and visibility

This one sounds trivial and isn't. When the UniFi client list is 80+ IoT devices called "Google-Home-Mini," "iPhone," "ESP_3A7F21" and a string of random hex, you can't read a single log or firewall flow without detective work. I had no real idea what half of those devices were.

Now every device on the network has a name. All of them. That includes more than 50 smart bulbs, plugs, speakers, cameras, air purifiers, TVs and the rest, each labeled in a `type - room last4` format, like `WiZ Bulb - Basement 3f:a1` or `Nest Cam - Driveway fd:71`. For the first time I have full visibility: I can look at the client list and know exactly what every single thing is and where it lives.

The interesting part is how fast it went. Claude pulled the whole client list through the UniFi API and worked through it using hostnames, MAC vendors, which access point each device hangs off and what it talks to on the internet. For Google Cast devices it just asked the devices, since they'll report their own room name over the LAN. It built a spreadsheet of proposed names, I reviewed it, and then it applied the renames through the API. The renaming itself took minutes. Doing it by hand in the UniFi UI, one click-through at a time, is exactly the job I'd been putting off for two years.

It also cleared out 27 stale entries for old phones and watches, and flagged the few devices it couldn't identify so I could go look at them in person. Along the way it found that my Peloton Tread reports its hostname as `Nest-Doorbell-Battery`. I'm still not sure what to make of that.

### Documentation

Everything lives in a private git repo: an inventory of the whole environment, runbooks, the Ansible code, the dashboards. Every change is a commit. This matters more than it sounds. Claude doesn't remember last week's session, so the inventory doc is the memory. It reads it at the start of each session and updates it at the end. Same is true for me, honestly.

## How I kept it safe

This is the part I'd want to know before trying it, so here's exactly how it was set up.

Claude had SSH as a normal user. Anything needing `sudo` was a command it wrote and I pasted, after reading it. Every runbook step follows the same shape: back up, change, verify, roll back.

The UniFi account was view-only. When it needed to rename things I bumped it to admin, then dropped it back to view-only and changed the password when we were done.

Changes went one host at a time, always keeping two Pi-holes up. Nothing was "done" until it was verified with a real test: `dig` against the host, a phone on the guest Wi-Fi, a failover test with a Pi-hole actually stopped.

And I made the calls. Claude recommended pinning container versions; I chose to follow `latest` and alert on failure instead. It's my house. It gave me the trade-offs and I picked.

## Where it was wrong

It wasn't flawless, and I'd be suspicious of anyone who said otherwise.

It named two Nest hubs based on traffic patterns and got them swapped. It caught that the next day when it pulled the names straight from the devices.

A basement Chromecast was hammering DNS with about 1,800 queries an hour. Claude's first theory was a wildcard DNS record on my domain answering internal names. That turned out to be a real problem worth fixing, but it wasn't the cause: the query rate didn't budge afterward. It then worked through the network side (DNS answers, firewall, other Google devices behaving fine) and concluded the problem was on the device. A power cycle and a long-overdue firmware update fixed it.

That's actually the pattern I'd point to. It forms a hypothesis, tests it, and tells you when the data says it was wrong. That's what I'd want from a good engineer too.

## So, is it worth it?

For me the value isn't that Claude knows more about Pi-hole than the internet does. It's that it actually does the tedious part. It reads every config file, every log, every one of 80 client records, and it writes down what it found. The audit I'd have put off forever got done, and the fixes came with backup and rollback steps attached.

If you have a homelab you've been meaning to clean up, start the way I did: read-only access, ask for a review, and read what comes back. You'll probably find a fan that isn't spinning too.

There's still a list of open items. There always will be. But it's a written list now, in git, and it's getting shorter.
