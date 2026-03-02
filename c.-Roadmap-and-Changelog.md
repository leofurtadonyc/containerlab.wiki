# Roadmap and Changelog

This page tracks what has been built, what is in progress, and where the project is heading. Because this is a training and engineering research repository rather than a production software product, the timeline is intended rather than committed delivery dates.

---

## Current State

The repository contains three functional lab families and one automation framework.

**`ceos-4s4l`** is the most mature lab. It has a complete startup-config set, a fully populated intent file, both shell- and Python-based validation, and failure-drill procedures. It is the reference lab for all automation framework development.

**`ceos-2dc-4s4l`** is complete at the topology and configuration levels. It extends the single-DC architecture to an active/active two-DC design with EVPN-MPLS DCI. The intent file is in place and covers both intra-DC and inter-DC validation. Automation coverage is active for the Arista nodes.

**`nokia-sr-mpls`** has a complete three-stage topology progression from IP addressing through full SR-MPLS deployment with CsC hierarchy. The topology files and startup configs are in place. Automation framework coverage for Nokia SR OS is not yet implemented — all validation is manual.

**Automation framework (`netlab-automation`)** is functional for Arista EOS labs. It supports all seven check kinds, baseline capture, drift detection, structured JSON and Markdown reports, and a clean CLI. All checkpoints from the design phase are marked complete. The remaining work is extension to new platforms and deeper check coverage.

---

## In Progress

### Nokia SR OS adapter for `netlab`

The automation framework currently has a hard dependency on gNMI for evidence collection, which is Arista EOS-specific. Extending it to Nokia SR OS requires:

1. A Nokia evidence collector adapter in `automation/src/netlab/adapters/`. Nokia SR OS supports gNMI (Netconf is more common in SR OS environments), or evidence can be collected via NETCONF over SSH.
2. A mapping from Nokia SR OS CLI output structures to the intent check schemas expected by the framework.
3. Updated node role handling in the intent file schema to support a `sros` role alongside `eos`.

Once the adapter is in place, Nokia lab nodes can be added to intent files, and `netlab validate` will cover the Nokia lab topology the same way it covers the Arista labs.

### Additional intent checks for `ceos-2dc-4s4l`

The two-DC intent file covers the major validation categories, but could be extended with:

- Explicit inter-DC dataplane ping checks running from DC1 hosts to DC2 hosts.
- DCI-specific route validation asserting that VLAN 10 routes from DC2 are visible as imported EVPN routes on DC1 leaves.
- A MPLS LDP adjacency check on the DCI router WAN interfaces.

### Config drift noise reduction

The current `config_drift` output for EOS nodes produces false positives because EOS canonicalizes the running config in ways that do not exactly match the startup config format. Work is planned to normalize the config text before comparison — stripping comment lines, sorting sections, and applying known EOS normalization patterns. Until this is done, the documented guidance is to treat `config_drift` as a diagnostic signal, not an alarm, and to rely primarily on `netlab validate` for operational correctness.

---

## Roadmap

### New Labs

**FRRouting (FRR) BGP Unnumbered Lab**

A lean, fast-starting lab using FRRouting containers instead of commercial NOS images. FRR brings up BGP unnumbered sessions over point-to-point links, eliminating the need for explicit IP address plans on underlay links. This lab is well-suited as a quick learning environment for operators who don't yet have access to commercial cEOS images. No license required; approximately 256 MB per node.

**Arista cEOS + SRv6**

An evolution of the single-DC Clos model that replaces VXLAN with SRv6 (Segment Routing over IPv6) as the overlay transport. SRv6 has different operational semantics than VXLAN — each endpoint is identified by a 128-bit IPv6 SID rather than a VNI and UDP destination. This lab will demonstrate how SRv6 end-to-end ID space works, how policies are expressed, and how the fallback to VXLAN interop would work in a migration scenario.

**Juniper cRPD BGP Route Reflection Lab**

A small-scale BGP route reflection design using Juniper cRPD (containerized routing protocol daemon). This lab focuses on iBGP policy, route-reflector cluster design, and convergence behavior. cRPD is a lightweight image that requires a Juniper account but not a full NOS license.

**Nokia SR OS EVPN-VXLAN DC Fabric**

An extension of the existing Nokia SR-MPLS work into a data center model. Would model a leaf-spine Clos fabric using Nokia SR OS with EVPN-VXLAN, directly comparable to the `ceos-4s4l` lab from a design standpoint, but running entirely on Nokia. Cross-lab comparison becomes an explicit learning objective — same architecture, two different platform implementations.

### Automation Framework Enhancements

**Prometheus/Grafana telemetry integration**

Add an optional infrastructure component (a `telemetry/` directory or a compose file) that deploys a Prometheus scraper against the gNMI telemetry streams from EOS nodes and a Grafana dashboard for real-time visualization. This turns the lab into an observable environment where BGP session states, interface counters, and VXLAN tunnel states are visible on a live dashboard during failure drills.

**SRv6 check kinds**

When the SRv6 lab is in place, new check kinds will be needed: `srv6_sid_present` to verify that the expected SIDs are in the forwarding table, and `srv6_path_reachable` to validate that an SRv6 policy path resolves correctly.

**CI/CD pipeline integration guide**

A documented workflow (and a sample GitHub Actions YAML) showing how to run `netlab validate` and `netlab drift` in a CI pipeline. This would enable a pull-request workflow in which every config change against a lab automatically runs the full automation suite. Building on the `netlab drift` non-zero exit code semantics, a passing PR would mean that intent is satisfied and no unexpected drift is detected.

**Intent rendering from templates**

A `netlab render` command that takes a structured design file (VNI plan, ASN plan, node roles) and generates both the startup configs and the intent file from templates. This removes the manual step of keeping configs and intent in sync when the design changes.

**A completely new, revamped Automation workflow**

> [!NOTE]
> The automation framework described here—including the netlab CLI, intent files, validation modes, baseline/drift workflows, and adapter/evidence architecture—will be replaced by a more powerful platform.
>
> The new framework will add telemetry, observability, real-time metrics, distributed tracing, and visualization dashboards. It will include intelligent autoremediation, safety guardrails, broader NOS support, pluggable collectors, and event-driven automation. When this happens, the current automation/ structure and CLI will be deprecated, and this wiki will be restructured. Users should expect breaking changes and plan to migrate their intent files and workflows.
---

## Changelog

### Initial Repository Publication

- Established repository structure: lab directories, automation package, docs (documentation being developed)
- Published `ceos-4s4l`: 4-spine/4-leaf Arista Clos fabric with EVPN-VXLAN, ESI-LAG, and intent-based validation
- Published `ceos-2dc-4s4l`: two-DC extension of the single-DC model with EVPN-MPLS DCI via LDP
- Published `nokia-sr-mpls`: three-stage Nokia service provider topology with SR-MPLS and CsC (Lab1 through Lab3)
- Published `netlab-automation` package: `netlab validate`, `netlab baseline`, `netlab drift` commands; seven check kinds; JSON and Markdown report output
- All CHECKPOINTS in `automation/CHECKPOINTS.md` confirmed complete

### Post-Publication Documentation

- Created a comprehensive wiki in `docs/` covering all labs, the automation framework, installation, concepts, how-to guides, reference, troubleshooting, and this roadmap
