# Installation and Environment Setup

Before you deploy your first lab, you need to prepare the environment that makes these labs possible.

This is one of the most important parts of the project, especially for first-time users. A topology can be perfectly valid on paper and still fail immediately if the underlying runtime is missing, the required images are unavailable, the host machine is undersized, or the automation dependencies are not installed correctly. The goal of this page is to take you from zero to **environment ready** with a clear understanding of what each layer does and what you need to prepare before you start experimenting.

A good way to think about the setup stack is this:

1. Your machine needs enough resources to run the lab you want (e.g., RAM, CPU)
2. Your machine needs a working container runtime (e.g., Docker, OrbStack (Mac)).
3. Containerlab needs to be installed and working on top of that runtime.
4. The required lab images need to exist and be usable (BYOI–Bring Your Own Image (and licenses!)).
5. Python needs to be ready if you want to use the automation and validation framework.

Once those five pieces are in place, the rest of the project becomes much easier to use.

---

## System Requirements

The first requirement is not software. It is **capacity**.

These labs run as containers, and some of them are intentionally non-trivial. That means your machine needs enough CPU, memory, disk, and general stability to support the topology you choose. The project already warns that some labs are resource-intensive and that your computer must be able to handle the lab you intend to run. It also notes that capacity requirements are best understood in the context of each specific lab, because not every topology has the same footprint.

In practice, there is a meaningful difference between a **lightweight** lab and a **heavy** lab.

A smaller Arista cEOS lab, such as the single-DC Clos environment (`ceos-4s4l`), is much easier to approach as a first deployment. It uses a contained number of nodes, with cEOS devices plus Linux helper hosts, and is a reasonable starting point for learning the project’s operating model. By contrast, the repository's broader service-provider-oriented direction is designed to scale into much larger and more demanding environments, and those should be treated as resource-heavy from the beginning. Even at the project level, the repository explicitly cautions that some labs consume significant RAM and that users should size their machines accordingly.

There is no single universal hardware number that fits every user, because your experience will depend on:

* Which lab you run
* How many nodes that lab uses
* Which images those nodes require
* Wwhether you are also running telemetry, dashboards, or automation tooling in parallel
* Whether your host is doing other heavy work at the same time

The right mindset is not “What is the minimum possible machine?” but rather “Can my machine run this topology comfortably enough that the lab remains useful?” If the host is overloaded, even a valid topology becomes frustrating to learn from.

For most people, the safest path is to begin with a smaller topology, confirm that deployment and validation work cleanly, and only then move into heavier scenarios.

The README.md file in each lab folder will contain information on load, drag, and the expected RAM usage required to run them.

## Strong Recommendation for VM-Based Labs: Enable Memory Deduplication (KSM)

If you plan to run **VM-based network operating systems** in Containerlab, enabling Linux memory deduplication is one of the most useful host-side optimizations you can make.

This is especially important for larger and more demanding labs, where several nodes may be running the same virtual network OS image. In those cases, the host can end up spending a large amount of RAM holding many identical or near-identical memory pages across multiple virtual machines. Containerlab’s vrnetlab documentation calls this out directly: when a lab contains multiple VMs built from only a small number of VM image types, Linux can use a memory deduplication technique to **drastically reduce the memory footprint** of the lab.

The Linux mechanism typically used for this is **KSM (Kernel Same-page Merging)**, often managed through **`ksmtuned`**. The idea is simple but powerful: when multiple VM instances hold identical memory pages, KSM can detect the duplication and merge those pages, keeping fewer unique copies in RAM. For lab users, the practical effect is straightforward: less wasted memory, better density, and a much better chance that a large VM-based topology will run reliably on a finite workstation or server. Containerlab explicitly recommends installing KSM tooling on Linux and enabling it to save memory for vrnetlab-based labs.

This matters because VM-based labs are fundamentally different from pure container-native labs. A lab built only from lightweight containerized NOSes is usually much easier on RAM than a lab that launches multiple full virtual machines inside containers. Containerlab’s **vrnetlab** integration exists specifically to let you run VM-based routers inside a container-based topology, but that convenience comes with a cost: VM-based nodes are much heavier, and they benefit significantly from host-level memory optimization.

In practice, enabling KSM can be the difference between:

- A large lab starting cleanly
- A large lab thrashing the host
- Nodes booting slowly or unreliably
- The host running out of memory sooner than expected

That is why this is more than a “nice-to-have” tweak for VM-heavy environments. For some users, especially those running multiple similar VM routers, it may be the difference between a lab that is realistically usable and one that is too memory-hungry to be practical. Containerlab’s own guidance is clear that this optimization is intended for exactly that situation: labs with repeated VM types where deduplication can materially reduce RAM usage.

### When You Should Care About This

You should strongly consider enabling KSM if:

- You are running **vrnetlab-based nodes**
- Your lab includes **multiple instances of the same VM image**
- You are building **larger service provider or multi-vendor labs**
- Your host has limited RAM relative to the size of the topology

You will care much less about this if you are only running small, container-native labs with lightweight node types. In other words, this is most relevant when your topology includes VM-packaged NOSes rather than only native container images. Containerlab describes `vrnetlab` precisely as the mechanism that packages a regular VM inside a container so it can be used as part of a Containerlab topology. 

### Recommended Linux Setup

On Debian or Ubuntu, Containerlab provides a simple example for enabling KSM support:

```bash
sudo apt-get update -y
sudo apt-get install -y ksmtuned
sudo systemctl status ksm.service
sudo systemctl restart ksm.service
echo 1 | sudo tee /sys/kernel/mm/ksm/run
grep . /sys/kernel/mm/ksm/*
```
---

## Install Docker or a Compatible Runtime

Once your machine can run containers, the next layer is the **container runtime**.

These labs rely on Containerlab, and Containerlab in turn relies on a runtime that can actually execute containers. The most common choice is **Docker Engine**, which Docker documents as the engine used to build and run containers. In this project, Docker is the layer that runs the lab nodes, while Containerlab is the layer that assembles those nodes into a connected network topology. ([[Docker Documentation](https://docs.docker.com/engine/install/)][1])

That distinction matters because many early problems are not really “Containerlab problems.” They are runtime problems. If Docker is not installed, not running, or not usable by your user account, Containerlab cannot successfully deploy the lab.

### Linux

On Linux, the standard path is to install Docker Engine using Docker’s official installation guide for your distribution. After installation, Docker also documents a set of post-install steps, including how to manage Docker as a non-root user and how to configure Docker to start on boot. Those post-install steps are especially important because they affect whether you can run normal Docker and Containerlab commands cleanly without falling back to awkward privilege workarounds. ([[Docker Documentation](https://docs.docker.com/engine/install/)][1])

Once Docker is installed, a basic sanity check should confirm that:

* The Docker service is running
* Your user can access Docker
* Simple container operations work normally

If those basics are broken, stop there and fix them before moving on. Containerlab depends on this layer being healthy.

### macOS

On macOS, you still need a Docker-compatible runtime, but the implementation differs because macOS does not run Linux containers natively in the same way Linux does. The practical result is the same: you need a supported local runtime that can run containers and expose the expected Docker behavior to tools that depend on it. Docker Desktop is one path, and Docker’s installation documentation covers the broader installation ecosystem.

### OrbStack on Mac

For many Mac users, **OrbStack** is an especially attractive option. OrbStack provides Docker compatibility on macOS and documents support for Docker containers, images, volumes, and container networking, which makes it a very good fit for running Containerlab-based projects locally. Its quick-start documentation is also designed to get users productive quickly, which is valuable if you want to avoid unnecessary setup friction. ([[docs.orbstack.dev](https://docs.orbstack.dev/docker/)][2])

If you are using a Mac and want a lightweight, fast local experience, OrbStack is a very practical choice.

### Post-install checks

Before you install Containerlab, make sure your runtime passes a basic reality test:

* It starts cleanly
* It can list images and containers
* It can run a simple test container
* It does not require fragile manual workarounds just to function

A stable runtime is the foundation of everything else that follows.

---

## Install Containerlab

With the runtime in place, the next layer is **Containerlab** itself.

Containerlab is the orchestration layer for these labs. It is the tool that takes a topology definition and turns it into a running network environment by deploying nodes and wiring links according to the declared design. The official installation documentation provides the supported installation methods and the expected command-line interface for managing labs. ([[containerlab.dev](https://containerlab.dev/install/)][3])

What matters most at this stage is not only installing it, but verifying that it is actually usable in your environment.

A clean Containerlab setup should allow you to:

* Invoke the CLI successfully
* Confirm the binary is installed correctly
* Run basic help or version checks
* Proceed into deployment workflows without runtime-level failures

This is your second major sanity check after Docker. If the CLI is missing, broken, or not on your path, it is better to discover that now than while troubleshooting a failed topology later.

For a new user, the right pattern is:

1. Install Containerlab from the official guide
2. Verify the CLI responds correctly
3. Only then move on to lab-specific preparation

That sequence keeps troubleshooting small and contained.

---

## Python Setup for Automation

The labs can be deployed without the Python automation framework, but if you want to use the project as intended, Python matters.

The repository includes a dedicated automation package called **`netlab-automation`** (which will be revamped soon), and its project metadata defines it as a “gNMI-first containerlab validation and drift toolkit.” That package requires **Python 3.10 or newer**, and it exposes a CLI command named `netlab`. The package metadata also defines an optional `test` dependency set and the script entry point used to launch the CLI.

That means your Python setup needs to be modern enough to support the package cleanly.

The safest approach is to create a **virtual environment** inside the `automation/` directory and install the package there. In practical terms, that gives you isolation from the rest of your system Python and helps avoid dependency conflicts between this project and unrelated Python tools. The standard workflow in this project is to install the package in editable mode with test extras:

`pip install -e .[test]`

That installation model is especially useful during active development because it keeps the package linked to the working tree while still installing its dependencies. The project’s own metadata explicitly supports that workflow through the package definition and optional test dependencies.

Once Python is set up correctly, you should be able to run the `netlab` CLI from the virtual environment and use commands such as validation, baseline creation, and drift comparison through the project’s automation layer.

A good rule here is simple: if you plan to use validation or drift workflows, treat Python setup as part of the base installation, not as an optional afterthought.

**Notice:** Please avoid investing too much time in `netlab`, as the current automation framework will be revamped and replaced by a broader, more complete solution.

---

## Preparing Images

With the runtime, Containerlab, and Python in place, the next major step is to prepare the images the labs require.

This is one of the most common stumbling points for new users, because the topology can exist in the repository while the actual node images do not. The project is intentionally designed that way: it provides the topology definitions, binds, and supporting files, but it does not act as a source of proprietary vendor images.

### Local image availability

For a lab to deploy successfully, the required images must be available to your local runtime and match the names expected by the topology. If the image the topology references is missing or unavailable, the relevant nodes cannot be instantiated, which means the lab will not come up correctly. Even when the topology and configs are valid, missing images still stop the deployment at the foundation layer. This is why image preparation belongs in the environment setup, not as an afterthought after deployment.

### cEOS notes

The current Arista-based labs are a good example of how image expectations work. In the single-DC `ceos-4s4l` topology, the Arista node kind is defined with the image tag **`ceos:4.35.1F`**, while the Linux helper hosts use the public image **`ghcr.io/hellt/network-multitool`**. The lab’s own documentation also makes it clear that Arista images are not provided and that you must bring your own cEOS image. ([[cEOS 4S4L Lab](https://raw.githubusercontent.com/leofurtadonyc/containerlab/main/ceos-4s4l/ceos-4s4l.clab.yml)][4])

That means two things in practice:

* Some helper components may be based on public images that can be pulled normally
* Vendor NOS images are often expected to exist locally under a specific tag

If the vendor image is not present under the expected name, the topology definition and the actual runtime state will not match.

### Vendor images for future labs

As the repository grows to include more architectures and vendors, the same principle continues to apply. The topology may define the intended node kinds and image names, but you remain responsible for obtaining and preparing the images you are allowed to use. This matters even more in a multi-vendor repo because different platforms may have different import processes, naming conventions, and access restrictions.

### Image naming expectations

Image names are not just cosmetic. They are part of the contract between the topology file and your local runtime. If a topology expects a specific image tag, you should make sure the local image matches that expectation rather than assuming Containerlab will magically infer your preferred naming scheme. The cEOS example in this project illustrates that principle: the lab expects `ceos:4.35.1F`, not just “some Arista image.” ([[cEOS 4S4L Lab](https://raw.githubusercontent.com/leofurtadonyc/containerlab/main/ceos-4s4l/ceos-4s4l.clab.yml)][4])

### What happens if an image is missing

If a required image is missing, inaccessible, or incorrectly named, deployment will fail at the node-instantiation stage for the affected nodes. In practice, that means the lab never reaches a healthy running state, regardless of how good the configs or validation logic may be. The fix is rarely “edit random configs until it works.” The fix is usually to prepare the runtime correctly and make sure the expected image contract is satisfied first.

This is why image readiness should always be confirmed before your first real deployment.

---

## Licensing and Vendor Boundaries

The last major setup concept is not a technical command. It is a boundary of ownership and responsibility.

This project distributes the **lab framework** around the environments: topology definitions, configuration files, documentation, and automation logic. It does **not** distribute proprietary vendor software, licensed network operating system images, or the commercial rights to use them. The repository’s project-level guidance is explicit that lab images, vendor software, and licenses are not provided and that users must supply what is required themselves. ([[GitHub README.md](https://raw.githubusercontent.com/leofurtadonyc/containerlab/main/README.md)][5])

That means you are responsible for three things:

* Obtaining any required images through legitimate channels
* Bringing any licenses that are required for your intended use
* Complying with the licensing terms and distribution limits imposed by the relevant vendor or third party

This is not just a legal footnote. It affects the practical way you work with the project. It determines whether you can run a given lab, how you prepare your machine, and what material you can or cannot redistribute when collaborating with others.

A healthy way to think about this repository is:

* The project gives you the **lab design**
* The vendors control access to their **software**
* You are responsible for making sure your use of that software is valid

Once that boundary is clear, the rest of the setup process becomes much easier to reason about.

---

## Reaching “Environment Ready”

You can consider your environment ready when all of the following are true:

1. Your machine can comfortably support the lab you plan to run.
2. Your container runtime is healthy and usable.
3. Containerlab is installed and responds normally.
4. The required images exist and match the topology’s expectations.
5. Python is prepared if you plan to use validation and drift tooling.
6. You understand the licensing boundary for any vendor software involved.

At that point, you are no longer “setting up tools.” You are ready to start working with the project itself.

The best next step after this page is **Quick Start**, which moves you from preparation to your first real deployment and your first clean validation cycle.

[1]: https://docs.docker.com/engine/install/ "Install | Docker Docs"
[2]: https://docs.orbstack.dev/docker/ "Docker containers · OrbStack Docs"
[3]: https://containerlab.dev/install/ "Installation - containerlab"
[4]: https://raw.githubusercontent.com/leofurtadonyc/containerlab/main/ceos-4s4l/ceos-4s4l.clab.yml "cEOS 4S4L Lab"
[5]: https://raw.githubusercontent.com/leofurtadonyc/containerlab/main/README.md "GitHub README.md"