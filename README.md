<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-DIGITAL — repository foundation
-->

<p align="center">
  <img src="docs/assets/circuit-digital_header.png" width="1280" alt="Circuit Digital: Digital simulation, formal/synthesis and implementation adapters, timing and testability intent">
</p>

# Circuit Digital

[![Repository correctness](https://github.com/anulum/circuit-digital/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/circuit-digital/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/circuit-digital)](https://api.reuse.software/info/github.com/anulum/circuit-digital)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17579/badge)](https://www.bestpractices.dev/projects/17579)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24983722.svg)](https://doi.org/10.5281/zenodo.24983722)

Circuit Digital is being built to execute register-transfer-level elaboration, dual-simulator verification, unbounded and bounded formal checks, hardware security verification, logic synthesis, scan and JTAG design-for-test insertion, first-silicon survivability checks and signed boot-ROM or firmware bindings — completely deterministically without requiring AI. This checkout contains repository validation tooling and documentation only. Full foundation qualification is in progress. There is no installed RTL synthesis runner, formal verification harness, DFT generator, firmware binder or qualified record schema.

Circuit Digital is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

**What does not exist yet:**

- an RTL synthesis, formal-equivalence, DFT or firmware-binding runner;
- a registered runtime record schema;
- any migrated AXI, FIFO or address-event-representation HDL core in this checkout.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Digital operation | Pinned RTL/HLS operation request, target leaf-cell binding map, clock/reset constraints, secret-bearing register/memory annotations and formal or simulation obligations |
| Digital result | Synthesis netlist, area/gate metrics, dual-simulator X-propagation verdicts, hardware security results and formal-equivalence verdicts with explicit proof mode |
| Scan and JTAG DFT manifest | Scan-chain topology, built-in memory self-test (`autoMBIST`), authenticated debug lockouts and first-silicon dead-on-arrival survivability hooks (`pll_bypass_clk`, `por_override_n`, `TCK` scan dump, observation multiplexers) |
| Digital I/O vector trace | Cycle-accurate stimulus and reference response vectors produced by reference simulation of a pinned design view |
| Firmware and boot-ROM binding | Safe-rescue boot ROM image, post-silicon errata workarounds, register-map digests and hardware-root-of-trust signed A/B field-update bundles |

**Static imports:** only Circuit Core and Circuit Technology.

**Records read without importing domain code:**

| Source | Records consumed |
|---|---|
| Circuit Core | entity references, data-handling profiles, design views, operation profiles, approvals and system budgets |
| Circuit Technology | technology profiles and leaf-cell binding maps |
| Circuit Assembly | chiplet and 3D stack interface specifications |
| Circuit Prototyping | conversion manifests and host co-emulation bindings |
| Circuit Acceptance | acceptance reports |
| Circuit Flow | design-step learning records |
| Circuit Learning | circuit graph contracts and grader bundle specifications |
| Circuit Manufacturing | corrective-action silicon errata records |
| Spike Log | reference event-trace formats |

**Capability registration and handoffs:** Registers the digital tool profile manifest with Circuit Core, feeds formal/synthesis netlists and firmware bindings to Circuit Physical, Circuit Prototyping, Circuit Lab, Circuit Manufacturing, Circuit Acceptance, SNN Divergence Harness and Deploy Pack, and receives generic AXI, FIFO and AER HDL cores split from SC-NeuroCore.

**Explicit non-claims and operating boundaries:**

- Every digital design and verification step completes without machine learning via deterministic tools (`Yosys`, `SymbiYosys`, `Verilator`, `Icarus Verilog`) or deterministic generators and high-level synthesis (`XLS`, `CIRCT`).
- Bounded model checking is never reported as full equivalence: `equivalent` requires an unbounded proof.
- Tools whose licences have not yet been read and admitted (such as `Cascade` or unreviewed commercial EDA suites) are neither installed nor executed.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every future domain artefact will carry the platform's common provenance envelope, its source and environment digests, its confidentiality compartment and its explicit verification boundary. None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

**Not claimed:**

- a hosted service or released package;
- a performed simulation, hardware measurement or sign-off verdict.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-11-22. Requests for permission: contact the
rightsholder through the contact listed in this repository.
