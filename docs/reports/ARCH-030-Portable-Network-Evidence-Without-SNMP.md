# ARCH-030 — Portable Network Evidence Without SNMP

# Status

Investigation Complete

Implementation: Not Started. Not authorized by this report.

Production Code Modified: No

ADR Required: Not for the recommended first capability if it is recorded as run context (Section 8, Option R1). Yes, if scanner-local evidence is to become `RelationshipObservation`s: that needs a scanner-subject decision under ADR-012/ADR-013 and the `default_gateway` category registration that ADR-013 Amendment 1 currently withholds (Section 7.3).

Recommended Next Sprint:
PLAN-SCANNER-CONTEXT – Read-only scanner network context (Windows), subject to the owner decisions in Section 9.1.

Coordination: GitHub issue #3 (task ID ARCH-NON-SNMP-READINESS). ARCH-030 is the next free ARCH number at the baseline.

Baseline: `main` @ `5f36e7cf7af59550622e7af250383e6c7be02313`, confirmed before investigation. All file and line references are to that commit.

External sources were accessed on 2026-11-30 and 2026-12-01.

Revision: corrected on 2026-12-01 in response to independent review of PR #4 at `0ba424d` (findings R1–R4). The corrections narrow route, licensing, verification and provenance claims. They do not change the recommendation.

**Labels used throughout:**
- **[Repo]**: read directly from the repository at the baseline.
- **[Official]**: stated by an official vendor or project source, cited in Section 12.
- **[Prior]**: a finding of an earlier report, cited by section.
- **[Proposal]**: a recommendation of this report. Not accepted until reviewed and approved.
- **[Q]**: an open question.

**Collection statement.** No production scan, network probe, packet capture or intentional collection of the scanning computer's network data was performed for this investigation, and no real identifiers are retained in this report. One exception applies to validation: running the existing test suite performed a local read of the real scanner configuration. `tests/test_identity_pipeline.py` does not patch `detect_local_subnet`, so the run performed that function's UDP route lookup and its PowerShell `Get-NetIPAddress` query on the scanner (Section 7.5). The detected address was printed only into the test's in-memory stdout buffer (`tests/test_identity_pipeline.py:150-153`), which the passing test discarded. It did not appear in the validation output and was not stored or transmitted. All addresses below are documentation ranges (RFC 5737 IPv4, RFC 3849 IPv6) and all MAC addresses are documentation MACs (RFC 7042, `00-00-5E-00-53-xx`).

---

## 1. Executive Summary

- **[Repo] Without SNMP, NetworkMapper produces inventory but zero relationships.** Nmap host discovery and service enrichment populate devices and emit four kinds of identity observation. All three relationship providers are SNMP-only. With SNMP absent (the operator-reported production state, OPS-001 §7), every run yields zero canonical relationships.
- **[Prior] Prior work answers part of the objective.** ARCH-026 §5 and ARCH-021 §8 already established that only host-side evidence (a host's own default route, or its DHCP-assigned gateway) proves "H uses G as its gateway", and that collecting it from *remote* hosts needs WMI or SSH credentials. This report does not repeat that analysis.
- **[Repo] What prior work did not assess is the scanning computer itself.** The scanner is a host, and its own configured gateways, routes, interfaces, DHCP server and DNS servers are host-side evidence about that one host. They need no credentials to read. The Windows APIs and cmdlets assessed here are local-table reads. The consulted Microsoft documentation states neither an elevation requirement nor whether they send traffic. **Non-elevated operation and no network traffic are therefore required design properties of the proposed capability, expected of a local read, and not yet verified** (Section 10). ARCH-020 §4 rejected the scanner's *ARP cache* as relationship evidence, partly because local OS queries would be "a new, unprecedented execution boundary". FEAT-013A has since introduced that boundary: `local_subnet.py:105-119` already runs `Get-NetIPAddress` through PowerShell.
- **[Proposal] Recommended smallest useful capability:** a read-only **scanner network context** snapshot, captured once per run before discovery and shown in the console and `report.md`. It records the scanner's interfaces, prefixes, configured gateways, DHCP and DNS servers and configured routes. For each scan target it records the OS-selected route for explicitly identified destination addresses, or a route-consistent partition of the target range (Section 4.3). That is a configured-route prediction, never measured reachability. All claims are bounded to the scanner (Section 6). It also closes the run-metadata gap ARCH-026 §8.3 identified: scan targets are not recorded today.
- **[Official] Packaging constraint, larger than the question asked.** The current application drives an installed `nmap` executable through `python-nmap`, and its discovery relies on Nmap's privileged raw-packet and ARP paths. On Windows those paths need the Npcap driver ("Nmap requires the free Npcap packet capture library"). Nmap documents a limited Npcap-free mode, a TCP connect scan without pinging (`-sT -Pn`), which the current application does not use. The Nmap Public Source License restricts redistribution and use "within proprietary hardware and software products". Npcap's license says it may not be redistributed "without special permission"; Npcap OEM is the advertised commercial route. Which conditions apply depends on the distribution model and component versions, which are undecided. **No licensing conclusion is reached here.** Independently of licensing, an installed packet-capture driver is a separate component installation, so even a licensed driver would not meet the portable, no-install requirement as stated (Section 5.1; Section 9.1, decision 3).
- **[Proposal] Physical topology stays unknown for every candidate assessed.** No candidate that fits the stated constraints (no customer SNMP, no driver installation, no credentials) supports a physical-connectivity claim. This is a statement about the candidates in Section 5, not an exhaustive list of possible evidence, and no assessed source would by itself guarantee topology.

---

## 2. Duplicate-Work Check

| Prior work | What it settled | Bearing on this task |
|---|---|---|
| ARCH-020 §4 | The scanner's ARP cache is not *gateway-to-host* relationship evidence | Still holds. This report does not propose `arp_neighbor` evidence from the scanner. Its secondary "execution boundary" objection is superseded by FEAT-013A (Section 4.1) |
| ARCH-021 §8 | Host-side default gateway is the best evidence shape; remote acquisition (WMI/SSH) is too costly | Still holds for remote hosts. The scanner's own configuration was not considered |
| ARCH-026 §5, §8.3, §10.1 step 5 | No deterministic gateway evidence exists in the collected data; scan targets and the auto-detected subnet are not recorded | Directly addressed by the recommendation (Section 8) |
| ARCH-029 G4 | Run-level provenance is console-only | The recommendation is a narrow, compatible slice of G4 (Section 7.4) |
| OPS-001 §11 item 4 | Review alternative evidence sources before implementation | This report is that review |
| ROADMAP Phase 11 | "Standalone Windows executable" and "Installer" are planned, not started (`ROADMAP.md:275-279`) | No packaging investigation exists. Section 5.1 records the constraint without designing packaging |

No existing report or plan covers scanner-local network context or the Nmap/Npcap distribution constraint.

---

## 3. Current Non-SNMP Capability Inventory

### 3.1 Collection

| Component | What it collects without SNMP | Where |
|---|---|---|
| `NmapProvider`, FAST | `nmap -sn`: live hosts; MAC and vendor where Nmap reports them; reverse-DNS hostname | `nmap_provider.py:208-226`, `:498-523` |
| `NmapProvider`, STANDARD/DEEP | Adds `-Pn -sV` with curated NSE scripts: services, product, version, HTTP title and auth realm, TLS subject and issuer, SMB/RDP OS, computer name and domain | `nmap_provider.py:441-476` |
| `detect_local_subnet()` | The scanner's primary routed IPv4 source address and its prefix, used only when no `--subnet` is given and only printed to the console | `local_subnet.py:139-167`; `application.py:94-110` |
| SNMP providers | None. Each is constructed only when its flag is set and a community string exists | `application.py:121-136`, `:383-391` |

### 3.2 Retention, resolution and presentation

- **Observations.** `NmapProvider` emits `IdentityObservation`s for `hostname`, `mac_address`, `computer_name` and `domain` only, and only when a value was observed (`nmap_provider.py:157-187`). No non-SNMP provider emits a `RelationshipObservation`.
- **Provenance.** `observed_at` is one timestamp per `discover()` call. `source_run` is a fresh UUID generated **on each `discover()` call** (`nmap_provider.py:131-133`), so it identifies one provider invocation, not the application run. `Application` constructs one `NmapProvider` per subnet (`application.py:112-115`), so a run with two `--subnet` values carries two `source_run` values. Any new scanner-context record would need its own correlation to the run.
- **Resolution.** `IdentityResolver` groups by subject (an IP address) and sorts its output (`identity/resolver.py:57-79`). `RelationshipResolver` keeps only observations whose endpoints both have canonical identities and differ (`relationships/resolver.py:136-144`), and sorts by `(subject, category, related_subject)` (`:157-166`). Cardinality policy lists `arp_neighbor`, `bridge_fdb` and `connected_to`; `default_gateway` is deliberately absent (`relationships/categories.py:14-15`, `:38-44`).
- **Presentation.** `report.md`, `devices.csv`, `relationships.csv` and `observations.json` are written on every run (`application.py:221-256`). `RunMetadata` holds only timestamp, profile, customer name, device count and version (`reporting/report_run.py:11-24`). The detected subnet, scan targets and scanner address are not in any artifact.
- **Replay.** `observations.json` is deterministic and versioned (`observations/replay_format.py:17-35`), and ADR-011 Amendment 1 Decision 4 forbids it from containing "host, operator or credential data of its own".

### 3.3 Result without SNMP

**[Repo + Prior]** Inventory and identity: yes. Relationships, gateway, routing and topology: none. The collected data cannot answer "which network was the scanner on, through which configured gateway, and which configured route did the OS select toward each target?" That information is lost even though the scanner's operating system holds it.

---

## 4. Windows-Native Scanner-Local Sources

### 4.1 Execution boundary already exists

**[Repo]** `local_subnet.py` already combines a UDP `connect()`, which its docstring says transmits no packet, to learn the routed source address with a PowerShell `Get-NetIPAddress` subprocess (5-second timeout, failures degrade to `None`). PLAN-013A §Step 3 chose the cmdlet over `ipconfig` text because `ipconfig` labels are localized. The same reasoning applies to every source below: read structured fields, never localized text.

### 4.2 Sources

| Source | What it returns | Kind | Traffic (as documented) | Elevation (as documented) |
|---|---|---|---|---|
| `GetAdaptersAddresses` with `GAA_FLAG_INCLUDE_GATEWAYS` / `_PREFIX`; `Get-NetIPConfiguration` | Per adapter: unicast addresses, prefixes, default gateways, DHCPv4 server, DNS servers, IANA interface type, operational status, tunnel type, IPv4 interface metric | **Local configuration** | Not stated. Expected none for a local table read | Not stated |
| `GetIpForwardTable2`; `Get-NetRoute` | IPv4 and IPv6 routes: destination prefix, next hop, route metric offset, interface, and `Origin` (manual, well-known, **DHCP**, router advertisement) | **Local configuration** | Not stated. Expected none | Not stated |
| `GetBestRoute2` | The best route and source address for **one specified destination address** | **Local configuration** (route lookup for one address) | Not stated. The existing UDP `connect()` technique relies on the same kind of lookup sending nothing (`local_subnet.py:52-59`) | Not stated |
| `GetIpNetTable2`; `Get-NetNeighbor` | Neighbor cache: IP, MAC, interface, `State` (Reachable, Stale, Probe, Delay, Incomplete, Unreachable, Permanent), `IsRouter` | **Cached observation** | Not stated. Expected none | Not stated |
| `ResolveIpNetEntry2` | Forces resolution | **Active measurement**: documented to flush the entry and send ARP/ND requests | Yes | — |
| `IcmpSendEcho2` | ICMP echo | **Active measurement** | Yes | Not stated |
| Raw sockets (`SOCK_RAW`) | Arbitrary packets | Active | Yes | **Required**: "requires administrative privileges" |

**[Proposal]** The recommended capability uses only the first three rows (local configuration), with the neighbor cache optional and limited (Section 4.4). "Not stated" means the consulted page is silent. It is not evidence that no traffic is sent or that elevation is never needed. Both properties must be validated for the chosen mechanism on an explicitly authorized, non-production setup before implementation is accepted. No such experiment is authorized by this report. Active rows are out of scope.

### 4.3 Limitations

| Limitation | Effect | Required handling **[Proposal]** |
|---|---|---|
| **Route lookup is per address, not per subnet** | `GetBestRoute2` returns the best route "to the specified destination IP address". A more-specific route can split a target CIDR. The selected route for some addresses can be on-link, through a VPN tunnel, or loopback (the scanner's own address) | Never generalize one representative address to a whole target. Either (a) report lookups only for explicitly identified destination addresses, or (b) partition the target range against the configured route table into route-consistent sub-ranges and report each. Report no-route and mixed-route cases explicitly |
| **Configured route, not reachability** | A route says where the OS would send packets. It does not show that any target answered or that the next hop forwards | Use wording such as "OS-selected route" or "configured route", never "reached via". Measured reachability comes only from discovery results, reported separately |
| **Multiple interfaces** | Wired, Wi-Fi and docking adapters can be up at once, each with its own gateway | Record every up interface. Never pick "the" interface except through the per-address OS route lookup above |
| **VPN** | A full-tunnel VPN can own the default route (already documented in PLAN-013A §Step 1) | Record tunnel type and interface type as reported. Do not relabel or hide VPN interfaces |
| **Multiple routes and metrics** | Several routes, including several default routes, can exist with different metrics | Record each route's metric offset **and** its interface's metric. Microsoft documents the effective metric as their sum, used for preference. The consulted pages do not document how prefix length and metric interact, so the report must not imply that the lowest metric alone selects a route. Selection is reported only through the OS lookup |
| **Stale entries** | Neighbor states age: "Reachable" means recently confirmed; "Stale" means not recently confirmed | Record the state and collection time. Never present a Stale entry as current |
| **Remote subnets** | For a routed target, the scanner knows only its own configured next hop toward it | State "configured route via G", never "G is the gateway of the target's hosts" |
| **Freshness** | All of this is a point-in-time snapshot of the scanner | Capture once per run, before discovery, with an explicit timestamp |
| **IPv6** | Routes and neighbor entries include IPv6; the application accepts only IPv4 `--subnet` values (`application.py:530-536`) | Record IPv6 configuration as context only; make no IPv6 target claims |
| **Privacy** | The snapshot describes the technician's computer: addresses, DNS servers, VPN presence | Owner decision on what customer-facing output may include (Section 9.1, decision 2) |

### 4.4 Why the neighbor cache stays minimal

**[Prior + Official]** After an Nmap scan, the scanner's neighbor cache mostly reflects Nmap's own ARP traffic. Its host-level content is largely redundant with the MACs `NmapProvider` already records (ARCH-020 §4), and it is not relationship evidence. One limited use remains: the cache entry for the scanner's **configured gateway address** gives that gateway's MAC as the scanner's OS last resolved it, with a state.

**This is not independent corroboration.** Nmap's MAC for the device at that address and the OS cache entry may both come from the same ARP or neighbor-discovery exchange. Reading the cache afterwards is a lookup of existing state, not a new active measurement. Agreement between the two may be shown as consistency. It must not count as two independent sources under ADR-012/ADR-013 independence rules. Neither shows that the device routes for anyone but the scanner.

---

## 5. Candidate Comparison

### 5.1 The existing discovery dependency (context for every candidate)

**[Official]**
- `python-nmap` is a GPL-licensed wrapper that invokes the `nmap` program and fails when it is "not found in path".
- Nmap on Windows "requires the free Npcap packet capture library" for its full feature set. Nmap also documents that "users stuck without a Npcap installation can use a TCP connect scan without pinging" (`-sT -Pn`).
- The Nmap Public Source License prohibits "redistribution and use of Nmap within proprietary hardware and software products". Nmap OEM is the documented commercial route for that case. The restriction is stated for proprietary products. Whether it applies depends on NetworkMapper's distribution model, which is undecided.
- Npcap's license says Npcap "may not be redistributed or used in other software without special permission from the Nmap Project". Npcap OEM is the advertised commercial route. The free license allows "five (5) copies", except copies used solely with Nmap, Wireshark or Microsoft Defender for Identity. The license also says "free and open source software producers are also welcome to contact us for redistribution requests", while normally recommending that such authors have users install Npcap themselves. Only Npcap OEM provides a silent installer.
- The vendor describes Npcap as "a Windows packet sniffing driver and library". Nmap OEM's guidance is to ship Nmap's installer and run it silently. Either way, a driver installation remains. **A license, OEM or otherwise, does not remove that installation**, so it does not by itself satisfy the portable, no-install requirement.

**[Repo]**
- The current application uses `nmap -sn` for FAST (`nmap_provider.py:212`) and `-Pn -sV` with NSE scripts for STANDARD/DEEP (`:441-476`). It does not use `-sT`.
- The MAC evidence it relies on comes from Nmap's ARP host discovery on the local segment (ARCH-029 §3.2, external note), which is a raw-packet path.
- The OPS-001 procedure ran in "one elevated PowerShell session" (`docs/plans/OPS-001-SNMP-Enabled-Production-Evidence-Collection.md:183`).
- The repository documents no Nmap or Npcap install prerequisite (`README.md`, `docs/DEPENDENCIES.md`).

**[Official] The Python side is not the blocker.** The PSF License permits redistributing the Python runtime with notices retained. PyInstaller-built executables "can be shipped with whatever license you want", subject to the dependencies' own licenses. In one-file mode the executable extracts to a temporary `_MEIxxxxxx` folder, which is not removed if the program crashes. `pysnmp` is BSD-2-Clause. `python-nmap` is GPL-licensed, which is a further licensing question for any closed-source distribution.

**Unresolved [Q]:**
- the distribution model (proprietary, internal-only, open source);
- exact component versions and the license terms attached to them;
- whether a technician-installed Nmap and Npcap, outside the product, is acceptable;
- whether the five-copy cap or the Nmap-only exception applies;
- whether Nmap's limited `-sT -Pn` mode, or a different discovery approach, is acceptable for discovery without the driver.

None of these is decided here, and none of this is a legal opinion.

### 5.2 Comparison

| # | Candidate | Evidence yielded | Missing | Credentials | Elevation / driver / services | Offline | Redistribution / licensing | Packaging and maintenance | Verdict **[Proposal]** |
|---|---|---|---|---|---|---|---|---|---|
| C1 | **Scanner configuration** (adapters, gateways, DHCP, DNS, routes, per-address route lookups) | Scanner's own interfaces, configured gateways, OS-selected routes toward identified target addresses or route-consistent sub-ranges | Any other host's gateway; reachability; physical links | None | Elevation and traffic not documented; non-elevated, no-traffic operation is a design requirement to validate. No driver or service | Yes | OS APIs (PowerShell or `iphlpapi`); nothing to redistribute | Low. Structured, non-localized fields; existing precedent | **Recommend (first)** |
| C2 | Scanner neighbor cache, gateway entry only | Gateway MAC as last resolved by the scanner, with state | Independence from Nmap's ARP; freshness beyond the cache state; anything about other hosts | None | As C1 | Yes | As C1 | Low | **Optional, bounded; consistency only** |
| C3 | Scanner neighbor cache, all entries as relationships | "The scanner recently resolved H" | Gateway or topology meaning | None | As C1 | Yes | As C1 | Low | **Reject** as relationship evidence (ARCH-020 §4 stands) |
| C4 | Discovery without Npcap (Nmap `-sT -Pn`, or own TCP connect and `IcmpSendEcho2`, then read the neighbor cache) | Live hosts with open probed ports or ICMP replies; MACs of on-link responders through the OS cache | Hosts that answer only ARP; service depth unless reimplemented | None | Not documented for ICMP API or `connect()`; raw sockets would need admin | Yes | Removes the driver for host discovery. A bundled Nmap still raises the NPSL question | **High**: discovery-engine change, coverage regression risk | **Defer to its own investigation** (Section 9.1, decision 3) |
| C5 | Nmap `--traceroute` | Scanner's layer-3 path to a target | Other hosts' paths; empty within one segment | None | Nmap's raw-packet path (Npcap) | Yes | Inherits Section 5.1 | Low code, inherits dependency | **Defer** (ARCH-026 §5: scanner-centric) |
| C6 | Remote host default route / DHCP lease (WMI, SSH) | Deterministic `default_gateway` per host | Hosts without credentials | **Admin credentials per host** | Remote services (WMI/DCOM, SSH) | Yes | A WMI client library would be new | High | **Unchanged: defer** (ARCH-021 §8) |
| C7 | Passive LLDP/CDP/DHCP frame capture on the scanner | Scanner's switch and port; DHCP options | Everything beyond the scanner's own link | None | **Packet-capture driver (Npcap)**: a driver installation | Yes | Npcap redistribution needs permission (Section 5.1) | Medium | **Reject** under the no-driver constraint |
| C8 | SNMP (existing) | ARP, FDB, LLDP relationships | — | Community string | None on scanner | Yes | `pysnmp` is BSD-2-Clause | Exists | **Keep as optional enrichment** only |

---

## 6. Claim Boundaries

| Claim | Supported by | Kind | Must stay unknown |
|---|---|---|---|
| The scanner had interface E with address A/p at time T | C1 | Inventory of the scanner (local configuration) | — |
| The scanner's configured default gateway on interface E was G | C1 | **Logical, scanner-only**: host-side configured-gateway evidence for one host | Whether any discovered device uses G |
| For destination address D, the OS-selected route at time T was on-link via interface E | C1 (per-address lookup) | Logical, scanner-only, configured | That D answered; that other addresses in D's range use the same route; that the range is one broadcast domain |
| Sub-range R of target S matched configured route X (route-consistent partition) | C1 (route table) | Logical, scanner-only, configured | That any host in R was reachable; how R's hosts route |
| For destination address D, the OS-selected route was via next hop G | C1 | Logical, scanner-only, configured | That D was reached; that D's hosts use G as their gateway |
| No configured route covered address D | C1 | Logical, scanner-only | Why; whether D exists |
| The scanner's DHCP lease came from server D | C1 | Logical, scanner-only | That D serves other hosts |
| The device discovered at G's address had MAC M, and the scanner's cache mapped G to M (state at T) | C2 plus Nmap identity | **Consistency**, not independent corroboration (Section 4.4) | That M is the "real" router where HA or VRRP virtual MACs are possible |
| H is physically connected to switch X, port N | No assessed candidate within the constraints | **Physical topology** | **Stays unknown** for every candidate assessed |
| H's default gateway is G (H not the scanner) | C6 only | Logical | **Stays unknown** without credentials |

**[Proposal]** Every rendering must keep the subject as "this scanner" and the verb as "configured" or "OS-selected". A technician-facing report must never generalize a scanner-only, configured fact to the network or to measured reachability.

---

## 7. Architecture Compatibility

### 7.1 Provider roles (ADR-010)

**[Repo]** Scanner context is not host discovery and not enrichment of discovered devices. It describes the scanning host, so it fits neither `DiscoveryProvider` nor `EnrichmentProvider` cleanly. The closest precedent is `detect_local_subnet()`, which runs in `Application` before providers are built (`application.py:94-110`). Treating it as a pre-discovery context step avoids a provider-role change.

### 7.2 Evidence and provenance (ADR-011)

A snapshot needs: collection time; source (API or cmdlet name, as `collection_method`); interface identity for every row; and the run it belongs to. No run-level identifier exists that observations and metadata share (Section 3.2). How to correlate them is a plan-level design choice (Section 9.2).

### 7.3 Identity and relationship gates (ADR-012, ADR-013 Amendment 1)

If scanner-gateway evidence were modelled as `RelationshipObservation(subject=scanner, related_subject=G, category="default_gateway")`:
- **Scanner subject.** The scanner is usually not in the discovered set and has no canonical identity, so the endpoint gate would drop the edge (`relationships/resolver.py:136-144`). Giving the scanner an identity needs a decision on what the scanner subject is, and whether a non-discovered subject may hold an identity.
- **Category registration.** ADR-013 Amendment 1 Explicit Limits forbids gateway inference and says `default_gateway` is not enabled. `categories.py:14-15` mirrors that. A *host-side, configured* gateway is the kind of deterministic evidence that amendment points to, but registering the category still needs an explicit decision.
- **No inference.** Nothing here derives any other host's gateway. That stays prohibited.

Therefore **[Proposal]** the first slice records scanner context as run context, not as relationship observations (Option R1, Section 8). Promotion to observations is a later ADR question.

### 7.4 Run metadata and reporting (ARCH-029 G4)

Run context belongs with `RunMetadata` and `report.md`, which ARCH-029 G4 already identified as the home for run-level provenance. It must **not** go into `observations.json` (ADR-011 Amendment 1, Decision 4). Consequence: scanner context is not covered by `devtools replay-observations`. That is acceptable, because no resolver consumes it, but the plan should state it.

### 7.5 Determinism and test isolation

**[Proposal]** The plan should specify total, deterministic orderings for every rendered table (interfaces, routes, target sub-ranges, neighbor rows), and record timestamps without normalizing them. Tests should use injected fake readers, following `local_subnet.py`'s injection pattern (`:139-143`). No test should read the real machine.

**Gap found [Repo].** `tests/test_identity_pipeline.py:134-153` patches `NmapProvider` but not `detect_local_subnet`. That test therefore performs the real UDP route lookup and PowerShell `Get-NetIPAddress` query on whatever machine runs it. **This happened during this task's validation run on the scanner** (see the collection statement at the top). The detected address went only into the test's discarded in-memory stdout buffer. Nothing was stored or transmitted, and the test sends no probe to other hosts. It is still a read of real scanner configuration, and it makes the suite depend on the machine having a routed IPv4 address. A future, separately authorized change should inject or patch the detector there. This report-only task does not modify the test, and validation was not rerun after these corrections, to avoid repeating that read.

---

## 8. Recommendation

### 8.1 Recommended capability (Option R1)

**[Proposal]** "Scanner network context": read-only, Windows-native, no credentials, no new dependency. Required design properties: no network traffic and non-elevated operation. Both are expected for local reads and must be validated for the chosen mechanism before acceptance (Section 4.2).

1. **Collect** once per run, before discovery: up interfaces (type, tunnel, status, addresses, prefixes, interface metric), default gateways, DHCPv4 server, DNS servers, and IPv4 routes with metric offsets. Optionally (C2), collect the neighbor-cache entry for each configured gateway.
2. **Relate scan targets to configured routes** without generalizing: for each `--subnet` or auto-detected target, either partition it against the route table into route-consistent sub-ranges, or report OS lookups for explicitly identified destination addresses. Report no-route and mixed-route results as such.
3. **Render** in the console and as a `report.md` section, with the collection time and an explicit "what this does not show" line.
4. **Record** scan targets and the auto-detected subnet in run metadata (closing ARCH-026 §8.3 and §10.1 step 5).
5. **Fail soft**: any read failure leaves the section saying "not collected" with a reason, and never stops the run.

### 8.2 Technician-facing example (synthetic)

```text
## Scanner Network Context

Collected 2026-12-01 09:14:03 from this computer's Windows network configuration.
These are configured settings and the routes Windows would select. They do not
show that any target was reached; see the discovery results for that.

| Interface     | Type     | Status | Address          | If. metric | Default gateway | DHCP server | DNS servers   |
|---------------|----------|--------|------------------|-----------:|-----------------|-------------|---------------|
| Ethernet      | Ethernet | Up     | 192.0.2.57/24    | 25         | 192.0.2.1       | 192.0.2.10  | 192.0.2.10    |
| Corporate VPN | Tunnel   | Up     | 198.51.100.14/32 | 5          | —               | —           | 198.51.100.53 |

Scan targets against this computer's configured routes
| Target         | Sub-range                     | Configured route matched            |
|----------------|-------------------------------|-------------------------------------|
| 192.0.2.0/24   | 192.0.2.0/24 (whole target)   | On-link, Ethernet                   |
| 203.0.113.0/24 | 203.0.113.0/25                | Next hop 192.0.2.1, Ethernet        |
| 203.0.113.0/24 | 203.0.113.128/25              | Corporate VPN (more-specific route) |
| 198.18.0.0/24  | 198.18.0.0/24 (whole target)  | No configured route                 |

Target 203.0.113.0/24 is split across two routes; no single route describes it.
Target 198.18.0.0/24 has no configured route on this computer.
192.0.2.57 is this computer's own address.

Configured gateway 192.0.2.1
- Discovered in this run: yes (Nmap reported MAC 00-00-5E-00-53-01).
- This computer's neighbor cache: 192.0.2.1 -> 00-00-5E-00-53-01, state Reachable at 09:14:03.
  Both values may come from the same ARP exchange; this is consistency, not independent confirmation.

What this does not show: whether any target answered, which gateway other devices
use, how devices are physically connected, or whether 192.0.2.1 is the only router
on the segment.
```

A second synthetic case the section must handle plainly: two default routes, Wi-Fi (gateway 192.0.2.1) and Ethernet (gateway 203.0.113.1). Each row shows its route metric offset and its interface metric. Selection is shown only through the OS lookup result for each identified destination address or sub-range. The report does not rank the routes itself, and says nothing about which network is "correct".

### 8.3 Why this is the smallest useful step

- It turns information NetworkMapper already depends on implicitly (auto-detection prints it and then discards it) into recorded evidence.
- It explains the inventory a technician is looking at: which network the scan actually covered, and which configured route each part of each target matched. The latter is a likely reason some devices have MACs and others do not, presented as context, not proof.
- It needs no ADR change, no resolver change, no new category and no dependency.
- Its claims are about one host the tool fully controls.

### 8.4 Alternatives considered

- **R2: scanner gateway as a `default_gateway` relationship observation.** Rejected for the first slice. It needs the ADR decisions in Section 7.3 and would yield at most one edge per run.
- **R3: start with Npcap-free discovery (C4).** Larger, with higher risk to existing coverage. It is the right *follow-on* investigation if the owner confirms that the no-install constraint applies to discovery itself.
- **R4: do nothing until packaging.** Rejected. Scanner context is independent of packaging and useful immediately.

### 8.5 Proposed next task

**PLAN-SCANNER-CONTEXT** (plan, then implementation, each separately approved):
- scope as in Section 8.1, within the owner decisions of Section 9.1;
- the plan recommends the technical choices listed in Section 9.2;
- validation of the no-traffic and non-elevated design properties on an explicitly authorized, non-production setup, as a separately approved step;
- injected readers and fixture-based tests only; no test reads the real machine;
- `report.md` and console rendering, `RunMetadata` fields; nothing added to `observations.json`;
- benchmarks unaffected (they do not run discovery).

---

## 9. Open Decisions

### 9.1 Owner decisions

1. **[Q] Capability scope.** Approve Option R1 (run context), or require R2 (relationship observations) from the start. Approve or decline the optional gateway neighbor-cache entry (C2).
2. **[Q] Privacy.** Whether the scanner's addresses, DNS servers and VPN presence may appear in reports intended for customers, or only in engineering reports.
3. **[Q] Distribution constraints.** The intended distribution model, and how the Nmap/Npcap dependency fits "portable, no separate install" (Section 5.1). Options include: a technician-installed Nmap outside the product; commercial or permission-based redistribution; or an Npcap-free discovery investigation (C4). Any licensing route needs review by someone qualified to give legal advice.
4. **[Q] Later.** Whether a scanner identity and the `default_gateway` category should be introduced (ADR-012/ADR-013 amendment).

### 9.2 Implementation choices for the plan to recommend

These do not need an owner choice unless the plan raises a conflict:
- collection mechanism: PowerShell cmdlets (existing precedent) or `ctypes` with `iphlpapi` (no subprocess; possibly better suited to a frozen executable);
- route-to-target method: route-consistent partition, identified-address lookups, or both;
- run-level correlation of scanner context with per-invocation `source_run` values;
- one snapshot or two (before and after discovery) to detect changes during a run;
- exact sort keys and rendering layout.

---

## 10. Risks

- **Over-reading scanner facts.** The main risk is a reader generalizing "this computer's configured route" to "the network's gateway" or to "the target was reached". Mitigated by the subject and verb wording and the "does not show" line (Section 6). A rendering that dropped them would go against ADR-013 Amendment 1's no-inference limit.
- **Unverified elevation and traffic behavior.** The consulted Microsoft documentation is silent on both for the read APIs. The recommendation treats them as design requirements, which must be validated before acceptance.
- **Route generalization.** A single representative lookup applied to a whole target would be wrong wherever more-specific routes exist. Mitigated by requiring partition or identified-address lookups (Section 4.3).
- **False corroboration.** Counting the gateway cache entry and Nmap's MAC as independent would overstate support (Section 4.4).
- **Portability may be blocked by discovery, not by context.** Scanner context adds no install burden, but the application still depends on Nmap and, for its current discovery modes, on the Npcap driver. Treating R1 as progress on portability would be misleading.
- **PowerShell availability.** Restricted environments may limit PowerShell. Failure must degrade to "not collected".

---

## 11. Assumptions

- No usable customer SNMP is the baseline (issue #3; OPS-001 §7, operator report).
- The scanner is a Windows 10/11 computer operated by a technician (`ENGINEERING.md:585-590`; PLAN-013A).
- Microsoft documentation describes current Windows behavior where it is not version-qualified. The raw-socket page's restrictions are listed for older versions only.
- License facts are as published on the access dates and may change. No legal conclusion is drawn.

---

## 12. Sources

Accessed 2026-11-30 unless marked otherwise.

**Nmap and Npcap**
- Nmap on Windows: https://nmap.org/book/inst-windows.html
- Nmap host discovery: https://nmap.org/book/man-host-discovery.html
- Nmap Public Source License: https://nmap.org/npsl/
- Nmap OEM: https://nmap.org/oem/
- Npcap OEM: https://npcap.com/oem/
- Npcap license (also accessed 2026-12-01): https://github.com/nmap/npcap/blob/master/LICENSE

**Microsoft**
- GetAdaptersAddresses: https://learn.microsoft.com/en-us/windows/win32/api/iphlpapi/nf-iphlpapi-getadaptersaddresses
- IP_ADAPTER_ADDRESSES: https://learn.microsoft.com/en-us/windows/win32/api/iptypes/ns-iptypes-ip_adapter_addresses_lh
- GetIpForwardTable2: https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-getipforwardtable2
- MIB_IPFORWARD_ROW2 (also accessed 2026-12-01): https://learn.microsoft.com/en-us/windows/win32/api/netioapi/ns-netioapi-mib_ipforward_row2
- GetIpNetTable2: https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-getipnettable2
- MIB_IPNET_ROW2: https://learn.microsoft.com/en-us/windows/win32/api/netioapi/ns-netioapi-mib_ipnet_row2
- ResolveIpNetEntry2: https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-resolveipnetentry2
- GetBestRoute2 (also accessed 2026-12-01): https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-getbestroute2
- Interface metric (accessed 2026-12-01): https://learn.microsoft.com/en-us/windows-server/networking/technologies/network-subsystem/net-sub-interface-metric
- Get-NetRoute: https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute
- Get-NetNeighbor: https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netneighbor
- Get-NetIPConfiguration: https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipconfiguration
- IcmpSendEcho2: https://learn.microsoft.com/en-us/windows/win32/api/icmpapi/nf-icmpapi-icmpsendecho2
- Raw sockets: https://learn.microsoft.com/en-us/windows/win32/winsock/tcp-ip-raw-sockets-2

**Packaging and libraries**
- PyInstaller license: https://pyinstaller.org/en/stable/license.html
- PyInstaller operating mode: https://pyinstaller.org/en/stable/operating-mode.html
- Python license: https://docs.python.org/3/license.html
- Python on Windows (embeddable package): https://docs.python.org/3/using/windows.html
- python-nmap: https://pypi.org/project/python-nmap/
- pysnmp: https://pypi.org/project/pysnmp/

---

## 13. Sanitization

This report contains no production addresses, hostnames, MACs, credentials or customer names, and no data from the scanning computer. All examples use documentation address and MAC ranges (198.18.0.0/24 in Section 8.2 is the RFC 2544 benchmarking range, used as an address with no configured route).
