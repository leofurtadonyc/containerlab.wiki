# Home

Welcome to **Leonardo Furtado’s Containerlab Labs** — a growing, production-minded network engineering lab platform built for engineers who want more than disposable topologies and one-off protocol demos.

This project is designed as a serious practice field for people who want to **build, test, validate, observe, troubleshoot, and evolve** realistic network environments. It brings together data center fabrics, service provider transport, automation, observability, and architecture-driven learning in a way that helps labs feel closer to real engineering work. Today, the public repository includes an automation framework plus lab families for Arista-based EVPN-VXLAN Clos designs and a Nokia-focused service provider/MPLS environment, with the repository explicitly positioned as an actively evolving platform rather than a fixed set of exercises. Much more is on the way, including labs, vendors, architectures, and more.

This wiki is the project’s **front door**. Its job is not to mirror the repository folder tree line by line. Its job is to help you understand what this project is, what it already contains, how to get started, and how to go deeper once you are ready. Whether you are brand new to Containerlab or already comfortable with large-scale network design, this wiki is meant to guide you through the repository in a structured, practical, and technically honest way. This project is a “flagship network engineering lab platform” that focuses on active development, regular updates, and a blend of work involving service providers, data centers, observability, and automation.

---

## Project Overview

At its core, this repository is a **multi-domain network engineering lab platform**. It is built on Containerlab, uses container-based topologies, and combines topology definitions, startup configurations, automation workflows, and supporting documentation into a reusable environment for hands-on experimentation. The repository’s current structure includes dedicated lab folders, an `automation/` framework, and project-level documentation and licensing files, reflecting a deliberate effort to treat the repo as a coherent platform rather than a loose collection of configurations. However, this structure will soon be completely revamped with a more comprehensive automation framework that will replace the existing layout. This wiki will be updated accordingly once those changes are implemented.

The project is especially useful for engineers who want to move beyond “the lab booted successfully” and toward a more mature workflow: defining expected behavior, validating intent, detecting drift, and understanding how architecture and operations interact. The automation layer reinforces that philosophy. The automation framework will combine a Python CLI and a modern frontend UI, along with a source of truth, observability, telemetry, and other software components. It will validate Containerlab labs, capture baselines, report drift, and perform various actions, all designed around intent-driven checks and producing structured outputs in the console, YAML, JSON, CSV, and Markdown.

In practical terms, this means the repo is not only about launching nodes. It is about using labs as environments to test ideas, challenge assumptions, and build confidence in both design and operations.

---

## Current Lab Families

The repository already includes multiple lab families, each aimed at a different slice of modern network engineering.

The `ceos-4s4l` lab is a single-data-center Arista cEOS Clos fabric built on EVPN-VXLAN. It is a training-grade digital twin of a four-spine, four-leaf fabric, with dual-homed Linux endpoints and a deliberate service-boundary design where one VLAN is stretched globally while another remains rack-local. That makes it a strong lab for learning not just how EVPN-VXLAN is configured, but why bounded failure domains and explicit service intent matter.

The **`ceos-2dc-4s4l`** lab expands that idea into a two-data-center architecture. It presents two EVPN-VXLAN Clos fabrics connected by a constrained DCI that carries inter-DC services using MPLS semantics. This makes it a richer environment for learning about multi-site architecture, service boundaries, DCI constraints, and how interconnect design affects operational behavior.

The **`nokia-sr-mpls`** folder is present in the repository as a separate lab family, representing the service provider side of the project and reinforcing that this repo is not limited to data center fabrics alone. It covers service provider, transport, and observability scenarios, which align with that broader direction.

Alongside the topology labs, the **`automation/`** folder provides the shared validation framework that ties the project together operationally. It already supports multiple labs, defines intent-based checks, and is designed to add additional labs over time without hardcoding each lab’s behavior into the runtime. However, as mentioned earlier, this automation framework will be completely revamped—brand-new and comprehensive.

As the repository continues to grow, it is reasonable to expect more vendors, more architectures, and more lab styles to be added. This project is intended to keep expanding with new topologies, vendors, protocol combinations, automation workflows, and observability integrations.

---

## Start Here

If you are new to this repository, the best approach is to start simple and build confidence in layers.

Begin by understanding the **platform basics**: what Containerlab is, why the labs rely on a container runtime, what is required to run them, and what this repository does *not* provide. It's important to note that lab images, vendor software, and licenses are *not* distributed in the repo, and you are expected to supply any required images and to comply with vendor licensing terms.

From there, your next step should be the environment setup path:

1. Prepare a working container runtime and Containerlab environment.
2. Review the requirements for the lab you want to run.
3. Start with a smaller, easier topology before jumping into heavier environments.
4. Learn the basic deploy / validate / baseline / drift flow.
5. Use the lab documentation and automation outputs together, not in isolation.

For most people, the best first hands-on experience will be a smaller Arista-based EVPN lab paired with the automation framework, because that path teaches both topology behavior and the repo’s intended operating model.

If you are just getting started, use this wiki in the following order:

**Start Here → Installation and Environment Setup → Quick Start → Lab Catalog → First Lab Chapter**

That path is designed to help you move from “What is this?” to “I successfully deployed and validated a lab” with as little confusion as possible.

---

## Recommended Learning Paths

Different readers will come to this project with different goals, so the best path depends on what you want to learn.

If you are focused on **data center fabrics**, start with the single-DC Arista Clos lab. It gives you a contained but realistic EVPN-VXLAN environment with enough complexity to teach underlay/overlay interactions, service scoping, and edge behavior without overwhelming you on day one. The lab’s own README emphasizes deterministic behavior, observability, and automation-friendliness, which makes it a strong foundation.

If you are interested in **multi-site architecture**, the two-DC Arista lab is the natural next step. It adds DCI thinking, constrained interconnect behavior, and a richer architectural story about how services should cross data center boundaries.

If your primary interest is **operations and validation**, spend time in the automation framework early. The automation tooling is not an optional sidecar; it is central to the repo’s philosophy. It teaches you to think in terms of intent, evidence, baselines, and drift rather than relying solely on ad hoc CLI checks.

If your focus is **service provider and transport engineering**, keep an eye on the service provider-oriented lab families, especially the Nokia-focused area of the repository and the broader roadmap implied by the project’s root documentation. The repository already positions itself as a platform spanning service provider, transport, data center, and automation domains, which means this wiki is intentionally built to support that broader journey over time.

A good way to think about the learning paths is this:

* Start with **one lab**
* Learn the **deployment model**
* Learn the **validation model**
* Learn the **architecture behind the lab**
* Then expand into **larger or more cross-domain scenarios**

That progression builds not only familiarity with the repo, but also stronger engineering habits.

---

## Latest Changes / Active Development Notice

This project is active and changes frequently. New labs, architecture updates, configuration changes, automation improvements, fixes, and documentation refinements are added regularly, encouraging users to pull updates often to avoid drift.

That matters for two reasons.

First, it means this wiki should be treated as a **living guide**, not as static documentation. New lab chapters, setup notes, troubleshooting material, and automation behaviors will be added and refined over time as the repository evolves.

Second, it means users should expect the project to grow in both breadth and depth. What is visible today is already enough to establish the project’s direction: data center fabrics, multi-site designs, service provider-oriented work, and an intent-driven validation framework. But the structure is intentionally open-ended, so the repo can expand into additional vendors, new protocols, richer observability, and more advanced automation workflows without losing coherence.

If you are actively using this repository, it is a good habit to stay up to date with the latest changes before starting new work. That will reduce confusion, prevent a mismatch between documentation and lab behavior, and help ensure you are learning from the most up-to-date version of the project.

---

This wiki is here to make the project easier to navigate, understand, and use over time.

If you are new, start with the basics and get one lab working well.

If you are experienced, use the deeper sections to understand the architecture, validation model, and engineering intent behind each environment.

Either way, welcome — and enjoy the build.