---
title: "My Homelab, End to End (and Why It's Small on Purpose)"
date: 2026-12-08
draft: false
summary: "The whole thing, from the fiber coming into the house to the access points: what's running, why it's there, what's next, and why anything meaningful lives on AWS instead."
tags: ["Homelab", "UniFi", "Raspberry Pi", "Architecture", "AWS", "DNS"]
---

I've written about [cleaning up my homelab with Claude](/posts/claude-on-the-homelab/). The obvious follow-up question is what's actually in it. So this is the reference post. The whole thing, from the fiber coming into the house to the access points, plus what each piece is for and what's next.

First, the part that shapes everything else.

## Why it's small

My homelab is a handful of Raspberry Pis. That's on purpose.

I work at AWS, so that's where my bigger projects live: anything that needs to scale, stay up when my power goes out, or be used by people who don't live in my house. This blog is a static site that costs pennies a month. [The Open WebUI project](/posts/open-webui-enterprise-architecture-on-aws/) I wrote about in August ran on EKS. My GenAI experiments pay per request.

That has less to do with where I work than with how my projects actually get used. Most of them sit idle most of the time. A project I touch twice a month doesn't need a server humming in my basement around the clock, and it doesn't need me patching it. If something can cost nothing while it's idle, I'd rather it did.

So the homelab only runs what has to be in the house, or what I want to be in the house:

- DNS for every device, with ad and tracker blocking. This has to be local. It's the one thing every device touches.
- Home automation, which should keep working when the internet doesn't.
- Monitoring of all of the above, because I want to know before my family does.
- A few small apps for my kids (math practice, sight words) and a couple of static sites.

That's it. No Kubernetes cluster, no rack, no 10-node anything.

## The connection

Every homelab starts at the wall, and this is the part of my setup I'd brag about. I've had all three providers available at my house, so this comparison is from experience, not a brochure.

| | BAM Broadband | Comcast Xfinity | CenturyLink |
|---|---|---|---|
| Technology | Fiber to the house | Cable | VDSL over copper phone lines |
| Download | Up to 8 Gbps | Up to 1.2 Gbps | 80 Mbps max |
| Upload | Same as download | About 40 Mbps typical | 10 Mbps |
| Data cap | None | 1.2 TB a month when I had it | None |
| Price | $69/month for 1 Gbps, $149/month for 8 Gbps | $110/month for 1 Gbps, $140/month for 1.2 Gbps | $55/month, plus $17/month to lease the modem |

CenturyLink at my address is still DSL. It's 2026. I'll leave it there.

Comcast was fine for downloading. The problem was everything going the other direction. Upload on cable is about 40 Mbps, a rounding error next to the download, and that's the half a homelab actually uses: backups, pushing code and container images, video calls while the kids are streaming, sending a big file to someone. Add a monthly data cap on top, and running anything at home meant keeping one eye on a meter. (Comcast has since moved new plans to unlimited data, which tells you how customers felt about it.)

BAM is fiber with symmetrical speeds at every tier. Their 1 Gbps plan costs less than Comcast's, with 25 times the upload. And 8 Gbps each way is $149 a month, barely more than Comcast charges for 1.2 Gbps down and 40 up. There's no cap. The gateway's WAN port is 10 GbE, so the connection is never the bottleneck, and I don't think about bandwidth at all anymore. That's the best thing I can say about an internet provider, except maybe this: their customer service is next level. When I call, I get local reps who know my account and my area. After years of cable and phone company support, that alone would have been worth switching for.

I started on 2 Gbps. UniFi's traffic stats showed the house rarely tops 600 Mbps, so I dropped to 1 Gbps and put the savings toward a backup: T-Mobile's 5G home internet, for $20 a month. Well worth it.

## The physical layout

```mermaid
flowchart TB
    BAM([BAM Broadband<br/>1 Gbps fiber])
    TMO([T-Mobile 5G<br/>failover])

    UCG[UniFi Cloud Gateway Fiber<br/>routing, firewall, DHCP, VPN]

    PRO[USW Pro Max 16 PoE<br/>core switch]

    subgraph LAB[Homelab]
        U1[ubuntu-1<br/>Pi 5]
        U2[ubuntu-2<br/>Pi 5]
        U3[ubuntu-3<br/>Pi 5]
        DNS1[dns-1<br/>Pi 4]
    end

    DMZ1[dmz-1<br/>Pi 4, DMZ]

    subgraph EDGE[Around the house]
        CLOSET[USW-8<br/>closet]
        TV[USW-8<br/>living room TV]
        DESK[USW Flex 2.5G<br/>desk]
        MINI[USW Flex Mini<br/>basement TV]
    end

    subgraph WIFI[Access points]
        ENT[U6 Enterprise]
        OUT[U7 Outdoor]
        PROAP[U6 Pro]
        LR[U6 LR]
        IW[U6 In-Wall]
    end

    BAM -->|10 GbE| UCG
    TMO -.->|1 GbE| UCG
    UCG -->|10 GbE SFP+| PRO
    PRO --> U1 & U2 & U3 & DNS1
    PRO --> DMZ1
    PRO --> CLOSET & TV
    PRO -->|PoE| MINI
    PRO -->|2.5 GbE PoE| DESK & ENT & OUT
    PRO -->|1 GbE PoE| PROAP & LR
    PROAP -.->|wireless mesh| IW
```

BAM fiber is the primary connection and T-Mobile 5G is the backup. This is where the UCG Fiber is incredible. When it needs to fail over, it does it on its own and drops a single ping. One. Video calls stay up, streams keep playing, and nobody in the house notices.

A UniFi Cloud Gateway Fiber does routing, the zone-based firewall, DHCP for every network, and the WireGuard VPN for when I'm away. It uplinks to the core switch over 10 GbE.

A USW Pro Max 16 PoE is the core, and it powers the access points too. Everything else hangs straight off it: an 8-port in the closet, another behind the living room TV, a little Flex at my desk on a 2.5 GbE link, and a Flex Mini behind the basement TV that runs on power from the core. No switch hangs off another switch, so one unplugged box only takes out its own corner of the house. Every Pi plugs straight into the core too, so DNS never depends on a desk switch.

For Wi-Fi, a handful of UniFi access points (U6 Enterprise, U6 Pro, U6 LR, a U6 In-Wall and a U7 Outdoor), all managed from the same controller. The Enterprise and the Outdoor get 2.5 GbE uplinks, and the In-Wall meshes wirelessly off the U6 Pro where there's no cable run. The LR and the Outdoor are the ones I'd recommend to anyone. Between the two of them I still get over 100 Mbps almost a block from the house, standing outside chatting with the neighbors.

## The networks

Everything is split into VLANs, and the firewall works in zones. The short version of who can talk to whom:

| Network | What's on it | Can reach |
|---|---|---|
| Trusted | Phones, laptops, tablets | Everything (it's us) |
| VPN | Me, when I'm away | Same as Trusted |
| IoT | 80+ smart devices | Internet, local DNS, Home Assistant. Nothing else. |
| Guest | Visitors' phones | Internet and filtered DNS. Nothing else, not even each other. |
| Homelab | The Pis | Their own services. Can't reach Trusted, and only Home Assistant can reach IoT. |
| DMZ | One Pi serving public sites | The internet, plus shipping its logs to monitoring |

A few rules that matter more than they look:

- IoT can't use outside DNS. Some Google devices hardcode Google's DNS servers. Those queries get quietly redirected to my Pi-holes, and any other attempt to reach public DNS is blocked. IoT devices use my DNS whether they were built to or not.
- IoT can't reach the gateway's admin pages. A compromised smart plug shouldn't get a login screen.
- The DMZ is a dead end. If something on the public sites goes wrong, it can't reach anything else in the house.
- Guests are fully isolated: internet, ad blocking, and nothing else. The trade-off is that guests can't cast to our TVs. That's fine.

## What runs on the Pis

| Host | Hardware | Job |
|---|---|---|
| ubuntu-1 | Pi 5, 8 GB, NVMe | Private web apps, the kids' apps, my start page, DNS |
| ubuntu-2 | Pi 5, 8 GB, NVMe | Home Assistant, DNS, a second Uptime Kuma |
| ubuntu-3 | Pi 5, 8 GB, NVMe | Monitoring (Prometheus, Loki, Grafana, Uptime Kuma), Pi-hole sync, DNS |
| dns-1 | Pi 4 | DNS load balancer in front of the three Pi-holes |
| dmz-1 | Pi 4 | Public sites: my recipe site and a family calendar |

The Pi 5s run Ubuntu with Docker, and everything lives in compose files. Each runs its own Pi-hole and unbound pair, so DNS survives losing any one of them. The Pi 4s are simpler: dns-1 has no Docker at all and is built entirely from an Ansible playbook, and dmz-1 runs one compose file.

No ports are open on my router for any of this. Private sites sit behind a single sign-on login and reach the Pis through an outbound-only tunnel. The public sites on dmz-1 use their own separate tunnel, so the public and private paths never share anything.

## How DNS works

There's an old sysadmin haiku:

> It's not DNS.\
> There's no way it's DNS.\
> It was DNS.

It's funny because it's true. When something breaks, it's almost always DNS. And when DNS breaks at home, it isn't one thing that stops working. It's everything at once, and the whole family notices immediately. So DNS gets its own diagram, and the most redundancy of anything in the house.

```mermaid
flowchart LR
    C([Devices]) -->|DHCP hands out dns-1 first| D[dns-1<br/>dnsdist]
    D -->|hash by name,<br/>health checked| P1[Pi-hole 1]
    D --> P2[Pi-hole 2]
    D --> P3[Pi-hole 3]
    P1 --> UB1[unbound]
    P2 --> UB2[unbound]
    P3 --> UB3[unbound]
    UB1 & UB2 & UB3 -->|DNS over TLS,<br/>DNSSEC validated| UP([Public resolvers])
    C -.->|if dns-1 is down,<br/>clients fall back| P1 & P2 & P3
```

1. DHCP hands almost every device dns-1 first, then the three Pi-holes as fallbacks.
2. dns-1 spreads queries across the three Pi-holes and drops any that stop answering. In testing, a dead Pi-hole is out of rotation in about 15 seconds. It sends each domain name to the same Pi-hole every time, so a name is looked up once and cached once, not three times. The first lookup of a new site takes tens of milliseconds. Every one after that comes back in 1 to 2. It also passes the real device's address through, so Pi-hole still knows which device asked for what.
3. Each Pi-hole blocks ads and trackers, then hands the query to its own unbound.
4. unbound validates DNSSEC and forwards upstream over TLS, so my ISP can't read the house's DNS traffic.

A separate sync job keeps all three Pi-holes' blocklists identical. I make changes in one place.

## Keeping it running

The point of the cleanup was to make this run itself.

- Patching. OS packages and Docker update on their own, and containers update nightly. Every host has its own update and reboot time, so the three Pi-holes never restart together. Home Assistant is the one exception. I update it by hand after reading the release notes.
- Monitoring. Prometheus and Grafana for metrics, Loki for logs from every host, and Uptime Kuma for alerts. A second Kuma on a different Pi watches the first, so a dead monitor doesn't fail silently.
- Backups. Weekly restic backups in a ring between the Pis, restore-tested. The hosts built from git don't need backups: the playbook is the backup.
- Documentation. One inventory file in a private git repo describes the whole thing, plus runbooks with backup, change, verify and rollback steps. Every change is a commit.

## What's next

- Ansible for everything. dns-1 proved the pattern: flash a card, run a playbook, done. The Pi 5s are next.
- Booting straight from NVMe on the Pi 5s, now that they all run from it.
- More Home Assistant. Every device on the network is named and identified now, so bringing the cameras, speakers, TVs and the rest into Home Assistant is the fun part.

## The takeaway

If you're building a homelab, start by asking what actually needs to be in your house. For me that's DNS, home automation, and enough monitoring to know when either breaks. For everything else, ask whether it really needs a box running all day, or whether something that costs nothing while it sits idle would do.

That question is the useful part, homelab or not. Every server you run is one more thing to patch, back up and worry about. Keep the lab small, segment the network properly, write down what you have, and spend the time you save on the things you actually enjoy building. Your evenings are worth more than another server to patch.

## Is this overkill for a house?

Probably. Small on purpose still means three Pi-holes, a DNS load balancer, eight networks and gigabit fiber, for one house.

But it's worth it. I get to learn, play and tinker with real networking and real infrastructure, on my own time, with nothing at stake but my own Saturday. And most importantly, I never have to wonder whether the TV stream will start. It just does. Every time. It's rock solid, and that's the part my family actually cares about.
