<div align="center">

# 🌐 University Campus Network Design & Subnetting

<br>

> **One Class C block. Six departments. Zero wasted addresses.**
> Designing a scalable campus network from a single 192.168.1.0/24 block.

<br>

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Subnetting](https://img.shields.io/badge/Subnetting-VLSM%20%2F28-orange?style=flat-square)
![Routers](https://img.shields.io/badge/Routers-5%20Configured-green?style=flat-square)
![Namal](https://img.shields.io/badge/Namal%20University-EE--342L-teal?style=flat-square)

---

</div>

## The Challenge

Namal University is growing. New departments, a hostel, guest Wi-Fi, and plans for future expansion — all needing their own network segment. But there's only **one Class C IP block** to work with:

```
192.168.1.0 — 192.168.1.255  (256 addresses total)
```

The task: carve this single block into **isolated subnets** for each department, connect them through routers, and still leave room for the future. No address waste. No overlap. Full connectivity.

## The Solution

A **Variable-Length Subnet Masking (VLSM)** scheme using `/28` subnets (255.255.255.240), giving each department **16 total addresses (13 usable hosts)** — more than enough for current needs with headroom for growth. Five routers interconnect all segments, and a wireless access point serves guest Wi-Fi.

## Network Topology

```
                        ┌──────────────────┐
                        │   CS DEPARTMENT  │
                        │  .17 — .30       │
                        │  5 hosts         │
                        └────────┬─────────┘
                                 │
┌──────────────────┐    ┌────────┴─────────┐    ┌──────────────────┐
│  BBA DEPARTMENT  │────│    ROUTER 1      │────│   ROUTER 3       │
│  .1 — .14        │    │  (Central Hub)   │    │                  │
│  5 hosts         │    └────────┬─────────┘    └────────┬─────────┘
└──────────────────┘             │                        │
                                 │               ┌────────┴─────────┐
                        ┌────────┴─────────┐     │  CHAGDA HOSTEL   │
                        │    ROUTER 2      │     │  .81 — .94       │
                        │                  │     │  7 hosts          │
                        └───┬──────────┬───┘     └────────┬─────────┘
                            │          │                   │
               ┌────────────┘          └──────┐   ┌───────┴──────────┐
               │                              │   │    ROUTER 4      │
    ┌──────────┴───────┐          ┌───────────┴─┐ └───────┬──────────┘
    │  EE DEPARTMENT   │          │MATH DEPARTMENT│        │
    │  .33 — .46       │          │ .49 — .62    │ ┌──────┴───────────┐
    │  5 hosts         │          │ 5 hosts      │ │    ROUTER 5      │
    └──────────────────┘          └──────────────┘ └──────┬───────────┘
                                                          │
                                              ┌───────────┴──────────┐
                                              │  FUTURE EXPANSION    │
                                              │  .97 — .110          │
                                              │  + Guest Wi-Fi       │
                                              └──────────────────────┘
```

## Subnet Allocation Table

All subnets use **Subnet Mask: 255.255.255.240 (/28)**

| Subnet | Network Addr | Usable Range | Broadcast | Hosts Needed | Hosts Available |
|--------|-------------|--------------|-----------|:---:|:---:|
| **BBA Department** | 192.168.1.0 | .2 — .14 | .15 | 5 | 13 |
| **CS Department** | 192.168.1.16 | .18 — .30 | .31 | 5 | 13 |
| **EE Department** | 192.168.1.32 | .34 — .46 | .47 | 5 | 13 |
| **Math Department** | 192.168.1.48 | .50 — .62 | .63 | 5 | 13 |
| **Chagda Hostel** | 192.168.1.80 | .82 — .94 | .95 | 7 | 13 |
| **Future Expansion** | 192.168.1.96 | .98 — .110 | .111 | — | 13 |
| **Guest Wi-Fi** | 192.168.0.0/24 | DHCP | — | 10 | 253 |

## Router Configuration Summary

| Router | Interface | IP Address | Subnet Mask | Connects To |
|--------|-----------|-----------|-------------|-------------|
| **Router 1** | Fa0/0 | 192.168.1.1 | 255.255.255.240 | BBA Dept |
| **Router 2** | Fa0/0 | 192.168.1.33 | 255.255.255.240 | EE Dept |
| **Router 3** | Fa0/0 | 192.168.1.81 | 255.255.255.240 | Chagda Hostel |
| **Router 4** | Fa0/0 | 192.168.1.97 | 255.255.255.240 | Future Expansion |
| **Router 5** | Fa0/0 | 192.168.1.113 | 255.255.255.240 | Guest Wi-Fi |

## How the Subnetting Works

Starting from a single Class C block (`192.168.1.0/24`), the key calculation:

```
Largest department needs: 5 hosts (most depts) / 10 hosts (Guest Wi-Fi)

For 5-host subnets:
  Minimum bits for hosts: 2^n ≥ 5  →  n = 3  →  8 addresses
  But with /28 (4 host bits): 2^4 = 16 addresses (13 usable)
  → Gives comfortable growth room

Subnet mask: 255.255.255.240 (/28)
Network bits borrowed: 4 (from host portion)
Total possible /28 subnets: 16
```

Each subnet gets its own **network address** (first IP, reserved), **broadcast address** (last IP, reserved), and **gateway** (first usable IP, assigned to router interface). The remaining 13 addresses are available for PCs, laptops, and other devices.

## What's in the Network

- **5 Routers** — interconnecting all department subnets with static routing
- **5 Switches** (Cisco 2950-24) — one per wired subnet
- **1 Wireless Router** — serving Guest Wi-Fi via DHCP
- **PCs & Laptops** — statically assigned IPs within each subnet
- **Smartphones** — connected via wireless to Guest Wi-Fi

## What I Learned

This wasn't just about plugging numbers into a subnet calculator. It was about thinking like a network administrator — balancing current requirements against future growth, isolating traffic between departments, and making every address count from a single /24 block. The handwritten calculations (included in the report) made the binary math stick in a way that no online tool ever could.

## Repository Contents

```
University-Network-Design-Packet-Tracer/
│
├── README.md                       # You're reading it
└── CCN_CEP_Report.pdf              # Full report — topology, configs, subnetting calculations
```

> The PDF includes the full Packet Tracer network snapshot, all router/host IP configurations (screenshots), handwritten subnetting calculations, and IP range tables for every subnet.


<div align="center">

**One /24 block. Six subnets. Room to grow.**

[![Email](https://img.shields.io/badge/Email-engr.ahtishamsaleem%40gmail.com-red?style=flat-square&logo=gmail)](mailto:engr.ahtishamsaleem@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahtisham%20Salim-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ahtisham-salim)
[![GitHub](https://img.shields.io/badge/GitHub-codebyahtisham-181717?style=flat-square&logo=github)](https://github.com/codebyahtisham)

⭐ **Star this repo if subnetting finally clicked for you too!** ⭐

</div>
