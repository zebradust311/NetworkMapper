# Status

Investigation Complete

Implementation: Completed

Production Code Modified: No

ADR Required: No. A test-only isolation change; no model, contract or
architectural boundary changed.

Recommended Next Sprint:
PLAN-031-T2 – Tracked generated artifacts audit (T1, the Codex integration
diagnosis, is owner-side and independent). Per PLAN-031 §13, Phase 1a also
needs owner decisions P4–P6, P8, P9 and P12.

---

## Summary

Implements PLAN-031 prerequisite T0 (§2.1; issue #9), which ARCH-031 §3.3
identified as blocking any CI validation.

`tests/test_identity_pipeline.py` ran `Application().run()` with
`sys.argv = ["networkmapper"]`, so `Application.run()` fell back to
`detect_local_subnet()` (`networkmapper/application.py:94-110`). The real
detector opens a UDP route-lookup socket and runs `powershell.exe`
(`networkmapper/discovery/local_subnet.py`). The test's outcome therefore
depended on the workstation's network configuration. ARCH-031 §3.3 infers
(not run) that on a Linux runner it would error through `SystemExit(2)`.

The change, test-only:

1. **Explicit documentation-range subnet.** The patched argv is now
   `["networkmapper", "--subnet", "192.0.2.0/24"]` (RFC 5737 TEST-NET-1), so
   `Application.run()` takes the explicit `--subnet` path.
   `_FakeNetworkProvider` ignores the subnet, as before.
2. **Fail-on-call guard.** `networkmapper.application.detect_local_subnet`,
   the import site `Application.run()` actually calls, is patched with a
   `side_effect` that raises `AssertionError`. The test's existing
   `except Exception` → `self.fail(...)` surfaces it as a failure; nothing
   is caught or suppressed.
3. **Explicit isolation assertions.** The guard is asserted
   `assert_not_called()`. Stdout must contain `Subnet: 192.0.2.0/24` (the
   explicit subnet reached discovery) and must not contain
   `No --subnet supplied` (the auto-detection branch was not taken).
4. **Docstring.** The module docstring now states the host-isolation
   contract.

`Application.run()`'s wiring through `DiscoveryEngine`, observation
collection, `IdentityResolver` and `RelationshipResolver` is exercised
unchanged. Every existing stub and pipeline assertion is unmodified.

## Files Changed

- `tests/test_identity_pipeline.py`: isolation change above (+30/−1).
- `docs/reports/PLAN-031-T0-Identity-Pipeline-Test-Isolation.md`: this
  report.

No product code, dependency, workflow, setting or other test changed.

## Validation Performed

All results are Claude-reported, not independently verified. They were run
on the Windows development workstation with Python 3.13, on local branch
`task/issue-9-t0-test-isolation` based on `main` `bcf1f97`.

The isolation change was applied and its diff inspected before the
previously unisolated test or full validation was run.

| Check | Command | Result |
|---|---|---|
| Focused test | `python -m unittest -v tests.test_identity_pipeline` | 1 test, OK |
| Guard is effective (negative check) | Scratch copy of the test, outside the repository, with `--subnet` removed and the guard still active | **FAIL as intended**, with `AssertionError: detect_local_subnet() was called: … (PLAN-031 T0)`, surfaced through `self.fail` |
| Full canonical validation | `python -m devtools validate --all` | PASS: 882/882 tests; Enterprise, Homelab and Small Office benchmarks PASS |
| Suite-wide host-read audit | The full suite (built with `devtools.validate._build_full_test_suite`) run with `socket.socket(AF_INET, SOCK_DGRAM)` creation and any `powershell` `subprocess.run` blocked and counted, from a scratch script | 0 PowerShell invocations. 1 UDP socket creation, in a different test (see Known Issues). No other hits |

The scratch copy and the audit script were not added to the repository.

## Known Issues

- **Unconnected UDP socket in a unit test (outside T0's scope).**
  `tests/test_local_subnet_detection.py`
  `test_default_socket_factory_creates_a_udp_socket` calls the production
  `_default_socket_factory()` to assert it builds an `AF_INET`/`SOCK_DGRAM`
  socket, then closes it. It never connects, performs no route lookup and
  reads no host configuration, so it should behave the same on any OS
  runner. A sandbox that forbids socket creation entirely would fail it.
  Left unchanged, as the issue scopes T0 to one test.
- **Not verified on Linux.** The suite's independence from the host OS is
  inferred from code reading and the audit above. It has not been run on a
  Linux runner; that belongs to PLAN-031 Phase 1a verification.
- **Audit coverage is bounded.** The audit observed only the two host-read
  mechanisms the real detector uses (UDP socket creation and PowerShell
  subprocesses). It is not proof that no test touches any other host state,
  such as files under the temp directory, which the benchmark tests use.

## Next Recommended Sprint

PLAN-031-T2 (tracked generated artifacts audit). Owner-side T1 can proceed
in parallel. Independent review of this change by ChatGPT is pending; owner
integration is not granted.
