# Leonardo Furtado's Containerlab Labs Wiki

Welcome to the documentation hub for this repository.

This project is a production-minded network engineering lab platform built on Containerlab. It focuses on realistic data center and service provider scenarios, with a strong emphasis on repeatable workflows, intent-driven validation, and drift-aware operations.

## Active Development Notice

This repository evolves quickly. Labs, automation behavior, and documentation are regularly updated.

- Pull changes frequently: `git pull`
- Re-run validation after updates
- Treat documentation and automation outputs together as operational truth

## Project Overview

The repository combines three major building blocks:

- Lab topologies and startup configurations (for example, Arista cEOS single-DC and two-DC EVPN fabrics).
- A Python automation framework under `automation/` (`netlab`) for validation, baselining, and drift checks.
- Supporting scripts and guidance to help engineers run labs as deterministic systems rather than one-off demos.

The core operating model is simple: declare topology, define intent, validate outcomes, detect drift, and iterate safely.

## Current Lab Families

- `ceos-4s4l`: single-data-center Clos (4 spines, 4 leaves) with EVPN-VXLAN service validation.
- `ceos-2dc-4s4l`: two data centers, each 4-spine/4-leaf, connected with constrained DCI links.
- `nokia-sr-mpls`: large Nokia SR OS service provider lab set (work in progress, multiple topology stages).

See [Lab-Catalog.md](https://github.com/leofurtadonyc/containerlab/wiki/7.-Lab-Catalog) for a quick comparison.

## Start Here

If you are new to this project or to Containerlab, use this sequence:

1. [Start-Here.md](https://github.com/leofurtadonyc/containerlab/wiki/2.-Start-Here)
2. [Installation-and-Environment-Setup.md](https://github.com/leofurtadonyc/containerlab/wiki/3.-Installation-and-Environment-Setup)
3. [Quick-Start.md](https://github.com/leofurtadonyc/containerlab/wiki/4.-Quick-Start)
4. [Repository-Concepts.md](https://github.com/leofurtadonyc/containerlab/wiki/5.-Repository-Concepts)

This path takes you from first principles to your first validated lab run.

## Go Deeper

If you already run labs regularly, use this path:

1. [Automation-Framework.md](https://github.com/leofurtadonyc/containerlab/wiki/6.-Automation-Framework)
2. [How-To-Guides.md](https://github.com/leofurtadonyc/containerlab/wiki/9.-How-To-Guides.md)
3. [Troubleshooting.md](https://github.com/leofurtadonyc/containerlab/wiki/11.-Troubleshooting.md)
4. Lab deep dives:
   - [Lab-ceos-4s4l.md](https://github.com/leofurtadonyc/containerlab/blob/main/ceos-4s4l/README.md)
   - [Lab-ceos-2dc-4s4l.md](https://github.com/leofurtadonyc/containerlab/blob/main/ceos-4s4l/README.md)
   - [Lab-nokia-sr-mpls.md](https://github.com/leofurtadonyc/containerlab/blob/main/ceos-4s4l/README.md)

## Recommended Learning Paths

### New learner path

Start with `ceos-4s4l`, run full validation, introduce one controlled fault, and re-run validation + drift. The goal is to build confidence in layered troubleshooting (intent → underlay → control plane → dataplane).

### Experienced network engineer path

Start with `ceos-2dc-4s4l` and focus on service boundaries and DCI policy behavior under partial failure. Use automation outputs as evidence for runbooks and change checks.

### Automation-focused path

Start with [Automation-Framework.md](https://github.com/leofurtadonyc/containerlab/wiki/6.-Automation-Framework), then use [How-To-Guides.md](https://github.com/leofurtadonyc/containerlab/wiki/9.-How-To-Guides.md) to add or adapt intent files and checks.
