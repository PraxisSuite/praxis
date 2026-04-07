# Praxis

> *"The philosopher Aristotle held that there were three basic activities of humans:*
> *theoria (thinking), poiesis (making), and praxis (doing)."*

**The goal of Praxis is simple: a homelab should not be a second job.**

Less time fighting system builds. Less time keeping track of what you have. More time dreaming up the next great idea.

Praxis is an open source suite of three tools that form a natural ecosystem for homelab infrastructure management — built around provisioning, moving, and documenting the systems you run. Each tool can stand on its own, but together they close the loop: build it, carry it, know it.

---

## The Problem

A homelab grows. What starts as one or two machines becomes a cluster of VMs, containers, NAS boxes, switches, and services — each configured just-so, each a product of hours of work you no longer remember in detail. Rebuilding a system means starting from scratch. Documenting what you have means carving out time you don't have. Deploying the same stack again means doing everything manually, again.

These are not interesting problems. They are friction. Praxis exists to remove them.

---

## The Suite

The three tools in the Praxis suite take their names from Aristotle's three fundamental human activities. They are designed to work independently or as a complete infrastructure management loop.

---

### ⚙️ [Poiesis](https://github.com/PraxisSuite/Poiesis) — *the maker*
> *From the Greek: the act of making, bringing something into being.*
> *Pronounced: poy-EE-sis*

A command-line wizard for provisioning, configuring, and onboarding LXC containers and QEMU virtual machines in a Proxmox VE homelab cluster. Handles the full lifecycle — from resource creation through post-deployment configuration, DNS registration, Ansible inventory registration, TTL-based auto-expiry, and batch cleanup — all from a single guided session or a pre-built deployment file. Companion decommission scripts reverse the process cleanly.

**Start here if:** You want to stop building VMs and containers by hand. Start here if you want consistency in every host you build — the same way, every time, without exception. Repeatability at scale is the foundation of a lab that works for you instead of against you.

---

### 🚢 [Poreia](https://github.com/PraxisSuite/Poreia) — *the carrier*
> *From the Greek: journey, passage, the act of carrying forward.*
> *Pronounced: por-EE-ah*

A dual-pane terminal file manager built for homelabs and sysadmins. Works natively over SSH/SFTP between any two hosts, treats archives as virtual filesystems you can browse and build into, and integrates tightly with Poiesis for building and delivering deployment archives onto freshly provisioned infrastructure.

Poreia stands on the shoulders of **Midnight Commander** (`mc`), written by **Miguel de Icaza** in 1994 and still going strong. `mc` defined what a terminal file manager should be: two panes, F-key operations, and zero ceremony between you and your files. Poreia is not a fork — it is a spiritual successor, built from scratch in Python with Textual, carrying that philosophy forward into a world of SSH-native homelabs and deployment automation. Thank you, Miguel.

**Start here if:** You spend too much time moving configs between hosts, or want to build repeatable deployment packages for Poiesis. Start here if the gap between "it works on this server" and "it works on every server" is where your time goes to die.

---

### 🔭 [Theoria](https://github.com/PraxisSuite/Theoria) — *the observer*
> *From the Greek: observation, contemplation, seeing clearly.*
> *Pronounced: theh-OH-ree-ah*

A comprehensive infrastructure documentation system that automatically discovers and documents servers, VMs, containers, and services across multiple platforms. Features intelligent network scanning, multi-platform authentication, detailed connection failure analysis, automatic service discovery, CVE vulnerability scanning, and MediaWiki integration with a flexible Jinja2 template system. Supports Windows, Linux, macOS, NAS systems, Proxmox, Docker, Kubernetes, F5 BIG-IP, and more.

**Start here if:** You've lost track of what's running in your lab, or your documentation is permanently out of date. Start here if every unplanned outage or lab issue ends the same way — with you spending as much time remembering what you built and where it runs as you do actually fixing the problem.

---

## The Loop

The tools were built independently to solve real problems, but they complement each other naturally:

```
                    ┌─────────────────────────────────┐
                    │                                 │
          Poreia carries configs between hosts        │
          and builds repeatable deployment packages   │
                    │                                 │
                    ▼                                 │
          Poiesis provisions infrastructure           │
          and deploys those packages onto             │
          freshly created VMs and containers          │
                    │                                 │
                    ▼                                 │
          Theoria scans, discovers, and documents     │
          everything that exists in your lab          │
                    │                                 │
                    └─────────────────────────────────┘
                         repeat, indefinitely.
```

Build more. Document automatically. Deploy repeatably. Spend your time on ideas, not infrastructure.

---

## Getting Started

Each tool is independent — start with whichever solves your most immediate problem:

| If you want to... | Start with... |
|---|---|
| Stop building VMs and containers by hand | [Poiesis](https://github.com/PraxisSuite/Poiesis) |
| Move configs between hosts and build deployment packages | [Poreia](https://github.com/PraxisSuite/Poreia) |
| Automatically document what's running in your lab | [Theoria](https://github.com/PraxisSuite/Theoria) |
| The full ecosystem | Start with Theoria to understand what you have, Poreia to capture and package configs from your best-configured hosts, and Poiesis to deploy them repeatably going forward |

See each tool's repository for installation instructions, prerequisites, and quick start guides.

---

## Platform Support

The Praxis suite currently targets **Proxmox VE** homelabs as its primary provisioning platform, with Theoria supporting a broad range of platforms for documentation and discovery. Expansion to other hypervisors and infrastructure platforms is a natural direction for the project as it matures.

---

## Contributing

Praxis welcomes contributions of all kinds:

- **Feature ideas** — open an issue and describe what you'd like to see
- **Bug reports** — open an issue with as much detail as possible; each tool's README has a bug report template
- **Code** — pull requests are welcome; check the open issues for things already on the list

Contributions go to the individual tool repositories — Poiesis, Poreia, or Theoria — depending on what you're working on. If you're unsure where something belongs, open an issue here and we'll point you in the right direction.

---

## License

The Praxis suite is released under the **Business Source License 1.1 (BSL 1.1)**.

**Personal, homelab, and non-commercial use is explicitly free and unrestricted** under the Additional Use Grant in each tool's LICENSE file.

Commercial use requires a license. For commercial licensing inquiries, open an issue in this repository and apply the `licensing` label.

Each major version carries a Change Date approximately five years from its release, after which that version's license converts automatically to the **GNU General Public License v3.0 (GPL-3.0)**.

Full license terms are in the `LICENSE` file in this repository and in each tool's repository.

---

## Status

All three tools are in **active development** and are currently functional. APIs, configuration formats, and interfaces may change between releases. See each tool's repository for current status, known issues, and planned features.

| Tool | Status |
|---|---|
| [Poiesis](https://github.com/PraxisSuite/Poiesis) | Active Development |
| [Poreia](https://github.com/PraxisSuite/Poreia) | Active Development |
| [Theoria](https://github.com/PraxisSuite/Theoria) | Active Development |
