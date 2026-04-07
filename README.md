# Praxis

> *"The philosopher Aristotle held that there were three basic activities of humans:*
> *theoria (thinking), poiesis (making), and praxis (doing)."*

**Praxis** is an open source suite of homelab management tools built around a simple idea: provisioning, moving, and documenting infrastructure should be as deliberate and coherent as the philosophy behind it.

The suite is named for Aristotle's concept of *praxis* — the active, practical doing that ties thinking and making together. Each tool in the suite takes its name from one of the three fundamental human activities Aristotle described. They are designed to work independently or as a complete infrastructure management loop.

---

## The Suite

### ⚙️ [Poiesis](https://github.com/PraxisSuite/Poiesis) — *the maker*
> *From the Greek: the act of making, bringing something into being.*

A command-line wizard for provisioning, configuring, and onboarding LXC containers and QEMU virtual machines in a Proxmox VE homelab cluster. Handles the full lifecycle from resource creation through post-deployment configuration, DNS registration, Ansible inventory registration, TTL-based auto-expiry, and batch cleanup — all from a single guided session or a pre-built deployment file.

---

### 🚢 [Poreia](https://github.com/PraxisSuite/Poreia) — *the carrier*
> *From the Greek: journey, passage, the act of carrying forward.*

A dual-pane terminal file manager built for homelabs and sysadmins. Works natively over SSH/SFTP between any two hosts, treats archives as virtual filesystems you can browse and build into, and integrates tightly with Poiesis for building and delivering deployment archives onto freshly provisioned Proxmox LXC containers and VMs.

---

### 🔭 [Theoria](https://github.com/PraxisSuite/Theoria) — *the observer*
> *From the Greek: observation, contemplation, seeing clearly.*

A comprehensive infrastructure documentation system that automatically discovers and documents servers, VMs, containers, and services across multiple platforms. Features intelligent network scanning, multi-platform authentication, automatic service discovery, CVE vulnerability scanning, and MediaWiki integration with a flexible Jinja2 template system.

---

## The Loop

```
Poreia carries configs between hosts and builds deployment packages.
     ↓
Poiesis provisions infrastructure and deploys them.
     ↓
Theoria discovers and documents everything that exists.
     ↓
repeat.
```

---

## Status

All three tools are in **active development** and are currently functional. APIs, configuration formats, and interfaces may change between releases. See each tool's repository for current status, known issues, and roadmap.

---

## Who Is This For?

Praxis is built for:

- **Homelabbers** running Proxmox who want a guided, repeatable provisioning workflow
- **Sysadmins** managing mixed infrastructure who need SSH-native file operations and automatic documentation
- **Self-hosters** who want their infrastructure documented without doing it by hand

---

## License

The Praxis suite is released under the **Business Source License 1.1 (BSL 1.1)**.

**Personal, homelab, and non-commercial use is explicitly free and unrestricted.**

Commercial use requires a license. For commercial licensing inquiries, open an issue in the relevant repository and apply the `licensing` label. We will respond promptly.

Each major version carries a Change Date approximately five years from its release, after which that version's license converts automatically to the GNU General Public License v3.0 (GPL-3.0).

See the `LICENSE` file in each repository for full terms.

