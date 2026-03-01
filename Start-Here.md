# Start Here

If this is your first time visiting this project, this is the right place to begin.

This repository brings together several different layers of modern network engineering work: container-based labs, multi-vendor topologies, startup configurations, validation logic, automation workflows, and supporting documentation. For someone already familiar with these tools, that can feel exciting. For someone new to the ecosystem, it can also feel like a lot to take in at once. The purpose of this page is to remove that friction and give you a clear mental model before you touch a single lab.

The central question this page answers is simple: **What is this project, what does it depend on, and how do I begin without getting lost?** Once that is clear, the rest of the wiki becomes much easier to navigate.

---

## What This Repository Is

At a high level, this project is a **network engineering lab platform** built around realistic, reusable, and expandable lab environments. It is not just a collection of random topology files. It is meant to function as a structured workspace where you can deploy labs, study architectures, validate expected behavior, introduce changes, observe results, and iterate with confidence. The public repository already spans service provider, data center, transport, observability, and automation themes, and it is designed to keep expanding over time rather than being locked to a single protocol or vendor.

That matters because the project is trying to teach and support a broader engineering habit: not merely standing up a lab, but understanding what the lab is supposed to do, proving that it does, and learning from the difference between the intended state and the actual state. The automation framework reinforces that by treating validation, baselining, and drift detection as first-class parts of the workflow. In other words, the project is built to help labs feel closer to real systems and less like temporary demos.

When you use this repository well, you are not only learning syntax or copying configs. You are practicing architecture, operations, troubleshooting, and evidence-based engineering.

---

## What Containerlab Is

Containerlab is the foundation that makes these labs practical to run.

In simple terms, **Containerlab is a tool for building and managing container-based network topologies**. Instead of manually launching a collection of containers and then hand-wiring every connection between them, Containerlab lets you describe the lab as a topology and then deploy it as a coherent environment. It provides commands for common lifecycle tasks such as deploying, destroying, inspecting, and interacting with labs, which is exactly why it is such a strong fit for repeatable network experimentation. The official documentation exposes it as an installable platform with a rich command set and built-in support for many network node kinds, lab examples, configuration artifacts, and topology operations. ([[containerlab.dev](https://containerlab.dev/install/)][1])

For this repository, that means Containerlab is the layer that turns your intended design into a running lab. It is responsible for taking a topology definition, instantiating the nodes, and stitching the virtual links together so the environment behaves like a lab rather than a pile of disconnected containers. Once you understand that role, the rest of the stack starts to make sense: this repository defines the *what*, and Containerlab handles the *bring-up and wiring*.

If you are new to it, think of Containerlab as the orchestration layer for network labs. It is the piece that turns a declared topology into something operational and repeatable.

---

## Why Docker (or a Docker-compatible runtime) Is Required

Containerlab does not run in isolation. It needs a **container runtime** underneath it.

That runtime is usually **Docker**. Docker Engine is the software layer that runs containers on your machine. It provides the environment where the lab nodes actually execute. Containerlab then sits on top of that runtime and organizes those containers into a connected network topology. This is why the two tools are related but not interchangeable: Docker runs the containers; Containerlab turns those containers into a lab. ([[Docker Documentation](https://docs.docker.com/engine/install/)][2])

This distinction is important for newcomers because it explains a very common point of confusion. If Docker is missing, misconfigured, or unhealthy, Containerlab cannot do its job properly. Containerlab depends on a working container runtime because the network nodes in these labs are typically represented as containerized systems. Without that lower layer, there is nothing for the topology engine to instantiate.

For macOS users, a Docker-compatible option such as **OrbStack** can be a very practical choice. OrbStack includes a Docker engine and supports common container features such as networking, bind mounts, and volumes, which makes it a suitable foundation for running this kind of project on a Mac. ([[docs.orbstack.dev](https://docs.orbstack.dev/docker/)][3])

A good way to remember the stack is this:

* The **runtime** provides the execution environment for containers
* **Containerlab** assembles those containers into a network
* This **repository** provides the topologies, supporting files, and workflows you use on top of both

Once you see the layers in that order, the overall model becomes much easier to understand.

---

## What Is Included in This Project — and What Is Not

One of the most important ideas to understand early is the boundary between **what this repository provides** and **what you must supply yourself**.

This repository provides the engineering framework around the labs: topology definitions, startup configurations, automation logic, validation workflows, documentation, and supporting project assets. That is the material that defines the lab experience and explains how to use it. The automation layer is especially important here because it provides a shared automation framework for validating labs, creating baselines, and reporting drift, rather than leaving everything to manual checks.

What it does **not** provide is equally important: it does not ship vendor operating system images, proprietary software, or the licenses required to run those images. That boundary is deliberate and should be treated as a core rule of the project, not as a minor disclaimer. This project is designed to help you work with labs; it is not a redistribution point for third-party network software.

Understanding that separation early will save you time and confusion. If a lab depends on a particular vendor image, the topology and documentation may assume that image is available in your environment — but obtaining it remains your responsibility.

---

## Bring Your Own Images / Bring Your Own Licenses

A practical way to think about this repository is: **bring your own lab engine, bring your own images, bring your own rights to use them.**

Many network operating system containers are proprietary. Even when they can be run in a lab environment, they usually come with licensing terms, access restrictions, or vendor-specific distribution rules. This project respects that boundary. You are expected to provide the required images yourself, bring any necessary licenses, and ensure your use complies with the relevant vendor terms. ([[README.md](https://raw.githubusercontent.com/leofurtadonyc/containerlab/main/README.md)][1])

This is not a small detail. It affects how you prepare your environment, how you read lab instructions, and how you plan your first deployment. A lab can be perfectly documented and still fail to start if the underlying images are unavailable or improperly named in your local environment. That is why environment preparation matters just as much as reading the topology itself.

For most users, the right mental sequence is:

1. Prepare the container runtime.
2. Install Containerlab.
3. Obtain the images you are allowed to use.
4. Make sure your machine has the resources for the target lab.
5. Only then move on to deployment and validation.

Approaching the project in that order prevents many of the most common early failures.

---

## Supported User Profiles

This project is broad enough that different people will use it in different ways, and it helps to know where you fit.

### New Learners

If you are new to Containerlab, Docker, or containerized network labs in general, your priority should be understanding the stack before chasing complexity. Start by learning the relationship between the runtime, Containerlab, and the repo’s topology files. Then move into a smaller lab, get one successful deployment, and only after that begin exploring automation and deeper architecture. For a new learner, success is not measured by running the biggest topology first. It is measured by reaching a point where the environment makes sense and the workflow feels repeatable.

### Experienced Network Engineers

If you are already comfortable with routing, switching, overlays, transport, or multi-vendor operations, this repository provides a place to work with richer architectural patterns and a more deliberate validation mindset. The value for an experienced engineer is often not in learning what a protocol is, but in exploring how design choices, scaling decisions, service boundaries, and operational evidence come together in a realistic lab environment. The project’s current scope already spans data center, service provider, transport, and observability themes, which makes it well-suited to that kind of deeper work.

### Automation-Focused Users

If your main interest is validation, drift detection, and automation-first workflows, the automation framework/area will likely become one of your primary entry points. The automation framework is built as a Python CLI with commands for validation, baseline creation, and drift comparison, but it will be completely revamped soon. It follows an intent-driven model, supports multiple labs, and produces both machine-readable and operator-friendly outputs. That makes it useful not only for “running checks,” but for treating labs as systems with declared expectations and repeatable evidence.

These profiles are not rigid categories. Many users will move between them as they grow more comfortable. Someone may begin as a new learner, become comfortable with lab bring-up, and then naturally shift into architecture analysis or automation-heavy workflows. The project is designed to support that progression.

---

## How to Begin Without Getting Lost

The easiest way to get overwhelmed in a repository like this is to jump straight into the deepest lab or the most advanced folder without first understanding the operating model.

A much better approach is to move in layers.

Start by making sure your environment is ready: install a supported container runtime, install Containerlab, and confirm both are functioning correctly. Then choose a smaller lab and focus on a clean first deployment. Once the topology is up, use the automation framework to validate what you expect to see. Only after you have gone through that cycle once should you move into larger, heavier, or more architecture-rich environments. The `netlab` workflow itself is designed around this progression: validate the lab, establish a baseline if useful, and then compare future state against that baseline to detect drift.

That layered approach gives you something much more valuable than a quick launch: orientation. And orientation is what turns a large technical repository from intimidating to useful.

If you are completely new, the next best page after this one is **Installation and Environment Setup**.
If you already understand the stack and want a first successful run, go straight to **Quick Start**.
If you want to understand the design of the project before deploying anything, continue to **Repository Concepts**.

The important thing is not to race. The important thing is to begin in the right order.

[1]: https://containerlab.dev/install/ "Installation - containerlab"
[2]: https://docs.docker.com/engine/install/ "Install | Docker Docs"
[3]: https://docs.orbstack.dev/docker/ "Docker containers · OrbStack Docs"