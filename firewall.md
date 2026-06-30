# Firewalls — Full Study Note

_Network and Cloud Security. Technical terms from the slides; simple connecting words. Checked against the professor's 125 slides._

---

## 0. How the professor asks (read this first)

He reuses the same question shapes. Learn the shape, not just the words.

- **"What is X? Why is it important?"** → 1 precise definition + 2–3 reasons.
- **"Describe the characteristics and types of X."** → define X, then list each type with one distinguishing property.
- **"What is the difference between X and Y?"** → define both + 2–3 points of difference.
- **"What can a firewall NOT do?" / "issues and limitations of X"** → a memorized list.
- **One bold term, 4–5 points** (e.g. _Shadowing anomaly_) → 2–3 sentences + one example.
- **The 8-point exercise** → write firewall rule sets. You must _do_ it, not memorize it.

**Tip:** always have a concrete **example** ready. He rewards examples.

---

## 1. What is a Firewall?

A **firewall** is a **security countermeasure** placed between two networks (e.g. the local network and the Internet) that **controls the flow of network traffic** and **blocks unauthorized access while permitting authorized communication**.

Definitions from the slides (know the idea, the citation is optional):

- **NIST SP 800-152:** a part of a system or network designed to **block unauthorized access while permitting outward communication**.
- **RFC 4949:** a device or program that **controls the flow of network traffic between networks or hosts that have different security postures**.
- **NIST SP 800-82 (ISA-62443):** an **inter-network connection device** that **forwards or rejects/drops packets**, used to **define zone borders**, with rules restricting **which ports are open**.

The name comes from a **fire door**: by segmenting the network into subnets, a firewall limits the damage that could spread from one subnet to another.

**Key properties:**

- It is a **single choke point** — all traffic must pass through it.
- It enforces **zone borders** — areas with different security levels and access control.
- Modern firewalls are **not a single device** but a system of components (filtering routers + proxy servers on bastion hosts, connected by a buffer zone / dedicated LAN).

⚠️ **Critical line (he stresses it):**

> If the firewall is **not the sole entry/exit point**, it **cannot guarantee** network security.
> So **all access to the local network must be physically blocked except via the firewall.**

A firewall **does not protect the data itself** — it **denies unauthorized access or actions**. Example: an internal user tries to send internal data to the outside; if the firewall does not block this, it is a security breach.

---

## 2. Main Design Goals (3)

> _List / "what are the design goals of a firewall?"_

1. **All traffic in both directions must pass through the firewall** — achieved by physically blocking every other path into the local network.
2. **Only authorized traffic** (as defined by the **local security policy**) is allowed to pass — the policy does **access control over traffic** (accept or deny).
3. The firewall itself must be **immune to penetration** — it runs on a **hardened system with a secured (trusted) operating system**.

---

## 3. What a Firewall Can and Can't Do

> _Asked directly: "What threats can a firewall alone NOT prevent?" (6 points). Memorize the "can't" list._

### Can do

- Defines a **single choke point** that keeps **unauthorized users** out of the protected network.
- **Prohibits potentially vulnerable services** from entering or leaving the network.
- Provides protection from **IP spoofing and routing attacks**.
- Provides a location for **monitoring security-related events**.
- Controls traffic between **"zones of trust"** (separate local networks).
- Serves as a platform for **VPNs**.

### CAN'T do (memorize — this is a full question)

- Protect against **internal threats**.
- Protect against **connections that bypass it**.
- Protect against **completely new threats**.
- Protect against **viruses and worms**.
- **Set itself up** correctly.

### Problems with firewalls

- **Interferes with the end-to-end communication model** (it is an intermediate device).
- Creates a **false sense of "perfect security"**.
- **Increases inconvenience** for users.

---

## 4. Types of Control (4)

A firewall can perform 4 types of control:

- **Service / Application control** — which Internet services can be accessed, inbound or outbound (directionality matters).
- **Direction control** — the direction in which a particular service request may be initiated and allowed to flow.
- **User control** (partial) — controls access according to **which user** requests the service. ⚠️ Often impossible at **L2/L3**: in TCP/IP there is **no trace of the user** responsible for generating a packet.
- **Behavior control** — controls **how** particular services are used.

---

## 5. Firewall Policy and Access Control Lists

> _Asked 2×: "What happens if more than one rule is triggered? Relation to Policy Anomalies?" (6 points)._

A **firewall policy** dictates how the firewall handles traffic for specific IP addresses/ranges, protocols, applications, and content types. It is composed of:

- an **(ordered) set of rules**,
- a **default action**,
- a **resolution strategy**.

**N.B.** each **interface** of the firewall has its own configured policy (ingress interface and egress interface).

**A firewall rule** (RFC 3198): **r = (C, a)** — a set of **conditions C** and one **action a**.

- A condition can be a single value or a **range of values** for a packet-header field.
- The action is **allow** (forward the packet) or **deny** (discard the packet).
- A packet matches a rule if its header satisfies **all** the conditions.

- **Default action** = the action applied if the packet does **not** match any rule (behaves like a `switch` default).
- **Resolution strategy** = which rule's action applies if **more than one rule matches** the packet.

### Type of Access Control List (Authorization Listing)

| Type          | Rule actions      | Default action    | Security | Management | Anomalies   |
| ------------- | ----------------- | ----------------- | -------- | ---------- | ----------- |
| **Denylist**  | all **deny**      | **allow**         | lower    | easier     | almost none |
| **Allowlist** | all **allow**     | **deny**          | higher   | harder     | almost none |
| **General**   | allow **or** deny | allow **or** deny | flexible | —          | **common**  |

- **Denylist:** _"All that is not explicitly forbidden is permitted."_ Lower security, easier to manage.
- **Allowlist:** _"All that is not explicitly permitted is forbidden."_ Higher security, harder to manage.
- **General:** the **most common** configuration. All actions can be allow or deny, the default can be allow or deny, and **each rule has a unique priority order** → a **resolution strategy is required**. _"In this configuration mode, it is common to make anomalies among rules."_

➡️ **The link he wants:** only the **General** list needs a resolution strategy, and **only the General list has anomalies** — because the denylist and allowlist never repeat or contradict rules.

### Six Resolution Strategies (memorize all six)

| Short    | Name                            | Meaning                                                                 |
| -------- | ------------------------------- | ----------------------------------------------------------------------- |
| **FMR**  | First Matching Rule             | selects the action of the **first** applicable rule in the ordered list |
| **LMR**  | Last Matching Rule              | selects the action of the **last** applicable rule                      |
| **ATP**  | Allow Takes Precedence          | on contradicting actions, enforce the **allow** rule                    |
| **DTP**  | Deny Takes Precedence           | on contradicting actions, enforce the **deny** rule (restrictive)       |
| **MSTP** | Most Specific Takes Precedence  | the **most specific** rule takes precedence                             |
| **LSTP** | Least Specific Takes Precedence | the **least specific** rule takes precedence                            |

---

## 6. Firewall Types

> _Mold B questions: "characteristics and types of filtering / proxy / stateful firewalls."_

**Firewall capabilities** — main: **filtering, state, proxy**. Other: **encryption/decryption (for VPN), NAT, Unified Threat Management (UTM)**.

### 6.1 Filtering Firewalls (filter at different layers)

#### Packet Filter (Layer 3, with some Layer 4)

- Filtering rules based on the **IP packet header**: **source IP, destination IP, protocol type (TCP/UDP/ICMP), source port number, destination port number**.
- ✅ Does not examine upper-layer data → **simple, very fast, good scalability, transparent to users**.
- ❌ **Complex to configure**; does **not support advanced user authentication**; **cannot prevent application-specific attacks**; **limited logging**.
- ❌ Vulnerable to attacks exploiting the **TCP/IP specification and stack**, and to **improper configuration**.

**Attacks on packet filters + countermeasures (he lists these):**

- **IP address spoofing** — packets sent from outside with an **internal source IP**. _Countermeasure:_ discard packets with an **internal source address arriving on an external interface** (often done at the external router).
- **Source routing attacks** — the source specifies the route to bypass security checks. _Countermeasure:_ **discard all packets that use the source-route option**.
- **Tiny fragment attacks** — IP fragmentation forces the TCP header into a separate fragment. _Countermeasure:_ enforce that the **first fragment contains a minimum amount of the transport header**; if rejected, discard subsequent fragments.

#### Ethernet Firewall (Layer 2)

- Maintains rule tables (in the Linux kernel) that **inspect Ethernet frames**. Analogous to the packet filter but **less complex** (Ethernet is simpler than IP).
- Filtering by **MAC address** (MAC spoofing still possible) or **VLAN tagging**.
- Tool example: **`ebtables`**; can also filter L3 protocols (IPv4) and ARP fields.

#### Application Firewall (Layer 7)

- Controls the **input/output or system calls** of an application or service.
- Examples from the slides:
  - Detect a forbidden **email attachment type** (e.g. an executable file).
  - Detect **instant messaging (IM) tunneled over port 80** (normally HTTP).
  - Block the **FTP `put`** command (writing files to the FTP server).
  - Allow/deny pages with **active content** (Java, ActiveX), or with SSL certificates signed by a **compromised/revoked CA**.
- Best example: **Web Application Firewall (WAF)** → monitors, filters, and blocks **HTTP** traffic; rules cover common web attacks such as **Cross-site Scripting (XSS)** and **SQL Injection**.
- ❌ Slower than L3 firewalls, ✅ but prevents a greater number of attacks (more sophisticated controls).

#### Deep Packet Inspection (DPI)

- Inspects (and can interoperate with) the **packet payloads**. Capabilities: **blocking malware, stopping data leaks, content policy enforcement**.
- ❌ **Cannot inspect an encrypted payload.** _Workaround:_ encrypt only at the company **border**, so an **internal DPI** can still inspect the traffic.

**Layer summary:** L3 = packet filter (IP header + some TCP, no application data). L5/7 = DPI (inspects application data, but slower).

### 6.2 Stateful Firewalls

> _Asked: "main features of a Stateful firewall + a configuration example."_

- A traditional packet filter makes decisions on an **individual packet basis**, with no **higher-layer context**.
- A **stateful firewall** keeps the **connection state** and filters based on it:
  - **TCP** → tracked with **sequence numbers**.
  - **UDP** → tracked with the tuple `<saddr, sport, daddr, dport>`.
- Connection states are stored in a **state table** (TCP/UDP, established or not).

**Decision when a packet arrives** (ingress or egress):

1. If it **belongs to an existing connection** in the state table → **allow** (and save info, e.g. TCP sequence number).
2. If it is a **SYN** packet → **create a new entry** in the state table.
3. If it is **neither** → **discard** it (then it may be analyzed by the stateless rules for a final decision).
4. When the connection ends, its state is **removed** from the table.

➡️ Key difference: decisions are based on the **connection history (state)**, not on individual packets.
ℹ️ A firewall can have **stateful and stateless rules**; the **stateful rules are searched first**.

_Config example (iptables, conntrack):_ a `NEW` rule on port 22 saves state; an `ESTABLISHED,RELATED` rule allows the follow-up packets of that connection.

### 6.3 Proxy Firewalls

> _"Proxy capability" is a recurring 6-point question (Mold B)._

A **proxy server** is an **intermediary** between a client requesting a resource and the server providing it. The client sends the request to the proxy, which **evaluates it and performs the required network transactions**.

- ➡️ The proxy **breaks the client-server model** — it is **not transparent to the client**.
- It gives **more protection for the server** and **may authenticate the client** (not mandatory).

**Two locations:**

- **Open proxy:** a proxy on the **Internet**, outside the local network, typically managed by a third party.
- **Reverse proxy:** a proxy **inside the local network**, used for **SSL/encryption acceleration, load balancing, caching, security (isolation)**.

**Three proxy levels:**

| Proxy                               | Layer                      | Key point                                                                                                                                                               |
| ----------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Circuit-Level Gateway**           | L4                         | **transparent proxy**; breaks/blocks the direct TCP/UDP connection; protects against **TCP handshake attacks** and **IP fragmentation**. Example: **SOCKS** (port 1080) |
| **Application-Level Gateway (ALG)** | L5/7 (can also inspect L4) | relays application-level traffic; only applications with proxy code are supported                                                                                       |
| **Application Firewall**            | L5/7 only                  | operates only at the application layer                                                                                                                                  |

**Application-Level Gateway (= application proxy):**

- It **relays application-level traffic**; the source contacts the gateway, which (after a valid user ID/authentication) **relays TCP segments** between the two endpoints. If the gateway has **no proxy code** for an application, that service is **not supported**.
- ✅ **Advantages:** more secure than packet filters; **user-level authentication**; **intelligent (application-specific) filtering**; can be **combined with caching**; **good logging/auditing**.
- ❌ **Disadvantages:** **processing overhead** (two spliced connections, gateway at the splice point, examines all traffic both directions); **a separate proxy per service**; **delay in supporting new applications**; **heavy on resources**; **requires client modifications** (not transparent).

**Circuit-Level Gateway:** a **transparent** generic proxy that **breaks the TCP/UDP connection** to the server. Protects against **TCP handshake attacks** and **IP fragmentation**. Example: **SOCKS** (server on port 1080).

---

## 7. Firewalling Solutions and Architectures

### 7.1 Categories (compared as opposites)

- **Open source vs proprietary** — open-source firewalls have a **secure foundation** but **fewer features**.
- **Hardware vs software:**
  - **Hardware** = specialized separate device; **more features, faster, more robust**, but **more expensive** and harder to configure; smaller attack surface.
  - **Software** = a program/service on a device; **cheaper**, but **slower** and **can be compromised by malware** on that device.
- **Host vs appliance vs virtual:**
  - **Host-based** = software firewall protecting a **single endpoint**; **topology-independent** and **extensible** (new servers add their own firewall, no network change); **application-centric** (open a port only when the application needs it).
  - **Appliance** = a separate hardware device protecting an **entire network**.
  - **Virtual** = runs **in the cloud**; designed for settings like **public cloud** where an appliance firewall would be hard or impossible to deploy.

### 7.2 Architectures (4) — ⚠️ only one provides a DMZ

1. **Screening router** (typical **packet filter**)
2. **Dual-homed gateway** (dual-homed host)
3. **Screened host** gateway
4. **Screened subnet** → ✅ **the only configuration that provides a DMZ**

**DMZ** = a **perimeter network segment**, logically **between the internal and external networks**. Its purpose is to **enforce the internal network's information-assurance policy for external exchange** and to give **untrusted external sources restricted access to releasable information** while **shielding the internal network from external attacks**.

---

## 8. Firewall Policy Anomalies (Al-Shaer / Valenza Classification)

> _Repeated 6-point question. Learn this tree by heart. The slides name two versions — Al-Shaer and Valenza — with the same types._

**Definition:** a **policy rules anomaly** occurs when **two or more rules are satisfied simultaneously** (they match the same traffic). The **combined actions may produce different results depending on the order of execution**.

**Top split:**

- **Inter-Policy** → among rules of **different** firewalls.
- **Intra-Policy** → among rules of the **same** firewall. Contains:
  - **Error** → enforcing the action fails (action or syntax **not supported** by the device). **Simple to detect and solve.**
  - **Conflict Anomalies** (3)
  - **Sub-Optimization Anomalies** (4)

### Sub-Optimization Anomalies (4) — _same/redundant action; the rule set is wasteful_

- **Irrelevance** → the rule **does not match any packet** that could reach the firewall (source or destination address outside the protected subnet). Removing it **improves performance** without changing behavior.
- **Duplication** → `rx` and `ry` **match the same packets and specify the same action**. Remove the one with **lower priority**.
- **Shadowing Redundancy** → `ry` is **shadowed** by `rx` when: (1) **same action**, (2) **rx has higher priority**, (3) all packets matched by `ry` are also matched by `rx`. `ry` is never applied → it can be **removed/modified**.
- **Unnecessary** → `rx` is unnecessary w.r.t. `ry` when: (1) **same action**, (2) **rx has higher priority**, (3) all packets matched by `rx` are also matched by `ry`, (4) there is **no rule rz** with **opposite action** and a priority **between** rx and ry. → `rx` can be **removed**.

### Conflict Anomalies (3) — _different (opposite) actions_

- **Contradiction** → `rx` and `ry` **match the same packets but specify different actions**. **No automatic removal** — the administrator decides which rule to remove.
- **Shadowing Conflict** → same as Shadowing Redundancy (ry shadowed by higher-priority rx, same packets) **but the actions are opposite**. `ry` is never applied; **no automatic removal** — the administrator decides.
- **Correlation** → `rx` and `ry` **specify different actions**; some packets match **both**, but others match **only rx** or **only ry**. **No automatic removal** — the administrator evaluates and decides.

⭐ **Classic trap — Shadowing Redundancy vs Shadowing Conflict:**

- Same situation (`ry` shadowed by higher-priority `rx`, same packets) — **only the action differs**.
- **Redundancy** = **same action** → can be **automatically removed**.
- **Conflict** = **opposite action** → **administrator must decide**.

---

## 9. The 8-Point Exercise: Writing Firewall Rule Sets

> _Appears 3×. Same use case each time. You must practice writing the rule sets._

**Rule structure:**

```
<priority>, <IP_Src>, <IP_Dst>, <Port_Src>, <Port_Dst>, <Proto>, <Action>
```

plus a stated **default action**.

### Method (step by step)

1. **Anchor on "what is not explicitly allowed must be blocked"** → configure a **General list** with **`default: deny`** (or an explicit deny rule at the bottom).
2. Translate each policy requirement into the **minimum** number of **allow** rules.
3. Traffic is **bidirectional** — either write **both directions**, or state you assume a **stateful** firewall (then one direction suffices). **State your assumption.**
4. Handle **exceptions** carefully. Example: _"S1 and S2 may interact, but S1 must NOT reach App."_
   → Place a **higher-priority DENY (S1 → App:80)** **above** the broader allow (S1 ↔ S2).
   → Rule: an exception = a **deny rule with higher priority** than the allow it carves out of.
5. Place each rule on the **firewall closest** to where it can be enforced (PF on the node, the FW nearest the server). This **minimizes** the total number of rules.
6. **State your resolution strategy.** **FMR** is the simplest to reason about.

### Common traps

- **Rule count** — he says "minimize," so use **subnet wildcards** and don't repeat unneeded directions.
- **Direction** — don't forget return traffic.
- **Exceptions** — always **higher priority** than the allow they restrict.

---

## 10. One-Page Memory Sheet

**Definition:** security countermeasure / inter-network device; **blocks unauthorized access, permits authorized communication**; single choke point; must be the sole entry/exit point.

**3 design goals:** all traffic passes through it / only authorized traffic (local security policy) / firewall immune to penetration (hardened OS).

**Can't do (5):** internal threats, connections that bypass it, completely new threats, viruses & worms, set itself up.

**4 controls:** service/application, direction, user (not at L2/L3), behavior.

**Policy = ordered rules + default action + resolution strategy.** Rule r = (C, a), action ∈ {allow, deny}.

**3 ACL types:** denylist (deny rules, default allow — "not forbidden is permitted"), allowlist (allow rules, default deny — "not permitted is forbidden"), general (mixed → unique priorities → resolution strategy → anomalies).

**6 strategies:** FMR, LMR, ATP, DTP, MSTP, LSTP.

**Filtering types:** packet filter (L3, IP header + ports), Ethernet (L2, MAC/VLAN, `ebtables`), application (L7, WAF → XSS, SQLi), DPI (payload, fails on encryption).

**Packet-filter attacks:** IP spoofing, source routing, tiny fragment (with their countermeasures).

**Stateful:** filters on connection state (TCP sequence numbers / UDP tuple); existing connection → allow; SYN → new state entry; else → discard. Stateful rules searched before stateless.

**Proxy:** intermediary, breaks client-server model, not transparent. Open vs Reverse. Levels: Circuit-Level Gateway (L4, SOCKS), Application-Level Gateway (L5/7), Application Firewall (L5/7).

**Architectures (4):** screening router (packet filter), dual-homed gateway, screened host, **screened subnet = DMZ**.

**Anomalies:** Inter vs Intra. Intra = Error + Conflict(3: contradiction, shadowing conflict, correlation) + Sub-optimization(4: irrelevance, duplication, shadowing redundancy, unnecessary). Trap: shadowing redundancy (same action → auto-remove) vs shadowing conflict (opposite action → admin decides).

**Exercise:** default deny → minimal allow rules → handle direction → exceptions get higher-priority deny → place rules near the source → state FMR.

---

### Examples to keep ready (he rewards examples)

- **Application firewall:** block FTP `put`, block executable email attachments, detect IM over port 80, block Java/ActiveX.
- **WAF:** block XSS and SQL Injection.
- **Circuit-level gateway:** SOCKS (port 1080).
- **Ethernet firewall:** `ebtables`.
- **DPI limitation:** fails on encrypted payload → encrypt only at the border.
- **DMZ:** public web server reachable from outside, internal network still shielded.

---

## 11. Self-Test — Check Yourself

> **How to use:** read the question, answer **out loud / on paper first**, then reveal the answer. Wrong → reread that section. Repeat with the file closed.

### Round A — Definitions and design

**A1.** Give two slide definitions of a firewall.

<details><summary>Answer</summary>(1) NIST: a part of a system/network designed to block unauthorized access while permitting outward communication. (2) RFC 4949: a device/program that controls the flow of network traffic between networks/hosts with different security postures.</details>

**A2.** Why must the firewall be the sole entry/exit point?

<details><summary>Answer</summary>If traffic can bypass it, it cannot guarantee security. So all access to the local network must be physically blocked except via the firewall.</details>

**A3.** State the 3 main design goals.

<details><summary>Answer</summary>(1) All traffic in both directions passes through the firewall. (2) Only authorized traffic (per local security policy) passes. (3) The firewall is immune to penetration (hardened/secured OS).</details>

**A4.** Does a firewall protect the data itself?

<details><summary>Answer</summary>No. It denies unauthorized access or actions. Example: it can block an internal user sending internal data to the outside.</details>

**A5.** Name the 4 types of control. Which is limited at L2/L3 and why?

<details><summary>Answer</summary>Service/Application, Direction, User, Behavior. User control is limited at L2/L3 because TCP/IP carries no trace of the user that generated a packet.</details>

### Round B — Capabilities

**B1.** List the 5 things a firewall CAN'T do.

<details><summary>Answer</summary>Internal threats; connections that bypass it; completely new threats; viruses and worms; set itself up correctly.</details>

**B2.** Name 3 problems firewalls introduce.

<details><summary>Answer</summary>Interferes with the end-to-end communication model; creates a false sense of perfect security; increases inconvenience for users.</details>

### Round C — Policy and strategies

**C1.** What 3 parts compose a firewall policy? What is a rule r = (C, a)?

<details><summary>Answer</summary>Ordered set of rules + default action + resolution strategy. C = set of conditions (single value or range) on header fields; a = action: allow (forward) or deny (discard).</details>

**C2.** Describe the 3 ACL types (rule action + default + anomalies).

<details><summary>Answer</summary>Denylist: all deny, default allow, almost no anomalies. Allowlist: all allow, default deny, almost no anomalies. General: mixed actions + mixed default, unique priorities, anomalies common.</details>

**C3.** Which ACL type needs a resolution strategy, and why? (the anomaly link)

<details><summary>Answer</summary>Only the General list — it has unique priorities and overlapping/contradicting rules. Denylist/allowlist never repeat or contradict, so no strategy and almost no anomalies.</details>

**C4.** Name all 6 resolution strategies.

<details><summary>Answer</summary>FMR (first match), LMR (last match), ATP (allow takes precedence), DTP (deny takes precedence), MSTP (most specific), LSTP (least specific).</details>

### Round D — Filtering firewalls

**D1.** Packet filter: which layer, which header fields, 2 advantages, 2 disadvantages?

<details><summary>Answer</summary>L3 (+ some L4). Fields: source/destination IP, protocol type, source/destination port. Advantages: simple, very fast, scalable, transparent. Disadvantages: no application-level control, no user authentication, complex to configure, limited logging, vulnerable to TCP/IP-stack attacks.</details>

**D2.** Name 3 packet-filter attacks and a countermeasure for each.

<details><summary>Answer</summary>IP spoofing → discard packets with internal source IP arriving on the external interface. Source routing → discard all packets using the source-route option. Tiny fragment → require the first fragment to carry a minimum transport header; else discard the fragments.</details>

**D3.** Ethernet firewall: layer, filters by what, example tool?

<details><summary>Answer</summary>L2. Filters by MAC address or VLAN tag (can also filter IPv4/ARP). Tool: ebtables. Simpler than the packet filter because Ethernet is simpler than IP.</details>

**D4.** Application firewall: what does it control, give 2 example actions it can block?

<details><summary>Answer</summary>Controls application input/output or system calls (L7). Examples: block FTP put, block executable email attachments, detect IM over port 80, block Java/ActiveX. WAF blocks XSS and SQL injection.</details>

**D5.** Why can DPI fail, and what is the workaround?

<details><summary>Answer</summary>It cannot inspect an encrypted payload. Workaround: encrypt only at the company border so internal DPI can still inspect.</details>

**D6.** Stateful firewall: what does it track? Walk through the decision for an arriving packet.

<details><summary>Answer</summary>Tracks connection state — TCP sequence numbers, or the UDP tuple (saddr, sport, daddr, dport). Decision: belongs to an existing connection → allow (save info); SYN → create new state-table entry; otherwise → discard. State removed when the connection ends.</details>

**D7.** Key difference between a packet filter and a stateful firewall?

<details><summary>Answer</summary>Packet filter decides per individual packet with no higher-layer context. Stateful decides using the connection history/state.</details>

### Round E — Proxy

**E1.** What is a proxy and which model does it break?

<details><summary>Answer</summary>An intermediary between client and server. It breaks the client-server model because it is not transparent to the client; it protects the server and may authenticate the client.</details>

**E2.** Open proxy vs Reverse proxy?

<details><summary>Answer</summary>Open = on the Internet, outside the local network, managed by a third party. Reverse = inside the local network; provides SSL acceleration, load balancing, caching, security/isolation.</details>

**E3.** Give the 3 proxy levels with their layers.

<details><summary>Answer</summary>Circuit-Level Gateway (L4, transparent, SOCKS). Application-Level Gateway (L5/7, can also inspect L4). Application Firewall (L5/7 only).</details>

**E4.** Application-Level Gateway: 2 advantages, 2 disadvantages.

<details><summary>Answer</summary>Advantages: more secure than packet filters, user-level authentication, application-specific filtering, caching, good logging. Disadvantages: processing overhead (two spliced connections), one proxy per service, delay supporting new applications, heavy on resources, requires client modifications.</details>

**E5.** Circuit-Level Gateway: what does it protect against, and the example?

<details><summary>Answer</summary>A transparent proxy at L4 that breaks the direct TCP/UDP connection; protects against TCP handshake attacks and IP fragmentation. Example: SOCKS (port 1080).</details>

### Round F — Architectures and anomalies

**F1.** Name the 4 architectures. Which provides a DMZ?

<details><summary>Answer</summary>Screening router (packet filter), dual-homed gateway, screened host, screened subnet. Only the screened subnet provides a DMZ.</details>

**F2.** Define a DMZ.

<details><summary>Answer</summary>A perimeter network segment logically between the internal and external networks; it enforces the internal information-assurance policy for external exchange and gives untrusted sources restricted access to releasable information while shielding the internal network.</details>

**F3.** Hardware vs software firewall — 2 differences.

<details><summary>Answer</summary>Hardware: faster, more robust, more features, more expensive, smaller attack surface. Software: cheaper, slower, can be compromised by malware on its host device.</details>

**F4.** Define a firewall policy anomaly.

<details><summary>Answer</summary>When two or more rules are satisfied simultaneously (match the same traffic), and the combined result depends on the order of execution.</details>

**F5.** Give the full anomaly tree.

<details><summary>Answer</summary>Inter-Policy (different firewalls) vs Intra-Policy (same firewall). Intra = Error + Conflict + Sub-optimization. Sub-optimization (4): Irrelevance, Duplication, Shadowing Redundancy, Unnecessary. Conflict (3): Contradiction, Shadowing Conflict, Correlation.</details>

**F6.** Shadowing Redundancy vs Shadowing Conflict? (the trap)

<details><summary>Answer</summary>Same situation (ry shadowed by higher-priority rx, same packets) — only the action differs. Redundancy = same action → can be auto-removed. Conflict = opposite action → administrator must decide.</details>

**F7.** State the 4 conditions for the Unnecessary anomaly.

<details><summary>Answer</summary>(1) rx and ry same action. (2) rx has higher priority than ry. (3) all packets matched by rx are also matched by ry. (4) no rule rz with opposite action and priority between rx and ry. Then rx can be removed.</details>

### Round G — The exercise (do it on paper)

**G1.** Which default action do you use, and why?

<details><summary>Answer</summary>default: deny — because what is not explicitly allowed must be blocked.</details>

**G2.** How do you handle "A and B may interact, but A must NOT reach service X"?

<details><summary>Answer</summary>Add a higher-priority DENY (A → X) above the broader allow (A ↔ B). An exception = a deny rule with higher priority than the allow it restricts.</details>

**G3.** Two ways to handle return traffic, and what you must state.

<details><summary>Answer</summary>Write both directions, or assume a stateful firewall (then one direction suffices). State which assumption you make.</details>

**G4.** How do you minimize the number of rules?

<details><summary>Answer</summary>Use subnet wildcards, avoid repeating unneeded directions, and place each rule on the firewall closest to where it can be enforced.</details>

---

### Final readiness check ✅

With the file closed, can you:

- [ ] State the 5 "can't do" items.
- [ ] State all 6 resolution strategies.
- [ ] Explain the 3 ACL types and which one has anomalies.
- [ ] Describe packet filter, stateful, and proxy with one key property each.
- [ ] Reproduce the full anomaly tree (3 conflict + 4 sub-optimization).
- [ ] Write the firewall rule-set exercise from scratch, twice, by hand.
