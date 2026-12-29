# PLAN-030 — Read-Only Scanner Network Context

# Status

Draft. Not approved for implementation.

Approval: none. Issue #5 (PLAN-SCANNER-CONTEXT) authorizes writing this plan only. Neither this document's presence on a branch nor a later documentation merge authorizes product implementation. Implementation needs a separate, explicit owner decision after independent review.

Design source: [ARCH-030](../reports/ARCH-030-Portable-Network-Evidence-Without-SNMP.md), Option R1 (§8.1), claim boundaries (§6), limitations (§4.3) and implementation choices (§9.2). Background: [ARCH-026](../reports/ARCH-026-Gateway-Relationship-Evidence-Readiness.md) and [ARCH-029](../reports/ARCH-029-Inventory-Mapping-Reporting-Capability-Boundaries.md).

Baseline: `main` @ `91eb3b01377942fa55e7374b68cdda494e2f5ef4`. File and line references are as of that commit unless marked otherwise (see the refreshed assessment baseline below).

Refreshed assessment baseline (revision 4, 2026-12-29): `main` @ `ba420aa83ebf8851b37f6844400a2b776d4542ba`. Between the two baselines, the only change to `networkmapper/`, `tests/` or `devtools/` is PLAN-031 T0 (`eb9ed7d1b3b142d769cf8e6d42d076a9c8850a5c`, merged in `65ad942667cc51dcad2b24611a5813eb728d5fc3`), which changes `tests/test_identity_pipeline.py` only. `ROADMAP.md` is unchanged. The plans added since (ARCH-031, PLAN-031) do not overlap this one. Every line reference into `application.py`, `local_subnet.py`, `nmap_provider.py`, `report_run.py`, `markdown_exporter.py` and `tests/test_application_cli.py` therefore still holds at the refreshed baseline. References into `tests/test_identity_pipeline.py` that describe its current state are given at the refreshed baseline and marked **[Repo @ ba420aa]**. The ones that describe the earlier state are kept as history and marked "historical, `91eb3b0`". This is static repository evidence, not a new runtime validation.

Revision 2 (2026-12-02): addresses review findings R1–R4 on head `0193ed0`:
- **R1:** a failed route lookup is reported as unavailable, never as "no route" (Sections 4.1, 4.5, 6.2, 6.3, 8, 12).
- **R2:** the privacy guarantee now states the actual collection boundary for each source. The strict "never read" proposal is replaced by an owner choice between guarantee levels (D5, P2, Section 5.2.1).
- **R3:** route roles no longer remove any route from the partition. Directed-broadcast classification needs a broadcast-capable scanner subnet and excludes /31 and /32 (Sections 5.3, 6.1).
- **R4:** Gate G1 has an attribution-based evidence standard, three outcomes and per-scenario expectations (Section 11).

Revision 3 (2026-12-02): addresses re-review findings on head `0ec1d94`:
- **R1b:** absence ("no configured route") is claimed only when the route table was read completely. A terminating-error policy and per-section counts prevent a failed read from looking like an empty list (Sections 5.3.1, 6.2, 6.3, 7.2, 8, 9.2, 12.2).
- **R2b:** PowerShell stderr goes to the null device and never enters Python. The runner interface has no stderr field (Sections 5.2.1, 7.1, 7.2, 9.2; P2).
- **R4b:** in-band marker datagrams are replaced by out-of-band timing and a separate per-adapter coverage and clock-offset check. Outcome precedence is explicit (Section 11).

Revision 4 (2026-12-29): plan-only refresh under the approved PLAN-030-REFRESH amendment on issue #5 (head `f2d9b19`). It records the refreshed assessment baseline. It also records that Step 0 (test isolation) was already delivered by PLAN-031 T0, and aligns Sections 2, 9.1, 9.2, 10.3 and 13 with that. A dated clarification is added to Section 10.4 and its original statement is kept. The feature design, recommended decisions D1–D13, owner proposals P1–P6, the target-metadata alternatives and Gate G1 are unchanged and remain proposals pending owner decisions. This revision chooses none of them and does not authorize implementation.

Production Code Modified: No. This is a planning document only.

New ADR Required: No, under the recommended scope. The plan keeps scanner context out of observations, identity, relationships, `observations.json` and `.nmproj`, so ADR-010, ADR-011 (with Amendment 1), ADR-012 and ADR-013 (with Amendment 1) are unchanged. An ADR becomes necessary only if a later decision promotes scanner facts into observations or registers `default_gateway` (ARCH-030 §7.3, §9.1 decision 4).

Labels used below: **[Repo]** is a fact read from the repository at the baseline. **[Official]** is a fact from cited primary documentation. **[Decision Dn]** is a technical choice this plan recommends; a reviewer may change it without an owner policy decision. **[Owner Pn]** is a policy or scope proposal that needs Myles's decision. **[Gate]** is an acceptance gate. **[Assumption]** is unverified.

---

## 1. Scope

### 1.1 What the capability does

Once per run, after scan targets are known and **before discovery starts**, NetworkMapper takes one read-only snapshot of the scanning computer's own network configuration:

- IP interfaces: index, alias, interface type, connection state, interface metric and DHCP setting per address family;
- unicast addresses and prefix lengths;
- configured routes relevant to the run, including all default routes (configured gateways);
- DNS server addresses per interface and family, in the order Windows reports them;
- the DHCPv4 server address per interface, where Windows reports one;
- OS route lookups for a bounded set of explicitly identified destination addresses chosen from the scan targets (Section 6).

The snapshot carries its collection time window, collection method and per-section status. The console and `report.md` render it from the same captured object. It describes **this computer only**. Route content is **configured** or **OS-selected**, never measured reachability.

### 1.2 What it does not do

- It is not an SNMP replacement and adds no physical-topology knowledge.
- It does not infer any other host's gateway.
- It does not solve portable discovery packaging. NetworkMapper still depends on Nmap and, for its current discovery modes, on Npcap (ARCH-030 §5.1).
- It does not read the neighbor cache. Neighbor-cache collection and gateway-MAC consistency (ARCH-030 C2) are deferred from this first capability.
- It does not create `RelationshipObservation`s or identity observations, change resolvers, categories or cardinality, or register `default_gateway`.
- It does not change `observations.json`, the replay command, `.nmproj` serialization, `devices.csv` or `relationships.csv`.
- It does not change `source_run` values or introduce a shared run identifier.
- It does not read remote hosts' configuration, use credentials, send probes, or capture packets.
- It does not promise capture of the entire network, or even of every route on the scanner (Section 5.4).

### 1.3 Duplicate-work check

**[Repo]** `ROADMAP.md` has no scanner-context, run-context or ARCH-030 entry. `docs/plans/` has no overlapping plan. ARCH-030 §8.5 is the only prior proposal. The nearest existing code is `detect_local_subnet()` (`networkmapper/discovery/local_subnet.py:139-167`), which this plan leaves unchanged.

---

## 2. Current Implementation Boundaries

| Area | Fact at baseline **[Repo]** | Consequence for this plan |
|---|---|---|
| Target selection | `Application.run()` resolves targets from `--subnet` (`application.py:94`, `_parse_subnets` `:505-543`, IPv4 only `:530-536`) or from `detect_local_subnet()` (`:95-110`) | The snapshot is taken immediately after `:110`, when the target list is final, and before providers are built (`:112-115`) |
| Auto-detection | `detect_local_subnet()` uses a UDP `connect()` to `8.8.8.8:80`, which its docstring says transmits no packet (`local_subnet.py:48-75`), then PowerShell `Get-NetIPAddress` with a 5 s timeout (`:95-119`). Any failure returns `None` | Precedent for structured PowerShell reads and injected runners (`:139-143`). Unchanged by this plan |
| Discovery | `engine.discover()` at `application.py:144`. `NmapProvider.discover()` assigns a fresh `uuid4().hex` per call (`nmap_provider.py:132`) as `source_run` (`:184`) | Scanner context is correlated with a run by being in the same run's `RunMetadata` and `report.md`, not through `source_run` |
| Run metadata | `RunMetadata` is a frozen dataclass: `generated_at`, `scan_profile`, `customer_name`, `device_count`, `version` (`reporting/report_run.py:11-24`). It is built after discovery (`application.py:221-226`) | New optional fields with defaults (Section 4.6). Directory naming in `build_report_run_paths` (`report_run.py:63-66`) is unchanged |
| Report | `MarkdownExporter.export(project, output_path, *, run_metadata=None)` renders `# Run Metadata` first when metadata is given (`markdown_exporter.py:30-73`) | The new section is rendered from `run_metadata`, directly after Run Metadata |
| Replay artifact | `ObservationJsonExporter` writes `project.observations` only (PLAN-029 D3; `application.py:229-235`) | Untouched. Scanner context never enters it |
| Tests | `tests/test_application_cli.py` patches `detect_local_subnet` in `_run_application` (`:50-129`) and at six ad hoc sites (patch blocks at `:260`, `:502`, `:564`, `:712`, `:739`, `:772`). *Historical, `91eb3b0`:* `tests/test_identity_pipeline.py:134-153` did **not** patch it and ran with `sys.argv = ["networkmapper"]` (`:146`), so it performed a real local read on the test machine (ARCH-030 §7.5). **[Repo @ ba420aa]** PLAN-031 T0 (`eb9ed7d`) closed that gap. The test now passes an explicit documentation-range subnet, `sys.argv = ["networkmapper", "--subnet", _TEST_SUBNET]` with `_TEST_SUBNET = "192.0.2.0/24"` (`:60`, `:168`). It replaces `detect_local_subnet` with a guard whose side effect `_fail_if_called` raises `AssertionError` (`:63-67`, `:165-167`). It asserts `detect_local_subnet_guard.assert_not_called()`, that `Subnet: 192.0.2.0/24` is printed and that the auto-detection message is absent (`:182-184`) | Every `Application.run()` test site must patch the new collector. The identity-pipeline isolation prerequisite (Section 9.1, Step 0) is already delivered and is kept as is |

---

## 3. Decisions

### 3.1 Technical decisions recommended by this plan

| # | Decision | Rationale |
|---|---|---|
| **D1** | **Run context, not observations.** The snapshot is a value carried in `RunMetadata` and rendered. It is never converted to `IdentityObservation` or `RelationshipObservation`, and no resolver reads it | ARCH-030 Option R1 and §7.3. Keeps ADR-011/012/013 unchanged and keeps it out of `observations.json` (ADR-011 Amendment 1, Decision 4) |
| **D2** | **New package `networkmapper/scanner_context/`**, separate from `discovery/` (which holds providers) and from `reporting/` (which renders) | Scanner context is neither a discovery nor an enrichment provider (ARCH-030 §7.1). A separate package makes the import-boundary guard tests (Section 9.2) simple |
| **D3** | **Collection is separate from interpretation.** The reader returns raw section data. A pure parser builds the snapshot. A pure view builder interprets the snapshot for rendering. Renderers read only the view | Requirement 7. Interpretation is testable without any reader, and no rendering path can trigger a read |
| **D4** | **Collection mechanism: structured PowerShell, two invocations** (configuration, then route lookups), each emitting JSON that Python parses with the standard library (Section 7) | Existing precedent, stdlib-only, cmdlets expose the needed fields. Native-API comparison in Section 7.4 |
| **D5** | **Serialization boundary, with source-level minimization where documented.** Each PowerShell script turns objects into allow-listed fields before `ConvertTo-Json`, so excluded properties never leave the PowerShell process. Where a documented provider-level selection exists (`Get-CimInstance -Property`), the script uses it to narrow what is populated. Section 5.2.1 states what each source returns into the PowerShell process. This plan does **not** claim that excluded properties are never requested or read by the OS: no consulted source documents that (P2) | A field that never reaches Python cannot leak through a later rendering, logging or debugging change. The upstream boundary is stated as it is documented, not assumed |
| **D6** | **Route method: route-consistent partition plus bounded identified-address lookups** (Section 6). Partition boundaries come from the configured route table. Each contiguous part gets at most one OS lookup, for one named address. Output states the lookup result for that address only | Requirement 5. Avoids ranking routes in Python (ARCH-030 §4.3) and never generalizes one address to a range |
| **D7** | **One snapshot per run**, before discovery. No second snapshot after discovery in the first version | Smallest useful step. A changed configuration during the scan is disclosed as a limitation (Section 5.5), not detected |
| **D8** | **Fail soft, never raise.** `collect_scanner_context()` always returns a snapshot. Every failure becomes a bounded status and issue code. The existing scan continues unchanged | Requirement 3 |
| **D9** | **Numeric, total ordering** for every collection, with explicit tie breakers (Section 4.7). DNS server order is the exception: it is preserved as reported, because the order is meaningful | Requirement 6 |
| **D10** | **No new identifier.** Correlation with observations is by run: the snapshot lives in the same `RunMetadata` and the same `report.md` as that run's other artifacts. `source_run` semantics are unchanged | Requirement 4 and issue scope |
| **D11** | **Scan targets recorded in `RunMetadata`** (`scan_targets`, `target_source`), rendered in Run Metadata whenever present, independent of whether scanner context is enabled | ARCH-030 §8.1 item 4; closes ARCH-026 §8.3 / §10.1 step 5. See compatibility note C2 (Section 10) |
| **D12** | **Timestamps:** naive local `datetime.now()` at collection start and end, matching `RunMetadata.generated_at` and provider `observed_at`. Never normalized | Consistency with existing conventions (PLAN-029 §6) |
| **D13** | **Bounded work:** at most 64 route lookups per run, at most 256 parts per target, and a 15 s timeout per PowerShell invocation. Limits are module constants and every limit hit is reported | Prevents a pathological route table from delaying the scan without disclosure |

### 3.2 Owner proposals (need Myles's decision)

These are proposals with recommended defaults, not decisions. The plan is written so each can change without architectural rework.

| # | Proposal | Recommended default | Alternatives |
|---|---|---|---|
| **P1** | **Collection trigger** | **Opt-in**: collected only with a new `--scanner-context` flag, until Gate G1 (Section 11) passes and the owner decides otherwise | Default-on with a `--no-scanner-context` opt-out |
| **P2** | **Collected fields and guarantee level** | **Fields:** allow-list in Section 5.2. Excluded: MAC addresses, adapter hardware descriptions, Wi-Fi network or profile names, DNS suffixes and search lists, DHCP lease times, the computer's hostname, proxy settings, neighbor cache. **Guarantee (recommended, P2-B):** excluded properties may exist transiently inside the PowerShell process (Section 5.2.1). The script never writes them to stdout, and PowerShell's stderr goes to the null device rather than into Python (Section 7.2). So they are never serialized to Python, retained in the snapshot, logged or rendered. Python-side tests verify this boundary. Neither tests nor G1 can verify what the OS provider read internally | **P2-A (strict):** excluded properties are never requested or read. No consulted Microsoft source supports this. Adopting it would mean dropping every source that lacks such a contract, which is all of them. Not recommended. **Other:** add or remove specific fields |
| **P3** | **Output destinations** | Console and `report.md` only. Not `devices.csv`, `relationships.csv`, `observations.json`, `.nmproj`, the workbench file, runtime telemetry or any separate artifact | Also write a separate machine-readable snapshot file (not proposed for the first version) |
| **P4** | **Audience** | `report.md` is treated as a **local engineering artifact** under the gitignored `output/` directory. The section heading and preamble say it describes the technician's computer. No customer-facing report exists today; any future customer-facing report must decide inclusion again, defaulting to excluded | Allow inclusion in customer-facing material now |
| **P5** | **IPv6** | Collect IPv6 addresses, default routes and DNS servers as context. Render them, except temporary (privacy-extension) addresses, which are counted but not shown. No IPv6 target claims | Collect IPv6 but render counts only; or omit IPv6 entirely |
| **P6** | **Interface aliases** | Rendered, because they are how a technician tells interfaces apart. Disclosed in the preamble that aliases can be user-chosen names | Replace aliases with `Interface <index>` |

No new customer-report system, redaction mode or approval flow is proposed.

---

## 4. Data Contract

All types live in `networkmapper/scanner_context/models.py`, are frozen dataclasses or `StrEnum`s, and use only the standard library. Addresses are stored as canonical strings produced by `ipaddress` (`str(ipaddress.ip_address(...))`, `str(ipaddress.ip_network(..., strict=True))`). Every comparison uses parsed `ipaddress` objects, never string ordering.

### 4.1 Enumerations

| Enum | Values | Meaning |
|---|---|---|
| `CollectionStatus` | `COMPLETE`, `PARTIAL`, `UNAVAILABLE`, `NOT_SUPPORTED` | Snapshot-level outcome. `PARTIAL`: at least one section or field failed but some data was read. `UNAVAILABLE`: nothing usable was read. `NOT_SUPPORTED`: not Windows; nothing was attempted |
| `SectionStatus` | `COLLECTED`, `UNAVAILABLE`, `TIMED_OUT`, `NOT_ATTEMPTED` | Per section |
| `SectionName` | `INTERFACES`, `ADAPTERS`, `ADDRESSES`, `ROUTES`, `DNS_SERVERS`, `DHCP_SERVERS`, `ROUTE_LOOKUPS` | Fixed order used for rendering and sorting |
| `IssueCode` | `UNSUPPORTED_PLATFORM`, `POWERSHELL_NOT_FOUND`, `POWERSHELL_FAILED`, `TIMEOUT`, `INVALID_OUTPUT`, `SECTION_FAILED`, `FIELD_INVALID`, `RECORD_DUPLICATE`, `ENCODING_LOSSY`, `LOOKUP_UNAVAILABLE`, `LOOKUP_LIMIT`, `ROUTE_TABLE_INCOMPLETE`, `PART_LIMIT`, `INCONSISTENT_SNAPSHOT`, `INTERNAL_ERROR` | Bounded reasons. Messages never include raw command output or exception messages, only exception **type names** |
| `TargetSource` | `OPERATOR`, `AUTO_DETECTED` | Whether targets came from `--subnet` or `detect_local_subnet()` |
| `AddressFamily` | `IPV4`, `IPV6` | |
| `RouteRole` | `DEFAULT`, `ON_LINK`, `VIA_NEXT_HOP`, `LOCAL_HOST`, `DIRECTED_BROADCAST`, `LOOPBACK` | Derived from the route's fields and the scanner's own addresses (Section 5.3). A label, not a preference. **Roles never remove a route from partitioning** |
| `LookupStatus` | `FOUND`, `UNAVAILABLE`, `TIMED_OUT`, `NOT_LOOKED_UP_LIMIT`, `NOT_APPLICABLE` | Per identified address. `UNAVAILABLE` means the lookup raised an error or returned an incomplete result: Windows' selection is **unknown**. It is never evidence that no route exists. There is deliberately no "no route" lookup status: the `Find-NetRoute` page documents no result that distinguishes "no route" from other errors |
| `NotApplicableReason` | `OWN_ADDRESS`, `DIRECTED_BROADCAST`, `LOOPBACK`, `NO_ELIGIBLE_ADDRESS`, `NO_CONFIGURED_ROUTE` | Why a part has no lookup (Section 6.2) |
| `PartKind` | `ORDINARY`, `OWN_ADDRESS`, `DIRECTED_BROADCAST`, `LOOPBACK` | Single-address parts that are labeled specially (Section 6.1) |
| `LookupReason` | `PART_REPRESENTATIVE` | Why the address was looked up. Single value in the first version, kept for extension |

### 4.2 Snapshot

```python
@dataclass(frozen=True)
class ScannerContextSnapshot:
    status: CollectionStatus
    collection_method: str            # "powershell-nettcpip/1"
    started_at: datetime | None       # None only for NOT_SUPPORTED
    completed_at: datetime | None
    target_source: TargetSource
    requested_targets: tuple[str, ...]   # canonical IPv4 CIDRs, Section 4.7 order
    sections: tuple[SectionResult, ...]  # one per SectionName, SectionName order
    interfaces: tuple[ScannerInterface, ...]
    routes: tuple[ConfiguredRoute, ...]  # relevant routes only (Section 5.3)
    routes_seen: int | None              # total routes read before filtering
    route_table_complete: bool           # Section 5.3.1; absence is claimed only when True
    lookups: tuple[RouteLookup, ...]
    issues: tuple[CollectionIssue, ...]
```

```python
@dataclass(frozen=True)
class SectionResult:
    section: SectionName
    status: SectionStatus
    issue: IssueCode | None

@dataclass(frozen=True)
class CollectionIssue:
    code: IssueCode
    section: SectionName | None
    subject: str | None   # a canonical address, prefix or "if:<index>"; never free text
    detail: str | None    # exception type name or a fixed phrase from Section 8; never raw output
```

### 4.3 Interfaces and addresses

```python
@dataclass(frozen=True)
class ScannerInterface:
    interface_index: int
    alias: str | None
    interface_type: int | None        # IANA ifType number, rendered via a fixed label map
    operational_status: int | None    # MSFT_NetAdapter InterfaceOperationalStatus (1 = Up, 2 = Down, ...), rendered via a fixed map
    hidden: bool | None
    virtual: bool | None
    families: tuple[InterfaceFamilySettings, ...]  # IPv4 before IPv6
    addresses: tuple[InterfaceAddress, ...]
    dns_servers: tuple[DnsServerList, ...]          # IPv4 before IPv6
    dhcpv4_server: str | None

@dataclass(frozen=True)
class InterfaceFamilySettings:
    family: AddressFamily
    connection_state: str | None      # "Connected" / "Disconnected"
    interface_metric: int | None
    dhcp_enabled: bool | None

@dataclass(frozen=True)
class InterfaceAddress:
    family: AddressFamily
    address: str
    prefix_length: int
    prefix_origin: str | None         # e.g. "Dhcp", "Manual", "WellKnown"
    suffix_origin: str | None         # "Random" marks an IPv6 temporary address (P5)
    address_state: str | None         # e.g. "Preferred", "Tentative"

@dataclass(frozen=True)
class DnsServerList:
    family: AddressFamily
    servers: tuple[str, ...]          # order preserved as reported
```

`interface_type` is stored as the number. A fixed map in `view.py` renders known values (6 Ethernet, 71 Wi-Fi, 24 Loopback, 131 Tunnel, 53 Virtual (proprietary)) and anything else as `ifType <n>`. `operational_status` is stored as the number and rendered through a fixed map of the class's documented values, with `status <n>` for anything else. Enum-name strings such as `Connected` are stored as reported and rendered unchanged. **[Assumption]** CIM enum names are not localized, unlike `ipconfig` labels (PLAN-013A §Step 3). Gate G1 confirms this on a non-English locale only if the owner authorizes that variant.

### 4.4 Routes

```python
@dataclass(frozen=True)
class ConfiguredRoute:
    family: AddressFamily
    destination_prefix: str           # canonical CIDR
    next_hop: str | None              # None means on-link (0.0.0.0 or ::)
    interface_index: int
    route_metric: int | None          # the route's metric offset
    interface_metric: int | None      # copied from the interface's family settings at parse time
    protocol: str | None              # e.g. "NetMgmt", "Dhcp", "Local", "RouterAdvertisement"
    role: RouteRole
```

Effective metric is **rendered** as `route_metric + interface_metric` when both are present, labeled with Microsoft's definition (Section 5.3). It is never used to rank or select.

### 4.5 Route lookups

```python
@dataclass(frozen=True)
class RouteLookup:
    destination: str                  # the one address looked up
    reason: LookupReason
    status: LookupStatus
    source_address: str | None        # local address Windows selected
    interface_index: int | None
    route_destination_prefix: str | None
    route_next_hop: str | None        # None means on-link
    route_metric: int | None
    error_type: str | None            # exception type name, or "incomplete-result", on UNAVAILABLE
    not_applicable_reason: NotApplicableReason | None   # set only for NOT_APPLICABLE
```

`FOUND` requires both a local-address object and a route object with every route field parsed. Anything less, including an empty result without an error, is `UNAVAILABLE` with `error_type="incomplete-result"`. It is never inferred to mean "no route".

### 4.6 `RunMetadata` integration

`networkmapper/reporting/report_run.py` gains three optional fields, after `version`:

```python
    scan_targets: tuple[str, ...] = ()
    target_source: TargetSource | None = None
    scanner_context: ScannerContextSnapshot | None = None
```

- Defaults keep every existing constructor valid (`tests/test_report_run.py`, `tests/test_markdown_exporter.py`, `tests/test_observation_capture.py`).
- `build_report_run_paths` does not read the new fields. Directory names are unchanged.
- `RunMetadata` is still built once, after discovery. `Application` passes the snapshot it captured before discovery. Nothing is recollected.
- `report_run.py` imports `TargetSource` and `ScannerContextSnapshot` from `networkmapper.scanner_context.models`, which imports nothing from `reporting/` (no cycle).

### 4.7 Ordering, duplicates, nullable fields and timestamps

All sort keys are tuples of integers, booleans and strings. `None` never meets a comparison: each nullable position is encoded as `(value is None, value or <zero of its type>)`, so `None` sorts last.

| Collection | Total sort key |
|---|---|
| `requested_targets` | `(int(network_address), prefix_length)` |
| `interfaces` | `(interface_index,)`. Unique after parsing (see duplicates) |
| `families`, `dns_servers` | `(family_rank,)` with IPv4 = 0, IPv6 = 1 |
| `addresses` | `(family_rank, int(address), prefix_length, prefix_origin?, suffix_origin?, address_state?)` |
| `routes` | `(family_rank, int(network_address), prefix_length, interface_index, next_hop is None, int(next_hop) or 0, route_metric?, protocol?)` |
| matched routes within a part | same as `routes`. Rendered with the note "listed in address order, not preference order" |
| target parts | `(target sort key, int(first_address))` |
| `lookups` | `(int(destination),)`. Unique: an address is looked up at most once per run |
| `issues` | `(code, section rank, subject?, detail?)` |
| `sections` | `SectionName` declaration order |
| DNS `servers` | **Not sorted.** Windows' order is the resolver preference order and is preserved. Exact duplicates within one list are kept, because removing them would change the reported configuration |

`?` marks a nullable position, encoded as above.

**Duplicates.** Records that are equal in every parsed field are collapsed to one and a `RECORD_DUPLICATE` issue is recorded once per section. Two interface records with the same index but different fields keep the first in sort order of their full field tuple and record `INCONSISTENT_SNAPSHOT` with `subject="if:<index>"`.

**Timestamps.** `started_at` is taken immediately before the first reader call. `completed_at` is taken after the last reader call returns or times out. Both are naive local `datetime.now()` values from the scanner's clock (D12). They bound when values were read. They do not make the reads atomic: the two PowerShell invocations, and the cmdlets within one invocation, read at slightly different moments (Section 5.5).

---

## 5. Collection Scope

### 5.1 Timing

| Moment | Action |
|---|---|
| After target resolution (`application.py:110`) | If enabled (P1), call `collect_scanner_context(...)` once |
| Immediately after | Print the console block (Section 7.6) |
| Discovery (`:144`) and everything after | Unchanged |
| Report generation (`:221-251`) | `RunMetadata` carries the snapshot. `MarkdownExporter` renders it |

Collection happens before discovery so that it describes the configuration the scan started with, and so that Nmap's own activity cannot affect what is read. It reflects **requested targets**, not discovery outcomes. The first version makes no per-discovered-host route lookups and does not correlate discovered devices with parts. That correlation is a possible later addition, listed in Section 12.

### 5.2 Fields (allow-list, P2)

| Section | Cmdlet **[Official]** | Properties selected (projected in the script, D5) |
|---|---|---|
| `INTERFACES` | `Get-NetIPInterface` ("gets an IP interface, including IPv4 and IPv6 addresses, and the associated address configuration") | `InterfaceIndex`, `InterfaceAlias`, `AddressFamily`, `ConnectionState`, `InterfaceMetric`, `Dhcp` |
| `ADAPTERS` | `Get-CimInstance -Namespace root/StandardCimv2 -ClassName MSFT_NetAdapter -Property InterfaceIndex, InterfaceType, InterfaceOperationalStatus, Hidden, Virtual` (the class behind `Get-NetAdapter`; property names from Microsoft's archived class page, to re-confirm in Step 2) | interface index, IANA interface type, operational status, hidden and virtual flags. **Not** `PermanentAddress` (MAC), **not** `InterfaceDescription` |
| `ADDRESSES` | `Get-NetIPAddress` (already used by `local_subnet.py:111-112`) | `InterfaceIndex`, `IPAddress`, `PrefixLength`, `AddressFamily`, `PrefixOrigin`, `SuffixOrigin`, `AddressState` |
| `ROUTES` | `Get-NetRoute`, active store only (the store-selection parameter is pinned in Step 2) | `DestinationPrefix`, `NextHop`, `InterfaceIndex`, `RouteMetric`, `Protocol`, `AddressFamily` |
| `DNS_SERVERS` | `Get-DnsClientServerAddress` ("Gets DNS server IP addresses from the TCP/IP properties on an interface") | interface index, address family, server address list |
| `DHCP_SERVERS` | `Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration -Filter "IPEnabled = TRUE" -Property InterfaceIndex, DHCPServer` (`DHCPServer`: "IP address of the dynamic host configuration protocol (DHCP) server"; `InterfaceIndex`: "Index value that uniquely identifies a local network interface") | `InterfaceIndex`, `DHCPServer`. Stored only if it parses as an IPv4 address |
| `ROUTE_LOOKUPS` | `Find-NetRoute -RemoteIPAddress <a>` ("Finds the best local IP address and the best route to reach a remote address"; returns a `NetIPAddress` and a `NetRoute`) | selected local address; selected route's destination prefix, next hop, interface index, metric |

**Property names to pin at implementation.** The consulted cmdlet pages document parameters, not output property lists. For example, the `Get-DnsClientServerAddress` page does not name its server-list property, and the `Get-NetAdapter` page does not list `InterfaceType` or `Status`. Implementation Step 2 must confirm each selected property name against current Microsoft class documentation (`MSFT_NetIPInterface`, `MSFT_NetAdapter`, `MSFT_NetIPAddress`, `MSFT_NetRoute`, `MSFT_DNSClientServerAddress`) and cite it in code comments. The parser treats a missing property as a field-level `FIELD_INVALID`, never as a guessed value. Shapes are confirmed on a real system only through Gate G1, never by reading the developer's machine.

### 5.2.1 Collection boundary per source (R2)

"Returned into PowerShell" is what the consulted documentation says the call returns into the PowerShell process. What the OS provider reads internally is undocumented for every source.

| Source | Returned into PowerShell (documented) | Leaves PowerShell (this plan) |
|---|---|---|
| `Get-NetIPInterface`, `Get-NetIPAddress`, `Get-NetRoute`, `Get-DnsClientServerAddress` | Full objects. Outputs are CIM instances (for example `MSFT_NetIPInterface`); the consulted pages document no property-level selection | Only the Section 5.2 fields, after `Select-Object` projection |
| `MSFT_NetAdapter` via `Get-CimInstance -Property` | **[Official]** "The object returned also contains the key properties even if you have not listed them … Other properties of the class are present but they are not populated." The consulted class page does not identify the key properties. It does list `SystemName` ("Scoping system's name"), which could be the computer's name | Only the five listed fields. Key properties, whatever they are, are dropped by projection |
| `Win32_NetworkAdapterConfiguration` via `Get-CimInstance -Property` | As above: requested plus key properties | `InterfaceIndex`, `DHCPServer` only |
| `Find-NetRoute` | Full `NetIPAddress` and `NetRoute` objects | Local address and the four route fields only |
| Error records | Exception objects, whose messages may include values | Only the exception **type name**, inside the JSON. PowerShell stderr is redirected to the null device by `subprocess` (`stderr=DEVNULL`), so its bytes never enter Python (Section 7.2) |

Python-side tests can verify the right-hand column only: the parser accepts nothing outside the allow-list, and the snapshot, renderers and issue details carry no excluded value. They cannot verify the middle column. Under P2-B, that limit is stated in the implementation report and in the code comment on each script.

### 5.3 Relevant routes and roles

All routes are read, `routes_seen` records the count, and only relevant routes are kept:

1. every default route (`0.0.0.0/0`, `::/0`): role `DEFAULT`;
2. every IPv4 route whose prefix overlaps at least one requested target;
3. no other routes. Multicast, unrelated host routes and unrelated subnets are counted in `routes_seen` but not stored.

Relevance is decided in Python from parsed records. A record whose family or destination prefix does not parse cannot be judged relevant or irrelevant, so it makes the table incomplete (Section 5.3.1).

### 5.3.1 Route-table completeness (R1b)

`route_table_complete` is `True` only if **all** of these hold:

1. The `ROUTES` section reported `ok: true`. The script runs every cmdlet with a terminating-error policy (Section 7.2), so a non-terminating error during enumeration turns the section into `ok: false` rather than a short, apparently successful list.
2. The section's emitted `count` equals the number of records in its `items` array. The script computes `count` from the same collection it serializes, so a mismatch means truncated or malformed output.
3. Every record's family and destination prefix parsed. These are the two fields matching depends on. A record with an unparseable next hop, interface index or metric is kept, with those fields `None` and a `FIELD_INVALID` issue. It does not make the table incomplete, because its match against a target is still known.
4. No route record was dropped as a duplicate conflict or for any other reason.
5. `routes_seen > 0`. **[Assumption]** A working Windows IP stack always reports at least its loopback routes, so a zero-row read is treated as an incomplete read rather than as proof that no routes exist.

When `route_table_complete` is `False`:
- partitioning still uses every route that did parse;
- matched sets are labeled "known configured routes; the route table could not be read completely, so this list may be missing routes";
- an empty matched set is **not** reported as absence. It reads "No matching route among the routes that could be read; absence not established";
- lookups are attempted for such parts as for any ordinary part, because the lookup can still add information;
- the snapshot status is `PARTIAL` with issue `ROUTE_TABLE_INCOMPLETE`.

Roles are assigned from the route's own fields and the scanner's own interface addresses (`ADDRESSES` section) only. They label routes for rendering and decide which single-address parts are looked up. **They never remove a route from partition boundaries or matched-route sets** (Section 6.1). A wrong label therefore cannot change which configured routes are reported for an address.

| Role | Rule |
|---|---|
| `DEFAULT` | prefix length 0 |
| `LOOPBACK` | destination within `127.0.0.0/8` or `::1/128` |
| `LOCAL_HOST` | full-length prefix (/32 or /128) equal to one of the scanner's own addresses **on the same interface** |
| `DIRECTED_BROADCAST` | all of: (a) IPv4 /32; (b) on-link next hop; (c) not equal to any scanner address; (d) equal to the broadcast address of a **broadcast-capable scanner subnet** on the same interface. A broadcast-capable scanner subnet is `ip_network(f"{address}/{prefix_length}", strict=False)` for one of the scanner's own IPv4 addresses on that interface, with prefix length **0 to 30**. Route-table prefixes are never the source, so a /32 route cannot qualify through its own prefix. /31 subnets (no broadcast address, RFC 3021) and /32 addresses are excluded |
| `ON_LINK` | next hop is `0.0.0.0` / `::` |
| `VIA_NEXT_HOP` | anything else |

Rules are applied in table order; the first match wins. Consequences:
- An on-link /32 to another host, for example `192.0.2.200/32` while the scanner has `192.0.2.57/24`, is `ON_LINK`. It is not that subnet's broadcast address.
- On a /31 link (scanner `192.0.2.10/31`), the scanner's own `/32` is `LOCAL_HOST` and the peer's `/32` is `ON_LINK`, whichever endpoint the scanner holds.

**Uncertainty.** If the `ADDRESSES` section is unavailable, `LOCAL_HOST` and `DIRECTED_BROADCAST` cannot be established. Such routes take the next applicable role (`ON_LINK`), and the view prints "Some host routes could not be classified because this computer's addresses were unavailable". The routes still take part in partitioning. **[Official]** Microsoft documents that the effective metric is the sum of the route metric and the interface metric. The consulted pages do not document how prefix length and metric interact, so this plan never ranks routes (ARCH-030 §4.3).

### 5.4 What is and is not captured

- Every IP interface Windows reports, including hidden adapters. The rendered interface table shows interfaces that are connected for at least one family, plus any interface referenced by a stored route or a lookup. Others are counted in one line ("3 other interfaces not shown: disconnected and not referenced").
- IPv4 targets only, because `--subnet` is IPv4-only (`application.py:530-536`). IPv6 is context only (P5).
- Not captured: routes unrelated to the targets, persistent-store routes that are not active, firewall or VPN-client policy, proxy settings, any per-application routing, and anything about other computers.

### 5.5 Configuration changes

- **During collection.** Reads are not atomic. If a lookup reports an interface index absent from `interfaces`, or a selected route absent from `routes`, the parser records `INCONSISTENT_SNAPSHOT` with the subject, and the view prints "Configuration may have changed during collection".
- **During the scan.** Not detected in the first version (D7). The rendered preamble states that the snapshot was taken before discovery and that later changes, such as a VPN connecting, are not reflected.

---

## 6. Route Method

### 6.1 Route-consistent partition (pure)

`networkmapper/scanner_context/partition.py`:

```python
def partition_target(
    target: ipaddress.IPv4Network,
    routes: Sequence[ConfiguredRoute],      # relevant IPv4 routes
    own_addresses: Sequence[ipaddress.IPv4Address],
    *,
    max_parts: int = MAX_PARTS_PER_TARGET,  # 256
) -> TargetPartition
```

1. **Boundary routes:** **every** IPv4 route overlapping `target`, whatever its role (R3). `LOCAL_HOST`, `DIRECTED_BROADCAST` and on-link host routes are boundaries like any other route. The matched-set guarantee in step 4 therefore holds for every address, including broadcast and host-route addresses.
2. **Cut points:** for each boundary route, its first address and last address + 1, clipped to `target`. For each own address inside `target`, the address and address + 1.
3. **Ranges:** sort cut points as integers and form contiguous ranges covering `target` exactly.
4. **Matched set:** for each range, the set of boundary routes whose prefix contains it. By construction every address in a range is matched by exactly the same set.
5. **Merge:** join adjacent ranges whose matched sets are equal and which contain no own address.
6. **Kind:** a single-address range that is an own address is `OWN_ADDRESS`. A single-address range whose matched set contains a `DIRECTED_BROADCAST` route for that address is `DIRECTED_BROADCAST`. A range inside `127.0.0.0/8` is `LOOPBACK`. Everything else is `ORDINARY`. Kind affects labels and lookups only (Section 6.2), never the matched set.
7. **Limit:** if the part count exceeds `max_parts`, keep the first `max_parts` in address order and record `PART_LIMIT` with the target as subject.

```python
@dataclass(frozen=True)
class TargetPart:
    first_address: str
    last_address: str
    address_count: int
    matched_routes: tuple[ConfiguredRoute, ...]   # Section 4.7 order
    kind: PartKind
    representative: str | None                    # Section 6.2

@dataclass(frozen=True)
class TargetPartition:
    target: str
    parts: tuple[TargetPart, ...]
    truncated: bool
    routes_complete: bool    # copied from snapshot.route_table_complete
```

The partition is a **statement about configured routes**: "every address in this part is matched by these configured routes". It is not a statement about which route Windows selects. An empty matched set means no configured route matches, which is itself a configuration fact.

### 6.2 Identified-address lookups (collection)

- **No lookup** (`NOT_APPLICABLE`, with the reason) for parts of kind `OWN_ADDRESS`, `DIRECTED_BROADCAST` or `LOOPBACK`, and for parts with an **empty matched set while `route_table_complete` is `True`** (`NO_CONFIGURED_ROUTE`). Only that case is a **valid absence**, established by a completely read route table (Section 5.3.1). It needs no lookup. With an incomplete table, an empty-set part is looked up like an ordinary part, and absence is never stated.
- **Representative** for other parts: the lowest address in the part that is not the target's network address and not the target's broadcast address (both only for target prefixes up to /30), and not an own address. If none exists, `representative` is `None` and the reason is `NO_ELIGIBLE_ADDRESS`.
- **Lookups** run for representatives across all targets in `(target, first_address)` order, up to `MAX_ROUTE_LOOKUPS = 64` per run. The rest are `NOT_LOOKED_UP_LIMIT` and one `LOOKUP_LIMIT` issue is recorded.
- **Results:**
  - `FOUND`: "Windows selected, for 203.0.113.1: next hop 192.0.2.1 on Ethernet".
  - `UNAVAILABLE`: "Route lookup unavailable for 203.0.113.1 (<error type>); Windows' selection is unknown".
  - `TIMED_OUT`: "Route lookups timed out; Windows' selection is unknown".

  No wording says "for this part", "reached via" or "no route" for a lookup. "No configured route" appears only for an empty matched set.

**Why this is bounded and not generalized.** The partition guarantees the matched configured routes are identical across a part. **[Assumption]** Windows' choice should then be the same for every address in the part, because selection depends on the destination through the matching routes. Microsoft does not document that, so the output reports the selection for the looked-up address only and lists the part's matched configured routes beside it. The reader sees both facts and their scope.

### 6.3 Corner cases

| Case | Partition result | Lookup | Rendered statement |
|---|---|---|---|
| Whole target on-link | One part matched by the on-link route and the default route; additional single-address parts for an own address and for a directed-broadcast route, if present (S1) | One per part | Matched routes listed; selection for the named address |
| More-specific VPN route splits a target | Two parts with different matched sets | One per part | "Target is split across 2 parts with different configured routes" |
| Mixed: several splits | Up to 256 parts | Up to 64 lookups overall | Limits reported when hit |
| No configured route (valid absence; table complete) | One part, empty matched set | `NOT_APPLICABLE` (`NO_CONFIGURED_ROUTE`); not attempted | "No configured route on this computer matches this part" |
| Empty matched set, table incomplete (for example, the only matching record had an unparseable prefix) | One part, empty known set | Looked up normally | "No matching route among the routes that could be read; absence not established", plus the lookup result |
| Lookup raises an error, for example access denied or a provider error | Unchanged | `UNAVAILABLE` with the error type | "Route lookup unavailable for <a> (<type>); Windows' selection is unknown". Never "no route" |
| Lookup returns without error but incompletely | Unchanged | `UNAVAILABLE`, `incomplete-result` | As above |
| Own address inside target | Single-address part, kind `OWN_ADDRESS` | `NOT_APPLICABLE` (`OWN_ADDRESS`) | "<a> is this computer's own address" |
| Target equals own /32 | One own-address part | `NOT_APPLICABLE` (`OWN_ADDRESS`) | as above |
| Directed-broadcast route inside target (scanner `192.0.2.57/24`, route `192.0.2.255/32` on-link) | Single-address part, kind `DIRECTED_BROADCAST`, matched set includes the /32 | `NOT_APPLICABLE` (`DIRECTED_BROADCAST`) | "Broadcast address of this computer's subnet 192.0.2.0/24" |
| On-link host route to another address (`192.0.2.200/32`) | Single-address part, kind `ORDINARY`, matched set includes the /32 (`ON_LINK`) | Looked up normally | Matched routes include "192.0.2.200/32 on-link" |
| /31 link (scanner `192.0.2.10/31` or `192.0.2.11/31`; target `192.0.2.10/31`) | Own endpoint is `OWN_ADDRESS`; peer endpoint is `ORDINARY`, with its /32 `ON_LINK` in the matched set | Peer looked up; own not | No broadcast wording |
| Addresses section unavailable | Host routes stay boundaries with role `ON_LINK`; no own-address parts | Looked up normally | "Some host routes could not be classified because this computer's addresses were unavailable" |
| Loopback target (`127.0.0.0/8`, accepted by `_parse_subnets`) | Matched by the loopback route, kind `LOOPBACK` | `NOT_APPLICABLE` (`LOOPBACK`) | "Loopback range on this computer" |
| Multiple default routes | Both appear in matched sets | Selection for the named address only | Both listed with route metric, interface metric and their sum. No "preferred" label |
| Route on a disconnected interface | Included as configured | Whatever Windows returns | Interface state shown beside the route |
| Lookup selects a route not in the stored table | — | `FOUND` | Shown, plus `INCONSISTENT_SNAPSHOT` note |
| `/31` and `/32` targets | Representative rules skip network/broadcast exclusion for prefixes longer than /30 | As normal | As normal |
| Routes section failed | No partition; parts unavailable | Not attempted | "Routes could not be read; target routes not shown" |

---

## 7. Mechanism and Interfaces

### 7.1 Modules and symbols

| File | Symbols | Purity |
|---|---|---|
| `networkmapper/scanner_context/__init__.py` | Re-exports `collect_scanner_context`, `ScannerContextSnapshot`, `ScannerContextView` | — |
| `networkmapper/scanner_context/models.py` | Section 4 types and enums | Pure |
| `networkmapper/scanner_context/powershell_reader.py` | `RunnerResult(exit_code, stdout)`, `PowerShellRunner = Callable[[str, float], RunnerResult]`, `run_powershell(script, timeout) -> RunnerResult` (the only function that starts a process; stderr to `DEVNULL`, Section 7.2), `CONFIGURATION_SCRIPT`, `build_lookup_script(addresses)`, `read_configuration(runner)`, `read_route_lookups(addresses, runner)` | I/O only through `runner` |
| `networkmapper/scanner_context/parsing.py` | `parse_configuration(raw) -> ParsedConfiguration`, `parse_lookups(raw, requested) -> tuple[RouteLookup, ...]` | Pure |
| `networkmapper/scanner_context/partition.py` | `partition_target`, `TargetPart`, `TargetPartition`, `select_representative`, `MAX_PARTS_PER_TARGET` | Pure |
| `networkmapper/scanner_context/collector.py` | `collect_scanner_context(targets, *, target_source, runner=run_powershell, clock=datetime.now, platform=sys.platform) -> ScannerContextSnapshot`, `MAX_ROUTE_LOOKUPS`, `POWERSHELL_TIMEOUT_SECONDS = 15.0` | Orchestration |
| `networkmapper/scanner_context/view.py` | `ScannerContextView.from_snapshot(snapshot)` with interface rows, gateway rows, partitions with lookups, notes and limitation lines | Pure |
| `networkmapper/reporting/scanner_context_rendering.py` | `render_scanner_context_console(view) -> list[str]`, `render_scanner_context_markdown(view) -> list[str]` | Pure |

Modified:

| File | Change |
|---|---|
| `networkmapper/reporting/report_run.py` | Three optional `RunMetadata` fields (Section 4.6) |
| `networkmapper/exporters/markdown_exporter.py` | `_render_run_metadata` adds `- Scan Targets: ...` and `- Target Source: ...` lines when present (D11). `export` appends the scanner-context section after Run Metadata when `run_metadata.scanner_context` is not `None` |
| `networkmapper/application.py` | `--scanner-context` flag (P1); `TargetSource` tracking at `:94-110`; one collector call after `:110`; console print; pass `scan_targets`, `target_source`, `scanner_context` into `RunMetadata` at `:221-226` |

Unchanged: `networkmapper/discovery/` (including `local_subnet.py`), `observations/`, `identity/`, `relationships/`, `project/`, `exporters/observation_json_exporter.py`, `csv_exporter.py`, `relationship_csv_exporter.py`, `devtools/` (including `replay_observations.py` and `validate.py`), `docs/ADR.md`, `requirements` files.

### 7.2 Configuration script contract

One `powershell.exe -NoProfile -NonInteractive -NoLogo -Command <script>` invocation. The script:

- begins by setting `$ErrorActionPreference = 'Stop'`, and passes `-ErrorAction Stop` to every cmdlet. A non-terminating error during enumeration therefore becomes a terminating one, caught by that section's handler. A failed read can never look like a successful empty or short list (R1b);
- silences the other output streams: `$WarningPreference`, `$VerbosePreference`, `$InformationPreference` and `$ProgressPreference` are all set to `'SilentlyContinue'`. Only the final JSON object is written to stdout;
- wraps each section in its own `try { ... } catch { ... }`, so one failing cmdlet yields `{"ok": false, "error": "<exception type name>"}` for that section only. The exception message is never emitted. A successful section emits `{"ok": true, "count": <n>, "items": [...]}`, with `count` taken from the same collection that is serialized (Section 5.3.1);
- wraps the whole script in an outer `try/catch` that emits only `{"format": ..., "fatal": "<exception type name>"}` and exits with code 3;
- uses `Get-CimInstance -Property` for the two CIM sources (Section 5.2.1);
- projects each object with `Select-Object` to the allow-listed properties, casting enums to their names, so the JSON shape is owned by this script rather than by default CIM serialization;
- emits one object `{"format": "networkmapper.scanner-config", "version": 1, "sections": {...}}` with `ConvertTo-Json -Depth 5 -Compress`. **[Official]** ConvertTo-Json's default depth is 2, and it "emits a warning if the number of levels in an input object exceeds this number"; the explicit depth avoids silent truncation;
- tries to set UTF-8 console output encoding, ignoring failure. Python decodes stdout as UTF-8 with `errors="replace"` and records `ENCODING_LOSSY` if a replacement character appears;
- does not pass `-ExecutionPolicy`. **[Official]** Execution policy "controls the conditions under which PowerShell loads configuration files and runs scripts", and `Restricted` "permits individual commands". Whether a `-Command` string counts as a script is not stated on the page; Gate G1 covers it indirectly, and failure maps to `POWERSHELL_FAILED`;
- takes no external input. It is a constant string.

**Process streams (R2b).** `run_powershell` calls `subprocess.run(args, stdin=subprocess.DEVNULL, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, timeout=timeout, check=False)`.
- **stderr** is never captured, merged into stdout (`stderr=STDOUT` is never used) or read. Its bytes never enter the Python process. **[Official]** Python's `subprocess` documentation distinguishes `PIPE` (capture) from `DEVNULL` (the special file `os.devnull`).
- **stdout** is the only channel into Python. It carries the script's controlled JSON, including the bounded error fields above.
- **Timeouts:** `subprocess.TimeoutExpired.stderr` is `None` with this configuration. The handler records only `TIMEOUT` and discards any partial `stdout` without parsing or storing it.
- **Runner signature:** the runner returns `RunnerResult(exit_code: int, stdout: bytes)`. There is no stderr field, so no caller or fake runner can carry stderr into the snapshot.
- **Non-JSON stdout:** text that is not the expected JSON (for example host output that the script's stream preferences did not suppress) is rejected as `INVALID_OUTPUT`. The bytes are discarded without being stored, logged or rendered.
- **Residual:** stdout content the script does not control is reachable only through the PowerShell host, not through cmdlet error records. That residual is in Python memory transiently and is stated here, not hidden.

Under P2-B, the promise is that excluded values are never written by the script to stdout, and stderr never reaches Python.

### 7.3 Lookup script contract

`build_lookup_script(addresses)` accepts only `ipaddress.IPv4Address` objects and embeds `str(address)` (digits and dots only) as single-quoted literals. Operator input never reaches the script. For each address it runs `Find-NetRoute -RemoteIPAddress '<a>' -ErrorAction Stop` in its own `try/catch` and emits `{"address": "<a>", "ok": true, "source": ..., "route": {...}}` or `{"address": "<a>", "ok": false, "error": "<type>"}`. `ok: true` with a missing `source` or `route` is parsed as `UNAVAILABLE`, `incomplete-result` (Section 4.5). No result is interpreted as "no route": the `Find-NetRoute` page documents only its `NetIPAddress` and `NetRoute` outputs, and no distinguishable no-route result. The script is skipped entirely when there are no representatives or the routes section failed.

### 7.4 PowerShell versus native APIs

| | Structured PowerShell (recommended) | `ctypes` + `iphlpapi` (`GetAdaptersAddresses`, `GetIpForwardTable2`, `GetBestRoute2`) |
|---|---|---|
| Dependencies | Windows PowerShell and its NetTCPIP, NetAdapter, DnsClient and CIM cmdlets. **[Assumption]** Present by default on Windows 10/11, as `local_subnet.py` already assumes | Standard library only |
| Precedent | `local_subnet.py` | None in repository |
| Code size and review | Small: two scripts and a JSON parser | Large: hand-written structures (`SOCKADDR_INET`, `MIB_IPFORWARD_ROW2`, linked `IP_ADAPTER_ADDRESSES`), table freeing, 32/64-bit layout care |
| Testing | Fake runner returns JSON bytes | Fake function layer needed; structure layout bugs surface only on Windows |
| Restricted environments | **[Official]** "PowerShell automatically runs in ConstrainedLanguage mode when it's running under a system application control policy" (AppLocker, WDAC). Cmdlets still run, but some .NET access does not; failures degrade to `PARTIAL` or `UNAVAILABLE` | Not affected by PowerShell policy |
| Latency | Process start per invocation (two per run); not measured | In-process |
| Frozen-executable fit | Unaffected by bundling, but depends on the OS's PowerShell | Better self-contained fit |

The collector depends only on the `runner` signature and the JSON contract, so a native backend can later replace `powershell_reader.py` behind the same parser input without changing models, view or renderers.

### 7.5 Application flow

```python
subnets = self._parse_subnets(args.subnet)
target_source = TargetSource.OPERATOR if subnets else TargetSource.AUTO_DETECTED
# ... existing auto-detection unchanged ...

scanner_context = None
if args.scanner_context:                       # P1
    scanner_context = collect_scanner_context(subnets, target_source=target_source)
    for line in render_scanner_context_console(ScannerContextView.from_snapshot(scanner_context)):
        print(line)

# ... providers, discovery, classification, resolvers unchanged ...

run_metadata = RunMetadata(
    generated_at=datetime.now(), scan_profile=scan_profile,
    customer_name=project.customer_name, device_count=before_save_count,
    scan_targets=tuple(subnets), target_source=target_source,
    scanner_context=scanner_context,
)
```

`Project(...)` is constructed exactly as today. Scanner context is not attached to it.

### 7.6 Presentation

Both renderers take a `ScannerContextView`. The console prints a compact form at collection time. `report.md` gets the full section. Neither re-reads anything.

Required wording in both:

- heading names the subject: "Scanner Network Context (this computer only)";
- preamble: collected between `<start>` and `<end>` on this computer's clock, before discovery; configured settings and the routes Windows selected for named addresses; "does not show that any target was reached; see the discovery results for that";
- every route statement uses "configured" or "Windows selected, for <address>";
- matched-route lists carry "listed in address order, not preference order";
- a closing "What this does not show" line: whether any target answered, which gateway other devices use, physical connections, whether the configured gateway is the only router, and configuration changes after collection;
- section and issue statuses in plain words (Section 8).

Banned phrases, enforced by a test: "reached via", "reachable via", "the gateway for", "network gateway", "topology". In addition, "no route" must not appear in any rendered lookup result. It may appear only in the empty-matched-set sentence "No configured route on this computer matches this part".

---

## 8. Failure Behavior

`collect_scanner_context` catches every exception (D8). An unexpected exception becomes `INTERNAL_ERROR` with only its type name, status `UNAVAILABLE` if nothing was parsed, otherwise `PARTIAL`. The scan always continues.

| Condition | Snapshot result | Rendered |
|---|---|---|
| `sys.platform != "win32"` | `NOT_SUPPORTED`; runner never called; all sections `NOT_ATTEMPTED` | "Not collected: scanner context is supported on Windows only." |
| `powershell.exe` not found (`FileNotFoundError`) | `UNAVAILABLE`, `POWERSHELL_NOT_FOUND` | "Not collected: Windows PowerShell could not be started." |
| Timeout (`subprocess.TimeoutExpired`) on configuration | `UNAVAILABLE`, `TIMEOUT`; lookups `NOT_ATTEMPTED` | "Not collected: reading the configuration took longer than 15 seconds." |
| Non-zero exit, empty stdout, or the script's `fatal` envelope (blocked by policy, cmdlet module missing) | `UNAVAILABLE`, `POWERSHELL_FAILED` (with the type name when the envelope gives one) | "Not collected: PowerShell did not complete (exit code <n>)." |
| Output not valid JSON, wrong `format` or `version` | `UNAVAILABLE`, `INVALID_OUTPUT` | "Not collected: unexpected output format." |
| One section `ok: false` | `PARTIAL`; that section `UNAVAILABLE`, `SECTION_FAILED` with type name | Table shown; affected column reads "unavailable" |
| Field missing or wrong type | `PARTIAL`, `FIELD_INVALID` with subject; field `None` | Cell reads "unknown" |
| Address or prefix that does not parse | Record dropped, `FIELD_INVALID` | Counted in the issues line |
| Lookup timeout | Lookups `TIMED_OUT`; configuration kept; `PARTIAL` | "Route lookups timed out; Windows' selection is unknown." |
| One lookup raises or returns incompletely | That lookup `UNAVAILABLE`, `LOOKUP_UNAVAILABLE`; `PARTIAL` | "Route lookup unavailable for <a> (<type>); Windows' selection is unknown." Never "no route" |
| Part with empty matched set, table complete | Not a failure: `NOT_APPLICABLE` (`NO_CONFIGURED_ROUTE`); status unaffected | "No configured route on this computer matches this part." |
| Route table incomplete (Section 5.3.1) | `PARTIAL`, `ROUTE_TABLE_INCOMPLETE`; known routes kept; empty-set parts looked up | Matched-route lists carry the "may be missing routes" label; an empty known set reads "absence not established". Never "No configured route" |
| Lookup limit | `NOT_LOOKED_UP_LIMIT`, `LOOKUP_LIMIT` | "<n> parts not looked up (limit 64)." |
| Part limit | `PART_LIMIT`, `truncated=True` | "Target <t> has more than 256 parts; first 256 shown." |

Statuses are snapshot facts. They never become guessed network facts: a missing gateway because the routes section failed is "unavailable", not "no gateway".

---

## 9. Implementation Sequence

One implementation PR, after plan approval, on a dedicated task branch. Each step is a separate commit with its tests.

### 9.1 Steps

0. **Isolate the machine-reading test: already delivered by PLAN-031 T0** (`eb9ed7d`, merged in `65ad942`). There is no Step 0 commit in the implementation PR. Keep the current isolation as it is (Section 2, **[Repo @ ba420aa]**): the explicit synthetic `--subnet 192.0.2.0/24`, the fail-if-called `detect_local_subnet` guard, and `detect_local_subnet_guard.assert_not_called()`. Do not replace the guard with a detector mock that returns a value or is expected to be called. The implementation PR starts from a base that contains T0, and Section 10.3 item 2 confirms that before the full suite runs.
1. **Models and partition** (`models.py`, `partition.py`) with `tests/test_scanner_context_partition.py`.
2. **Parser** (`parsing.py`) with `tests/test_scanner_context_parsing.py`. Pin property names here (Section 5.2).
3. **Reader and collector** (`powershell_reader.py`, `collector.py`) with `tests/test_scanner_context_collector.py`. Fake runners only.
4. **View and renderers** (`view.py`, `reporting/scanner_context_rendering.py`) with `tests/test_scanner_context_rendering.py`.
5. **`RunMetadata` and Markdown section** with updates to `tests/test_report_run.py` and `tests/test_markdown_exporter.py`.
6. **Application wiring and flag** with updates to `tests/test_application_cli.py`: patch `networkmapper.application.collect_scanner_context` in `_run_application` and at all six ad hoc patch sites, so no test can reach the default runner.
7. **Boundary guard tests** (Section 9.2, last group).
8. **Validation** (Section 10.3), then the mandatory implementation report `docs/reports/FEAT-030-Scanner-Network-Context.md` per `docs/reports/README.md`.

Gate G1 (Section 11) is a separate, separately authorized step after Step 8.

### 9.2 Test plan

All fixtures are synthetic: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` and `2001:db8::/32`, placeholder aliases such as `Ethernet` and `Corporate VPN`. No fixture is derived from a real machine.

**`tests/test_scanner_context_partition.py`**
1. On-link /24 with a default route: one part, matched set `{on-link, default}`.
2. Own address inside the target: three parts, middle part kind `OWN_ADDRESS`, representative `None`.
3. More-specific /25 route: two parts, different matched sets.
4. Nested /25 inside /24 inside default: correct sets per part.
5. No matching route with a complete table: one part, empty set, `NOT_APPLICABLE` (`NO_CONFIGURED_ROUTE`), no representative. The same input with `routes_complete=False`: empty known set, a representative, no `NO_CONFIGURED_ROUTE`.
6. Two default routes: both in every part's set, ordered by Section 4.7 key.
7. **Real directed broadcast:** scanner `192.0.2.57/24`, route `192.0.2.255/32` on-link on the same interface. It is a boundary, its single-address part has kind `DIRECTED_BROADCAST` and its /32 is in that part's matched set.
8. **Non-own on-link /32:** route `192.0.2.200/32` on-link with scanner `192.0.2.57/24`. Role `ON_LINK`, a boundary, kind `ORDINARY`, looked up.
9. **/31 endpoints:** scanner `192.0.2.10/31`, and separately scanner `192.0.2.11/31`. The own /32 is `LOCAL_HOST` and the peer /32 is `ON_LINK`. Neither is `DIRECTED_BROADCAST`, and the peer is looked up.
10. A /32 route whose only matching scanner address has prefix /32 (VPN-style `198.51.100.14/32`) never becomes `DIRECTED_BROADCAST`.
11. Addresses section unavailable: host routes are `ON_LINK` boundaries, and the uncertainty note is set.
12. `/32` and own-/32 targets. Loopback target: kind `LOOPBACK`, representative `None`.
13. 300-part synthetic table: 256 parts, `truncated=True`.
14. Representative skips network, broadcast and own addresses.
15. 200 random shuffles of routes and own addresses produce identical partitions.
16. Integer comparison: `192.0.2.100` sorts after `192.0.2.20`.
17. Property test over random synthetic route tables: every address in every part is contained in exactly that part's matched routes, whatever the roles.

**`tests/test_scanner_context_parsing.py`**
1. Full synthetic configuration JSON parses to the expected snapshot fields.
2. Each section `ok: false` gives `PARTIAL` with that section `UNAVAILABLE`.
3. Missing property, wrong type and unparseable address each produce `FIELD_INVALID` and `None` or a dropped record, never a default value.
4. Exact duplicate records collapse with one `RECORD_DUPLICATE`; conflicting same-index interfaces give `INCONSISTENT_SNAPSHOT`.
5. DNS server order is preserved exactly, including a repeated server.
6. Unknown `format` or `version` gives `INVALID_OUTPUT`.
7. Route roles: one case per role rule, including the R3 cases from the partition tests (directed broadcast with a /24 scanner subnet; non-own on-link /32; both /31 endpoints; /32 scanner address).
8. IPv6 temporary address keeps `suffix_origin="Random"`.
9. Lookup result referring to an unknown interface gives `INCONSISTENT_SNAPSHOT`.
10. Allow-list: input JSON carrying extra keys with sentinel values (`PermanentAddress`, `InterfaceDescription`, `SystemName`, and an extra key inside a route) yields a snapshot in which no sentinel appears in any field, issue or `repr`. Extra keys are dropped without being stored, and recorded only as a `FIELD_INVALID` count. This verifies the Python-side boundary only (Section 5.2.1).
11. Lookups: `ok: false` gives `UNAVAILABLE` with the type name. `ok: true` with no `route` gives `UNAVAILABLE`, `incomplete-result`. Neither produces any "no route" value.
12. **Completeness (R1b):**
    - a complete synthetic table with no route covering a target gives `route_table_complete=True`;
    - the same table plus one record whose destination prefix is invalid (and which would have matched) gives `False` and `ROUTE_TABLE_INCOMPLETE`;
    - `ok: false` for routes gives `False`;
    - a `count` that differs from the number of items gives `False`;
    - zero route records gives `False`;
    - a record with only an invalid next hop keeps the table complete, with that field `None`.

**`tests/test_scanner_context_collector.py`**
1. Non-Windows `platform` returns `NOT_SUPPORTED` and the runner is never called.
2. Runner raising `FileNotFoundError`, `subprocess.TimeoutExpired`, `OSError`, and an arbitrary `RuntimeError`: correct status and issue; `collect_scanner_context` never raises.
3. Non-zero exit and empty output: `POWERSHELL_FAILED`.
4. Lookup script contains only the representative literals; a non-`IPv4Address` argument to `build_lookup_script` raises `TypeError`.
5. More than 64 representatives: exactly 64 looked up, the rest `NOT_LOOKED_UP_LIMIT`.
6. Lookup invocation timeout keeps configuration, `PARTIAL`.
7. Routes section failed: lookup runner not called.
8. `started_at` and `completed_at` come from the injected clock, in order.
9. Replacement character in output gives `ENCODING_LOSSY`.
10. Issue `detail` values never contain runner stdout text (sentinel string test). Non-JSON stdout carrying a sentinel gives `INVALID_OUTPUT`, and the sentinel appears nowhere in the snapshot or rendered output.
11. With a complete table, a part with an empty matched set is not passed to the lookup runner. Its status is `NOT_APPLICABLE` (`NO_CONFIGURED_ROUTE`), and the snapshot stays `COMPLETE`. With an incomplete table, the same part **is** looked up, and the snapshot is `PARTIAL`.
12. The configuration script uses `-Property` for both CIM sources and requests no excluded property name (a string check on the constant script).
13. **Stream arguments (R2b):**
    - with `subprocess.run` patched, `run_powershell` passes `stdin=DEVNULL`, `stdout=PIPE`, `stderr=DEVNULL` and `check=False`;
    - it never passes `stderr=PIPE`, `stderr=STDOUT` or `capture_output=True`;
    - a patched `TimeoutExpired` carrying partial stdout gives `TIMEOUT`, and the partial bytes are not parsed or stored;
    - `RunnerResult` has no stderr field.
14. The configuration script string:
    - sets `$ErrorActionPreference = 'Stop'`;
    - passes `-ErrorAction Stop` to every cmdlet;
    - silences the warning, verbose, information and progress streams;
    - emits `count` for every section.

    A `fatal` envelope with exit code 3 gives `POWERSHELL_FAILED` with the type name only.

**`tests/test_scanner_context_rendering.py`**
1. Synthetic scenario S1 (Section 12.1) renders the expected Markdown and console lines exactly.
2. Both renderers take one view built from one snapshot; the test passes the same object and asserts no reader is imported by the rendering module.
3. Banned phrases (Section 7.6) never appear for any scenario in Section 12.
4. "Listed in address order, not preference order" appears wherever matched routes are listed.
5. Every failure row in Section 8 renders its stated sentence.
6. Effective metric shown only when both metrics are present; otherwise "unknown".
7. Temporary IPv6 addresses are counted, not shown (P5 default).
8. **Generic lookup error (R1):** a lookup `UNAVAILABLE` with `error_type="UnauthorizedAccessException"`, and another with `CimException`. Each renders "Route lookup unavailable for <a> (<type>); Windows' selection is unknown". The test asserts that neither "no route" nor "No configured route" appears in that row, and that the part's matched routes are still listed.
9. Directed-broadcast part renders "Broadcast address of this computer's subnet …" with no lookup. A non-own on-link /32 part renders as an ordinary part with its lookup.

**Updates to existing tests**

| File | Change |
|---|---|
| `tests/test_report_run.py` | New fields default to empty or `None`; directory name unchanged with them set |
| `tests/test_markdown_exporter.py` | No `scanner_context`: output byte-identical to baseline output for the same input. With a snapshot: section placed after Run Metadata. Scan-target lines appear only when `scan_targets` is non-empty |
| `tests/test_application_cli.py` | Collector patched everywhere (Step 6). Flag absent: collector not called. Flag present: called once with the resolved subnets and `target_source`, before `DiscoveryEngine.discover`; snapshot reaches `MarkdownExporter` through `run_metadata`; console block printed; an `UNAVAILABLE` snapshot does not stop the run; `Project` construction is unchanged |
| `tests/test_identity_pipeline.py` | Step 0 already delivered by PLAN-031 T0. Keep its `detect_local_subnet` guard, explicit `--subnet` and `assert_not_called()` unchanged. Its `Application().run()` call site is covered by the `collect_scanner_context` patch check in Section 10.3 item 2, like every other site |

**Boundary guard tests** (in `tests/test_scanner_context_collector.py`)
1. No module under `networkmapper/observations/`, `identity/`, `relationships/`, `project/`, or the three non-Markdown exporters imports `networkmapper.scanner_context`.
2. `networkmapper/reporting/scanner_context_rendering.py` and `scanner_context/view.py` do not import `powershell_reader` or `collector`.
3. Only `powershell_reader.py` references `subprocess` within `networkmapper/scanner_context/`.
4. `ObservationJsonExporter` output for a project is byte-identical whether or not the run's `RunMetadata` carries a snapshot.

`STANDARD_REGRESSION_TESTS` in `devtools/validate.py` is unchanged.

---

## 10. Compatibility, Replay and Validation

### 10.1 Compatibility

| # | Item | Effect |
|---|---|---|
| C1 | Default run under P1 (no flag) | No collection; no new console output |
| C2 | Scan targets in Run Metadata (D11) | `report.md` gains two lines in Run Metadata on every run. Existing tests that construct `RunMetadata` without targets see no change. This is a visible report change for default runs; the reviewer or owner may scope it under the flag instead |
| C3 | `RunMetadata` | Additive optional fields; existing constructors and `build_report_run_paths` unchanged |
| C4 | `MarkdownExporter.export` | Signature unchanged |
| C5 | `observations.json`, replay, `.nmproj`, CSVs, workbench | Byte-for-byte unchanged |
| C6 | `source_run` | Unchanged, still per `discover()` call |
| C7 | `detect_local_subnet()` | Unchanged, including its UDP `connect()` technique |
| C8 | Benchmarks | Unaffected; they do not run `Application` |
| C9 | Run duration with the flag | Up to two PowerShell invocations before discovery, each bounded at 15 s |

### 10.2 What replay does and does not verify

`python -m devtools replay-observations <run_dir>` replays `observations.json` through the resolvers and compares the result with `relationships.csv` (PLAN-029 §7). It does **not** read `report.md`, so it verifies nothing about scanner context. Scanner context is not replayable: it cannot be regenerated after the run, and nothing in the run directory other than `report.md` records it. Because no resolver consumes it, its absence from replay does not weaken any existing determinism or replay guarantee.

### 10.3 Validation for the future implementation

1. Targeted: `python -m pytest tests/test_scanner_context_partition.py tests/test_scanner_context_parsing.py tests/test_scanner_context_collector.py tests/test_scanner_context_rendering.py tests/test_report_run.py tests/test_markdown_exporter.py tests/test_application_cli.py tests/test_identity_pipeline.py -q`.
2. Before the full suite, confirm that the PLAN-031 T0 isolation is still in place: `tests/test_identity_pipeline.py` still passes the explicit synthetic `--subnet`, still guards `detect_local_subnet` with the fail-if-called side effect, and still asserts `assert_not_called()`. Also confirm that every `Application().run()` call site in `tests/` patches `collect_scanner_context`. Record both as `git grep` checks in the implementation report.
3. Full: `python -m devtools validate --all`. All existing tests plus new ones pass; benchmarks PASS.
4. `git diff --stat <base> -- networkmapper/observations networkmapper/identity networkmapper/relationships networkmapper/project networkmapper/discovery devtools` is empty.
5. No real snapshot in any committed file.

### 10.4 Validation for this plan (performed)

Static only: plan-only diff, Markdown link targets resolve, cited line ranges spot-checked at the baseline, sort keys reviewed for totality, and all examples use documentation ranges. Revision 2 adds a consistency check: the stale terms from revision 1 (`FAILED` lookup status, "returned no route", `own_address`, never-read wording) appear nowhere, and the S1 part counts sum to each target's size. The test suite was **not** run for this plan: the diff contains no code, and the full suite still contains the unpatched machine-reading test (Section 2). No execution result is claimed.

*Current-state clarification (revision 4, 2026-12-29):* the paragraph above records what was true and what was done at revisions 1–3 (baseline `91eb3b0`), and it is left unchanged. Since then, PLAN-031 T0 (`eb9ed7d`) has isolated that test (Section 2, **[Repo @ ba420aa]**), so the stated reason not to run the full suite no longer applies to the current `main`. Revision 4 is still a documentation-only change, and the suite was again **not** run for it. Its validation is static: the diff contains only this file, relative links resolve, the obsolete Step 0 instructions are gone, and the new `tests/test_identity_pipeline.py` line references were checked against `ba420aa`. No execution result is claimed. Any pass/fail figures for T0 belong to issue #9 and its report, not to this plan.

---

## 11. Gate G1: No-Traffic and Non-Elevated Verification (proposed, not executed)

No-traffic and non-elevated operation are **required design properties, not verified properties**. The consulted Microsoft pages for `Find-NetRoute`, `Get-NetIPInterface`, `Get-DnsClientServerAddress`, `Get-NetAdapter`, `MSFT_NetAdapter` and `Win32_NetworkAdapterConfiguration` say nothing about elevation or traffic. The `Get-CimInstance` page mentions network traffic only for remote sessions (`-ComputerName`), which this plan does not use. **[Gate]** The capability is not accepted, and P1's default stays opt-in, until G1 passes.

**Execution requires a separate, explicit Myles authorization** that names the machine. This plan does not authorize it, and nothing below was run.

### 11.1 Setup and capture coverage

- **Machine.** A non-production Windows 10/11 virtual machine used only for this test. Every virtual network adapter is attached to one isolated virtual switch with no uplink, no other guests and no host-shared networking. The guest's operating system version and build, and the implementation commit, are recorded.
- **Addressing.** Static documentation-range addresses, with no DHCP or DNS server on the switch. **Every next hop and every lookup address is an unused address**: the default gateway, the more-specific route's next hop and the on-link lookup address are configured, but no device holds them. Any ARP request, neighbor solicitation or packet involving them can therefore only come from the VM, and they appear in no background protocol. This is the main way collection traffic is told apart from background traffic.
- **Quieting.** Before the test, the verifier disables what can be disabled without changing the network stack under test: Windows Update, telemetry uploads, network discovery, LLMNR and NetBIOS over TCP/IP, and scheduled tasks known to use the network. Each is recorded.
- **Capture.** On the hypervisor side of the isolated switch, outside the guest, so nothing is installed in the VM. One capture per guest adapter, each covering that adapter's frames and timestamped by the host clock.
- **No in-band markers (R4b).** Revision 2 proposed marker UDP datagrams to an unused address. On this network, a unicast datagram to an unused on-link address needs address resolution first, so the capture could show ARP requests and retries without either payload (RFC 1180 §4.3–4.4, cited in review; not re-read for this revision). The markers would then be missing and would add their own traffic. They are dropped.
- **Window timing, out of band.** The Python session in the guest records `time.time()` immediately before and after the `collect_scanner_context(...)` call and prints both values. Control windows are timed the same way. Hypervisor time synchronization is enabled. Windows are mapped onto the host capture using the clock offset measured by the coverage check below, and widened on both sides by a margin `m = 2 × (largest observed offset) + 1 s`. Frames inside the widened window count as in-window.
- **Capture-coverage and clock-offset check, outside measurement windows.** Before the first control window and after the last window of each run, the verifier, from the guest, pings one dedicated **coverage address** per adapter. The coverage address is unused, on that adapter's on-link subnet, and distinct from every test address. With no responder, Windows is expected to broadcast ARP requests for it. **[Assumption]** This is standard ARP behavior and is not re-verified here. Broadcast ARP requests appear on the wire whether or not anything answers, so their presence in each adapter's capture shows that capture is covering that adapter. The check verifies itself: if no ARP request appears for an adapter, coverage is not established and the run is INCONCLUSIVE (Section 11.4, rule 4).
  - The guest timestamp recorded just before each ping, compared with the host timestamp of the first resulting ARP request, bounds the clock offset (plus send latency).
  - A settle gap of at least `30 s + m` separates each check from the next window, so its ARP retries cannot fall inside a widened window.
  - Coverage addresses are excluded from the neighbor-cache criterion: an `Incomplete` or `Unreachable` entry for them is expected.
- **Account.** A standard local user. Before the run, `whoami /groups` confirms the token is not elevated.

### 11.2 Procedure

For each configuration in Section 11.3, repeated 3 times:
1. Coverage and offset check (Section 11.1); settle gap.
2. Read the guest's neighbor cache (before).
3. Control window: 120 s with no collection, timed out of band.
4. Collection window: one `collect_scanner_context(...)` call from a Python prompt, timed out of band.
5. Second control window: 120 s.
6. Read the neighbor cache (after). Save the snapshot's statuses and counts, not its values.
7. Settle gap; coverage and offset check.
8. **Only if a section or lookup was not `COLLECTED`/`FOUND` as expected:** in a separate elevated session, repeat just the collection once to tell an elevation requirement apart from another operational failure. Traffic from this diagnostic step is not evaluated. Running elevated is part of what the G1 authorization must cover.

### 11.3 Scenarios and expected outcomes

| Config | Exercises | Expected snapshot outcome |
|---|---|---|
| **A: normal** | Default route via an unused gateway; on-link subnet; a more-specific /25 via an unused next hop; the guest's own address inside a target | Every section `COLLECTED`; status `COMPLETE`; lookups `FOUND` for the on-link, default-routed and more-specific representatives; own-address and directed-broadcast parts `NOT_APPLICABLE` |
| **B: valid absence** | No default route; one target outside every configured route | Every section `COLLECTED`; `route_table_complete=True`; status `COMPLETE`; the uncovered part has an empty matched set and lookup `NOT_APPLICABLE` (`NO_CONFIGURED_ROUTE`). This is the correct result, not a failure. No lookup is attempted for it, so it exercises the route-table read only |
| **Operational failure** (not deliberately induced) | Any section `UNAVAILABLE`/`TIMED_OUT`, any lookup `UNAVAILABLE`/`TIMED_OUT` in A, or `route_table_complete=False` | Not a pass. Classified by the precedence rules in Section 11.4: **FAIL** if the elevated diagnostic (step 8) succeeds where the standard user failed, otherwise **INCONCLUSIVE**, and repeated after the cause is understood |

### 11.4 Evidence standard and outcomes

Every frame from the guest inside a collection window is classified:
- **Attributable to collection:** any ARP request or IPv6 neighbor solicitation for a lookup address, next hop or gateway; any frame to or about a lookup address, next hop or gateway; any DNS, LLMNR, mDNS or NetBIOS name query; any ICMP or ICMPv6 other than router solicitation. Because these addresses are unused and unique to the test, nothing else on the isolated switch can account for such frames.
- **Explained background:** a frame that is neither attributable nor addressed to a test address, matches a protocol and destination that the control windows also show, and has a documented cause recorded in the VER report.
- **Unexplained:** anything else, including a frame that matches background traffic in kind and destination but cannot be excluded as collection-caused.

**Per-run outcome, by precedence.** Rules are checked in this order, and the first that applies decides the run:

| # | Outcome | Condition |
|---|---|---|
| 1 | **FAIL (traffic)** | Any attributable frame in the widened collection window; or any new neighbor-cache entry, in any state, for a lookup address, next hop or gateway. This applies even if the run also had an operational failure or unexplained frames |
| 2 | **FAIL (elevation)** | Any UAC prompt; or a section or lookup that failed as the standard user succeeds in the elevated diagnostic (step 8) |
| 3 | **FAIL (result)** | Every read completed (no operational failure), but the snapshot contradicts Section 11.3. For example: B's uncovered part is not `NO_CONFIGURED_ROUTE`, a status is not `COMPLETE`, or an expected `NOT_APPLICABLE` reason is wrong |
| 4 | **INCONCLUSIVE** | Any unexplained frame; a coverage check that did not show ARP on every adapter; a clock offset that could not be bounded; a coverage-address frame inside a widened window; or an operational failure not shown to be elevation-related by rule 2 |
| 5 | **PASS** | None of the above |

**Overall G1 outcome:**
- **FAIL** if any of the 6 runs (3 per configuration) is FAIL;
- otherwise **INCONCLUSIVE** if any run is INCONCLUSIVE;
- otherwise **PASS**.

INCONCLUSIVE is never treated as a pass. It is resolved by repeating with a quieter setup or by owner decision.

**Scope of the conclusion.** A PASS shows that, for the recorded build, guest OS version, account type, setup and cases, collection produced no attributable traffic and needed no elevation. It is not a universal proof of no traffic on every Windows configuration, and the VER report must say so.

**Fail handling.** Any FAIL stops acceptance. Results are reported in a separate VER report as outcomes and counts only, without real identifiers. A FAIL attributed to `Find-NetRoute` leads to a design revision (for example, dropping lookups and keeping only the configured-route partition), not to a workaround.

**Recommended order.** G1 runs on the implementation branch build, before the owner decides on integration into `main`.

Not covered by G1 unless separately authorized: Constrained Language Mode under AppLocker or WDAC, non-English locales, and physical-hardware variants. These degrade to the statuses in Section 8 by design, tested with fakes.

---

## 12. Synthetic Scenarios

### 12.1 S1: split target, own address, VPN (rendered Markdown)

Input: Ethernet (index 12, ifType 6, IPv4 metric 25, DHCP enabled, `192.0.2.57/24`, DNS `192.0.2.10`, `192.0.2.11`, DHCP server `192.0.2.10`). Corporate VPN (index 31, ifType 131, IPv4 metric 5, DHCP disabled, `198.51.100.14/32`, DNS `198.51.100.53`). Routes: `0.0.0.0/0` via `192.0.2.1` on 12 (metric 0); `192.0.2.0/24` on-link on 12 (metric 256); `192.0.2.57/32` on-link on 12 (local host); `192.0.2.255/32` on-link on 12 (directed broadcast); `203.0.113.128/25` via `198.51.100.1` on 31 (metric 0). Targets (operator): `192.0.2.0/24`, `203.0.113.0/24`.

```text
# Scanner Network Context (this computer only)

Collected 2026-12-01 09:14:03 to 09:14:05 (this computer's clock), before discovery.
These are this computer's configured settings and the routes Windows selected for
the named addresses. They do not show that any target was reached; see the
discovery results for that. Interface names may be user-chosen.
Status: complete.

## Interfaces

| Interface | Type | IPv4 state | IPv4 address | IPv4 metric | DHCP | DHCP server | DNS servers (in order) |
|---|---|---|---|---:|---|---|---|
| Ethernet | Ethernet | Connected | 192.0.2.57/24 | 25 | Enabled | 192.0.2.10 | 192.0.2.10, 192.0.2.11 |
| Corporate VPN | Tunnel | Connected | 198.51.100.14/32 | 5 | Disabled | — | 198.51.100.53 |

1 other interface not shown: loopback, not referenced.

## Configured default gateways

| Gateway | Interface | Route metric | Interface metric | Sum |
|---|---|---:|---:|---:|
| 192.0.2.1 | Ethernet | 0 | 25 | 25 |

## Scan targets and configured routes

Matched routes are listed in address order, not preference order.

| Target | Part | Configured routes matching every address in the part | Windows selected, for one address |
|---|---|---|---|
| 192.0.2.0/24 | 192.0.2.0 – 192.0.2.56 (57) | 0.0.0.0/0 via 192.0.2.1 (Ethernet); 192.0.2.0/24 on-link (Ethernet) | for 192.0.2.1: on-link, Ethernet, from 192.0.2.57 |
| 192.0.2.0/24 | 192.0.2.57 (1) | this computer's own address (0.0.0.0/0 via 192.0.2.1; 192.0.2.0/24 on-link; 192.0.2.57/32 local, all Ethernet) | — (own address) |
| 192.0.2.0/24 | 192.0.2.58 – 192.0.2.254 (197) | 0.0.0.0/0 via 192.0.2.1 (Ethernet); 192.0.2.0/24 on-link (Ethernet) | for 192.0.2.58: on-link, Ethernet, from 192.0.2.57 |
| 192.0.2.0/24 | 192.0.2.255 (1) | broadcast address of this computer's subnet 192.0.2.0/24 (0.0.0.0/0 via 192.0.2.1; 192.0.2.0/24 on-link; 192.0.2.255/32 on-link, all Ethernet) | — (broadcast address) |
| 203.0.113.0/24 | 203.0.113.0 – 203.0.113.127 (128) | 0.0.0.0/0 via 192.0.2.1 (Ethernet) | for 203.0.113.1: next hop 192.0.2.1, Ethernet, from 192.0.2.57 |
| 203.0.113.0/24 | 203.0.113.128 – 203.0.113.255 (128) | 0.0.0.0/0 via 192.0.2.1 (Ethernet); 203.0.113.128/25 via 198.51.100.1 (Corporate VPN) | for 203.0.113.128: next hop 198.51.100.1, Corporate VPN, from 198.51.100.14 |

Target 203.0.113.0/24 is split into 2 parts with different configured routes.

What this does not show: whether any target answered, which gateway other devices
use, how devices are physically connected, whether 192.0.2.1 is the only router,
or configuration changes after 09:14:05.
```

### 12.2 Further cases (each a rendering test)

| # | Scenario | Expected result |
|---|---|---|
| S2 | No default route; target `203.0.113.0/24` not covered; route table complete | One part, empty matched set: "No configured route on this computer matches this part". Lookup `NOT_APPLICABLE` (`NO_CONFIGURED_ROUTE`), not attempted. Status `COMPLETE` |
| S2d | As S2, plus one route record whose destination prefix is unparseable | Table incomplete. The part reads "No matching route among the routes that could be read; absence not established". `203.0.113.1` is looked up. Status `PARTIAL` |
| S2b | S1, with the lookup for `203.0.113.1` raising `UnauthorizedAccessException` | Row reads "Route lookup unavailable for 203.0.113.1 (UnauthorizedAccessException); Windows' selection is unknown". Matched routes still listed. No "no route" wording. Status `PARTIAL` |
| S2c | S1, with the lookup for `203.0.113.128` returning `ok: true` but no route object | `UNAVAILABLE`, `incomplete-result`; rendered as S2b |
| S3 | Two default routes: Wi-Fi via `192.0.2.1` (interface metric 35) and Ethernet via `198.51.100.1` (interface metric 25) | Both gateway rows with route metric, interface metric and sum; no "preferred" wording; selection shown per named address only |
| S4 | `powershell.exe` missing | "Not collected: Windows PowerShell could not be started." Scan continues |
| S5 | DNS section `ok: false` | Status partial; DNS column "unavailable"; rest shown |
| S6 | Non-Windows | "Not collected: scanner context is supported on Windows only." |
| S7 | Target `192.0.2.57/32` equal to own address | One own-address part; no lookup |
| S8 | Target `127.0.0.0/8` | Loopback part; no lookup |
| S9 | 70 representatives | 64 lookups; "6 parts not looked up (limit 64)" |
| S10 | Lookup names interface 40, absent from interfaces | `INCONSISTENT_SNAPSHOT`; "Configuration may have changed during collection" |
| S11 | Auto-detected target | Run Metadata "Target Source: auto-detected"; scanner-context preamble unchanged |
| S12 | IPv6 temporary address present | "1 temporary IPv6 address not shown" (P5 default) |
| S13 | Scanner `192.0.2.57/24` with on-link host route `192.0.2.200/32`; target `192.0.2.0/24` | `192.0.2.200` is its own ordinary part, matched by the /24 on-link route, the /32 on-link route and the default route, and looked up. It is not labeled broadcast |
| S14 | Scanner `192.0.2.10/31` (and, separately, `192.0.2.11/31`); target `192.0.2.10/31` | Own endpoint: own-address part. Peer endpoint: ordinary part, looked up. No broadcast wording |
| S15 | Addresses section unavailable, with S1's routes | `192.0.2.57/32` and `192.0.2.255/32` are labeled on-link and remain boundaries; their parts are looked up; "Some host routes could not be classified because this computer's addresses were unavailable". Status `PARTIAL` |

---

## 13. Risks

| # | Risk | Mitigation |
|---|---|---|
| R1 | Readers over-read scanner facts as network facts or reachability | Fixed wording, banned-phrase test, "does not show" line (Section 7.6) |
| R2 | `Find-NetRoute` or another cmdlet sends traffic or needs elevation | Gate G1 before acceptance; P1 opt-in until then; design fallback to partition-only |
| R3 | Property names or shapes differ from this plan | Pinned against Microsoft class docs in Step 2; strict parser with field-level issues; confirmed in G1 |
| R4 | PowerShell blocked or constrained | Fail-soft statuses; scan unaffected |
| R5 | A test reaches the real collector | Collector patched at every `Application.run()` site; the known identity-pipeline gap is already closed by PLAN-031 T0 (Step 0) and rechecked in Section 10.3 item 2; guard tests; implementation report records the check |
| R6 | Privacy: technician's configuration in a report that is later shared | P2–P6 proposals, allow-list enforced at serialization, preamble disclosure, `output/` is gitignored, no customer-facing use without a new decision |
| R6b | Excluded properties exist transiently in the PowerShell process (Section 5.2.1), and what the OS provider reads is undocumented | Stated as a limit, not hidden. The owner chooses the guarantee level (P2-A or P2-B). `-Property` narrows what CIM sources populate |
| R11 | A lookup error is mistaken for absence of a route | No "no route" lookup status; fixed "selection is unknown" wording; a rendering test forbids "no route" in lookup rows (R1) |
| R12 | Host routes misclassified | Roles never change partition boundaries or matched sets. Broadcast classification is limited to /0–/30 scanner subnets and falls back to `ON_LINK` when addresses are unavailable (R3) |
| R7 | Configuration changes mid-collection or mid-scan | `INCONSISTENT_SNAPSHOT` detection during collection; disclosed limitation for the scan |
| R8 | Added start-up delay | Two bounded invocations; opt-in by default |
| R9 | Partition assumption (same matched routes, same selection) is wrong in some Windows configuration | Output never extends a lookup beyond its named address |
| R10 | Mistaken as progress on portable packaging | Stated in Section 1.2; Nmap/Npcap remain separate (ARCH-030 §5.1) |

---

## 14. Open Decisions

**Owner (Myles):**
1. P1–P6 (Section 3.2), including the P2 guarantee level: P2-B (serialization boundary, recommended) or P2-A (strict "never requested or read", which no consulted source supports).
2. Whether scan targets are recorded on every run (D11, C2) or only with `--scanner-context`.
3. Authorization, machine and timing for Gate G1, and whether G1 must pass before integration into `main` (recommended).
4. Later and outside this plan: neighbor-cache consistency (ARCH-030 C2), a second snapshot after discovery, relating discovered devices to parts, and any promotion of scanner facts into observations (ADR question).

**Reviewer may adjust without owner decision:** D2–D13, limits, module names, rendering layout.

---

## 15. Sources

Accessed 2026-12-01 unless marked otherwise.

**Repository** (baseline `91eb3b0`; refreshed at `ba420aa` for revision 4, where the only cited file that changed is `tests/test_identity_pipeline.py`): `networkmapper/application.py`, `networkmapper/discovery/local_subnet.py`, `networkmapper/discovery/nmap_provider.py`, `networkmapper/reporting/report_run.py`, `networkmapper/exporters/markdown_exporter.py`, `tests/test_application_cli.py`, `tests/test_identity_pipeline.py`, `devtools/__main__.py`, `devtools/validate.py`, [PLAN-029](PLAN-029-Observation-JSON-Export.md), [ARCH-030](../reports/ARCH-030-Portable-Network-Evidence-Without-SNMP.md).

**Microsoft**
- Find-NetRoute: https://learn.microsoft.com/en-us/powershell/module/nettcpip/find-netroute
- Get-NetIPInterface: https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipinterface
- Get-NetRoute (accessed 2026-11-30 for ARCH-030; not re-read for this plan): https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute
- Get-NetAdapter: https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter
- Get-DnsClientServerAddress: https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientserveraddress
- Win32_NetworkAdapterConfiguration: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapterconfiguration
- Get-CimInstance (5.1), `-Property` (accessed 2026-12-02): https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance?view=powershell-5.1
- MSFT_NetAdapter (archived page, dated 2015-08-31; accessed 2026-12-02): https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/hh968170(v=vs.85)
- ConvertTo-Json (5.1): https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/convertto-json?view=powershell-5.1
- about_Execution_Policies (5.1): https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-5.1
- about_Language_Modes (5.1): https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_language_modes?view=powershell-5.1
- Interface metric (accessed 2026-12-01 for ARCH-030): https://learn.microsoft.com/en-us/windows-server/networking/technologies/network-subsystem/net-sub-interface-metric
- GetAdaptersAddresses, GetIpForwardTable2, GetBestRoute2: as cited in ARCH-030 §12
- Find-NetRoute was re-read on 2026-12-02 to check for a documented no-route result; none is documented

**Other**
- Python `subprocess` (3.13): `PIPE`, `DEVNULL`, `STDOUT`, `TimeoutExpired` (accessed 2026-12-02): https://docs.python.org/3.13/library/subprocess.html
- RFC 1180, A TCP/IP Tutorial, §4.3–4.4 (cited in review; not re-read for this revision, because the page could not be fetched in this session): https://www.rfc-editor.org/rfc/rfc1180.html

---

## 16. Sanitization

All addresses are from documentation ranges (RFC 5737 IPv4, RFC 3849 IPv6) or loopback. Interface names are placeholders. No real machine configuration was read for this plan, and no credentials, customer evidence or real identifiers appear.
