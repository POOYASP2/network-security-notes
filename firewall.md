# Firewalls — Full Study Note

_Network and Cloud Security. Simple words, ready to memorize._

---

## 0. How the professor asks (read this first)

He uses the same question shapes again and again. Learn the shape, not just the words.

- **"What is X? Why is it important?"** → give 1 clear definition + 2–3 reasons.
- **"Describe the characteristics and types of X."** → define X, then list each type with one thing that makes it different.
- **"What is the difference between X and Y?"** → define both + 2–3 points of difference.
- **"What can a firewall NOT do?" / "issues and limits of X"** → a memorized list.
- **One bold word, 4–5 points** (like _Skewed channel_, _Hyperjacking_) → 2–3 sentences + one example.
- **The 8-point exercise** → write firewall rules. You must _do_ it, not memorize it.

**Big tip:** always have an **example** ready. He loves examples.

---

## 1. What is a Firewall?

A **firewall** is a security tool that sits between two networks (for example your local network and the Internet). It **lets good traffic pass and blocks bad traffic**, based on a set of rules.

Two short definitions to remember:

- It **blocks unauthorized access but allows wanted communication**.
- It **controls the flow of traffic between networks** that have different security levels.

The name comes from a real **fire door**: it stops the fire (the attack) from moving from one room (subnet) to another.

**Key ideas:**

- It is a **single choke point** — one door that all traffic must pass through.
- It makes **zone borders** — it splits the network into areas with different security levels.
- A firewall is **not one box** today. It is a system of parts (firewall + IDS + IPS, etc.).

⚠️ **Very important line (he stresses this):**

> If the firewall is **not the only way in and out**, it **cannot** keep the network safe.
> So you must **physically block all other paths** into the network.

A firewall **does not protect the data itself**. It only **blocks unauthorized actions**. Example: a user inside tries to send secret data outside; if the firewall does not block it, you have a problem.

---

## 2. Main Design Goals (3)

> _Question type: list / "what are the goals of a firewall?"_

1. **Only authorized traffic passes** (as defined by the local security policy).
2. The **policy decides** what traffic is allowed (it does access control on traffic).
3. The **firewall itself must be secure** — it must use a secure OS and only dedicated parts (never shared).

---

## 3. What a Firewall Can and Can't Do

> _Asked directly: "What threats can a firewall alone NOT prevent?" (6 points). Memorize the "can't" list._

### Can do

- Make a **single choke point** to keep bad users out.
- Block **risky services** from entering or leaving.
- Protect against some **IP spoofing and routing attacks**.
- Give a place to **monitor** security events.
- Control traffic between **"zones of trust"**.
- Be the platform for a **VPN**.

### CAN'T do (memorize this — it is a full question)

- Protect against **internal threats** (attacks from inside).
- Protect against connections that **go around it** (bypass).
- Protect against **brand-new threats**.
- Protect against **viruses and worms**.
- **Set itself up** correctly (someone must configure it well).

### Side effects

- It **breaks the end-to-end model** (it is a middle device).
- It can give a **false feeling of perfect safety**.
- It can be **annoying** for users.

---

## 4. Types of Control (4)

A firewall can control traffic in 4 ways:

- **Service / Application control** — which services can be used (in or out). Direction matters here.
- **Direction control** — in which direction a service request can go.
- **User control** — based on _who_ the user is. ⚠️ Often **not possible at Layer 2 or Layer 3**.
- **Behavior control** — how a service is used.

---

## 5. Access Control List (ACL) and Resolution Strategies

> _Asked 2×: "What happens if more than one rule is triggered? Link to Policy Anomalies?" (6 points)._

A firewall **policy** = a list of **rules** + a **default action** + a **resolution strategy**.

A rule is: **r = (C, a)** → a set of conditions **C** and one action **a** (allow or deny).

- **Default action** = what to do if no rule matches.
- **Resolution strategy** = needed only when **more than one rule matches** the same packet.

### Three list styles

| Style               | Rules             | Default           | Security      | Anomalies?  |
| ------------------- | ----------------- | ----------------- | ------------- | ----------- |
| **Denylist**        | all _deny_        | allow             | lower (easy)  | almost none |
| **Allowlist**       | all _allow_       | deny              | higher (hard) | almost none |
| **General (mixed)** | allow **or** deny | allow **or** deny | flexible      | **common**  |

- **Denylist:** "What is not forbidden is allowed." Easy to manage, weaker.
- **Allowlist:** "What is not allowed is forbidden." Strong, harder to manage.
- **General:** most common. Each rule has a **unique priority**, so you **need a resolution strategy**. This is where anomalies appear.

➡️ **The link he wants:** only the **General** list needs a resolution strategy, and only the General list has anomalies — because the other two never repeat or conflict.

### Six Resolution Strategies (memorize all six)

| Short    | Name                            | Meaning                                         |
| -------- | ------------------------------- | ----------------------------------------------- |
| **FMR**  | First Matching Rule             | use the **first** matching rule (order matters) |
| **LMR**  | Last Matching Rule              | use the **last** matching rule                  |
| **ATP**  | Allow Takes Precedence          | if conflict, **allow** wins                     |
| **DTP**  | Deny Takes Precedence           | if conflict, **deny** wins (stricter)           |
| **MSTP** | Most Specific Takes Precedence  | the **most specific** rule wins                 |
| **LSTP** | Least Specific Takes Precedence | the **least specific** rule wins                |

---

## 6. Firewall Types (very important section)

> _Mold B questions: "characteristics and types of filtering / proxy / stateful firewalls."_

Firewalls differ by **what they control** (filtering, stateful, proxy) and **what extra services** they give (NAT, UTM, VPN encryption).

### 6.1 Filtering Firewalls (filter at different layers)

#### Packet Filter (Layer 3 + a bit of Layer 4)

- Filters on: **source/destination IP, source/destination port, protocol type**.
- ✅ Simple, **fast, cheap, scalable, transparent** to users.
- ❌ **Cannot** check application data (no URL/URI). **No user authentication.** Hard to configure.
- ❌ Weak against: **spoofing**, **fragmentation** attacks, **source routing**.
- _Countermeasures:_ drop packets with an internal source IP coming from outside; drop bad fragments.

#### Ethernet Firewall (Layer 2)

- Like packet filter, but **simpler** (Ethernet is simpler than IP).
- Filters by **MAC address** (MAC spoofing still possible) or **VLAN tag**.
- Tool example: **`ebtables`**. It can also filter L3 protocols like IPv4.

#### Application Firewall (Layer 7)

- Controls the **input/output or system calls** of an app.
- Can block specific actions. Examples from the slides:
  - Block the FTP **`put`** command (stops writing files to the FTP server).
  - Block an **email attachment** type (like an executable file).
  - Detect **IM (instant messaging) hidden over port 80** (port 80 is normally HTTP).
  - Allow/deny pages with **active content** (Java, ActiveX), or with **bad CA certificates** (revoked/compromised).
- Best example: **WAF (Web Application Firewall)** → filters HTTP traffic, blocks **XSS** and **SQL Injection**.
- ❌ Slower than L3, ✅ but stops more attacks.

#### Deep Packet Inspection (DPI)

- Looks **inside the payload** to find malware, stop data leaks, enforce content policy.
- ❌ **Does not work if the payload is encrypted.**
- _Trick:_ a company can encrypt only at its **border**, so the **internal DPI** can still inspect.

**Summary of layers:**

- **Layer 3 = packet filter** → IP header + some TCP. Cannot read app data.
- **Layer 5/7 = DPI** → can read app data, but slower.

### 6.2 Stateful Firewalls

> _Asked: "main features of a Stateful firewall + a config example."_

- A normal packet filter decides **packet by packet** (no memory).
- A **stateful firewall** keeps the **state of the connection** and decides using the **history**.
- It tracks: **TCP sequence numbers**, or the tuple **`<src addr, src port, dst addr, dst port>`** for UDP.

**How it works when a packet arrives:**

1. If the packet **belongs to an existing connection** → **allow**.
2. If it is a **SYN** packet → allow and **add a new entry** to the state table.
3. If neither → **drop** it (then the stateless firewall checks it and makes the final decision).

➡️ Main difference: decisions are based on the **history (state)** of the connection, not single packets.
ℹ️ Note: inside a stateful firewall there are also **stateless rules**. Stateful rules are checked **first**.

### 6.3 Proxy Firewalls

> _"Proxy capability" is a repeated 6-point question. Know this well._

A **proxy** is a server that acts as a **middle-man** between client and server. The client talks to the proxy, the proxy talks to the real server.

- ➡️ The proxy **breaks the client-server model** because it is **not transparent** to users.
- It can do **user authentication** (not required) and gives **extra protection** for servers.

**Two locations:**

- **Open proxy:** on the **Internet**, not in your network, managed by **someone else**.
- **Reverse proxy:** **inside your network**. Gives **load balancing, caching, security (isolation), SSL/encryption acceleration**.

**Three levels of proxy:**

| Proxy                               | Layer                  | Key point                                                                                                               |
| ----------------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Circuit-Level Gateway**           | L4                     | **transparent**; blocks direct TCP/UDP; stops handshake & fragmentation attacks. Example: **SOCKS** (runs on port 1080) |
| **Application-Level Gateway (ALG)** | L5/7 (can also see L4) | relays app traffic; only apps with proxy code are supported; more secure than packet filter                             |
| **Application Firewall**            | L5/7 only              | works only at app layer                                                                                                 |

**Application-Level Gateway — good and bad:**

- ✅ More secure than packet filters; can do **user authentication**, deep HTTP filtering, **caching**, **logging**.
- ❌ Big **overhead** (two connections joined in the middle); needs a **separate gateway for each app**; **not transparent** (needs client changes).

---

## 7. Firewalling Solutions and Architectures

### 7.1 Categories (opposites)

- **Open source vs Proprietary** — open source has fewer features but a secure base; widely used.
- **Hardware vs Software:**
  - Hardware = **faster, more robust** against malware, but **more expensive**.
  - Software = **cheaper**, but **slower** and **can be infected** (runs on a device).
- **Host vs Appliance vs Virtual:**
  - **Host** = software firewall on one device (one endpoint).
  - **Appliance** = a separate hardware device that protects a whole network.
  - **Virtual** = runs in the **cloud**; good for public cloud where an appliance is hard to put.

### 7.2 Architectures (4) — ⚠️ only one gives a DMZ

1. **Packet filter architecture**
2. **Dual-homed gateway architecture**
3. **Screened host architecture**
4. **Screened subnet architecture** → ✅ **the only one with a DMZ**

**DMZ** = a small "middle" network between inside and outside. It lets outside users reach some public info, while still protecting the inside network from attacks.

---

## 8. Firewall Policy Anomalies (Al-Shaer / Valenza Classification)

> _Repeated 6-point question. Learn this tree by heart. The slides show two named versions — **Al-Shaer** and **Valenza** — but the types are the same._

An **anomaly** happens when **two or more rules match the same traffic**, and the result changes depending on the order.

**Top split:**

- **Inter-Policy** → between rules of **different** firewalls.
- **Intra-Policy** → between rules of the **same** firewall.

**Intra-Policy has:**

- **Error** → an action or syntax is **not supported**. Easy to find and fix.
- **Conflict Anomalies** (3)
- **Sub-Optimization Anomalies** (4)

### Sub-Optimization Anomalies (4) — _same/redundant action, just wasteful_

- **Irrelevance** → the rule never matches any real packet (wrong subnet). Remove it → faster, same behavior.
- **Duplication** → two rules match the same packets and do the **same action**. Remove the lower-priority one.
- **Shadowing Redundancy** → rule `ry` is hidden by `rx`: **same action**, `rx` has higher priority, same packets. `ry` never runs → remove/change it.
- **Unnecessary** → `rx` is not needed if: same action as `ry`, same traffic, no opposite rule in between, and `rx` has higher priority. Remove `rx`.

### Conflict Anomalies (3) — _different (opposite) actions_

- **Contradiction** → same packets, **different actions**. Admin must choose which rule to drop.
- **Shadowing Conflict** → like Shadowing Redundancy, **but the actions are opposite**. Cannot auto-remove; admin decides.
- **Correlation** → two rules with **different actions**; some packets match both, some match only one. Admin must decide.

⭐ **Classic trap:** **Shadowing Redundancy vs Shadowing Conflict**

- Same situation, **only the action differs**.
- **Redundancy** = same action → can be **auto-removed**.
- **Conflict** = opposite action → **admin must choose**.

---

## 9. The 8-Point Exercise: Writing Firewall Rules

> _Appears 3×. Same case each time. You must practice writing the rules._

**Rule format:**

```
<priority>, <IP_Src>, <IP_Dst>, <Port_Src>, <Port_Dst>, <Proto>, <Action>
```

plus a stated **default action**.

### Method (step by step)

1. **Anchor on "what is not allowed must be blocked"** → use a **General list** with **`default: deny`** (or an explicit deny rule at the bottom).
2. Turn each policy line into the **fewest allow rules** possible.
3. Remember traffic is **bidirectional**. Either write **both directions**, or say "I assume a **stateful** firewall" (then one direction is enough). **State your assumption.**
4. Handle **exceptions in brackets** carefully. Example: _"S1 and S2 can talk, but S1 must NOT reach App."_
   → Put a **higher-priority DENY (S1 → App:80)** **above** the broader allow (S1 ↔ S2).
   → Rule: an exception = a **deny rule with higher priority** than the allow it cuts into.
5. Put each rule on the **firewall closest** to where it can be enforced (PF on the node, the FW nearest the server, etc.). This **minimizes** the number of rules.
6. **Say your resolution strategy.** **FMR** is the easiest to reason about.

### Common traps

- **Rule count** — he says "minimize", so use **subnet wildcards** and don't repeat directions you don't need.
- **Direction** — don't forget the return traffic.
- **Exceptions** — always higher priority than the allow they limit.

---

## 10. One-Page Memory Sheet

**Definition:** blocks bad traffic, allows good traffic; single choke point; must be the only way in/out.

**3 design goals:** only authorized traffic / policy decides / firewall itself must be secure.

**Can't do (5):** internal threats, bypass connections, brand-new threats, viruses & worms, set itself up.

**4 controls:** service, direction, user (not at L2/L3), behavior.

**3 list styles:** denylist (deny rules, default allow), allowlist (allow rules, default deny), general (mixed → needs strategy → has anomalies).

**6 strategies:** FMR, LMR, ATP, DTP, MSTP, LSTP.

**Filtering types:** packet filter (L3), Ethernet (L2), application (L7 / WAF → XSS, SQLi), DPI (payload, fails if encrypted).

**Stateful:** decides by connection state (TCP seq / UDP tuple); existing conn → allow; SYN → allow + add entry; else → drop.

**Proxy:** middle-man, breaks client-server model, not transparent. Open vs Reverse. Levels: Circuit (L4, SOCKS), ALG (L5/7), App Firewall (L5/7).

**Architectures (4):** packet filter, dual-homed, screened host, **screened subnet = DMZ**.

**Anomalies:** Inter vs Intra. Intra = Error + Conflict(3: contradiction, shadowing conflict, correlation) + Sub-opt(4: irrelevance, duplication, shadowing redundancy, unnecessary). Trap: shadowing redundancy (same action, auto-remove) vs shadowing conflict (opposite action, admin decides).

**Exercise:** default deny → minimal allow rules → handle direction → exceptions get higher-priority deny → place rules near the source → state FMR.

---

### Examples to keep ready (he loves examples)

- **Application firewall:** block FTP `put`, block executable email attachments, catch IM over port 80, block Java/ActiveX.
- **WAF:** block XSS and SQL Injection.
- **Circuit-level gateway:** SOCKS (port 1080).
- **Ethernet firewall:** `ebtables`.
- **DPI fails:** when payload is encrypted → encrypt only at border.
- **DMZ:** public web server reachable from outside, inside network still protected.

---

## 11. Self-Test — Check Yourself

> **How to use:** read the question, say or write the answer **out loud / on paper first**, then open the answer to check. If you get it wrong, go back to that section. Do this until you can answer all of them with the file closed.

### Round A — Quick recall (warm up)

**A1.** Give two short definitions of a firewall.

<details><summary>Answer</summary>(1) It blocks unauthorized access but allows wanted communication. (2) It controls the flow of traffic between networks with different security levels.</details>

**A2.** Why must the firewall be the only way in and out?

<details><summary>Answer</summary>If traffic can go around it, it cannot protect the network. So all other paths must be physically blocked.</details>

**A3.** What are the 3 main design goals?

<details><summary>Answer</summary>(1) Only authorized traffic passes. (2) The policy decides what is allowed. (3) The firewall itself must be secure (hardened OS, dedicated parts).</details>

**A4.** Does a firewall protect the data itself?

<details><summary>Answer</summary>No. It only blocks unauthorized actions/access. Example: it can block a user who tries to send secret data out.</details>

**A5.** Name the 4 types of control. Which one is often not possible at L2/L3?

<details><summary>Answer</summary>Service/Application, Direction, User, Behavior. **User control** is often not possible at L2/L3 (TCP/IP has no trace of the responsible user).</details>

### Round B — The "can't do" list (high value)

**B1.** List the 5 things a firewall CAN'T do.

<details><summary>Answer</summary>(1) Internal threats. (2) Connections that bypass it. (3) Completely new threats. (4) Viruses and worms. (5) Set itself up correctly.</details>

**B2.** Name 3 side effects / problems of firewalls.

<details><summary>Answer</summary>Breaks the end-to-end model; creates a false sense of perfect security; increases inconvenience for users.</details>

### Round C — Lists and strategies

**C1.** Describe the 3 ACL styles (rule action + default + anomalies).

<details><summary>Answer</summary>**Denylist:** rules deny, default allow, almost no anomalies. **Allowlist:** rules allow, default deny, almost no anomalies. **General:** mixed rules + mixed default, unique priorities, anomalies common.</details>

**C2.** Which list needs a resolution strategy, and why? (this is the anomaly link)

<details><summary>Answer</summary>Only the **General** list — because rules can overlap/conflict and have priorities. Deny/Allow lists never repeat or conflict, so no strategy and almost no anomalies.</details>

**C3.** Name all 6 resolution strategies (short forms).

<details><summary>Answer</summary>FMR (first match), LMR (last match), ATP (allow wins), DTP (deny wins), MSTP (most specific wins), LSTP (least specific wins).</details>

**C4.** A rule is r = (C, a). What are C and a?

<details><summary>Answer</summary>C = a set of conditions (single or range values matched against packet fields). a = one action: allow (forward) or deny (drop).</details>

### Round D — Firewall types (the heart of the exam)

**D1.** Packet filter: which layer, what fields, 2 pros, 2 cons?

<details><summary>Answer</summary>L3 (+ a bit L4). Fields: src/dst IP, src/dst port, protocol type. Pros: fast, cheap, scalable, transparent. Cons: no app data, no user auth, weak vs spoofing/fragmentation/source routing, hard to configure.</details>

**D2.** Name 3 attacks on packet filters and a countermeasure for each.

<details><summary>Answer</summary>**IP spoofing** → drop packets with an internal source IP arriving on an external interface. **Source routing** → drop all packets using the source-route option. **Tiny fragment** → require the first fragment to carry a minimum transport header; if rejected, drop the rest.</details>

**D3.** Ethernet firewall: which layer, filters by what, example tool?

<details><summary>Answer</summary>L2. Filters by MAC address or VLAN tag. Tool: `ebtables`. Simpler than packet filter because Ethernet is simpler than IP.</details>

**D4.** Application firewall: what does it control, give 2 example actions it can block.

<details><summary>Answer</summary>Controls app input/output or system calls (L7). Examples: block FTP `put`, block executable email attachments, catch IM over port 80, block Java/ActiveX. WAF blocks XSS and SQL injection.</details>

**D5.** Why can DPI fail, and what is the trick to fix it?

<details><summary>Answer</summary>It fails when the payload is encrypted (it can't read it). Trick: encrypt only at the company border so internal DPI can still inspect.</details>

**D6.** Stateful firewall: what does it track? Walk through the decision for an arriving packet.

<details><summary>Answer</summary>Tracks connection state — TCP sequence numbers, or UDP tuple `<saddr, sport, daddr, dport>`. Decision: belongs to existing connection → allow (save info); SYN packet → allow + create new state-table entry; otherwise → drop. State removed when connection ends.</details>

**D7.** What is the key difference between a packet filter and a stateful firewall?

<details><summary>Answer</summary>Packet filter decides per single packet (no memory). Stateful decides using the history/state of the whole connection.</details>

### Round E — Proxy (recurring question)

**E1.** What is a proxy and what model does it break?

<details><summary>Answer</summary>A middle-man server between client and server. It breaks the client-server model because it is not transparent. It can authenticate the client and protect the server.</details>

**E2.** Open proxy vs Reverse proxy?

<details><summary>Answer</summary>Open = on the Internet, outside your network, managed by someone else. Reverse = inside your network; gives load balancing, caching, security/isolation, SSL acceleration.</details>

**E3.** Give the 3 proxy levels with their layer.

<details><summary>Answer</summary>Circuit-Level Gateway (L4, transparent, SOCKS). Application-Level Gateway (L5/7, can also see L4). Application Firewall (L5/7 only).</details>

**E4.** Application-Level Gateway: 2 advantages, 2 disadvantages.

<details><summary>Answer</summary>Advantages: user-level authentication, smart app-specific filtering, caching, good logging, more secure than packet filter. Disadvantages: overhead (two spliced connections), one gateway per app, delay supporting new apps, needs client modifications, not transparent.</details>

**E5.** Circuit-Level Gateway: what does it protect against, and what's the example?

<details><summary>Answer</summary>It is a transparent proxy at L4; blocks direct TCP/UDP connections; protects against TCP handshake attacks and IP fragmentation. Example: SOCKS (port 1080).</details>

### Round F — Architectures and anomalies

**F1.** Name the 4 architectures. Which one allows a DMZ?

<details><summary>Answer</summary>Packet filter (screening router), dual-homed gateway, screened host, screened subnet. Only **screened subnet** allows a DMZ.</details>

**F2.** What is a DMZ in one sentence?

<details><summary>Answer</summary>A middle network between inside and outside that lets outside users reach some public info while still protecting the internal network.</details>

**F3.** Hardware vs software firewall — 2 differences.

<details><summary>Answer</summary>Hardware: faster, more robust, more expensive, smaller attack surface. Software: cheaper, slower, can be infected by malware on its device.</details>

**F4.** Define a policy anomaly.

<details><summary>Answer</summary>When two or more rules match the same traffic, and the result changes depending on the order of execution.</details>

**F5.** Draw/say the full anomaly tree.

<details><summary>Answer</summary>Inter-Policy (different firewalls) vs Intra-Policy (same firewall). Intra = Error + Conflict + Sub-optimization. Sub-optimization (4): Irrelevance, Duplication, Shadowing Redundancy, Unnecessary. Conflict (3): Contradiction, Shadowing Conflict, Correlation.</details>

**F6.** Difference between Shadowing Redundancy and Shadowing Conflict? (the trap)

<details><summary>Answer</summary>Same situation (ry hidden by higher-priority rx, same packets) — only the action differs. Redundancy = same action → can be auto-removed. Conflict = opposite action → admin must decide.</details>

**F7.** When is a rule "Unnecessary"? (4 conditions)

<details><summary>Answer</summary>(1) rx and ry same action. (2) rx has higher priority than ry. (3) all packets matched by rx are also matched by ry. (4) no rule rz in between with opposite action. Then rx can be removed.</details>

### Round G — The exercise (do it on paper)

**G1.** What default action do you use, and why?

<details><summary>Answer</summary>`default: deny` — because "what is not allowed must be blocked."</details>

**G2.** How do you handle "A and B can talk, but A must NOT reach service X"?

<details><summary>Answer</summary>Add a higher-priority DENY (A → X) above the broader allow (A ↔ B). An exception = a deny rule with higher priority than the allow it cuts into.</details>

**G3.** Two ways to handle return traffic, and what you must state.

<details><summary>Answer</summary>Either write both directions, or assume a stateful firewall (then one direction is enough). You must state which assumption you make.</details>

**G4.** How do you minimize the number of rules?

<details><summary>Answer</summary>Use subnet wildcards, don't repeat directions you don't need, and put each rule on the firewall closest to where it can be enforced.</details>

---

### Final readiness check ✅

You are ready for full marks when, **with this file closed**, you can:

- [ ] Write the 5 "can't do" items.
- [ ] Write all 6 resolution strategies.
- [ ] Explain the 3 ACL styles and which one has anomalies.
- [ ] Describe packet filter, stateful, and proxy with one key point each.
- [ ] Draw the full anomaly tree (3 conflict + 4 sub-optimization).
- [ ] Write the FW-rules exercise from scratch, twice, by hand.
