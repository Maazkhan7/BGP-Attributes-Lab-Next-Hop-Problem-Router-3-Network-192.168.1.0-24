<div align="center">

# 🌐 BGP Attributes Lab — Next-Hop Problem, Router 3 & Network 192.168.1.0/24

### EBGP + IBGP | AS 10 ⇄ AS 20 | Inaccessible Next Hop → `next-hop-self` | GNS3 + Cisco IOS

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![BGP](https://img.shields.io/badge/Protocol-BGP-orange?style=for-the-badge)
![EBGP](https://img.shields.io/badge/AS%2010%20%E2%87%84%20AS%2020-EBGP-red?style=for-the-badge)
![IBGP](https://img.shields.io/badge/Inside%20AS%2020-IBGP-blueviolet?style=for-the-badge)
![Attribute](https://img.shields.io/badge/Focus-NEXT__HOP%20Attribute-yellow?style=for-the-badge)
![Fix](https://img.shields.io/badge/Fix-next--hop--self-brightgreen?style=for-the-badge)
![Lab](https://img.shields.io/badge/Lab-GNS3-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%E2%86%92%20CCNP-purple?style=for-the-badge)

*Router 3 learns `192.168.1.0/24` from AS 10 through IBGP, but the route never becomes the best path — its **next hop (2.1.1.1) is unreachable**. This lab walks through the diagnosis, a manual workaround, and the proper fix with `neighbor … next-hop-self`.*

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [BGP Introduction](#-bgp-introduction)
3. [Types of BGP](#-types-of-bgp)
4. [BGP Path Attributes](#-bgp-path-attributes)
5. [The NEXT_HOP Attribute (Lab Focus)](#-the-next_hop-attribute-lab-focus)
6. [Administrative Distance](#-administrative-distance-ad)
7. [Lab Topology](#-lab-topology)
8. [Addressing Table](#-addressing-table)
9. [Configuration](#-configuration)
10. [Verification (Stage by Stage)](#-verification-stage-by-stage)
11. [Fix Options Compared](#-fix-options-compared)
12. [Command Cheat Sheet](#-command-cheat-sheet)
13. [Key Takeaways](#-key-takeaways)
14. [Troubleshooting Checklist](#-troubleshooting-checklist)
15. [Skills Demonstrated](#-skills-demonstrated)
16. [Author](#-author)

---

## 🎯 Project Overview

| Item | Details |
|------|---------|
| **Lab Name** | BGP Attributes — Next-Hop reachability on Router 3 |
| **Platform** | GNS3 (Cisco IOS routers), accessed over Telnet |
| **Autonomous Systems** | **AS 10** (R1, originates `192.168.1.0/24`) and **AS 20** (R2, R3, R4) |
| **Focus Router** | **R3** (BGP Router ID `4.1.1.1`) |
| **Focus Prefix** | **`192.168.1.0/24`** |
| **Problem** | Prefix is in the BGP table but **not best (`>` missing)** and **not in the routing table** |
| **Root Cause** | Next hop `2.1.1.1` is outside AS 20 and **not reachable** from R3 |
| **Solution** | `neighbor 3.1.1.2 next-hop-self` on the AS 20 border router (R2) |
| **Result** | `*>i 192.168.1.0` with next hop `3.1.1.1` and `B 192.168.1.0/24 [200/0] via 3.1.1.1` |

### 🧪 The Experiment in 4 Phases

| Phase | What happened | Outcome on R3 |
|-------|---------------|---------------|
| **1. Problem** | R3 receives the route over IBGP with next hop `2.1.1.1` | `* i` — valid but **not best**, no routing-table entry |
| **2. Diagnose** | `ping 2.1.1.1` | **0/5** — next hop unreachable |
| **3. Workaround attempt** | Static route typed on R3 | Manual and does not scale (see note) |
| **4. Real fix** | `next-hop-self` on R2 toward R3 | `*>i`, next hop `3.1.1.1`, route installed |

---

## 📘 BGP Introduction

**BGP (Border Gateway Protocol)** is the routing protocol of the Internet and the only **EGP (Exterior Gateway Protocol)** in use today (RFC 4271).

| Property | Description |
|----------|-------------|
| **Category** | Exterior Gateway Protocol — routing *between* autonomous systems |
| **Algorithm** | **Path Vector** (tracks the list of ASNs a route has crossed) |
| **Transport** | **TCP port 179** |
| **Neighbors** | **Manually configured** (no auto-discovery) |
| **Updates** | Incremental, triggered — no periodic full refresh |
| **Metric** | No single metric — decisions use **path attributes** |
| **Loop prevention** | AS-Path check (EBGP) and split-horizon rule (IBGP) |
| **Focus** | **Policy, control and scalability** |

### 🆚 IGP vs EGP

| | IGP (OSPF, EIGRP, RIP) | EGP (BGP) |
|---|---|---|
| Scope | Inside **one** AS | **Between** ASes |
| Goal | Fast, optimal paths | Policy-based path selection |
| Neighbor discovery | Automatic | Manual `neighbor` |
| Transport | Own protocol / IP | TCP 179 |

---

## 🔀 Types of BGP

| | **EBGP** | **IBGP** |
|---|---|---|
| **Neighbors in** | Different AS | **Same AS** |
| **`remote-as`** | ≠ local AS | = local AS |
| **Administrative Distance** | **20** | **200** |
| **Default TTL** | 1 | 255 |
| **AS-Path** | Local ASN **prepended** | **Not** changed |
| **Local Preference** | Not carried | **Carried (default 100)** |
| **Next-Hop** | Changed to the advertiser | **NOT changed** ⭐ |
| **Loop prevention** | AS-Path check | Split-horizon rule |

### 🧭 Where each type appears in this lab

| Session | Type | Why |
|---------|------|-----|
| AS 10 (R1) ⇄ AS 20 border router (R2) | **EBGP** | Different AS numbers |
| R2 ⇄ R3 (both AS 20) | **IBGP** | Same AS number |

> ⭐ The `NEXT_HOP` row is the whole story of this lab: **IBGP does not change the next hop that EBGP set**.

---

## 🧩 BGP Path Attributes

BGP selects paths using **attributes** attached to each prefix. They fall into four categories:

| Category | Must be recognized? | Must be in every UPDATE? | Examples |
|----------|--------------------|--------------------------|----------|
| **Well-known mandatory** | ✅ | ✅ | **ORIGIN, AS_PATH, NEXT_HOP** |
| **Well-known discretionary** | ✅ | ❌ | **LOCAL_PREF**, ATOMIC_AGGREGATE |
| **Optional transitive** | ❌ | ❌ | **COMMUNITY**, AGGREGATOR |
| **Optional non-transitive** | ❌ | ❌ | **MED**, ORIGINATOR_ID, CLUSTER_LIST |
| **Cisco-proprietary (local)** | — | — | **Weight** (never sent to neighbors) |

### 🔎 Every attribute visible for `192.168.1.0` on R3

```
     Network          Next Hop            Metric LocPrf Weight Path
 *>i 192.168.1.0      3.1.1.1                  0    100      0 10 i
      │                  │                     │     │       │  │  │
      │                  │                     │     │       │  │  └─ ORIGIN code: i = IGP
      │                  │                     │     │       │  └──── AS_PATH: 10 (route came from AS 10)
      │                  │                     │     │       └─────── WEIGHT: 0 (learned, not local)
      │                  │                     │     └─────────────── LOCAL_PREF: 100 (IBGP default)
      │                  │                     └───────────────────── MED (Metric): 0
      │                  └─────────────────────────────────────────── NEXT_HOP
      └────────────────────────────────────────────────────────────── Status: * valid, > best, i = IBGP
```

| Attribute | Value on R3 | What it tells us |
|-----------|-------------|------------------|
| **NEXT_HOP** | `2.1.1.1` → `3.1.1.1` | The IP R3 must reach to forward traffic (changed by the fix) |
| **AS_PATH** | `10` | The prefix originated in AS 10 |
| **ORIGIN** | `i` | Injected into BGP with the `network` command (IGP origin) |
| **LOCAL_PREF** | `100` | Default value, shared inside AS 20 (IBGP) |
| **MED (Metric)** | `0` | Optional hint to neighbors; 0 here |
| **WEIGHT** | `0` | Cisco-local; 0 = learned from a neighbor |

### 🏆 Best-Path Selection Order (simplified)

| Order | Step | Prefer |
|-------|------|--------|
| 0 | **Next hop must be reachable** ⭐ | Otherwise the path is **not eligible** |
| 1 | **Weight** | Highest |
| 2 | **Local Preference** | Highest |
| 3 | **Locally originated** | Network/aggregate on this router |
| 4 | **AS-Path** length | Shortest |
| 5 | **Origin** | IGP (`i`) < EGP (`e`) < Incomplete (`?`) |
| 6 | **MED** | Lowest |
| 7 | **EBGP over IBGP** | EBGP |
| 8 | **IGP metric to next hop** | Lowest |
| 9 | **Router ID** | Lowest |

> ⭐ Step 0 is why R3 never chose the route: BGP will not select a path whose next hop it cannot reach.

---

## 🎯 The NEXT_HOP Attribute (Lab Focus)

`NEXT_HOP` tells the receiving router **which IP address to forward packets to** in order to reach the prefix.

### Rules for how the next hop changes

| Where the route goes | Next hop becomes |
|----------------------|------------------|
| Originated locally and sent to a neighbor | The sending router's own address |
| **EBGP → EBGP** | The advertising router's own address |
| **EBGP → IBGP** | **Unchanged** (stays the *external* peer's address) ⭐ |
| **IBGP → IBGP** | **Unchanged** |
| Any session with `next-hop-self` | The advertising router's own address |

### 📉 What happened in this lab

```
   AS 10                              AS 20
 ┌────────┐   EBGP   ┌────────────┐   IBGP    ┌────────┐
 │  R1    │─────────►│ AS 20      │──────────►│  R3    │
 │ 2.1.1.1│  next hop│ border (R2)│ next hop  │ 4.1.1.1│
 │        │  2.1.1.1 │            │ still     │        │
 └────────┘          └────────────┘ 2.1.1.1 ❌ └────────┘
                                    R3 has no route to 2.1.1.1
```

After the fix:

```
 R2 ──── IBGP (neighbor 3.1.1.2 next-hop-self) ────► R3
         next hop rewritten to R2's own 3.1.1.1 ✅  (directly connected to R3)
```

### 🧠 IOS Help Output for the Command

```
R2(config-router)# neighbor 3.1.1.2 next-hop-?
next-hop-self  next-hop-unchanged
```

| Command | Meaning |
|---------|---------|
| `next-hop-self` | Advertise **this router's own address** as the next hop to that neighbor |
| `next-hop-unchanged` | Keep the original next hop (used for multihop EBGP) |

---

## 📏 Administrative Distance (AD)

| Route Source | AD |
|--------------|----|
| Connected | 0 |
| Static | 1 |
| **EBGP** | **20** |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| **IBGP** | **200** ⭐ |
| Unknown | 255 |

R3 learned `192.168.1.0/24` through **IBGP**, so the final routing-table entry shows **`[200/0]`** — AD 200, metric 0.

---

## 🗺️ Lab Topology

![Network topology](images/topology.png)

```
        ┌─────────────── AS 10 ───────────────┐          ┌───────────────────────── AS 20 ─────────────────────────┐
        │                                     │          │                                                          │
        │   ┌────────┐                        │   EBGP   │  ┌────────┐        IBGP         ┌────────┐               │
        │   │   R1   │ 2.1.1.1 ───────────────┼──────────┼─►│   R2   │ 3.1.1.1 ─── 3.1.1.2 │   R3   │ 4.1.1.1 ── R4 │
        │   └────────┘                        │          │  └────────┘                     └────────┘               │
        │  192.168.1.0/24 (advertised)        │          │  border router                  FOCUS ROUTER             │
        └─────────────────────────────────────┘          └──────────────────────────────────────────────────────────┘
```

| Link | Subnet | Session |
|------|--------|---------|
| R1 ⇄ AS 20 border (R2) | `2.1.1.0/24` | EBGP |
| R2 ⇄ R3 | `3.1.1.0/24` | IBGP |
| R3 ⇄ R4 | `4.1.1.0/24` | AS 20 internal link |

---

## 📋 Addressing Table

| Device | Interface | IP Address | Notes |
|--------|-----------|------------|-------|
| **R1** (AS 10) | link toward AS 20 | 2.1.1.1 | Becomes the **original next hop** of `192.168.1.0/24` |
| **R1** (AS 10) | — | 192.168.1.1 | Reachable from R3 (ping tested) |
| **R2** (AS 20) | link toward R3 | 3.1.1.1 | Becomes the **new next hop** after `next-hop-self` |
| **R3** (AS 20) | Ethernet1/1 | 3.1.1.2/24 | Link to R2 |
| **R3** (AS 20) | Ethernet1/0 | 4.1.1.1/24 | Link toward R4 |

### BGP Parameters

| Parameter | Value |
|-----------|-------|
| AS of R1 | 10 |
| AS of R2, R3 (and R4) | 20 |
| R3 BGP Router ID | **4.1.1.1** |
| Advertised prefix | **192.168.1.0/24** (AS 10) |
| IBGP neighbor pair for the fix | R2 `3.1.1.1` ⇄ R3 `3.1.1.2` |

---

## 🛠️ Configuration

### 🔹 R2 (AS 20) — the fix

```bash
R2# configure terminal
R2(config)# router bgp 20
R2(config-router)# neighbor 3.1.1.2 next-hop-self
R2(config-router)# do write
Building configuration...
[OK]
```

> The `neighbor 3.1.1.2 remote-as 20` statement already existed (IOS only accepts `next-hop-self` for a configured neighbor). The command affects **routes sent to that neighbor** only.

### 🔹 R3 (AS 20) — manual workaround that was tried

```bash
R3(config)# ip route 2.0.0.0 255.255.255.0 3.1.1.1
R3(config)# do write
Building configuration...
[OK]
```

> 📝 **Note:** The mask `255.255.255.0` with `2.0.0.0` describes `2.0.0.0/24` — that prefix **does not contain `2.1.1.1`**. To actually cover the next hop the route would need to be `ip route 2.1.1.0 255.255.255.0 3.1.1.1`. In the final routing table (Stage 6) no static entry remains, and BGP works without it because the next hop is now `3.1.1.1`.

### 📝 Command Explanation

| Command | What it does |
|---------|--------------|
| `router bgp 20` | Enters the BGP process of AS 20 |
| `neighbor 3.1.1.2 next-hop-self` | Tells R2 to put **its own IP** in the NEXT_HOP of routes it sends to R3 |
| `ip route <net> <mask> <next-hop>` | Manual static route (AD 1) — a workaround, not a BGP fix |
| `do write` | Saves the config from inside a config mode |

---

## 🔍 Verification (Stage by Stage)

### 🔴 Stage 1 — The Problem: Route is Not Best (R3)

```
R3# show ip bgp
BGP table version is 1, local router ID is 4.1.1.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,
              x best-external, a additional-path, c RIB-compressed,
Origin codes: i - IGP, e - EGP, ? - incomplete

     Network          Next Hop            Metric LocPrf Weight Path
 * i 192.168.1.0      2.1.1.1                  0    100      0 10 i      ◄── focus on this network
```

```
R3# show ip route
Gateway of last resort is not set

      3.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        3.1.1.0/24 is directly connected, Ethernet1/1
L        3.1.1.2/32 is directly connected, Ethernet1/1
      4.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        4.1.1.0/24 is directly connected, Ethernet1/0
L        4.1.1.1/32 is directly connected, Ethernet1/0
                                                                    ◄── 192.168.1.0 is NOT here
```

#### 📌 Annotated Reading

| Marker | Explanation |
|--------|-------------|
| `* i` | `*` = valid, `i` = learned from an **IBGP** neighbor |
| **No `>`** | The path was **never selected as best** |
| `2.1.1.1` | Next hop is **R1's address in another AS** — it was **not changed** when IBGP received it |
| `10` | AS_PATH: originated in AS 10 |
| `100` | LOCAL_PREF default |
| BGP table version `1` | First version of the table |
| Routing table | Only connected/local routes — **no `B` route** for `192.168.1.0` |
| Router ID `4.1.1.1` | Highest active interface IP on R3 when BGP started |

❌ **Result:** The prefix exists in BGP, but R3 cannot use it.

---

### 🔎 Stage 2 — Diagnose: Is the Next Hop Reachable?

```
R3# ping 2.1.1.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.1.1.1, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

| Check | Result | Meaning |
|-------|--------|---------|
| `ping 2.1.1.1` | **0 / 5** | R3 has **no route** to the next hop |
| Routing table | No `2.x.x.x` entry | Confirms the next hop is not reachable |

🧠 **Diagnosis:** *"A BGP route needs a reachable next hop. `2.1.1.1` sits on the AS 10 link, which R3 knows nothing about."*

---

### 🟡 Stage 3 — Workaround Attempt: Manual Static Route on R3

```
R3(config)# ip route 2.0.0.0 255.255.255.0 3.1.1.1
R3(config)# do wr
Building configuration...
[OK]
```

| Aspect | Notes |
|--------|-------|
| Idea | Give R3 a route toward the next-hop network via R2 (`3.1.1.1`) |
| Weakness 1 | Must be repeated on **every** IBGP router in the AS |
| Weakness 2 | Static routes do not react to topology changes |
| Weakness 3 | As typed, `2.0.0.0/24` does **not** include `2.1.1.1` |

---

### 🟢 Stage 4 — The Fix: `next-hop-self` on R2

```
R2(config)# router bgp 20
R2(config-router)# neighbor 3.1.1.2 next-hop-?
next-hop-self  next-hop-unchanged
R2(config-router)# neighbor 3.1.1.2 next-hop-self
R2(config-router)# do wr
Building configuration...
[OK]
```

| Marker | Explanation |
|--------|-------------|
| `next-hop-self` | R2 now advertises **its own address (3.1.1.1)** to R3 |
| Applied on | The **AS border router (R2)** — the router that learns the route via EBGP |
| Scope | Only routes sent to neighbor `3.1.1.2` |

---

### 🟢 Stage 5 — Result on R3: Best Path Selected

```
R3# show ip bgp
BGP table version is 2, local router ID is 4.1.1.1
     Network          Next Hop            Metric LocPrf Weight Path
 *>i 192.168.1.0      3.1.1.1                  0    100      0 10 i
```

| Marker | Before | After |
|--------|--------|-------|
| Status | `* i` | **`*>i`** (valid + **best** + internal) |
| Next Hop | `2.1.1.1` ❌ | **`3.1.1.1`** ✅ (directly connected link to R2) |
| BGP table version | 1 | **2** |
| AS_PATH / LocPrf / MED / Weight | `10` / 100 / 0 / 0 | **Unchanged** — only NEXT_HOP changed |

✅ **Result:** Only the NEXT_HOP attribute changed, and that was enough for R3 to select the path.

---

### 🟢 Stage 6 — Verification: Routing Table and Reachability

```
R3# show ip route
Gateway of last resort is not set

      3.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        3.1.1.0/24 is directly connected, Ethernet1/1
L        3.1.1.2/32 is directly connected, Ethernet1/1
      4.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        4.1.1.0/24 is directly connected, Ethernet1/0
L        4.1.1.1/32 is directly connected, Ethernet1/0
B     192.168.1.0/24 [200/0] via 3.1.1.1, 00:01:37

R3# show ip bgp
BGP table version is 6, local router ID is 4.1.1.1
     Network          Next Hop            Metric LocPrf Weight Path
 *>i 192.168.1.0      3.1.1.1                  0    100      0 10 i
```

| Marker | Explanation |
|--------|-------------|
| `B` | Route learned by **BGP** |
| **`[200/0]`** | **200 = IBGP AD**, 0 = MED |
| `via 3.1.1.1` | Next hop is now R2's reachable address |
| `00:01:37` | Route age |
| BGP table version `6` | Versions increase with every table change |

```
R3# ping 2.1.1.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 24/30/40 ms

R3# ping 192.168.1.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 16/25/36 ms
```

| Test | Result |
|------|--------|
| `ping 2.1.1.1` | ✅ 5/5 (24/30/40 ms) |
| `ping 192.168.1.1` | ✅ 5/5 (16/25/36 ms) — **AS 10's network is reachable from R3** |

---

### 🔄 Stage Summary

| Stage | Check | Result |
|-------|-------|--------|
| 1 | `show ip bgp` / `show ip route` on R3 | ❌ `* i`, no best path, no `B` route |
| 2 | `ping 2.1.1.1` | ❌ 0/5 → next hop unreachable |
| 3 | Static route on R3 | 🟡 Manual workaround |
| 4 | `next-hop-self` on R2 | 🔧 Fix applied |
| 5 | `show ip bgp` on R3 | ✅ `*>i`, next hop `3.1.1.1` |
| 6 | `show ip route` + pings | ✅ `B 192.168.1.0/24 [200/0]`, pings 5/5 |

---

## 🛠️ Fix Options Compared

| Option | How | Pros | Cons |
|--------|-----|------|------|
| **`next-hop-self`** ⭐ | On the AS border router: `neighbor <ibgp-peer> next-hop-self` | Simple, scalable, standard practice | Must be set on every border router/peer |
| **Static route** | `ip route 2.1.1.0 255.255.255.0 3.1.1.1` on each IBGP router | Quick for a lab | Manual, no failover, doesn't scale |
| **Advertise the external link in the IGP** | Add `2.1.1.0/24` to OSPF/EIGRP (usually as passive) | Dynamic | Leaks external link into the IGP |
| **Advertise the link in BGP** | `network 2.1.1.0 mask 255.255.255.0` | Works | Pollutes the BGP table |

---

## 🧾 Command Cheat Sheet

| Purpose | Command |
|---------|---------|
| Start BGP | `router bgp <asn>` |
| Fix IBGP next hop | `neighbor <ip> next-hop-self` |
| Keep original next hop | `neighbor <ip> next-hop-unchanged` |
| BGP table | `show ip bgp` |
| One prefix in detail | `show ip bgp 192.168.1.0` |
| Neighbor summary | `show ip bgp summary` |
| BGP routes in RIB | `show ip route bgp` |
| Test next hop | `ping <next-hop-ip>` |
| Refresh policy | `clear ip bgp <ip> soft` |
| Save | `write memory` |

---

## 🧠 Key Takeaways

1. 🎯 **NEXT_HOP is a mandatory BGP attribute** — a path is only usable if the next hop is reachable.
2. 🚫 **IBGP does not change the next hop** of routes learned from EBGP — R3 kept `2.1.1.1`.
3. 🔤 `* i` **without `>`** = valid, internal, but **not selected as best** — check next-hop reachability first.
4. 🔍 **Diagnosis recipe:** `show ip bgp` → find the next hop → `ping` it → `show ip route` for it.
5. 🔧 `neighbor <ip> next-hop-self` on the **AS border router** rewrites the next hop to the router's own address.
6. 📈 After the fix, **only NEXT_HOP changed** — AS_PATH `10`, LOCAL_PREF `100`, MED `0` and Weight `0` stayed the same.
7. 📏 IBGP route in the RIB: `B … [200/0]` — **AD 200**.
8. 🧱 Static routes can patch the problem, but `next-hop-self` is the scalable, standard design.
9. 🔢 **BGP table version** increases every time the table changes (1 → 2 → 6 in this lab).
10. 🧩 BGP chooses paths with **attributes** (Weight, Local Pref, AS-Path, Origin, MED…) — not a single metric.

---

## 🩺 Troubleshooting Checklist

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Prefix in BGP table with no `>` | Next hop not reachable | `ping` the next hop; use `next-hop-self` or provide a route |
| IBGP prefix missing from `show ip route` | Same as above | Same |
| `r` flag (RIB-failure) | A route with better AD exists | Check ADs (`show ip bgp rib-failure`) |
| Next hop is an external IP inside the AS | EBGP → IBGP keeps the next hop | `next-hop-self` on the border router |
| Session up but no prefixes | Missing `network` statement / filter | `show ip bgp neighbors <ip> advertised-routes` |
| Pings to the prefix fail after BGP is fixed | Return path missing | Check the route back to the source network |

---

## 💡 Ideas to Extend This Lab

- 🔁 Peer IBGP over **loopbacks** with `update-source Loopback0` and an IGP underlay
- 🔬 Use `show ip bgp 192.168.1.0` to read the full attribute list
- 🎛️ Change **Local Preference** or **Weight** on R3 and observe best-path changes
- ➕ Prepend the **AS-Path** from AS 10 to influence path selection
- 🧪 Bring **R4** into the verification and compare its table with R3
- 🧭 Replace the static workaround with `2.1.1.0/24` in the IGP and compare the result

---

## 🧰 Skills Demonstrated

`BGP` · `EBGP` · `IBGP` · `BGP Path Attributes` · `NEXT_HOP` · `next-hop-self` · `Best-Path Selection` · `Administrative Distance` · `Routing Table Analysis` · `Cisco IOS` · `GNS3` · `Network Troubleshooting` · `Network Documentation`

---

## 📸 Screenshots

**R3 IP BGP IP route**

![R3 IP BGP IP route](images/01-r3-ip-bgp-ip-route.png)

**R3 IP BGP ping**

![R3 IP BGP ping](images/02-r3-ip-bgp-ping.png)

**R2 configuration**

![R2 configuration](images/03-r2-configuration.png)

**R3 IP BGP**

![R3 IP BGP](images/04-r3-ip-bgp.png)

**R3 ping**

![R3 ping](images/05-r3-ping.png)

**R3 IP route IP BGP**

![R3 IP route IP BGP](images/06-r3-ip-route-ip-bgp.png)

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer
📍 Lower Dir, KPK, Pakistan

![CCNA](https://img.shields.io/badge/CCNA-Certified-blue?style=flat-square&logo=cisco)
![NOC](https://img.shields.io/badge/NOC-Engineer-orange?style=flat-square)

⭐ If this lab helped you, give the repo a star!

</div>

---

<div align="center">

**#BGP #BGPAttributes #NextHop #IBGP #EBGP #CCNA #CCNP #Cisco #GNS3 #Networking #NetworkEngineer #NOC**

</div>
