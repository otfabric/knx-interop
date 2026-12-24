# knx-interop Releases

A release is a tag `vX.Y.Z` equal to `interop_version` in versions.yaml:
run the Release workflow on `main` and pick the bump (`patch` by default,
`minor` or `major`), or push the tag. The workflow builds the published
images, smoke-tests them on both architectures, publishes them by digest
with `manifest.json`, and takes this file's section of that version as the
release notes. Add the
section, headed exactly `## vX.Y.Z` and closed by a line `---`, first.

## v0.10.5

**Date:** 2026-12-24
**Previous release:** v0.10.4

### Changed

- Calimero server and tools 3.0-M2 (were 3.0-M1), the official images pinned by digest. Those images run as the user `app` now; the adapters add their files as root and go back to that user.
- `calimero-server`: the adapter runs the JVM with one virtual thread carrier. Calimero server 3.0-M2 starts its dispatcher thread before it sets the flag that thread checks, so a server sometimes accepted tunnels and never confirmed a frame (docs/INTEROPERABILITY.md, Other observations).
- KNXUltimate 6.4.4 (was 6.3.2). It waits for the time a ROUTING_BUSY asks for and its `write` returns a promise that rejects when a request is not acknowledged; the adapter awaits it. The known differences `knxultimate-routing-busy-ignored` and `knxultimate-unacked-write-reported` are gone.
- cB-Sigma knx v0.2.1 and knx-sim v0.2.1 (were v0.2.0): the simulator reuses the tunnel addresses it announces, and a plain router ignores its own datagrams.
- Base images python:3.12-slim-bookworm, node:22-bookworm-slim, debian:trixie-slim and golang:1.27.5-trixie at their current digests.
- The two known differences of Calimero server and those of Calimero tools still reproduce with 3.0-M2; the fix of the control endpoint (d276d8a8) is not in that milestone.
- The container contract (1.6), the scenarios, the fixtures and the schemas are unchanged. knxd 0.14.73-1 and xknx 4.1.1 are unchanged.
- The full matrix of the third-party stacks: 329 pass, 10 known differences, 77 unsupported, 0 fail.

---

## v0.10.4

**Date:** 2026-12-14
**Previous release:** v0.10.3

### Changed

- `own/go-knx`, the adapter of OT Fabric's own stack, builds against go-knx v0.22.0 (was v0.20.0). From the go-knx notes of v0.21.0 and v0.22.0: v0.21.0 adds `device.Device.Remove`, which the adapter does not use, and moves the KNX master data pin to version 334 with no subtype changes; v0.22.0 gives the metrics of security-relevant facts a queue of their own, and the adapter sets no logger or metrics. No API change reaches the adapter; its `capabilities` document is unchanged apart from the version, its tests pass with the race detector and govulncheck is clean. The `knx-interop-otfabric` image is not part of this release (`own/go-knx/README.md`).
- The container contract (1.6), the scenarios, the fixtures, the schemas and the reference adapters and their pins are unchanged; the published images of this release are built from the same Dockerfiles as those of v0.10.3.
- Follows otfabric/engineering policy 1.11 (was 1.9).

### Documentation

- docs/CAPABILITIES.md: the `otfabric` column is as built from go-knx v0.22.0, and its row in the roles table names that version.

---

## v0.10.3

**Date:** 2026-12-05
**Previous release:** v0.10.2

### Security

- go-knx v0.19.0 closes the published advisories [GHSA-f8xx-4jw7-5f3f](https://github.com/otfabric/go-knx/security/advisories/GHSA-f8xx-4jw7-5f3f), [GHSA-52h5-hrrw-p7mq](https://github.com/otfabric/go-knx/security/advisories/GHSA-52h5-hrrw-p7mq), [GHSA-mpr2-jrhx-54wh](https://github.com/otfabric/go-knx/security/advisories/GHSA-mpr2-jrhx-54wh) and [GHSA-jmcp-vqf8-fgwg](https://github.com/otfabric/go-knx/security/advisories/GHSA-jmcp-vqf8-fgwg). Of these, [GHSA-52h5-hrrw-p7mq](https://github.com/otfabric/go-knx/security/advisories/GHSA-52h5-hrrw-p7mq) (the KNXnet/IP server runs `Subscribe` taps and device handlers on goroutines that every connection depends on) reaches the adapter: its server's virtual device (the group objects 1/0/1 to 1/0/5) was also served from the server's janitor for the repeated answers of the server's own device; with v0.19.0 the janitor runs no device handlers. The others do not reach it: the adapter sets no logger or metrics ([GHSA-f8xx-4jw7-5f3f](https://github.com/otfabric/go-knx/security/advisories/GHSA-f8xx-4jw7-5f3f)), no event hook ([GHSA-mpr2-jrhx-54wh](https://github.com/otfabric/go-knx/security/advisories/GHSA-mpr2-jrhx-54wh)) and serves no `mgmt.Responder` of its own ([GHSA-jmcp-vqf8-fgwg](https://github.com/otfabric/go-knx/security/advisories/GHSA-jmcp-vqf8-fgwg)).

### Changed

- `own/go-knx`, the adapter of OT Fabric's own stack, builds against go-knx v0.20.0 (was v0.18.0). From the go-knx notes of v0.19.0 and v0.20.0, what reaches the adapter: its `OnTelegram` callbacks (`monitor`, `answer`) run on a goroutine of the client's own, in order, behind a queue of 256 per callback, instead of on the client's reader; both are quick and guard their state with a mutex or a buffered channel. The client's logger, which the adapter does not set, runs on a goroutine of its own. `Close` of the client and of the server waits for the application's code (the callbacks, the server's virtual device) at most one second (v0.19.0) and, called from a callback, returns promptly (v0.20.0); the adapter calls `Close` from no callback. No API change reaches the adapter; its commands and documents are unchanged, and its tests pass with the race detector. The `knx-interop-otfabric` image is not part of this release (`own/go-knx/README.md`).
- The container contract (1.6), the scenarios, the fixtures, the schemas and the reference adapters and their pins are unchanged; the published images of this release are built from the same Dockerfiles as those of v0.10.2.

### Documentation

- docs/CAPABILITIES.md: the `otfabric` column is as built from go-knx v0.20.0, and its row in the roles table names that version.

---

## v0.10.2

**Date:** 2026-12-04
**Previous release:** v0.10.1

### Security

- `own/go-knx`, the adapter of OT Fabric's own stack, builds against go-knx v0.18.0 (was v0.17.0), which closes the published advisory [GHSA-w843-v5vc-fv3r](https://github.com/otfabric/go-knx/security/advisories/GHSA-w843-v5vc-fv3r) (go-knx: connection and telegram decisions run on the KNXnet/IP server's single UDP read loop). The adapter's server sets no connect or telegram authorizer, but its virtual device (the group objects 1/0/1 to 1/0/5) ran there as well; with v0.18.0 it runs on a goroutine per tunnelling connection over UDP, in that connection's order.
- go-knx v0.17.1 recovers a logger method that panics instead of ending the process; the adapter sets no logger, so this does not reach it.

### Changed

- The container contract (1.6), the scenarios, the fixtures, the schemas and the reference adapters and their pins are unchanged; the published images of this release are built from the same Dockerfiles as those of v0.10.1.
- From the go-knx notes of v0.17.1 and v0.18.0, what else reaches the adapter's server: the telegrams of different tunnelling connections reach its virtual device not necessarily in the order the server received them, and over UDP a client that sends more than 5 telegrams without waiting for their L_Data.con may get a negative L_Data.con for those beyond them. The deadline of a telegram decision (3 s) and the share per source of the connect decisions apply to the authorizers, which the adapter does not set. No API change reaches the adapter; its commands and documents are unchanged, and its tests pass with the race detector. The `knx-interop-otfabric` image is not part of this release (`own/go-knx/README.md`).

### Documentation

- docs/CAPABILITIES.md: the `otfabric` column is as built from go-knx v0.18.0, and its row in the roles table names that version (it named v0.8.1).

---

## v0.10.1

**Date:** 2026-11-30
**Previous release:** v0.10.0

### Changed

- The container contract (1.6), the scenarios, the fixtures, the schemas and the reference adapters and their pins are unchanged; the published images of this release are built from the same Dockerfiles as those of v0.10.0.
- `own/go-knx`, the adapter of OT Fabric's own stack, builds against go-knx v0.17.0 (was v0.11.1 in v0.10.0; v0.12.0 to v0.14.0 on `main` since). From the go-knx notes of v0.15.0 to v0.17.0, what reaches the adapter: 95 more datapoint subtypes from the KNX master data (v0.15.0), `discovery.Search` and `discovery.Describe` stop waiting when their context ends (v0.15.0), the bits of bit sets are named (v0.16.0), and the policy 1.7 release (v0.17.0): the server's connect and telegram authorizers and events (not used by the adapter), and application callbacks (the adapter's `OnTelegram` callbacks) run on a goroutine of their own, so a callback that panics or ends its goroutine no longer stops the client's reader. The adapter's commands and documents are unchanged. The `knx-interop-otfabric` image is not part of this release (`own/go-knx/README.md`).

### Documentation

- docs/CAPABILITIES.md: the `otfabric` column is as built from go-knx v0.17.0.

---

## v0.10.0

**Date:** 2026-11-16
**Previous release:** v0.9.2

### Added

- `schemas/capabilities.schema.json` and `schemas/client-result.schema.json`: the JSON Schemas of the capabilities and client result documents of the container contract, as the adapters write them (the contract is unchanged, 1.6). `scripts/smoke.py` checks each image's capabilities document and the result documents of its client checks against them, with the standard library (`scripts/document_schema.py`).
- The GitHub release has a `manifest.json` asset: the digest of every published multi-arch image, the commit, the contract version and the upstream versions from versions.yaml (`scripts/release-manifest.py`).
- versions.yaml: `published: true` or `false` for every implementation; `make validate` checks it against the release's `PUBLISHED`.
- `make lock-xknx` regenerates `adapters/xknx/requirements.txt` from the new `requirements.in`.

### Changed

- Release workflow: on each architecture it smoke-tests the images it publishes before it pushes any of them, and records the digest of each push. Each multi-arch tag is made from those two digests instead of the `<version>-<arch>` tags, and a missing digest stops the release before the GitHub release and its tag are created. Job names, inputs and permissions are unchanged.
- xknx image: `requirements.txt` locks xknx 4.1.1 and its dependencies (cryptography 50.0.2, cffi 2.1.1, pycparser 3.12, ifaddr 0.2.0, typing-extensions 4.16.0) with their hashes, and the build installs exactly that, wheels only (`pip --require-hashes --only-binary=:all:`). Before, pip resolved the dependencies when the image was built. The pin is in `requirements.in`, where the Upstream workflow and `scripts/candidate.sh` now read and move it.
- The xknx, knxultimate, cbsigma and probe images carry this repository's licence under `/licenses/knx-interop/`, and the xknx and knxultimate images the licence files of the packages they install under `/licenses/<component>/` (THIRD_PARTY_NOTICES.md). The smoke test checks them.
- `scripts/check-versions.py` compares the calimero-server, calimero-tools, knxd, xknx and knxultimate pins with versions.yaml instead of with constants in the script. It also fails when a requirement of the xknx lock has no hash, when `published` differs from the release's `PUBLISHED`, or when `adapters/LICENSE` (the copy the images take) differs from `LICENSE`.
- The cbsigma and own go-knx image builds run the adapter's tests with the race detector.
- The own-stack workflow installs `jsonschema==4.26.0`; before, the latest jsonschema.

### Documentation

- AGENTS.md and versions.yaml's header say how the pins work (no source archive hash). CONTRIBUTING.md's "When CI runs" table and REQUIREMENTS.md R5.1 and R5.2 say what the release runs. THIRD_PARTY_NOTICES.md lists the xknx dependencies and the licence texts in each image; the README and the contract link the schemas.

### Testing

- `scripts/test_check_versions.py`, `scripts/test_smoke.py` and `scripts/test_release_manifest.py` (run by `make validate`), and `adapters/cbsigma/main_test.go`: flag parsing, the group value encoding of the fixture vectors, and the secure session options of the test profile.

---

## v0.9.2

**Date:** 2026-11-07
**Previous release:** v0.9.1

### Changed

- The knxd server is now started from a configuration file instead of `-D -T -S` command-line options, with an `ets_router` server (UDP tunnelling, discovery, routing) and the `tcptunsrv` TCP tunnelling server that knxd 0.14.68 added (knxd#573). knxd deprecated its command line in favour of the config file, and the TCP server can only be configured there. The adapter now declares `server.tcp`. Thanks to dallmair (knxd) for pointing this out (#33).
- Results: knxd's TCP tunnelling server passes write and read over TCP with xknx, KNXUltimate, Calimero tools and cB-Sigma knx (8 results that were unsupported). Matrix: 327 pass, 12 known differences, 77 unsupported, 0 fail.

### Documentation

- docs/CAPABILITIES.md: knxd `server.tcp` yes. docs/INTEROPERABILITY.md: the new results, and the note on knxd's lost source address now names its cause, knxd#537.

---

## v0.9.1

**Date:** 2026-11-06
**Previous release:** v0.9.0

### Changed

- The cbsigma capabilities no longer report `adapterVersion`: the release build passes none, so v0.9.0 reported `dev`. No other reference image reports one.

### Documentation

- AGENTS.md, REQUIREMENTS.md (R2.1), docs/CANDIDATES.md and the Upstream workflow's header name cB-Sigma knx and knx-sim with the other references.

---

## v0.9.0

**Date:** 2026-11-06
**Previous release:** v0.8.1

### Summary

cB-Sigma knx v0.2.0 and its simulator knx-sim v0.2.0 (Apache-2.0, Go) join as an independent reference: `cbsigma` is a client in every suite, and knx-sim drives two new suites. `sim` runs every client against a simulated gateway and router with fault switches; `files` checks ETS keyring import offline. The cbsigma image is published.

### Added

- `adapters/cbsigma`: cB-Sigma knx v0.2.0 as a contract client (UDP and TCP tunnelling, discovery, busmonitor, routing, KNX IP Secure over TCP and secure routing, KNX Data Secure); the image also carries knx-sim v0.2.0 (`run sim`, `run sim-ctl`, `run sim-keyring`), which is no contract server. Published as `ghcr.io/otfabric/knx-interop-cbsigma`; the Upstream workflow follows both modules (`cbsigma`, `cbsigma-sim`).
- Suite `sim`: against a fresh knx-sim per scenario, each client's tunnel writes and reads over UDP and TCP, a repeated indication, an unacknowledged TUNNELLING_REQUEST, secure tunnel writes and reads, Data Secure both ways, a replayed and a tampered SECURE_WRAPPER, a SESSION_STATUS close from the gateway, an idle secure session past the 60 s timeout, ROUTING_BUSY (an answer must wait the 500 ms wait time) and ROUTING_LOST_MESSAGE.
- Suite `files` (offline, apart from the wire scenarios): each adapter with the new `keyring` operation reads the test profile's keyring and the same profile written by knx-sim, and refuses a wrong password.
- Container contract 1.6: the client operation `keyring` and its feature; OT Fabric's own image implements it.
- Known differences, found by the sim suite and reported upstream (knxd#669, KNXUltimate#118 and #119, xknx#2024, calimero-core#181; tracked in #21 to #25): knxd 0.14.73 and KNXUltimate 6.3.2 do not pause after ROUTING_BUSY; xknx 4.1.1 and KNXUltimate 6.3.2 cannot report an unacknowledged write to the application; calimero-tools 3.0-M1 keeps its tunnel after a SESSION_STATUS close and reads Data Secure groups only through a surrogate.

### Changed

- The Own stack workflow tests OT Fabric's image against cbsigma too.

---

## v0.8.1

**Date:** 2026-11-06
**Previous release:** v0.8.0

### Changed

- xknx 4.1.1 (was 4.0.0) and KNXUltimate 6.3.2 (was 6.3.1); base images python:3.12-slim-bookworm, node:22-bookworm-slim and debian:trixie-slim at their current digests.

### Fixed

- KNXUltimate 6.3.2 fixes [KNXUltimate#117](https://github.com/Supergiovane/KNXUltimate/issues/117) (the DESCRIPTION_REQUEST announced port 3671): the waiver `knxultimate-describe-hpai-port` is removed, and KNXUltimate's description passes against every server.

---

## v0.8.0

**Date:** 2026-11-06
**Previous release:** v0.7.1

### Added

- OT Fabric's own stack: `own/go-knx/` puts go-knx behind the container contract, and the manual workflow "Own stack (go-knx)" builds it from the latest go-knx release, tests it against the published references (xknx, KNXUltimate, the probe) on amd64 and arm64, and publishes it from `main` as `ghcr.io/otfabric/knx-interop-otfabric:<go-knx version>` and `:latest`. Not an independent implementation, not a reference, and not part of this or any release (otfabric/engineering ADR-0012).
- Container contract 1.5: the capabilities document has `upstream` (`name`, `version`, `independentEngine`); every adapter declares it, and `results.json` takes `independent` from it.
- `scripts/smoke.sh <adapter>` (`make smoke`): the contract of one image on its own. `scripts/interop.sh <adapters…>` (`make interop`): the matrix between exactly those adapters, each in the roles its capabilities declare. `scripts/lib.sh`: `ADAPTER_IMAGE_<adapter>` names the image of an adapter, for the scripts and `scripts/run-matrix.py`.
- `REQUIREMENTS.md` (R1: nothing outside `own/` names a library under test, checked in CI) and `docs/CAPABILITIES.md`.

### Changed

- CI smoke-tests every image and runs the matrix through `make interop`. `make matrix` with `ADAPTER=name=image` and `GATE` stays for a system under test with its own adapter image.
- `compose.yaml` offers OT Fabric's own image in place of the removed `goknx` services.
- docs/INTEROPERABILITY.md: Calimero 3.0-M1 fails about 1 S-A_Sync in 256 ("MAC mismatch") because it drops trailing zero octets of the response's random ([calimero-core#176](https://github.com/calimero-project/calimero-core/issues/176), fixed on master, not released).

---

## v0.7.1

**Date:** 2026-11-01
**Previous release:** v0.7.0

### Changed

- Policy 1.2: build output in `bin/` and `release/`, and shared CI at v3.3.0.

---

## v0.7.0

**Date:** 2026-10-31
**Previous release:** v0.6.0

### Added

- Adds `results.json` in the interop-result-v1 format.
- Policy 1.2: build output in `bin/` and `release/`, and shared CI at v3.3.0.

---

## v0.6.0

**Date:** 2026-10-30
**Previous release:** v0.5.0

## Summary

Container contract 1.4: remote device management, plain and secured with
a device's tool key (KNX Data Secure point to point).

## Additions

- `remote-property` client operation: the remote property services
  (A_PropertyValue_Read, _Write) of a device through a tunnel,
  connectionless or in a transport connection (`--connected`), with the
  object found by its type in the device's interface object list.
  `--tool-access` secures the access with the device's tool key from the
  test profile (S-A_Sync, then S-A_Data with tool access).
- `server --tool-access`: the server's device accepts only management
  secured with its tool key.
- Capabilities `remoteProperty`, `toolAccess`, `server.remoteProperty`,
  `server.toolAccess`.
- `management` suite: per server and client, read, read in a connection
  and write (friendly name of the KNXnet/IP parameter object); with tool
  access the same, and the refusal of plain access by a secured device.
- Adapters: Calimero tools (`get -r`, `-c`, keyring tool key), xknx (its
  point-to-point management connection), Calimero server (its emulated
  device answers the remote property services; no tool key access).

## Notes

- Calimero tools 3.0-M1 computes the Data Secure MAC over the source
  address it sends, 0.0.0 unless set, while the tunnelling server
  replaces it by the tunnel address; the adapter sets the tunnel address
  (`-k 1.1.10`).

---

## v0.5.0

**Date:** 2026-10-30
**Previous release:** v0.4.0

## Summary

knx-interop holds third-party stacks only and depends on no system under
test.

## Changes

- The goknx adapter (knxctl) is removed, with its build from sibling go-knx
  and knxctl checkouts and the CI checkouts of their `main` branches.
- The runner takes external adapters: `--adapter name=image` (`make
  matrix ADAPTER=...`) adds a system under test that implements the
  container contract in an image of its own; it joins the roles of its
  capabilities and is preferred as observer and responder. go-knx runs
  the matrix this way from its own repository.
- Observers and responders default to third-party stacks (xknx, Calimero
  tools, KNXUltimate); the surrogate scenario of Calimero tools' Data
  Secure runs when a monitor offers the `surrogate` capability.
- The KNX Secure test profile is written by `scripts/secure-fixture.py`
  (Python, `make fixture`) instead of a Go tool importing go-knx; the
  profile is unchanged.
- `matrix-table.py` adds a column per external adapter.

---

## v0.4.0

**Date:** 2026-10-30
**Previous release:** v0.3.0

## Summary

Container contract 1.3: KNX IP Secure sessions over UDP, the servers'
secure routing, and Calimero tools' Data Secure through go-knx as the
surrogate.

## Additions

- `--udp` with `--secure` in the goknx and calimero-tools adapters (xknx:
  unsupported, its secure sessions are TCP only); `server --secure
  --routing` in the goknx and calimero-server adapters.
- The test profile: go-knx's routing source 15.15.255 is a device with a
  tool key, the only sender of the new Data Secure group 1/3/3; Calimero
  tools' tool key for 15.15.240.
- The `secure` suite: secure sessions over UDP (connect, write, read);
  each server's secure routing in from secure routers (seen through a
  secure tunnel) and out to them (from a secure tunnel); Calimero tools
  write Data Secure over secure routing through the surrogate.
- calimero-server 3.0-M1 secure routing: the adapter sets the latency
  tolerance and opens `io.calimero.knxnetip` to the server module (the
  official image fails with an IllegalAccessException otherwise).
- Known differences narrowed: Calimero tools' Data Secure through a tunnel
  (no surrogate there) and towards xknx alone (xknx is no surrogate).
- The goknx adapter builds knxctl v0.4.0 by default.

---

## v0.3.0

**Date:** 2026-10-30
**Previous release:** v0.2.0

## Summary

Container contract 1.2: KNX IP Secure and KNX Data Secure, with one public
test profile, in the adapters and in a new `secure` suite of the matrix.

## Additions

- The KNX Secure test profile in `adapters/common/secure` (keyring,
  Calimero keyfile, profile.json), written by `tools/secure-fixture` with
  go-knx v0.3.0 and copied into every adapter image. All values are public
  test values.
- `--secure` and `--user` in the goknx (knxctl keyring flags), xknx
  (`TUNNELING_TCP_SECURE`, `ROUTING_SECURE`, keyring for Data Secure) and
  calimero-tools (`--user`/`--device-key`, `--group-key`, `--keyring`)
  adapters; `server --secure` in the goknx (keyring host) and
  calimero-server (keyfile, tunnelling users) adapters.
- The `secure` suite: secure tunnelling against each secure server (bound
  user address, write, read, Data Secure through the tunnel, device
  management as user 1, plain connection refused) and secure routing with
  Data Secure between every pair of secure routers.
- A known difference: Calimero tools 3.0-M1 do not send Data Secure group
  telegrams with the profile (they need a "surrogate" and S-A_Sync).
- The matrix lets a read responder end by itself, so that a secure user's
  bound address is free for the next scenario.
- The goknx adapter builds knxctl v0.3.0 by default.

---

## v0.2.0

**Date:** 2026-10-29
**Previous release:** v0.1.0

## Summary

Container contract 1.1: tunnelling over TCP, device management and
busmonitor, in the adapters and in a new `v2` suite of the matrix.

## Additions

- `--tcp` in the calimero-tools, xknx (TUNNELING_TCP), KNXUltimate
  (TunnelTCP) and goknx adapters.
- `property` (M_PropRead) in the calimero-tools (`get --local`) and goknx
  adapters; `busmonitor` in the calimero-tools (`monitor`) and goknx
  adapters.
- `server` capabilities: TCP, device management and busmonitor of
  calimero-server, knxd and go-knx.
- The goknx adapter builds knxctl v0.2.0 by default.

---

## v0.1.0

**Date:** 2026-10-29
**Previous release:** none

## Summary

The first set of adapters: Calimero server and tools 3.0-M1, knxd
0.14.73, xknx 4.0.0, KNXUltimate 6.3.1, go-knx (through knxctl) and a raw
KNXnet/IP probe, the container contract 1.0, the matrix runner with JSON
and Markdown reports, DPT fixtures and known differences. Matrix: 336
pass, 5 known differences, 6 unsupported, 0 fail. Upstream reports:
KNXUltimate#117, calimero-tools#24, knxd#667.

Published images (MIT): knx-interop-xknx, knx-interop-knxultimate,
knx-interop-probe. The images with GPL binaries are built when needed.

---
