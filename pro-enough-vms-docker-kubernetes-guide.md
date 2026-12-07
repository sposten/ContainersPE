# The "Pro Enough" Guide to VMs, Docker & Kubernetes

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or a new engineer, you've probably noticed that almost nobody runs software "straight on the computer" anymore. Your class project runs in a VM, your internship's API ships as a Docker image, and the company's whole product lives on a Kubernetes cluster that someone describes, in a meeting, with a lot of hand-waving about "pods."

This guide is the decoder ring. It covers the three big layers of modern infrastructure, **virtual machines**, **containers** and **container orchestration**, and shows you how they stack on top of each other instead of competing. You'll learn what each one really is under the hood, how to drive the tools engineers use every day, and how to tell which one a problem actually needs.

You don't need to become a platform engineer or memorize every Kubernetes field. You need to be **Pro Enough**: able to spin up a VM without fear, write a Dockerfile you're not embarrassed by, read a Kubernetes manifest and know what it will do, and calmly debug a pod that refuses to start. That level of comfort will carry you through most of your first few years, and it's the foundation everything fancier is built on.

The guide has six parts. **Part 1** explains why isolation and packaging matter and where these ideas came from. **Parts 2, 3 and 4** are the three big toolboxes: VMs, Docker and Kubernetes. **Part 5** is a hands-on project: one small web app with a database that you'll move from a VM, into a Docker image, into Docker Compose, and finally onto a local Kubernetes cluster, complete with a rolling update and a rollback. **Part 6** is about running things for real, and ends with a "Something broke, now what?" playbook. The appendices hold a cheat sheet, a glossary of every term in the guide, and a list of where to learn more.

*Last updated: December 2026. Tool versions, Kubernetes APIs and desktop app licensing change every few months, so double-check anything that looks dated against the official docs.*

---

## Part 1: Foundations — Why Isolation and Packaging Matter

### 1. "It Works on My Machine": The Problem All of This Solves

Every tool in this guide exists to fix one of two headaches. Once you can name them, VMs, Docker and Kubernetes stop feeling like a random pile of buzzwords and start feeling like obvious answers.

#### Headache 1: Isolation
Picture a single server running three apps. App A needs Python 3.10, App B needs Python 3.13, and App C has a memory leak that slowly eats all the RAM. Upgrade Python for B and you break A. When C leaks, A and B crash with it. If C gets hacked, the attacker can read A's and B's files too.

**Isolation** means giving each workload its own walls: its own files, its own view of the network, its own slice of CPU and memory, and ideally no way to see or touch its neighbors. A noisy neighbor stays noisy in its own room.

#### Headache 2: Packaging
Now picture shipping your app to a teammate, a test server and production. Each machine has a slightly different OS version, a slightly different set of libraries, and an environment variable someone set by hand in 2023 and forgot about. The app runs on your laptop and crashes everywhere else. That's the famous *"works on my machine"* problem.

**Packaging** means bundling the app *with* everything it needs, so the thing you tested is exactly the thing that runs. Not "the same source code," but the same bytes.

#### How the Three Layers Answer Them

| Layer | What It Isolates | What It Packages | Typical Size | Starts In |
| :--- | :--- | :--- | :--- | :--- |
| **Virtual machine** | A whole computer, including its own kernel | A full disk image (OS + apps) | Gigabytes | Seconds to a minute |
| **Container** | A process tree that shares the host kernel | The app plus its libraries, no kernel | Megabytes to a few hundred MB | Under a second |
| **Kubernetes** | Doesn't add isolation itself; it *manages* containers across many machines | Your desired state, as YAML | Kilobytes of config | N/A (it's a manager) |

The key idea: these are **layers, not rivals.** In a typical cloud setup, Kubernetes schedules containers onto nodes, and each node is a virtual machine running on a physical server you'll never see. Learning all three is learning one stack from the bottom up.

> **Try It Yourself (2 mins):** Write down every piece of software your current project needs to run: language version, database, OS packages, environment variables, config files. That list is exactly what VMs and containers exist to capture. Keep it handy; by Part 5 you'll turn a list just like it into a Dockerfile.

---

### 2. The 90-Second History Lesson

None of this was invented by a startup in 2013. The ideas are more than fifty years old; what changed was how easy they got.

```mermaid
flowchart LR
    A["1960s-70s: IBM mainframe VMs (CP-67, VM/370)"] --> B["1979: chroot in Unix"]
    B --> C["1999: VMware on x86"]
    C --> D["2000-05: FreeBSD jails, Solaris Zones"]
    D --> E["2003: Xen; 2005-06: VT-x and AMD-V"]
    E --> F["2007-08: KVM, cgroups, LXC"]
    F --> G["2013: Docker"]
    G --> H["2014: Kubernetes (from Borg)"]
    H --> I["2015+: OCI standards, CNCF"]
```

1. **1960s–70s — Mainframes invent the VM.** IBM's CP-67 and **VM/370** let one expensive mainframe act like many smaller machines, each with its own OS. In 1974, Popek and Goldberg wrote down the rules a CPU must follow to be cleanly virtualizable.
2. **1979 — `chroot`.** Unix gained a call that changes what a process sees as `/`: a flimsy wall, but the ancestor of every container filesystem.
3. **1999 — VMware tames x86.** PC chips weren't designed for virtualization, so VMware used clever binary translation, and companies consolidated dozens of idle servers onto a few.
4. **2000–2005 — Jails and Zones.** FreeBSD **jails** and Solaris **Zones** partitioned one kernel into isolated systems: containers in everything but name.
5. **2003–2008 — The building blocks.** **Xen** (2003) powered the early public cloud. Intel **VT-x** and **AMD-V** (2005–06) put virtualization in hardware. **KVM** made Linux a hypervisor (2007), Google engineers contributed **cgroups**, and **LXC** (2008) combined them with namespaces into usable Linux containers.
6. **2013 — Docker.** Solomon Hykes demoed Docker at PyCon. The kernel features already existed; Docker's genius was the *experience*: a simple `Dockerfile`, shareable layered images, and `docker run` that just worked.
7. **2014 — Kubernetes.** Google had run its internal cluster manager, **Borg**, for about a decade. Kubernetes (Greek for "helmsman," hence the ship's-wheel logo) rebuilt those lessons in the open, reached 1.0 in 2015, and became the first project of the **Cloud Native Computing Foundation (CNCF)**.
8. **2015 onward — Standards win.** The **Open Container Initiative (OCI)** standardized images and runtimes, so a Docker-built image runs under Podman, containerd or Kubernetes. That's why this guide can teach all of these tools at once.

> [!NOTE]
> **Why "K8s"?** It's a numeronym: K, then 8 letters ("ubernete"), then s. Same trick as "i18n" for internationalization. You'll see both spellings everywhere.

---

### 3. The Mental Model (and Setting Up Your Lab)

Before diving into any one tool, lock in a picture you can come back to whenever something is confusing.

#### Houses, Apartments and the Harbor Master
- **A VM is a house.** It has its own foundation, plumbing and wiring (its own kernel and virtual hardware). Very private, very sturdy, and expensive to build.
- **A container is an apartment.** Every apartment shares the building's foundation and plumbing (the host's Linux kernel) but has its own locked door, its own furniture and its own utility meter (namespaces and cgroups). Cheap and fast to move into.
- **Kubernetes is the harbor master** at a port full of shipping containers. You don't tell it *which* crane to use; you hand it a manifest ("keep three of these running, reachable on port 80") and it keeps that true, even when ships sink.

```mermaid
flowchart TB
    subgraph K8s["Kubernetes: decides where containers run"]
        direction LR
        subgraph Node1["Node 1 (often a VM)"]
            C1["Container"]
            C2["Container"]
        end
        subgraph Node2["Node 2 (often a VM)"]
            C3["Container"]
            C4["Container"]
        end
    end
    Node1 --> HW["Hypervisor on physical servers"]
    Node2 --> HW
```

#### What Shares What
The single most useful question to ask about any isolation tool is **"what is shared?"**

| | Shares the CPU and RAM | Shares the kernel | Shares the filesystem | Shares the network stack |
| :--- | :--- | :--- | :--- | :--- |
| Two processes on one OS | Yes | Yes | Yes | Yes |
| Two containers on one host | Yes (with limits) | **Yes** | No (each has its own) | No (by default) |
| Two VMs on one host | Yes (with limits) | **No** | No | No |
| Two physical servers | No | No | No | No |

That "shares the kernel" column explains most of the trade-offs you'll hear about. Containers are lighter because they skip the kernel; VMs are stronger walls because they don't share it. It also explains why a Linux container needs a Linux kernel: on macOS and Windows, Docker quietly runs a small Linux VM to host your containers.

#### Setting Up Your Lab
You don't need a cluster or a cloud account to follow this guide. A laptop with 16 GB of RAM is comfortable; 8 GB works if you run one thing at a time.

| Your Machine | VMs | Containers | Local Kubernetes |
| :--- | :--- | :--- | :--- |
| **Linux** | KVM + virt-manager (built in) | Docker Engine or Podman | kind, k3d or minikube |
| **Windows 11** | Hyper-V (Pro and up) or VirtualBox | Docker Desktop or Podman Desktop on WSL2 | kind, or Docker Desktop's built-in Kubernetes |
| **macOS (Apple Silicon)** | UTM or Parallels | Docker Desktop, OrbStack, Colima or Podman | kind, k3d, or OrbStack's built-in Kubernetes |

Then install the command-line tools you'll use in Parts 4 and 5. On macOS or Linux with Homebrew:

```bash
brew install kubectl kind helm         # Kubernetes CLI, local clusters, package manager
kubectl version --client               # Prints the client version if it worked
kind version
```

On Windows, `winget install Kubernetes.kubectl Kubernetes.kind Helm.Helm` does the same. Every Linux distro also has these in its package manager or as single-file downloads from the projects' release pages.

> **Try It Yourself (5 mins):** Install your container tool and check it end to end:
> ```bash
> docker run --rm hello-world     # Pulls a tiny image, runs it, deletes the container
> docker info | head -20          # Shows the engine, storage driver and OS it runs on
> ```
> On a Mac or Windows machine, look for the `Operating System` line in `docker info`. It names a Linux system, even though you're not running Linux. That's the hidden VM.

---

## Part 2: Virtual Machines — A Whole Computer in a File

Virtual machines are the oldest and sturdiest layer of the stack. Even if you plan to live in containers, you'll meet VMs constantly: your cloud servers are VMs, your Kubernetes nodes are usually VMs, and the safest place to try something risky is still a VM you can throw away.

### 4. How Hardware Virtualization Works

#### The Big Idea
A **hypervisor** (also called a *virtual machine monitor*) is software that carves one physical computer into several virtual ones. Each **guest** gets virtual CPUs, virtual RAM, a virtual disk and a virtual network card, and boots its own operating system as if it owned the hardware. The machine doing the hosting is the **host**.

The tricky part is the CPU. An operating system expects to run in the processor's most privileged mode, where it can talk to hardware and manage memory. If every guest did that for real, they'd trample each other. Early x86 hypervisors had to rewrite guest code on the fly to work around this.

#### VT-x and AMD-V: Hardware to the Rescue
Around 2005–2006, Intel added **VT-x** and AMD added **AMD-V** (sometimes shown as "SVM" in firmware menus). These extensions give the CPU a special mode for guests: the guest kernel runs at full speed on the real processor, and only sensitive operations "trap" out to the hypervisor. Later additions (Intel **EPT**, AMD **NPT**) did the same for memory address translation, which removed one of the biggest remaining slowdowns. ARM chips, including Apple Silicon, have their own equivalent built into the architecture.

The result: for most workloads, a VM runs at close to native speed. The overhead you *do* notice usually comes from virtual disks and networks, which is why hypervisors use **paravirtualized** drivers like **virtio**: drivers that know they're in a VM and cooperate with the host instead of pretending to be a real 1990s network card.

Check whether your machine has the feature switched on:

```bash
# Linux: a non-zero count means VT-x (vmx) or AMD-V (svm) is present
grep -Ec '(vmx|svm)' /proc/cpuinfo
lsmod | grep kvm                     # kvm_intel or kvm_amd loaded = ready to go

# Windows (PowerShell): look for "Virtualization Enabled In Firmware: Yes"
systeminfo | findstr /i "Virtualization"
```

If the answer is no, reboot into your BIOS/UEFI settings and enable "Intel Virtualization Technology," "VT-x," "SVM Mode" or "AMD-V." It's often off by default on desktop motherboards.

#### Type 1 vs. Type 2 Hypervisors

```mermaid
flowchart TB
    subgraph T1["Type 1: bare metal"]
        direction TB
        G1["Guest VMs"] --> H1["Hypervisor (ESXi, Proxmox VE, Hyper-V)"] --> HW1["Physical hardware"]
    end
    subgraph T2["Type 2: hosted"]
        direction TB
        G2["Guest VMs"] --> H2["Hypervisor app (VirtualBox, UTM)"] --> OS2["Your normal OS"] --> HW2["Physical hardware"]
    end
```

- **Type 1 (bare metal):** The hypervisor *is* the operating system on the machine. VMware ESXi, Proxmox VE, Microsoft Hyper-V and Xen live here. This is what data centers and home-lab servers run.
- **Type 2 (hosted):** The hypervisor is an app running on your normal desktop OS. VirtualBox, VMware Workstation and Fusion, Parallels and UTM live here. This is what you use on a laptop.

The line is blurrier than textbooks admit. **KVM** is a kernel module that turns all of Linux into a type 1 hypervisor while you keep using it as a desktop, and when you enable Hyper-V, Windows itself quietly moves into a VM on top of it. Don't lose sleep over the labels; the useful question is "what's underneath my guest, and how thick is it?"

> **Try It Yourself (2 mins):** Run the check above for your machine. On a Mac with Apple Silicon, run `sysctl kern.hv_support` instead; `1` means the hypervisor framework is available.

---

### 5. KVM, QEMU and libvirt: Linux's Built-In VM Stack

#### Three Pieces, One Job
On Linux, "making a VM" usually means three cooperating projects:

| Piece | Role | Analogy |
| :--- | :--- | :--- |
| **KVM** (Kernel-based Virtual Machine) | Kernel module that uses VT-x/AMD-V to run guest CPUs at native speed | The engine |
| **QEMU** | User-space program that builds the rest of the virtual computer: disks, network cards, display, firmware | The car body and dashboard |
| **libvirt** | A management layer and API: defines VMs, networks and storage pools, starts and stops them | The fleet manager's clipboard |

On top of libvirt sit friendly tools: **virt-manager** (a desktop GUI), **virsh** (the command line), **virt-install** (create VMs from a script) and **Cockpit** (a web UI). Much of the public cloud runs on this same KVM stack.

QEMU also has a party trick: without KVM, it can *emulate* a completely different CPU, so you can boot an ARM or RISC-V system on an x86 laptop. It's slow, because every instruction is translated, but it's faithful.

#### Installing and Creating a VM

```bash
# Ubuntu / Debian
sudo apt install qemu-kvm libvirt-daemon-system virtinst virt-manager
sudo usermod -aG libvirt "$USER"       # Log out and back in afterward

# Fedora
sudo dnf install @virtualization
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt "$USER"       # Log out and back in afterward
```

By default, `virsh` and `virt-install` connect to a per-user `qemu:///session` daemon (which lacks the `default` NAT network and won't show VMs created in `virt-manager`), while `virt-manager` uses the system daemon (`qemu:///system`). Point the CLI at the system daemon (add this line to `~/.bashrc` to make it permanent), then create a VM from an installer ISO:

```bash
export LIBVIRT_DEFAULT_URI="qemu:///system"

virt-install \
  --name lab1 \
  --memory 4096 --vcpus 2 \
  --disk size=20 \
  --cdrom ~/Downloads/ubuntu-24.04-live-server-amd64.iso \
  --osinfo ubuntu24.04 \
  --network network=default
```

That opens a console where you click through the OS installer. Run `virt-install --osinfo list` to see the names your system knows about. If you'd rather point and click, open **virt-manager**, press "Create a new virtual machine," and answer the same questions.

#### Everyday `virsh`

```bash
virsh list --all              # Every VM, running or not
virsh start lab1              # Power on
virsh shutdown lab1           # Polite ACPI shutdown (like pressing the power button)
virsh destroy lab1            # Pull the plug (doesn't delete anything, despite the name)
virsh dominfo lab1            # CPUs, memory, state
virsh domifaddr lab1          # The VM's IP address on the virtual network
virsh undefine lab1 --remove-all-storage   # Actually delete it, disk and all
```

> [!CAUTION]
> **`virsh destroy` is harmless; `virsh undefine --remove-all-storage` is not.** The scary-sounding one just forces power off. The polite-sounding one deletes your VM's disk forever.

> **Try It Yourself (15 mins):** On a Linux machine, install the packages above, open virt-manager and create a VM from any small Linux ISO. Then run `virsh list --all` and `virsh domifaddr` to see it from the terminal. Keep it around for the snapshot exercise in Section 9.

---

### 6. Desktop Hypervisors: VirtualBox, VMware, Hyper-V and WSL2

Linux has KVM built in. On Windows and macOS you pick a hypervisor app, and the choice mostly comes down to your OS, your budget and what else is fighting for the hardware.

| Tool | Runs On | Cost | Best For | Watch Out For |
| :--- | :--- | :--- | :--- | :--- |
| **VirtualBox** (Oracle) | Windows, Linux, macOS (Intel and Apple Silicon) | Free, open source; the optional Extension Pack has a separate license | Classes, cross-platform labs, Vagrant | Slower graphics; can clash with Hyper-V on Windows |
| **VMware Workstation Pro / Fusion Pro** (Broadcom) | Windows, Linux / macOS | Free for personal and commercial use since late 2024 | Polished desktop VMs, snapshots, labs that mirror VMware shops | Downloads require a Broadcom account |
| **Hyper-V** | Windows 11 Pro, Enterprise, Education | Included | Windows-native VMs, servers, WSL2's engine | Not available on Windows Home |
| **Parallels Desktop** | macOS | Paid | The smoothest Windows-on-Mac experience | Subscription pricing |
| **UTM** | macOS (and iPad) | Free, open source | Linux VMs on Apple Silicon, emulating other CPUs | Fewer bells and whistles (Section 7) |

#### Hyper-V in Two Commands
Hyper-V is a type 1 hypervisor that Windows can switch on:

```powershell
# PowerShell as Administrator, then reboot
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Open **Hyper-V Manager** and use **Quick Create** for a ready-made Ubuntu or Windows dev VM. The PowerShell module (`Get-VM`, `Start-VM`, `Checkpoint-VM`) scripts everything.

#### WSL2: A VM You Barely Notice
The **Windows Subsystem for Linux 2** runs a real Linux kernel inside a lightweight, managed utility VM. You get a Linux shell in seconds, your Windows drives under `/mnt/c`, and integration with VS Code and Docker Desktop. It even works on Windows Home, because it uses the lighter "Virtual Machine Platform" feature rather than full Hyper-V. Microsoft also open-sourced most of WSL in 2025.

```powershell
wsl --install                 # First time: installs WSL2 and Ubuntu
wsl -l -v                     # List distros and confirm VERSION is 2
wsl --shutdown                # Stop the VM (frees its RAM)
```

Cap its appetite with a `%UserProfile%\.wslconfig` file; by default WSL2 can grow to use a large share of your RAM:

```ini
[wsl2]
memory=8GB
processors=4
```

#### The "Two Hypervisors Fighting" Problem
When Hyper-V, WSL2 or virtualization-based security is on, Hyper-V owns VT-x and other hypervisors must run on top of it. Modern VirtualBox and VMware cope, but often more slowly. If a VM is mysteriously slow on Windows, suspect this first.

> **Try It Yourself (10 mins):** On Windows, run `wsl --install` (or `wsl -l -v` if you already have it), then inside Ubuntu run `uname -r`. That kernel version string, often with "microsoft" in it, is the Linux kernel running in WSL2's VM.

---

### 7. Apple Silicon: UTM, the Virtualization Framework, and ARM vs. x86 Guests

Macs with M-series chips are wonderful developer machines with one twist: they're **ARM** computers. That changes which VMs run fast.

#### The Rule of Thumb
- **ARM64 guests run at near-native speed.** Ubuntu, Fedora, Debian and Windows 11 all publish ARM64 builds. Use them.
- **x86-64 guests must be emulated** instruction by instruction with QEMU. They work, but they're slow: fine for checking that an old tool installs, painful for daily use.
- **Linux on ARM can still run x86 *programs*.** Apple's Virtualization framework can share a translation layer into Linux VMs, so individual Intel Linux binaries run inside a fast ARM Linux VM. (It used to be part of Rosetta; Apple has said this Linux-VM support continues beyond macOS 27, even as Rosetta for Intel Mac *apps* winds down.)

#### Two Engines Under the Hood
Apple provides **Hypervisor.framework** (low-level CPU virtualization, which QEMU uses on macOS) and **Virtualization.framework** (a higher-level kit for complete Linux and macOS VMs). Docker Desktop, OrbStack, Colima, Apple's `container` tool and Tart all build on the latter.

#### UTM: The Friendly Front End
**UTM** (free from its website or the App Store for a small fee that supports the project) wraps both: choose **Virtualize** for an ARM guest using Apple's frameworks, or **Emulate** for an x86 or other-architecture guest using QEMU.

1. Download an **ARM64** ISO, for example "Ubuntu Server for ARM."
2. In UTM: **Create a New Virtual Machine → Virtualize → Linux**, pick the ISO, give it 4 GB RAM and 2 CPUs.
3. Optionally tick **Use Apple Virtualization** and **Enable Rosetta** to run x86 Linux binaries inside it.
4. Install as normal, then remove the ISO from the virtual CD drive and reboot.

For quick, disposable Linux VMs from the terminal, Canonical's **Multipass** and the **Lima** project are excellent; we'll use Multipass in Part 5.

> [!TIP]
> **Building containers on a Mac?** The same ARM-vs-x86 story applies to Docker images. An image built on your M-series Mac is `linux/arm64` by default; your cloud servers may be `linux/amd64`. Section 17 shows how to build for both at once.

> **Try It Yourself (20 mins):** In UTM, create an ARM64 Ubuntu VM with the "Virtualize" option. Once it boots, run `uname -m`: it prints `aarch64`. If you enabled Rosetta in UTM, follow its documentation to register it, and run an x86-64 Linux binary to see the translation layer in action.

---

### 8. Proxmox VE: The Home Lab Favorite

#### What It Is
**Proxmox Virtual Environment** is a free, open-source, Debian-based type 1 hypervisor with a web interface. You install it on a spare PC or mini-PC instead of a normal OS, and from then on you manage everything from a browser at `https://<server-ip>:8006`. Under the hood it's KVM/QEMU for VMs plus LXC for lightweight system containers, so everything you learned in Section 5 still applies.

Proxmox is the default answer to "what should I run on my home server?" because it gives you, for free, many of the features enterprises pay for: snapshots, scheduled backups, VM templates and clones, software-defined networking, and clustering across multiple machines. It's also a popular landing spot for small businesses that left VMware after Broadcom's 2023 acquisition changed its licensing.

#### A Typical Home Lab Workflow
1. **Install:** Write the Proxmox ISO to a USB stick, boot the spare machine and install. Give it a fixed IP address on your home network.
2. **Upload ISOs:** In the web UI, pick your storage → **ISO Images → Upload** (or "Download from URL").
3. **Create a VM:** **Create VM** → name, ISO, disk (choose **VirtIO SCSI** and the **qcow2** or thin-provisioned format), CPU type `host`, memory, and the `vmbr0` bridge so it gets an address on your LAN.
4. **Make a template:** Install and update a clean Ubuntu VM, add `cloud-init` support, then right-click → **Convert to template**. Every new server is now a 10-second clone.
5. **Back it up:** Configure a scheduled backup job to a second disk or to Proxmox Backup Server.

The command line is there when you want it:

```bash
qm list                      # VMs on this node
qm start 101                 # Start VM with ID 101
qm snapshot 101 before-upgrade
qm rollback 101 before-upgrade
pct list                     # LXC containers
```

> [!NOTE]
> **The subscription nag.** Proxmox sells support subscriptions. Without one you'll see a login reminder; switch to the free "no-subscription" package repository and carry on.

> **Try It Yourself (30 mins, optional):** No spare hardware? You can install Proxmox *inside* a VM if your hypervisor supports nested virtualization (KVM and VMware do). Give the VM 4 GB RAM, open the web UI and create one tiny VM inside it. It's slow, but it's a free tour.

---

### 9. Disk Images and Snapshots

#### A Disk Is Just a File
A VM's hard drive is usually a single file on the host: **qcow2** (QEMU/KVM, Proxmox and UTM; grows as used and supports snapshots), **raw** `.img` (simplest and fastest), **VMDK** (VMware), **VDI** (VirtualBox) or **VHDX** (Hyper-V and WSL2). `qemu-img` is the universal tool for inspecting and converting them:

```bash
qemu-img info disk.qcow2                           # Virtual size vs. actual size on disk
qemu-img create -f qcow2 new.qcow2 20G             # A 20 GB disk that starts almost empty
qemu-img convert -f vmdk -O qcow2 old.vmdk new.qcow2   # Move a VM from VMware to KVM
qemu-img resize disk.qcow2 +10G                    # Grow it (then grow the partition inside)
```

**Thin provisioning** means a "100 GB" disk only uses the space actually written. It's convenient, but it means you can promise more disk than you have. If several VMs fill up at once, the host runs out of space and every VM stalls. Keep an eye on `df -h` on the host.

#### Backing Files: Copy-on-Write for VMs
A qcow2 file can point to a read-only **backing file** and store only its own changes. Ten VMs can share one 3 GB base image and each use a few hundred megabytes. Cloud images, Vagrant boxes and Proxmox linked clones all use this trick, and Docker's image layers (Section 15) are the same idea applied to containers.

```bash
qemu-img create -f qcow2 -b ubuntu-base.qcow2 -F qcow2 lab2.qcow2
```

#### Snapshots: Undo Buttons, Not Backups
A **snapshot** freezes a VM's disk (and optionally its memory) at a point in time so you can roll back:

```bash
virsh snapshot-create-as lab1 clean-install "Fresh OS, nothing else"
virsh snapshot-list lab1
virsh snapshot-revert lab1 clean-install
virsh snapshot-delete lab1 clean-install
```

VirtualBox, VMware, Hyper-V ("checkpoints") and Proxmox all have the same feature in their GUIs.

> [!WARNING]
> **A snapshot is not a backup.** It lives on the same disk as the VM, so if that disk dies, both are gone. Long chains of snapshots also slow the VM down and can balloon in size. Take one before a risky change, then delete it once you're happy. For real backups, copy the VM (or export it) to a different disk or machine.

> **Try It Yourself (5 mins):** Using the VM from Section 5 (or any VM in any hypervisor): take a snapshot, then inside the VM run something destructive like `sudo rm -rf /usr/share/doc`. Revert the snapshot and check that the files are back. That's the confidence a snapshot buys you.

---

### 10. VM Networking: NAT, Bridged and Host-Only

When a VM can't reach the internet, or you can't reach the VM, the cause is almost always its network mode. There are three you need to know.

```mermaid
flowchart LR
    subgraph Host["Your laptop (host)"]
        VNAT["VM in NAT mode"] --> NAT["Virtual router (NAT)"]
        VHO["VM in host-only mode"] --> HO["Private virtual switch"]
        VBR["VM in bridged mode"] --> BR["Bridge to physical NIC"]
    end
    NAT --> LAN["Home or office network"]
    BR --> LAN
    LAN --> NET["Internet"]
```

| Mode | The VM Gets | Can Reach the Internet? | Can Other LAN Machines Reach It? | Use It For |
| :--- | :--- | :--- | :--- | :--- |
| **NAT** (the default) | A private address from the hypervisor, like `192.168.122.x` on libvirt or `10.0.2.15` on VirtualBox | Yes | No (unless you add port forwarding) | Everyday dev VMs |
| **Bridged** | Its own address from your real router, as if it were a new physical machine | Yes | Yes | Servers others need to reach, home labs |
| **Host-only** | An address on a private network shared only with the host (and other VMs) | No | No | Isolated labs, malware analysis, multi-VM test networks |

**NAT** works exactly like your home router (the *Pro Enough Guide to IP Networking* goes deeper): the VM hides behind the host's address. To reach a service inside, add a **port forward**, such as host port 2222 to guest port 22, then `ssh -p 2222 alex@localhost`.

**Bridged** is the easiest way to make a VM a "real" machine on the network, but it often fails on Wi-Fi, because many access points only accept traffic from the one MAC address they associated with. If bridging misbehaves on a laptop, use NAT plus port forwarding instead.

On a libvirt host you can see the default NAT network and the DHCP leases it hands out:

```bash
virsh net-list --all
virsh net-dhcp-leases default
```

> **Try It Yourself (5 mins):** Inside any VM, run `ip addr` and `ip route` and note the address and default gateway. Switch the VM's network to bridged, reboot it and check again: the address should now come from your real router's range.

---

### 11. Cloud VMs: Instances, Images and cloud-init

#### The Same Idea, Rented
When you "launch an instance" on AWS EC2, Google Compute Engine, Azure Virtual Machines, DigitalOcean or Hetzner, you're getting a KVM-style VM on someone else's hardware. The vocabulary is a little different:

| Cloud Term | What It Really Is |
| :--- | :--- |
| **Instance** | A running VM |
| **Instance type / size** (e.g., `t3.small`, `e2-medium`) | A preset combination of vCPUs and RAM |
| **Image** (AWS calls it an **AMI**) | A template disk the VM boots from |
| **Block volume** (EBS, Persistent Disk) | A virtual disk that lives on the network, separate from the VM |
| **Security group / firewall rule** | The cloud's firewall in front of the VM |
| **Key pair** | The SSH public key injected so you can log in |

#### cloud-init: Configuring a VM on First Boot
Cloud images ship mostly blank. On first boot, a program called **cloud-init** reads **user data** you supply and configures the machine: creates users, installs packages, writes files, runs commands. It's built into the official Ubuntu, Debian, Fedora and RHEL cloud images, and it works on your laptop too (Multipass, Proxmox and libvirt all support it).

```yaml
#cloud-config
hostname: web1
users:
  - default                     # Keep the distro user (ubuntu/ec2-user) so multipass exec & EC2 --key-name still work
  - name: alex
    groups: [sudo]
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAFAKEFAKEFAKEFAKE alex@laptop
package_update: true
packages: [nginx, git]
runcmd:
  - systemctl enable --now nginx
```

The first line, `#cloud-config`, is required; without it cloud-init ignores the file. Including `- default` under `users:` keeps the image's built-in user alongside `alex`; without it, cloud-init replaces the default user and breaks `multipass exec` and EC2 `--key-name` logins. Pass the file in when you launch:

```bash
# AWS CLI (placeholder IDs)
aws ec2 run-instances --image-id ami-0123456789abcdef0 --instance-type t3.small \
  --key-name alex-laptop --user-data file://cloud-init.yaml

# Multipass on your own machine
multipass launch --name web1 --cloud-init cloud-init.yaml
```

If something didn't happen, log in and check `cloud-init status --long` and `/var/log/cloud-init-output.log`.

> [!CAUTION]
> **Cloud VMs cost money while they run, and some resources cost money even when stopped** (disks, reserved IP addresses, snapshots). Set a billing alert on day one, and delete experiments when you're done.

> **Try It Yourself (10 mins):** Install Multipass (`brew install --cask multipass`, `sudo snap install multipass`, or the Windows installer), save the YAML above with your own SSH public key, run `multipass launch --name web1 --cloud-init cloud-init.yaml`, then `multipass exec web1 -- curl -sI localhost`. You'll see nginx answer. Clean up with `multipass delete --purge web1`.

---

### 12. VMs as Code: Vagrant and Packer (and When a VM Is Still the Right Answer)

Clicking through installers is fine once. When a whole class or team needs the same VM, you want it described in a file that lives in Git.

#### Vagrant: Reproducible Dev VMs
**Vagrant** (from HashiCorp, now part of IBM) reads a `Vagrantfile` and builds a VM from a pre-made **box** on VirtualBox, VMware, Hyper-V or libvirt.

```ruby
# Vagrantfile
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.hostname = "devbox"
  config.vm.network "forwarded_port", guest: 8000, host: 8000
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update && apt-get install -y python3-venv postgresql
  SHELL
end
```

```bash
vagrant up          # Download the box, create and provision the VM
vagrant ssh         # Log in
vagrant halt        # Shut it down
vagrant destroy -f  # Delete it entirely
```

Your project folder is shared into the VM at `/vagrant`, so you edit on the host and run in the guest. Vagrant has lost ground to containers and dev containers for everyday app work, but it's still common in courses, infrastructure testing and anywhere you need a full OS with systemd.

*(HashiCorp moved Vagrant and Packer to the Business Source License in 2023; typical personal, educational and internal use is still free.)*

#### Packer: Build the Image Once
**Packer** automates building *images*: it boots a temporary VM, runs your provisioning scripts, shuts it down and saves the result as an AMI, a Proxmox template, a Vagrant box or a qcow2 file. You describe the source image and the provisioning steps in an HCL file (the same language as Terraform), then:

```bash
packer init .       # Download the plugins your template needs
packer validate .
packer build .      # Boot, provision, save the image, clean up
```

The idea to take away: **bake slow, boring setup into an image; do fast, per-instance setup with cloud-init.** It's the same split you'll see in Docker between the image and the runtime config.

#### When a VM Is Still the Right Answer
Containers get the hype, but reach for a VM when:
- **You need a different kernel or OS.** Windows apps, BSD, a specific Linux kernel version, kernel modules or drivers.
- **You need strong isolation.** Untrusted code, multi-tenant hosting, malware analysis, security labs. A VM boundary is far harder to escape than a container boundary.
- **The software expects a whole machine.** Legacy apps, things that need systemd and a dozen services, desktop GUIs, appliances shipped as OVA files.
- **You're building the platform.** Kubernetes nodes, CI runners and Docker hosts are themselves usually VMs.
- **You want a sandbox for this guide.** Running Docker and kind inside a Linux VM keeps your laptop pristine.

Increasingly the answer is *both*: **microVMs** such as Firecracker (behind AWS Lambda and Fargate) and Kata Containers give each container its own tiny VM, combining container speed with VM-grade walls.

> **Try It Yourself (10 mins):** If you have VirtualBox installed, save the Vagrantfile above in an empty folder, run `vagrant up`, then `vagrant ssh -c "psql --version"`. Run `vagrant destroy -f` when you're done. Notice that you never opened an installer.

---

## Part 3: Docker — Packaging Apps into Containers

Docker turned a pile of obscure Linux kernel features into the most popular packaging format in software. This part explains what a container *really* is, then walks through the everyday toolbelt: images, Dockerfiles, builds, storage, networking, Compose, registries, alternatives, debugging and security.

### 13. What a Container Really Is

#### Not a Tiny VM
A container is **a normal Linux process with a carefully restricted view of the world.** There's no guest kernel and no virtual hardware. Run `ps` on a Linux host and your container's processes show up right there in the list. What makes them "contained" is four kernel features working together.

```mermaid
flowchart TB
    P["Your app process"] --> NS["Namespaces: what it can SEE"]
    P --> CG["cgroups: how much it can USE"]
    P --> FS["Union filesystem: what files it HAS"]
    P --> SEC["Capabilities, seccomp, LSMs: what it can DO"]
    NS --> K["Shared host Linux kernel"]
    CG --> K
    FS --> K
    SEC --> K
```

#### 1. Namespaces — Private Views
A **namespace** gives a process its own copy of some global resource:

| Namespace | Isolates | Effect Inside the Container |
| :--- | :--- | :--- |
| **PID** | Process IDs | Your app is PID 1 and can't see host processes |
| **NET** | Network stack | Its own interfaces, IP address, ports and routing table |
| **MNT** | Mount points | Its own root filesystem |
| **UTS** | Hostname | Its own hostname |
| **IPC** | Shared memory, message queues | No eavesdropping on other apps' IPC |
| **USER** | User and group IDs | "root" inside can map to an unprivileged user outside |
| **CGROUP**, **TIME** | cgroup tree view, some clocks | Hides the host's details |

#### 2. cgroups — Resource Meters
**Control groups** limit and account for CPU, memory, disk I/O and process counts. When you run `docker run --memory 256m`, Docker writes that number into a cgroup file, and the kernel kills the process if it exceeds it. That's the **OOMKilled** you'll meet in Section 40. Modern distros use **cgroups v2**, a single unified hierarchy.

#### 3. Union Filesystems — Layered Files
An image is a stack of read-only **layers**. When a container starts, the runtime stacks them with **OverlayFS** and adds one thin writable layer on top. Changes go into that top layer (copy-on-write) and disappear when the container is deleted. That's why containers are disposable and why real data belongs in volumes (Section 18).

#### 4. Security Filters
On top of that, the runtime drops most root **capabilities** (fine-grained slices of root power), applies a **seccomp** filter that blocks risky system calls, and may apply an AppArmor or SELinux profile. Section 23 covers these.

#### The OCI Standards and the Runtime Chain
The **Open Container Initiative** defines three specs: the **image spec** (what an image's layers and config look like), the **runtime spec** (how to run a container from an unpacked filesystem plus a config file) and the **distribution spec** (how registries serve images). Because of them, the pieces are swappable:

```text
docker CLI  ->  dockerd (Docker Engine API)  ->  containerd (image + container lifecycle)
            ->  runc (low-level OCI runtime: sets up namespaces and cgroups, then exits)
```

Kubernetes talks to containerd or CRI-O directly and skips Docker entirely, yet runs the very same images.

> **Try It Yourself (3 mins, Linux):** Build a "container" by hand with nothing but `unshare`:
> ```bash
> sudo unshare --pid --fork --mount-proc --uts bash
> hostname inside-the-box   # Only changes the hostname in this UTS namespace
> ps aux                    # Only bash and ps: a brand-new PID namespace
> exit
> hostname                  # Your real hostname is untouched
> ```
> That's two of the four ingredients. Docker adds the rest and makes it pleasant.

---

### 14. Your First Containers: The Everyday Commands

#### Images vs. Containers
An **image** is a read-only template (like a class). A **container** is a running (or stopped) instance of it (like an object). You can start fifty containers from one image.

#### The Core Loop

```bash
docker run -d --name web -p 8080:80 nginx:1.29   # Start nginx in the background
docker ps                       # Running containers (add -a for stopped ones too)
curl -I http://localhost:8080   # Talk to it through the published port
docker logs -f web              # Follow its output (Ctrl+C stops following, not nginx)
docker exec -it web sh          # Open a shell inside the running container
docker stop web                 # Graceful stop: SIGTERM, then SIGKILL after 10 s
docker start web                # Start the same container again
docker rm -f web                # Delete it (-f stops it first)
```

Decoding the most important `docker run` flags:

| Flag | Meaning |
| :--- | :--- |
| `-d` | Detached: run in the background |
| `-it` | Interactive terminal: for shells |
| `--rm` | Delete the container automatically when it exits |
| `--name web` | A friendly name instead of a random one like `quirky_turing` |
| `-p 8080:80` | Publish: host port 8080 forwards to container port 80 |
| `-e KEY=value` | Set an environment variable |
| `-v data:/path` | Mount a volume (Section 18) |
| `--memory 512m --cpus 1` | cgroup limits |

`-p` always reads **host:container**. Getting it backwards is a rite of passage.

#### Housekeeping
Containers, images and build cache pile up quietly:

```bash
docker system df                # What's using space
docker container prune          # Delete stopped containers
docker image prune -a           # Delete images no container uses
docker system prune             # Stopped containers, unused networks, dangling images, cache
```

#### PID 1 and Signals
The command in a container runs as **PID 1**, which gets special treatment from Linux: the kernel drops unhandled `SIGTERM` signals for PID 1, and PID 1 is responsible for reaping orphaned zombie child processes. That creates two common causes of containers hanging for ten seconds before `SIGKILL`: using the **shell form** of `CMD` (which makes `/bin/sh` PID 1, and `sh` doesn't forward signals to your app), or running an app as PID 1 that doesn't register its own `SIGTERM` handler. Fixes: use the **exec form** of `CMD` (Section 16) so servers that handle `SIGTERM` (like Gunicorn and nginx) receive it directly, and for apps that don't handle signals or that spawn subprocesses, add a signal handler or run with `docker run --init`, which puts a tiny init process at PID 1.

> **Try It Yourself (5 mins):** Start a throwaway database and talk to it:
> ```bash
> docker run -d --name pg -e POSTGRES_PASSWORD=devonly -p 127.0.0.1:5432:5432 postgres:18
> docker logs pg | tail -3        # Wait for "ready to accept connections"
> docker exec -it pg psql -U postgres -c 'select version();'
> docker rm -f pg
> ```
> You just ran PostgreSQL without installing it. That's why developers fell in love with Docker.

---

### 15. Images, Layers, Tags and Registries

#### How an Image Is Built Up
Each instruction in a Dockerfile that changes files creates a **layer**: a tarball of the differences. Layers are identified by a hash of their contents, so identical layers are stored and downloaded only once, no matter how many images use them.

```mermaid
flowchart BT
    L1["Layer 1: debian slim base (about 30 MB)"] --> L2["Layer 2: Python runtime"]
    L2 --> L3["Layer 3: pip install requirements"]
    L3 --> L4["Layer 4: COPY app.py (a few KB)"]
    L4 --> RW["Container's thin writable layer"]
```

```bash
docker image ls                       # Images on this machine
docker image history python:3.13-slim # Layers and the instruction that made each
docker image inspect nginx:1.29       # Config: env, entrypoint, exposed ports, architecture
```

#### Names, Tags and Digests
A full image reference has up to four parts:

```text
ghcr.io/alex/tally:1.0@sha256:3f1c...e9a
└─registry─┘└repo─┘└tag┘ └────digest────┘
```

- **Registry:** where it lives. Omit it and Docker assumes Docker Hub (`docker.io`).
- **Repository:** the image's name, often with a user or org prefix. Official images like `nginx` live under `library/`.
- **Tag:** a human-friendly label like `1.0`, `3.13-slim` or `latest`. **Tags are movable**: the publisher can point `1.0` at different bytes tomorrow.
- **Digest:** `sha256:...`, a hash of the image manifest. **Digests are immutable**: the same digest always means the same bytes.

> [!WARNING]
> **`latest` is not "newest," it's "whatever was pushed without a tag."** Never deploy `:latest` to anything you care about. Use a specific version tag, and for production or CI, pin the digest (`image: nginx:1.29@sha256:...`) so a surprise re-tag can't change what runs.

#### Registries: Docker Hub, GHCR and Friends
A **registry** stores and serves images. The big ones:
- **Docker Hub** (`docker.io`): the default, home of the "Docker Official Images." Anonymous pulls are rate-limited per IP address (and more generously for logged-in accounts), which can bite CI systems and classrooms behind one shared IP. Run `docker login` to raise your limit.
- **GitHub Container Registry** (`ghcr.io`): free for public images, integrated with GitHub Actions and repo permissions.
- **Cloud registries:** Amazon ECR, Google Artifact Registry, Azure Container Registry: where production images usually live.

Pushing to GHCR:

```bash
# A GitHub token with the write:packages scope, piped in so it never hits your shell history
gh auth token | docker login ghcr.io -u alex --password-stdin
docker tag tally:1.0 ghcr.io/alex/tally:1.0
docker push ghcr.io/alex/tally:1.0
docker buildx imagetools inspect ghcr.io/alex/tally:1.0   # Shows the digest and platforms
```

*(If `gh auth token` lacks the scope, run `gh auth refresh -s write:packages` first.)*

> **Try It Yourself (3 mins):** Run `docker image history --no-trunc python:3.13-slim | head` and match each layer to an instruction. Then pull `python:3.13-alpine` and compare sizes with `docker image ls python`.

---

### 16. Writing Good Dockerfiles

A Dockerfile is a recipe for an image. Writing one that *works* takes five minutes. Writing one that builds fast, ships small and runs safely takes a handful of habits.

#### The Instructions You'll Actually Use

| Instruction | What It Does |
| :--- | :--- |
| `FROM image:tag` | Start from a base image (every Dockerfile begins here) |
| `WORKDIR /app` | Set (and create) the working directory |
| `COPY src dest` | Copy files from the build context into the image |
| `RUN command` | Run a command at build time and save the result as a layer |
| `ENV KEY=value` | Set an environment variable for build and runtime |
| `ARG NAME=default` | A build-time variable (`--build-arg NAME=...`) |
| `EXPOSE 8000` | Document the port the app listens on (it doesn't publish it) |
| `USER 10001` | Run later instructions and the container as this user |
| `HEALTHCHECK` | A command Docker runs periodically to judge health |
| `ENTRYPOINT` / `CMD` | The program to run (`CMD` is the default arguments, easy to override) |

#### Habit 1: Order for the Cache
Docker reuses a cached layer if the instruction and its inputs haven't changed, and **rebuilds every layer after the first one that did change.** So put things that change rarely (dependencies) before things that change constantly (your code):

```dockerfile
# Slow: any code change re-runs pip install
COPY . .
RUN pip install -r requirements.txt

# Fast: pip only re-runs when requirements.txt changes
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

#### Habit 2: Multi-Stage Builds
Compilers, headers and build tools are needed to *build* but not to *run*. A **multi-stage build** does the heavy work in one stage and copies only the results into a clean final stage:

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/server /server
USER 65532:65532    # distroless 'nonroot' UID (numeric so Kubernetes can verify runAsNonRoot)
ENTRYPOINT ["/server"]
```

The final image contains one static binary and almost nothing else: often under 20 MB, with nothing for an attacker to use. You'll write a Python version in Part 5.

#### Habit 3: Small, Trustworthy Bases

| Base | Size | Notes |
| :--- | :--- | :--- |
| `ubuntu`, `debian` | Medium | Familiar, full package manager |
| `*-slim` (e.g., `python:3.13-slim`) | Small | Debian minus docs and extras; the best default for interpreted languages |
| `alpine` | Tiny | Uses musl instead of glibc, which occasionally breaks prebuilt Python wheels and native libraries |
| **Distroless** (Google), **Chainguard**, **Docker Hardened Images** | Tiny | No shell or package manager; minimal CVEs; great final stages |
| `scratch` | Empty | For fully static binaries only |

Smaller isn't just faster to pull: every package you don't ship is a vulnerability you'll never have to patch.

#### Habit 4: Don't Run as Root
By default, containers run as root. If the app is compromised, the attacker is root inside the container, one kernel bug away from the host. Create a user and switch to it:

```dockerfile
RUN useradd --create-home --uid 10001 app
USER 10001
```

Use a numeric UID so Kubernetes can verify `runAsNonRoot` (Section 29).

#### Habit 5: A `.dockerignore`
`docker build .` sends the whole folder (the **build context**) to the builder. Without a `.dockerignore`, that includes `.git`, `node_modules`, virtualenvs and, worst of all, `.env` files full of secrets, which `COPY . .` then bakes into your image.

```text
.git
.venv
__pycache__/
node_modules/
*.log
.env
Dockerfile
compose.yaml
```

#### Habit 6: Exec Form, Health Checks and Labels
- Write `CMD ["gunicorn", "app:app"]` (exec form, a JSON array), not `CMD gunicorn app:app` (shell form), so your app is PID 1 and receives SIGTERM.
- Add a `HEALTHCHECK` so `docker ps` shows `healthy` or `unhealthy` and Compose can wait on it:
  ```dockerfile
  HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"]
  ```
  (Kubernetes ignores `HEALTHCHECK` and uses its own probes, Section 29.)
- Combine `apt-get update && apt-get install -y --no-install-recommends ...` in one `RUN` and clean up in the same layer, or the deleted files still ship in an earlier layer.

> [!TIP]
> **Lint before you build.** `docker build --check .` runs BuildKit's built-in checks, and **Hadolint** (`hadolint Dockerfile`) catches dozens of common mistakes, from unpinned versions to shell-form CMDs.

> **Try It Yourself (10 mins):** Take any small app you have and write a Dockerfile for it using all six habits. Build it twice in a row with `docker build -t myapp .` and watch the second build finish in seconds thanks to `CACHED` layers. Then change one line of code and see which steps re-run.

---

### 17. BuildKit and Multi-Arch Builds with `buildx`

#### BuildKit: The Modern Builder
Since Docker Engine 23, `docker build` uses **BuildKit**, a faster builder that runs independent stages in parallel, skips stages the final image doesn't need, and adds handy Dockerfile features. Two you'll use constantly (both need the `# syntax=docker/dockerfile:1` line at the top of the Dockerfile):

```dockerfile
# Cache mount: pip's download cache survives between builds but isn't in the image
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

# Secret mount: a token available only during this RUN, never written into a layer
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t web .
```

Never pass secrets with `ARG` or `ENV`: they're recorded in the image metadata for anyone to read with `docker image history`.

#### `buildx`: Builders and Platforms
`docker buildx` is the CLI for BuildKit's advanced features, most importantly building for **multiple CPU architectures**. You develop on an ARM Mac; your servers are x86; a Raspberry Pi cluster is ARM again. One command builds them all and pushes one multi-platform tag:

```bash
docker buildx create --name multi --use        # A builder that supports multi-platform output
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/alex/tally:1.0 \
  --push .
docker buildx imagetools inspect ghcr.io/alex/tally:1.0   # Lists both platforms
```

The non-native platform is built under QEMU emulation, which Docker Desktop sets up automatically. On a Linux host, install the emulators once with `docker run --privileged --rm tonistiigi/binfmt --install all`. Emulated builds are slow for compiled languages; big teams use native ARM and x86 build machines or cross-compile inside the Dockerfile with the automatic `BUILDPLATFORM` and `TARGETPLATFORM` arguments.

> [!NOTE]
> **"exec format error"** when a container starts almost always means an architecture mismatch: an `arm64`-only image on an `amd64` server, or vice versa. Section 40 has the fix.

> **Try It Yourself (5 mins):** Run `docker buildx ls` to see your builders and the platforms each supports. Then run `docker run --rm --platform linux/amd64 alpine uname -m` and `docker run --rm --platform linux/arm64 alpine uname -m`; one of them is running under emulation.

---

### 18. Data That Survives: Volumes and Bind Mounts

A container's writable layer vanishes with the container. Anything you want to keep (a database, uploads, logs you care about) must live outside it. Docker gives you three kinds of mounts.

| Type | Syntax | Lives In | Best For |
| :--- | :--- | :--- | :--- |
| **Named volume** | `-v pgdata:/var/lib/postgresql` | Docker's own storage area | Databases and app data |
| **Bind mount** | `-v "$PWD":/app` | A folder you choose on the host | Live-editing source code in development |
| **tmpfs** | `--tmpfs /tmp` | RAM only | Scratch files, secrets that must never hit disk |

```bash
docker volume create pgdata
docker run -d --name pg -e POSTGRES_PASSWORD=devonly \
  -v pgdata:/var/lib/postgresql postgres:18
docker rm -f pg                    # Container gone...
docker volume ls                   # ...but pgdata is still here
docker run -d --name pg2 -e POSTGRES_PASSWORD=devonly \
  -v pgdata:/var/lib/postgresql postgres:18   # New container, same data
```

> [!IMPORTANT]
> **Postgres 18 moved its data directory.** Starting with the `postgres:18` image, mount your volume at `/var/lib/postgresql` (the data lives in a version-named folder below it). Tutorials written for Postgres 17 and earlier use `/var/lib/postgresql/data`; mixing the two can fail at startup or quietly write data somewhere your volume isn't. Always check the image's documentation for its volume path.

#### Bind Mounts for Development

```bash
docker run --rm -it -v "$PWD":/app -w /app -p 8000:8000 python:3.13-slim \
  python -m http.server 8000
```

Edit files on your host and the container sees changes instantly. Two gotchas:
- **Permissions:** files created by a root container show up owned by root on a Linux host. Run with `--user "$(id -u):$(id -g)"` to match your user.
- **Speed on macOS and Windows:** bind mounts cross the VM boundary, so heavy file activity (like `node_modules`) can be slow. Keep dependency folders in a named volume, or keep the project inside WSL2's own filesystem on Windows.

Add `:ro` (`-v "$PWD/config":/config:ro`) to make a mount read-only. That's a good default for config files.

> **Try It Yourself (5 mins):** Run the Postgres example above, create a table in the first container (`docker exec -it pg psql -U postgres -c 'create table t(x int);'`), delete the container, start `pg2` on the same volume and check the table is still there with `\dt`. Clean up with `docker rm -f pg2 && docker volume rm pgdata`.

---

### 19. Container Networking

#### The Default Picture
Docker creates a virtual switch on the host called a **bridge network**. Each container plugs into it with its own private IP (often `172.17.0.x`), and Docker NATs outbound traffic through the host. Inbound traffic only arrives through ports you **publish** with `-p`.

```bash
docker network ls          # bridge, host, none, plus any you create
docker network inspect bridge
```

#### User-Defined Networks: Free DNS
The single most useful networking habit: **create your own network for each app.** On a user-defined bridge, containers can reach each other **by name**, through Docker's built-in DNS server. On the default bridge, they can't.

```bash
docker network create tallynet
docker run -d --name db --network tallynet -e POSTGRES_PASSWORD=devonly postgres:18
docker run --rm --network tallynet postgres:18 pg_isready -h db   # "db" resolves!
```

The database needs no `-p` at all: it's reachable by other containers on `tallynet` and invisible to the outside world. Only publish the ports humans need to hit.

#### Ports and the `0.0.0.0` Trap
`-p 5432:5432` listens on **every** interface on the host, which on a server means the whole internet can try your database password. And on Linux, Docker's port publishing inserts its own firewall rules that **bypass `ufw`**. Bind to localhost when only the host needs access:

```bash
docker run -d -p 127.0.0.1:5432:5432 -e POSTGRES_PASSWORD=devonly postgres:18
```

#### Reaching the Host from a Container
Inside a container, `localhost` means *the container itself*, not your laptop. To reach a service running on the host, Docker Desktop provides the name **`host.docker.internal`**. On Linux, add `--add-host=host.docker.internal:host-gateway` to get the same name.

> **Try It Yourself (5 mins):** Create `tallynet` as above, start the `db` container on it, then run `docker run --rm --network tallynet alpine nslookup db`. Run the same `nslookup` without `--network` and watch it fail. Clean up with `docker rm -f db && docker network rm tallynet`.

---

### 20. Docker Compose: Multi-Service Apps in One File

Real apps are rarely one container. A web app needs a database, maybe a cache, maybe a worker. Typing three long `docker run` commands in the right order gets old fast. **Docker Compose** describes the whole set in one YAML file and starts it with one command.

#### A Compose File

```yaml
# compose.yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      DATABASE_HOST: db
      REDIS_URL: redis://cache:6379/0
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: devonly
    volumes:
      - dbdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
  cache:
    image: redis:8
volumes:
  dbdata:
```

What Compose does for you:
- Creates a **dedicated network** for the project, so `web` reaches `db` and `cache` by service name (Section 19's DNS trick, automatically).
- Creates **named volumes** and keeps them across restarts.
- **Orders startup** with `depends_on`, and with `condition: service_healthy` waits until the database's health check passes instead of merely "started."
- **Prefixes everything** with the project name (the folder name by default), so two projects don't collide.

The modern file name is `compose.yaml`, and the old top-level `version:` key is obsolete; delete it if you see it. The command is `docker compose` (with a space), built into the Docker CLI; the old Python `docker-compose` is retired.

#### The Commands

```bash
docker compose up -d            # Build if needed, create network and volumes, start everything
docker compose ps               # Status of each service, including health
docker compose logs -f web      # Follow one service's logs
docker compose exec db psql -U postgres
docker compose up -d --build    # Rebuild after code changes
docker compose down             # Stop and remove containers and network (volumes stay)
docker compose down -v          # ...and delete volumes too (your data is gone)
```

#### Handy Extras
- **`.env` file:** Compose reads variables from a `.env` file next to `compose.yaml` and substitutes `${VAR}` in the YAML. Keep it out of Git.
- **Override files:** `compose.override.yaml` is merged automatically; use it for dev-only bind mounts and debug ports.
> [!TIP]
> **Compose is a fine production tool for small things.** One VM running `docker compose up -d` behind a reverse proxy like Caddy serves a surprising number of real apps. You don't need Kubernetes until you need multiple machines, zero-downtime rollouts and self-healing (Section 33).

> **Try It Yourself:** You'll write a full Compose file for a real app in Section 36. For now, save the `db` and `cache` services above (delete `web`) and run `docker compose up -d`, then `docker compose ps` to watch `db` go from `starting` to `healthy`.

---

### 21. Podman, Rootless Containers and the Docker Desktop Alternatives

Docker popularized containers, but thanks to the OCI standards it's one option among several. Knowing the alternatives helps when licensing, security policy or performance pushes you elsewhere.

#### Podman: Daemonless and Rootless
**Podman** (from Red Hat, default on Fedora and RHEL) runs the same images with a nearly identical CLI. Many people simply `alias docker=podman`. Two architectural differences matter:
- **No daemon.** Each container is a child of your own process (supervised by a tiny helper called `conmon`), not of a root-owned background service.
- **Rootless by default.** Containers run under your normal user account. Inside, the process may *think* it's root, but **user namespaces** map that to your unprivileged UID on the host, so a container escape lands an attacker as you, not as root.

```bash
podman run --rm -it docker.io/library/alpine sh    # Fully qualified names avoid a registry prompt
podman ps
podman compose up -d             # Uses a Compose provider such as podman-compose
podman generate kube mypod > pod.yaml   # Turn running containers into Kubernetes YAML
podman kube play pod.yaml        # Run Kubernetes Pod YAML locally
```

Podman also introduced **pods** (groups of containers sharing a network namespace, just like Kubernetes pods) and **Quadlet**, which runs containers as systemd services from small unit files. On macOS and Windows, `podman machine init && podman machine start` creates the Linux VM, and **Podman Desktop** adds a GUI.

#### Running Containers on macOS and Windows
Every option below runs a small Linux VM; they differ in polish, speed and license.

| Tool | Platforms | License / Cost | Why People Choose It |
| :--- | :--- | :--- | :--- |
| **Docker Desktop** | macOS, Windows, Linux | Free for personal use, education, open source and small businesses (under 250 employees *and* under $10M revenue); paid otherwise | The reference experience: GUI, extensions, built-in Kubernetes, Scout scanning |
| **OrbStack** | macOS | Free for personal use; paid for commercial use | Very fast startup, low memory and battery use, also runs Linux VMs and a local Kubernetes |
| **Colima** | macOS, Linux | Free, open source | Minimal CLI-only setup on Lima VMs; works with the regular `docker` CLI |
| **Rancher Desktop** | macOS, Windows, Linux | Free, open source (SUSE) | Choose `dockerd` or `containerd`/`nerdctl`; bundles k3s for local Kubernetes |
| **Podman Desktop** | macOS, Windows, Linux | Free, open source | Rootless Podman with a GUI, plus kind and minikube integration |
| **Apple `container`** | macOS 26+ on Apple Silicon | Free, open source | Apple's own tool; runs each container in its own lightweight VM |

```bash
brew install colima docker docker-compose docker-buildx   # CLI tools + plugins, no Docker Desktop
colima start --cpu 4 --memory 8                           # Boots the VM; `docker` now talks to it
docker context ls                                         # See (and switch) which engine the CLI uses
```

*(With Homebrew's `docker` CLI, follow the post-install caveat to add `"cliPluginsExtraDirs": ["/opt/homebrew/lib/docker/cli-plugins"]` to `~/.docker/config.json` — `/usr/local/...` on Intel Macs — or `docker compose` and `docker buildx` won't be recognized as subcommands.)*

`docker context` is worth knowing: if `docker ps` shows nothing you expected, you may be talking to a different engine than you think.

> **Try It Yourself (5 mins):** Run `docker context ls` and `docker info --format '{{.OperatingSystem}}'` to see exactly which engine and VM your CLI is pointed at. If you have Podman, run `podman run --rm alpine id` and then `podman unshare cat /proc/self/uid_map` to see the user-namespace mapping that makes rootless work.

---

### 22. Debugging Containers

Containers fail in a few predictable ways. Work through them in order, outside-in.

#### Step 1: Did It Start, and How Did It End?

```bash
docker ps -a                                   # STATUS: Up, Exited (1), Exited (137), Restarting...
docker inspect web --format '{{.State.Status}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}}'
```

| Exit Code | Usually Means |
| :--- | :--- |
| `0` | The command finished. (A web server shouldn't, so check your `CMD`.) |
| `1` | The app crashed; read the logs |
| `126` / `127` | Command not executable / not found (typo, wrong path, missing shell in a distroless image) |
| `137` | Killed with SIGKILL: out of memory (OOM) or `docker kill` |
| `139` | Segmentation fault |
| `143` | Stopped with SIGTERM (a normal `docker stop`) |

#### Step 2: Read the Logs
Containers should log to **stdout/stderr**, not files, so the platform can collect them.

```bash
docker logs --tail 50 web
docker logs -f --since 10m web
```

#### Step 3: Look Inside

```bash
docker exec -it web sh                 # Shell into a running container
docker exec web env                    # What environment did it actually get?
docker exec web cat /etc/resolv.conf   # DNS config
docker cp web:/app/config.yaml .       # Copy a file out to inspect it
docker run --rm -it --entrypoint sh myimage:1.0   # Start a crashing image with a shell instead
docker diff web                        # Files changed since the container started
docker stats                           # Live CPU, memory, network per container
```

**No shell in the image?** Distroless and scratch images have none by design. Borrow a toolbox by joining the container's namespaces from another container:

```bash
docker run --rm -it --network container:web --pid container:web nicolaka/netshoot
# Now ss -tlnp, curl localhost:8000, ps aux, tcpdump... all from web's point of view
```

`nicolaka/netshoot` is a popular image packed with networking tools. On Docker Desktop, `docker debug` provides a similar shell-into-anything experience.

#### Step 4: Check the Usual Suspects
Connection refused? Make sure the app listens on `0.0.0.0` inside the container (not `127.0.0.1`) and that `-p` reads host:container. Can't reach another container? Same user-defined network, and the service name instead of `localhost`. Section 40 goes deeper.

> **Try It Yourself (5 mins):** Break something on purpose: `docker run -d --name oops python:3.13-slim python -c "import nope"`. Then use `docker ps -a`, `docker inspect` and `docker logs oops` to diagnose it in under a minute. `docker rm oops` when done.

---

### 23. Container Security Basics

Containers are a convenient boundary, not a perfect one. Because every container shares the host kernel, a kernel bug or a careless flag can turn "inside the container" into "on the host." A handful of habits close most of the gaps. (*The Pro Enough Guide to DevSecOps* takes this much further.)

#### Build-Time Habits
- **Start from small, trusted, maintained bases** (Section 16) and rebuild regularly so you pick up security patches. An image is a snapshot; it doesn't patch itself.
- **Scan images** for known vulnerabilities (CVEs):
  ```bash
  docker scout cves tally:1.0          # Docker's built-in scanner
  trivy image tally:1.0                # Popular open-source scanner from Aqua
  grype tally:1.0                      # Another open-source option, from Anchore
  ```
- **Never bake secrets into images.** No API keys in `ENV`, `ARG` or copied `.env` files. Use BuildKit secret mounts at build time and inject secrets at runtime.
- **Generate an SBOM** (software bill of materials) so you can answer "are we affected?" the next time a big vulnerability hits: `docker buildx build --sbom=true ...` or `syft tally:1.0`.
- **Sign what you ship** with **Sigstore cosign**, so deployments can verify images came from your pipeline.

#### Run-Time Habits

```bash
docker run -d --name web \
  --user 10001:10001 \
  --read-only --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 256m --cpus 0.5 --pids-limit 200 \
  -p 127.0.0.1:8000:8000 \
  tally:1.0
```

| Setting | Protects Against |
| :--- | :--- |
| Non-root user | Most container escapes need root inside first |
| `--read-only` | Attackers dropping tools or modifying your app |
| `--cap-drop ALL` | Root powers like changing network config or loading kernel modules |
| `no-new-privileges` | `setuid` binaries regaining privileges |
| Memory, CPU, PID limits | One container starving the whole host (or a fork bomb) |
| Binding to `127.0.0.1` | Accidentally exposing internal services to the internet |

#### The Never List

> [!WARNING]
> **Never run untrusted images with `--privileged`, never mount `/var/run/docker.sock` into a container you don't fully trust, and never mount the host's root filesystem (`-v /:/host`).** Each one hands the container full control of the host. Tools that legitimately need the socket (CI runners, cloud-provider-kind in Part 5) are trusted infrastructure, and you should treat them that way.

If you need to run genuinely untrusted code, use a stronger boundary: a VM (Section 12), a microVM runtime like Kata Containers or Firecracker, or gVisor, which intercepts system calls in user space.

> **Try It Yourself (5 mins):** Install Trivy (`brew install trivy` or your package manager) and compare `trivy image python:3.13` with `trivy image python:3.13-slim`. The difference in vulnerability counts is the best argument for small base images you'll ever see.

---

## Part 4: Kubernetes — Running Containers at Scale

Docker runs containers on one machine. Kubernetes runs them across many machines, keeps them alive, connects them, scales them and updates them without downtime. It has a reputation for complexity, and some of that is earned, but the core ideas are few and elegant. Learn those and the rest is vocabulary.

### 24. Why Orchestration? The Declarative Model

#### The Problems Compose Can't Solve
Compose is great on one host. Now you have 40 servers and 300 containers, and:
- A server dies at 3 AM. Who restarts its containers somewhere else?
- Traffic triples. Who starts more copies, and how does traffic find them?
- You ship version 2. How do you replace old copies without dropping requests, and undo it if v2 is broken?
- Where should each new container go, given what's free on every machine?

An **orchestrator** answers those questions automatically. Kubernetes won that market; you'll also hear of HashiCorp Nomad and Docker Swarm, and managed services like AWS ECS that do a similar job.

#### Declarative, Not Imperative
**Imperative** is a list of commands: *"start container A on server 3, then start B."* **Declarative** is a description of the end state: *"there should be three copies of A running."* You hand Kubernetes the description (a **manifest**, usually YAML) and it works out the steps, now and forever after.

It's the difference between giving a taxi driver turn-by-turn directions and just giving them the address.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  replicas: 3            # desired state: "three copies, always"
  selector:
    matchLabels: {app: hello}
  template:
    metadata:
      labels: {app: hello}
    spec:
      containers:
        - name: hello
          image: nginx:1.29
```

#### Reconciliation Loops: The Thermostat
Inside Kubernetes, many small programs called **controllers** each run the same loop forever: *observe* the actual state, *compare* it with the desired state, *act* to close the gap. A thermostat does exactly this with temperature.

```mermaid
flowchart LR
    D["Desired state (your YAML, stored in etcd)"] --> C{"Controller compares"}
    A["Actual state (what is really running)"] --> C
    C -- "Match" --> W["Wait and watch again"]
    C -- "Too few pods" --> S["Create pods"]
    C -- "Too many pods" --> R["Delete pods"]
    S --> A
    R --> A
    W --> C
```

Delete one of the three pods above and, within seconds, the controller notices "2 ≠ 3" and creates a replacement. Nobody wrote a "restart on crash" script: self-healing falls out of the loop. This is the most important idea in Kubernetes. When you're confused about why something happened, ask *"which controller was reconciling what?"*

> **Try It Yourself:** You'll do this for real in Section 26. Remember the experiment: delete a pod, then watch it come back.

---

### 25. Kubernetes Architecture: Control Plane and Nodes

A Kubernetes **cluster** has two kinds of machines: the **control plane** (the brain) and **worker nodes** (the muscle).

```mermaid
flowchart TB
    U["You: kubectl"] --> API
    subgraph CP["Control plane"]
        API["kube-apiserver"]
        ETCD[("etcd")]
        SCH["kube-scheduler"]
        CM["kube-controller-manager"]
        API <--> ETCD
        SCH <--> API
        CM <--> API
    end
    subgraph N1["Worker node"]
        KL["kubelet"] --> CR["containerd"] --> P["Pods"]
        KP["kube-proxy"]
    end
    KL <--> API
    KP <--> API
```

#### The Control Plane
| Component | Job | Analogy |
| :--- | :--- | :--- |
| **kube-apiserver** | The front door. Every client (kubectl, controllers, nodes) reads and writes cluster state through its REST API; it authenticates, authorizes and validates every request | The receptionist |
| **etcd** | A distributed, strongly consistent key-value store holding all cluster state | The filing cabinet (back it up!) |
| **kube-scheduler** | Watches for pods with no node and picks one, based on free resources, constraints and affinity rules | The seating host |
| **kube-controller-manager** | Runs the built-in controllers: Deployments, ReplicaSets, Jobs, nodes, endpoints and more | The shift managers |
| **cloud-controller-manager** | Talks to your cloud for load balancers, routes and node lifecycle | The liaison with the landlord |

Only the API server talks to etcd. Everything else, including the scheduler, *watches* the API server for changes and writes its decisions back. That hub-and-spoke design is why the whole system is so pluggable.

#### Each Node
- **kubelet:** The node's agent. It watches for pods assigned to its node, tells the container runtime to start them, runs their health probes and reports status.
- **Container runtime:** Usually **containerd** or **CRI-O**, talking to the kubelet through the **Container Runtime Interface (CRI)**. Docker Engine itself is no longer used directly (its "dockershim" adapter was removed in Kubernetes 1.24), but Docker-built images run perfectly because they're OCI images.
- **kube-proxy:** Programs the node's networking rules (iptables, IPVS or nftables) so Service addresses route to the right pods. Some networking plugins, like Cilium, replace it with eBPF.
- **CNI plugin:** The **Container Network Interface** plugin (Calico, Cilium, Flannel, kindnet...) gives every pod its own IP address, routable from every other pod.

#### What Happens When You Apply a Deployment
1. `kubectl apply` sends the YAML to the API server, which validates it and stores it in etcd.
2. The Deployment controller sees it and creates a ReplicaSet; the ReplicaSet controller creates three Pod objects with no node assigned.
3. The scheduler assigns each pod to a node.
4. Each chosen node's kubelet sees its new pod, pulls the image via containerd and starts the containers.
5. The kubelet reports status back; `kubectl get pods` shows `Running`.

---

### 26. Local Clusters and `kubectl` Fluency

#### Pick a Local Cluster

| Tool | How It Runs | Best For |
| :--- | :--- | :--- |
| **kind** (Kubernetes IN Docker) | Each node is a Docker container | Fast throwaway clusters, multi-node testing, CI. Used in Part 5 |
| **k3d** | Runs **k3s** (Rancher's lightweight Kubernetes distribution) in Docker | Very fast, small footprint, Traefik included |
| **k3s** directly | A single binary on a Linux VM or Raspberry Pi | Home labs, edge devices, small real clusters |
| **minikube** | A VM or container with many add-ons | Beginners who like add-ons and a dashboard |
| **Docker Desktop / OrbStack / Rancher Desktop** | A checkbox in settings | Zero-setup single-node clusters |

They're all real, conformant Kubernetes. Pick one and move on.

```bash
kind create cluster --name lab            # About a minute
kubectl cluster-info                      # Where's the API server?
kubectl get nodes -o wide
kind delete cluster --name lab            # Gone, no trace
```

#### kubeconfig and Contexts
`kubectl` reads `~/.kube/config`, which lists clusters, users and **contexts** (a cluster + user + default namespace). Creating a kind cluster adds a context named `kind-lab` and switches to it.

```bash
kubectl config get-contexts               # Which clusters do I know about? (* = current)
kubectl config use-context kind-lab       # Switch
kubectl config set-context --current --namespace=tally   # Default namespace for this context
```

> [!CAUTION]
> **Always know which cluster you're pointed at.** The classic career-defining mistake is running a cleanup command against production when you thought you were on your laptop. Put the current context in your shell prompt (tools like `kube-ps1` or Starship do this), and be suspicious of any `delete`.

#### The Commands You'll Use Every Day

| Want To | Command |
| :--- | :--- |
| List things | `kubectl get pods` (`-A` all namespaces, `-o wide` more columns, `-w` watch) |
| See details and recent events | `kubectl describe pod <name>` |
| Read logs | `kubectl logs <pod>` (`-f` follow, `--previous` the last crashed run, `-c` pick a container) |
| Get a shell | `kubectl exec -it <pod> -- sh` |
| Apply YAML | `kubectl apply -f file.yaml` (or `-f folder/`) |
| Delete | `kubectl delete -f file.yaml` or `kubectl delete pod <name>` |
| Reach a pod or service from your laptop | `kubectl port-forward svc/web 8080:80` |
| Check the docs for a field | `kubectl explain deployment.spec.strategy` |
| Generate starter YAML | `kubectl create deployment web --image=nginx:1.29 --dry-run=client -o yaml` |
| Preview a change | `kubectl diff -f file.yaml` |
| See recent events | `kubectl get events --sort-by=.lastTimestamp` |

Short names save typing: `po` (pods), `deploy`, `svc`, `ns`, `cm` (configmaps), `pvc`, `ing`. Many people also `alias k=kubectl`. For a terminal UI, **k9s** is a favorite.

> **Try It Yourself (10 mins):** Create a kind cluster, then reconcile something by hand:
> ```bash
> kubectl create deployment hello --image=nginx:1.29 --replicas=3
> kubectl get pods -l app=hello
> kubectl delete pod -l app=hello --wait=false   # Delete them all...
> kubectl get pods -l app=hello -w               # ...and watch replacements appear (Ctrl+C)
> kubectl delete deployment hello
> ```

---

### 27. Pods, ReplicaSets and Deployments

#### Pods: The Smallest Unit
Kubernetes doesn't run containers directly; it runs **pods**. A pod is one or more containers that share a network namespace (one IP, can reach each other on `localhost`) and can share volumes. Most pods have one app container. Extra containers are for tightly coupled helpers: an **init container** that runs to completion before the app starts (waiting for a database, running migrations), or a **sidecar** that runs alongside it (a log shipper or proxy).

Pods are **disposable**. They get a new IP every time they're recreated, and you almost never create them by hand.

#### ReplicaSets and Deployments
- A **ReplicaSet** keeps N identical pods running, matched by **labels**.
- A **Deployment** manages ReplicaSets for you and adds **rollouts**: when you change the pod template (a new image, a new env var), it creates a new ReplicaSet and gradually shifts pods from old to new.

```mermaid
flowchart TB
    D["Deployment: web"] --> RS1["ReplicaSet web-7c9 (v1.0): scaling 3 to 0"]
    D --> RS2["ReplicaSet web-5d4 (v1.1): scaling 0 to 3"]
    RS1 --> P1["Pod"]
    RS2 --> P2["Pod"]
    RS2 --> P3["Pod"]
```

You will work with Deployments 95% of the time and should rarely touch ReplicaSets directly.

#### Labels and Selectors: The Glue
Labels are key-value tags (`app: web`, `tier: frontend`). Selectors are queries over them. Deployments find their pods by label, Services find their backends by label, and `kubectl get pods -l app=web` filters by label. If a Service "can't find" your pods, a label typo is the first suspect.

#### Rolling Updates and Rollbacks
The default `RollingUpdate` strategy has two knobs:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1          # At most 1 extra pod above the desired count during the update
    maxUnavailable: 0    # Never drop below the desired count of ready pods
```

With `maxUnavailable: 0`, Kubernetes only removes an old pod after a new one passes its **readiness probe** (Section 29). A broken release simply stalls instead of taking the site down.

```bash
kubectl set image deployment/web web=tally:1.1   # Change the image (triggers a rollout)
kubectl rollout status deployment/web            # Watch until done (or stuck)
kubectl rollout history deployment/web           # Past revisions
kubectl rollout undo deployment/web              # Back to the previous revision
kubectl rollout undo deployment/web --to-revision=2
kubectl rollout restart deployment/web           # Recreate all pods (e.g., to pick up a new Secret)
```

The other strategy, `Recreate`, kills all old pods before starting new ones. Use it only when two versions can't run at once (for example, an app that takes an exclusive lock).

> **Try It Yourself:** Section 38 walks through a full rolling update and rollback with a real app. For now, run `kubectl explain deployment.spec.strategy.rollingUpdate` and read the field descriptions straight from your cluster.

---

### 28. Services, Ingress and the Gateway API

Pods come and go with new IP addresses. Clients need something stable to talk to.

#### Services: A Stable Name and Address
A **Service** gives a set of pods (chosen by label selector) one stable virtual IP and DNS name, and load-balances across the pods that are **ready**. Inside the cluster, a Service named `web` in namespace `tally` is reachable as `web`, `web.tally` or `web.tally.svc.cluster.local`, thanks to the cluster DNS server, **CoreDNS**.

| Type | Reachable From | Use |
| :--- | :--- | :--- |
| **ClusterIP** (default) | Inside the cluster only | Internal services: databases, APIs called by other pods |
| **NodePort** | Every node's IP on a high port (30000–32767) | Quick tests, bare-metal setups |
| **LoadBalancer** | An external IP from the cloud (or a local stand-in) | Exposing one service directly to the internet |
| **Headless** (`clusterIP: None`) | DNS returns pod IPs directly | StatefulSets, databases that need stable per-pod names |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ports:
    - port: 80          # The Service's port
      targetPort: 8000  # The container's port
```

#### Ingress: HTTP Routing at the Edge
One LoadBalancer per service gets expensive. An **Ingress** describes HTTP routing rules (hostnames, paths, TLS) for many services behind one entry point, and an **ingress controller** (Traefik, HAProxy, Contour, NGINX Inc.'s controller, a cloud's own) implements them.

```mermaid
flowchart LR
    B["Browser"] --> LB["Load balancer"] --> IC["Ingress controller or Gateway"]
    IC -- "/" --> S1["Service: web"]
    IC -- "/api" --> S2["Service: api"]
    S1 --> P1["web pods"]
    S2 --> P2["api pods"]
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  rules:
    - host: tally.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: {name: web, port: {number: 80}}
```

> [!IMPORTANT]
> **The community ingress-nginx controller was retired in March 2026.** For years it was the default choice in tutorials, so you'll still see it everywhere, but it no longer receives fixes, including security fixes. Don't start new projects on it. Use another maintained controller or, better, the Gateway API.

#### The Gateway API: Ingress, Grown Up
The **Gateway API** is the official successor to Ingress. It splits one overloaded object into roles: a **GatewayClass** (which implementation, chosen by the platform team), a **Gateway** (a listener on a port, owned by cluster operators) and **HTTPRoute**s (routing rules, owned by app teams). It also supports traffic splitting, header matching and non-HTTP protocols without the vendor-specific annotations that made Ingress messy.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
spec:
  parentRefs: [{name: main-gateway}]
  hostnames: ["tally.example.com"]
  rules:
    - backendRefs: [{name: web, port: 80}]
```

Ingress isn't deprecated as an API, so you'll keep meeting it, and Part 5 uses it because it's the simplest place to start. For new platforms, learn Gateway.

> **Try It Yourself (3 mins):** On any cluster, run `kubectl run tmp --rm -it --image=busybox:1.37 --restart=Never -- nslookup kubernetes.default`. That's CoreDNS resolving the API server's own Service.

---

### 29. Configuration and Health: ConfigMaps, Secrets, Probes, Requests and Limits

The same image should run in dev, staging and production. What changes between them is **configuration**, and Kubernetes keeps it outside the image.

#### ConfigMaps and Secrets
A **ConfigMap** holds non-sensitive settings; a **Secret** holds sensitive ones (passwords, tokens, keys). Both can be injected as environment variables or mounted as files.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  GREETING: "Hello"
  LOG_LEVEL: "info"
---
apiVersion: v1
kind: Secret
metadata:
  name: web-db
type: Opaque
stringData:                     # Plain text here; Kubernetes stores it base64-encoded
  PGPASSWORD: "change-me-not-a-real-password"
```

In the pod spec:

```yaml
envFrom:
  - configMapRef: {name: web-config}      # Every key becomes an env var
env:
  - name: PGPASSWORD
    valueFrom:
      secretKeyRef: {name: web-db, key: PGPASSWORD}
```

> [!WARNING]
> **Base64 is not encryption.** Anyone who can read a Secret can decode it with `base64 -d`. Protect Secrets with RBAC (Section 31), turn on encryption at rest for etcd in real clusters, and never commit Secret YAML with real values to Git. Tools like **Sealed Secrets**, **SOPS** and the **External Secrets Operator** (which syncs from a vault such as AWS Secrets Manager or HashiCorp Vault) solve the Git problem.

Environment variables are read once at startup, so changing a ConfigMap doesn't affect running pods; run `kubectl rollout restart deployment/web` afterward. (Mounted files do update, after a short delay.)

#### Probes: Is It Alive? Is It Ready?
The kubelet can check each container three ways:

| Probe | Question | If It Fails |
| :--- | :--- | :--- |
| **startupProbe** | Has the app finished starting? | Keep waiting (up to a limit), and hold off the other probes |
| **livenessProbe** | Is the process stuck beyond saving? | **Restart the container** |
| **readinessProbe** | Can it serve traffic right now? | **Remove it from Service endpoints** (no restart) |

```yaml
readinessProbe:
  httpGet: {path: /readyz, port: 8000}
  periodSeconds: 5
livenessProbe:
  httpGet: {path: /healthz, port: 8000}
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3
```

The golden rule: **liveness should check only the process itself, never its dependencies.** If your liveness probe checks the database and the database blips, Kubernetes restarts every web pod at once, turning a small outage into a big one. Put dependency checks in readiness instead.

#### Requests, Limits and QoS
- **Requests** are what the scheduler reserves for the container. A pod only lands on a node with enough unreserved CPU and memory.
- **Limits** are the hard ceiling. Exceed the CPU limit and you're **throttled** (slowed down); exceed the memory limit and you're **OOMKilled**.

```yaml
resources:
  requests: {cpu: 100m, memory: 128Mi}   # 100m = 0.1 of a CPU core
  limits:   {memory: 256Mi}
```

From those numbers Kubernetes assigns a **Quality of Service (QoS) class**, which decides who gets evicted first when a node runs low on memory:

| QoS Class | When | Eviction Order |
| :--- | :--- | :--- |
| **Guaranteed** | Every container has requests equal to limits for CPU and memory | Last |
| **Burstable** | At least one request or limit set, but not Guaranteed | Middle |
| **BestEffort** | No requests or limits at all | First |

A common, sensible pattern: always set requests, always set a memory limit, and think carefully before setting a CPU limit, since throttling causes mysterious latency.

> **Try It Yourself (3 mins):** Run `kubectl explain pod.spec.containers.resources` and `kubectl get pod <any-pod> -o jsonpath='{.status.qosClass}'` on a pod in your cluster.

---

### 30. Scaling and Workload Types: HPA, Storage, StatefulSets, Jobs and DaemonSets

Deployments are for stateless, always-on services. Kubernetes has other controllers for other shapes of work.

#### Horizontal Pod Autoscaling
A **HorizontalPodAutoscaler (HPA)** changes a Deployment's replica count based on metrics. It needs the **metrics-server** add-on (Section 33) and CPU requests on the pods, since utilization is measured as a percentage of the request.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: web}
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 70}
```

`kubectl get hpa -w` shows current versus target utilization. (The **Cluster Autoscaler** or **Karpenter** add nodes when pods can't fit; **KEDA** scales on queue length and other events.)

#### Storage: PV, PVC and StorageClass
- A **PersistentVolume (PV)** is a piece of real storage: a cloud disk, an NFS share, a local folder.
- A **PersistentVolumeClaim (PVC)** is a pod's *request* for storage: "I need 1 GiB, read-write by one node."
- A **StorageClass** tells Kubernetes how to create PVs on demand (**dynamic provisioning**). Cloud clusters create real disks; kind uses a local-path provisioner that makes folders on the node.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: data}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 1Gi}}
```

`kubectl get storageclass` shows what your cluster offers; the one marked `(default)` is used when a PVC doesn't name one.

#### StatefulSets: Pods with Identity
Databases need stable names and their own disks. A **StatefulSet** gives each pod a fixed name (`db-0`, `db-1`), a stable DNS name through a headless Service, and its own PVC from a `volumeClaimTemplates` section that survives pod restarts. Pods start and stop in order. You'll build one for Postgres in Section 37.

#### Jobs and CronJobs: Run to Completion
A **Job** runs pods until a task succeeds (a migration, a report), retrying up to `backoffLimit`. A **CronJob** creates Jobs on a schedule using cron syntax.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: {name: nightly-report}
spec:
  schedule: "0 3 * * *"            # 03:00 every day (cluster time zone, usually UTC)
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: busybox:1.37
              command: ["sh", "-c", "echo generating report; date"]
```

Test a CronJob without waiting: `kubectl create job --from=cronjob/nightly-report manual-run`.

#### DaemonSets: One per Node
A **DaemonSet** runs exactly one pod on every node (or every matching node): log collectors, monitoring agents, CNI plugins, storage drivers. Add a node and it gets one automatically.

---

### 31. Namespaces, RBAC and Network Policies

A cluster is usually shared by several apps and teams. Three features keep them from stepping on each other.

#### Namespaces
A **namespace** is a folder for resources. Names only have to be unique within one, and RBAC, quotas and network policies can be applied per namespace. `kube-system` holds the cluster's own components; `default` is where things land if you don't say otherwise (avoid using it for real work).

```bash
kubectl create namespace tally
kubectl get pods -n tally
kubectl get all -n tally          # "all" is actually most common types, not literally all
```

A **ResourceQuota** caps a namespace's total CPU, memory and object counts, and a **LimitRange** sets default requests and limits for pods that don't specify any.

#### RBAC: Who Can Do What
**Role-Based Access Control** has four objects:
- A **Role** lists allowed verbs (`get`, `list`, `watch`, `create`, `update`, `delete`) on resources in one namespace. A **ClusterRole** does the same cluster-wide.
- A **RoleBinding** grants a Role to users, groups or **ServiceAccounts** (identities for pods). A **ClusterRoleBinding** grants cluster-wide.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: pod-reader, namespace: tally}
rules:
  - apiGroups: [""]
    resources: [pods, pods/log]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: alex-reads-pods, namespace: tally}
subjects:
  - kind: User
    name: alex
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Check permissions without guessing:

```bash
kubectl auth can-i delete pods -n tally
kubectl auth can-i list secrets -n tally --as alex
```

Grant the least privilege that works. In particular, `list secrets` and `create pods` are much more powerful than they sound: a person who can create pods can usually mount any Secret in that namespace.

#### Pod Security
**Pod Security Admission** enforces one of three built-in profiles per namespace (`privileged`, `baseline`, `restricted`) with a label. `restricted` requires the habits from Section 23: non-root, no privilege escalation, dropped capabilities, and a `seccompProfile` (`RuntimeDefault` or `Localhost`).

```bash
kubectl label namespace tally pod-security.kubernetes.io/enforce=restricted
```

#### Network Policies
By default, **every pod can talk to every other pod** in the cluster. A **NetworkPolicy** acts as a per-pod firewall. A common pattern is "deny everything inbound, then allow what's needed":

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: db-allow-web-only, namespace: tally}
spec:
  podSelector: {matchLabels: {app: db}}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {matchLabels: {app: web}}
      ports:
        - port: 5432
```

Only `web` pods can now reach the database on port 5432. Policies are enforced by the CNI plugin; Calico and Cilium do it, and current versions of kind's default plugin, kindnet, do too. If your plugin doesn't support them, policies are silently ignored, so test that they actually block traffic.

> **Try It Yourself (5 mins):** In any cluster, run `kubectl auth can-i --list` to see everything your current identity can do. On kind, you're cluster-admin, so the answer is "everything," which is exactly why you shouldn't use that identity for apps.

---

### 32. Packaging and Delivery: Helm, Kustomize and GitOps

Once an app needs a dozen YAML files across three environments, copy-pasting stops scaling.

#### Helm: The Package Manager
**Helm** bundles Kubernetes YAML into a **chart**: templates plus a `values.yaml` of settings. Installing a chart creates a **release** you can upgrade and roll back. It's how most third-party software is installed on Kubernetes.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
helm list -A
helm upgrade monitoring prometheus-community/kube-prometheus-stack -n monitoring -f my-values.yaml
helm rollback monitoring 1 -n monitoring
helm uninstall monitoring -n monitoring
```

`helm show values <chart>` prints every setting a chart accepts, and `helm template` renders the YAML without installing it, which is the best way to see what a chart will actually do. Write your own with `helm create mychart`.

#### Kustomize: Patches, Not Templates
**Kustomize** is built into kubectl (`kubectl apply -k`). Instead of templating, it takes plain YAML (a **base**) and applies environment-specific **overlays** on top.

```yaml
# k8s/overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: tally-prod
resources:
  - ../../base
images:
  - name: tally
    newName: ghcr.io/alex/tally
    newTag: "1.1"
patches:
  - path: replicas-patch.yaml
```

```bash
kubectl kustomize k8s/overlays/prod     # Preview the final YAML
kubectl apply -k k8s/overlays/prod
```

Rule of thumb: **Helm to install other people's software; Kustomize (or a simple chart) for your own apps.** Many teams use both.

#### GitOps: Git Is the Source of Truth
With **GitOps**, nobody runs `kubectl apply` against production. Instead, the desired state lives in a Git repo, and an agent inside the cluster continuously reconciles the cluster to match it. That's the controller loop from Section 24, applied to your whole platform. Every change is a pull request, reviewed and auditable, and rollback is `git revert`. (*The Pro Enough Guide to Git & GitHub* covers the PR workflow.)

```mermaid
flowchart LR
    Dev["Engineer"] -- "pull request" --> Git["Git repo (manifests)"]
    CI["CI pipeline"] -- "builds image, bumps tag" --> Git
    Agent["Argo CD or Flux (in cluster)"] -- "watches" --> Git
    Agent -- "applies changes" --> K["Cluster"]
```

The two leading tools are both CNCF graduated projects:
- **Argo CD:** A rich web UI showing every app's sync status and resource tree; very popular with app teams.
- **Flux:** A set of lightweight controllers driven entirely by YAML and the CLI; popular with platform teams.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get pods -w
```

> **Try It Yourself (10 mins):** Take the `hello` Deployment from Section 26, save it as `base/deployment.yaml` with a `kustomization.yaml` listing it, and create an overlay that changes `replicas` to 5. Compare `kubectl kustomize` output for both.

---

### 33. Observability, Managed Kubernetes, and When You Don't Need Kubernetes

#### Seeing What's Happening
**Metrics.** The **metrics-server** add-on powers `kubectl top` and the HPA. Many managed clusters include it; on kind, install it and allow the kubelets' self-signed certificates:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl top nodes
kubectl top pods -A
```

(The insecure-TLS flag is a local-lab shortcut only.) For history, dashboards and alerts, the standard stack is **Prometheus** (scrapes and stores time-series metrics) plus **Grafana** (dashboards), installed together by the `kube-prometheus-stack` Helm chart from Section 32. Then `kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80` and browse to `localhost:3000`.

**Logs.** `kubectl logs` only shows what's on the node right now, and it's gone when the pod is deleted. Real clusters ship logs to a central store: **Loki**, Elasticsearch/OpenSearch, or a cloud service, usually via a DaemonSet agent like Fluent Bit or Grafana Alloy. **Traces** (following one request across services) come from **OpenTelemetry**.

#### Managed Kubernetes
Running the control plane yourself (etcd backups, upgrades, certificates) is real work. Clouds will do it for you:

The big three are **EKS** (AWS), **GKE** (Google Cloud, whose Autopilot mode bills per pod and hides nodes entirely) and **AKS** (Azure); DigitalOcean, Akamai/Linode and others offer simpler, cheaper options for small projects.

You still own your workloads, node sizes, upgrades of your add-ons, security settings and the bill. Kubernetes releases a new minor version roughly three times a year and supports each for about a year, so plan for regular upgrades.

#### When You Don't Need Kubernetes
Kubernetes solves problems of **scale and change**. If you don't have them, it adds cost and complexity for nothing. Consider something simpler when:
- **It's one app with a small team.** A VM with Docker Compose (Section 20), or a platform-as-a-service like Fly.io, Render, Railway or Heroku.
- **You just want to run a container somewhere.** **Google Cloud Run**, **AWS App Runner** or **ECS on Fargate**, and **Azure Container Apps** run containers and scale them, even to zero, with no cluster to manage.
- **It's event-driven glue.** Serverless functions (AWS Lambda, Cloudflare Workers).
- **Nobody on the team wants to be on call for the cluster.**

Reach for Kubernetes when you have many services, several teams, a need for portability across clouds, or an organization that already runs it well. And learn it anyway: it's where a huge share of the industry's workloads live, so you'll meet it in your career whether or not your side project needs it.

---

## Part 5: The Running Scenario — One App, Four Homes

### Taking Tally from a VM to Kubernetes (Sections 34–38)

Here's a journey you'll repeat many times in your career. You have a small web app, **Tally**: a Python (Flask) service that counts visits in a PostgreSQL database and reports which copy of itself answered. You'll run it four ways, each one fixing the pain of the last:

```mermaid
flowchart LR
    A["34. VM: install by hand"] --> B["35. Docker image"]
    B --> C["36. Docker Compose: app + db"]
    C --> D["37. kind cluster: Deployment, Service, Ingress"]
    D --> E["38. Rolling update and rollback"]
```

Make a project folder and work from it throughout. *(Outputs are trimmed examples; your names, IDs and addresses will differ. Passwords here are throwaway lab values, never reuse them.)*

### 34. Home 1: Tally on a Virtual Machine

**The problem:** You need Tally running somewhere other than your laptop, the old-fashioned way.

First, the app. Create `tally/app.py`:

```python
import os
import socket

import psycopg
from flask import Flask, jsonify

app = Flask(__name__)
GREETING = os.environ.get("GREETING", "Hello")
VERSION = os.environ.get("APP_VERSION", "dev")
CREATE = "CREATE TABLE IF NOT EXISTS visits (id serial PRIMARY KEY, at timestamptz DEFAULT now())"


def connect():
    # psycopg reads PGHOST, PGUSER, PGPASSWORD and PGDATABASE from the environment
    return psycopg.connect(connect_timeout=3)


@app.get("/")
def index():
    with connect() as conn:
        conn.execute(CREATE)
        conn.execute("INSERT INTO visits DEFAULT VALUES")
        count = conn.execute("SELECT count(*) FROM visits").fetchone()[0]
    return jsonify(message=f"{GREETING} from Tally!", visits=count,
                   version=VERSION, served_by=socket.gethostname())


@app.get("/healthz")
def healthz():
    return "ok"          # Liveness: the process is up. No database check on purpose.


@app.get("/readyz")
def readyz():
    try:
        with connect() as conn:
            conn.execute("SELECT 1")
        return "ready"
    except psycopg.Error:
        return "database unavailable", 503
```

And `tally/requirements.txt`:

```text
flask>=3.1,<4
gunicorn>=23,<24
psycopg[binary]>=3.2,<4
```

Notice the design choices that will pay off later: configuration comes **only from environment variables**, logs go to stdout, and there are separate **liveness** (`/healthz`) and **readiness** (`/readyz`) endpoints (Section 29).

Now a VM. Multipass (Section 11) makes an Ubuntu LTS VM in one line:

```bash
cd tally
multipass launch lts --name tally-vm --cpus 2 --memory 2G --disk 10G
multipass transfer app.py requirements.txt tally-vm:/home/ubuntu/
multipass shell tally-vm
```

Inside the VM, install everything by hand:

```bash
sudo apt update && sudo apt install -y python3-venv postgresql
sudo -u postgres psql -c "CREATE USER tally WITH PASSWORD 'lab-only-pw';"
sudo -u postgres psql -c "CREATE DATABASE tally OWNER tally;"
python3 -m venv ~/venv && ~/venv/bin/pip install -r requirements.txt
export PGHOST=localhost PGUSER=tally PGPASSWORD=lab-only-pw PGDATABASE=tally
~/venv/bin/gunicorn --bind 0.0.0.0:8000 app:app
```

From a second terminal on your laptop:

```bash
multipass info tally-vm | grep IPv4        # e.g. 192.168.64.5
curl http://192.168.64.5:8000/
```

```text
{"message":"Hello from Tally!","served_by":"tally-vm","version":"dev","visits":1}
```

It works. Now be honest about the pain:
- **Snowflake setup:** Six manual commands that nobody wrote down. The next VM will differ.
- **Versions drift:** Whatever Python and Postgres the Ubuntu release ships is what you got.
- **No supervision:** Close the terminal and Tally dies. (You'd add a systemd unit next, as in *The Pro Enough New User's Guide to Linux*.)
- **Heavy:** A whole OS to run 40 lines of Python.

Press `Ctrl+C`, `exit`, and clean up with `multipass delete --purge tally-vm`.

---

### 35. Home 2: Tally as a Docker Image

**The fix:** Capture the setup in a Dockerfile so the environment is code, versioned in Git and identical everywhere.

`tally/Dockerfile` uses every habit from Section 16:

```dockerfile
# syntax=docker/dockerfile:1

# ---- Build stage: create a virtualenv with the dependencies ----
FROM python:3.13-slim AS build
RUN python -m venv /venv
ENV PATH="/venv/bin:$PATH"
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

# ---- Final stage: just the runtime, the venv and the code ----
FROM python:3.13-slim
ENV PATH="/venv/bin:$PATH" PYTHONUNBUFFERED=1
RUN useradd --create-home --uid 10001 app
WORKDIR /app
COPY --from=build /venv /venv
COPY app.py .
# Put fast-changing build args late so version bumps don't bust the /venv layer cache
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
USER 10001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"]
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

And `tally/.dockerignore`:

```text
.git
.venv
__pycache__/
*.pyc
.env
k8s/
compose.yaml
```

Build it, baking in a version number:

```bash
docker build --build-arg APP_VERSION=1.0 -t tally:1.0 .
docker image ls tally
```

Tally needs a database, so run both on a private network (Section 19):

```bash
docker network create tallynet
docker run -d --name db --network tallynet \
  -e POSTGRES_USER=tally -e POSTGRES_PASSWORD=lab-only-pw -e POSTGRES_DB=tally \
  -v tallydata:/var/lib/postgresql postgres:18
docker run -d --name web --network tallynet -p 127.0.0.1:8000:8000 \
  -e PGHOST=db -e PGUSER=tally -e PGPASSWORD=lab-only-pw -e PGDATABASE=tally \
  tally:1.0
curl localhost:8000/
```

```text
{"message":"Hello from Tally!","served_by":"5f2c9a1e7b3d","version":"1.0","visits":1}
```

`served_by` is now the container ID (its hostname). After about 30 seconds, `docker ps` shows `(healthy)` next to `web`.

Better: the environment is reproducible and the image runs anywhere. Still painful: two long commands in the right order, a network to remember, and passwords typed on the command line. Clean up:

```bash
docker rm -f web db && docker network rm tallynet && docker volume rm tallydata
```

---

### 36. Home 3: Tally with Docker Compose

**The fix:** Describe both services, their network, volume and startup order in one file.

`tally/compose.yaml`:

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_USER: tally
      POSTGRES_DB: tally
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD in .env}
    volumes:
      - dbdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U tally -d tally"]
      interval: 5s
      timeout: 3s
      retries: 10

  web:
    build:
      context: .
      args:
        APP_VERSION: "1.0"
    image: tally:1.0
    environment:
      PGHOST: db
      PGUSER: tally
      PGDATABASE: tally
      PGPASSWORD: ${DB_PASSWORD}
      GREETING: Hello
    ports:
      - "127.0.0.1:8000:8000"
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

volumes:
  dbdata:
```

The password comes from a `.env` file that stays out of Git (it's in `.dockerignore`; add it to `.gitignore` too). The `:?` syntax makes Compose stop with a clear error if it's missing.

```bash
echo "DB_PASSWORD=lab-only-pw" > .env
docker compose up -d --build
docker compose ps
```

```text
NAME          IMAGE         SERVICE   STATUS                    PORTS
tally-db-1    postgres:18   db        Up 12 seconds (healthy)   5432/tcp
tally-web-1   tally:1.0     web       Up 6 seconds (healthy)    127.0.0.1:8000->8000/tcp
```

```bash
curl localhost:8000/                 # visits: 1
docker compose restart web
curl localhost:8000/                 # visits: 2 (the data lives in the volume)
docker compose logs web --tail 5
```

This is a genuinely good setup for development, and for a small production app on a single VM. What it can't do: spread copies across machines, replace crashed hosts, or roll out a new version without a blip. That's the next home. Shut it down (keeping the image) with `docker compose down -v`.

> [!TIP]
> **Keep `compose.yaml` even after you move to Kubernetes.** It remains the fastest way for a teammate to run the app locally, and many teams use Compose for dev and Kubernetes for production.

---

### 37. Home 4: Tally on a kind Cluster

**The fix:** Hand Kubernetes the desired state, and let it keep three copies of Tally running, healthy and reachable.

#### Step 1: A Three-Node Cluster
`tally/kind-cluster.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

```bash
kind create cluster --name tally --config kind-cluster.yaml
kubectl get nodes
```

```text
NAME                  STATUS   ROLES           AGE   VERSION
tally-control-plane   Ready    control-plane   60s   v1.3x.x
tally-worker          Ready    <none>          40s   v1.3x.x
tally-worker2         Ready    <none>          40s   v1.3x.x
```

#### Step 2: Load Your Image and Start the Load Balancer Helper
kind nodes can't see the images on your laptop, so copy `tally:1.0` into them:

```bash
kind load docker-image tally:1.0 --name tally
```

For LoadBalancer and Ingress support, kind's project provides **cloud-provider-kind**, a small program that runs on your host next to the cluster (version 0.9 or newer handles Ingress with no extra controller). Install it and leave it running in its own terminal:

```bash
brew install cloud-provider-kind        # or: go install sigs.k8s.io/cloud-provider-kind@latest
sudo cloud-provider-kind                # macOS and WSL2 need sudo; Linux usually works without
```

*(On Windows, run it from an Administrator terminal.)*

#### Step 3: The Manifests
Create a `tally/k8s/` folder with five files. `kubectl apply -f k8s/` applies them in file-name order.

`k8s/00-namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: tally
  labels:
    pod-security.kubernetes.io/enforce: baseline
```

`k8s/10-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tally-config
  namespace: tally
data:
  PGHOST: db
  PGUSER: tally
  PGDATABASE: tally
  GREETING: Hello
---
apiVersion: v1
kind: Secret
metadata:
  name: tally-db
  namespace: tally
type: Opaque
stringData:
  password: lab-only-pw          # Lab value. In real life: Sealed Secrets or External Secrets
```

`k8s/20-db.yaml`, a StatefulSet with its own disk and a headless Service so the database is reachable as `db`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: tally
spec:
  clusterIP: None
  selector: {app: db}
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
  namespace: tally
spec:
  serviceName: db
  replicas: 1
  selector:
    matchLabels: {app: db}
  template:
    metadata:
      labels: {app: db}
    spec:
      containers:
        - name: postgres
          image: postgres:18
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              valueFrom: {configMapKeyRef: {name: tally-config, key: PGUSER}}
            - name: POSTGRES_DB
              valueFrom: {configMapKeyRef: {name: tally-config, key: PGDATABASE}}
            - name: POSTGRES_PASSWORD
              valueFrom: {secretKeyRef: {name: tally-db, key: password}}
          readinessProbe:
            exec: {command: ["pg_isready", "-U", "tally", "-d", "tally"]}
            periodSeconds: 5
          resources:
            requests: {cpu: 100m, memory: 256Mi}
            limits: {memory: 512Mi}
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests: {storage: 1Gi}
```

`k8s/30-web.yaml`, the Deployment and its Service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: tally
  annotations:
    kubernetes.io/change-cause: "Initial release 1.0"
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
  template:
    metadata:
      labels: {app: web}
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: web
          image: tally:1.0
          imagePullPolicy: IfNotPresent     # Use the image kind loaded; don't try a registry
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef: {name: tally-config}
          env:
            - name: PGPASSWORD
              valueFrom: {secretKeyRef: {name: tally-db, key: password}}
          readinessProbe:
            httpGet: {path: /readyz, port: 8000}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /healthz, port: 8000}
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {memory: 256Mi}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: tally
spec:
  selector: {app: web}
  ports:
    - port: 80
      targetPort: 8000
```

`k8s/40-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: tally
spec:
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: {number: 80}
```

#### Step 4: Apply and Watch It Converge

```bash
kubectl apply -f k8s/
kubectl get pods -n tally -o wide -w        # Ctrl+C once all are Running and READY 1/1
```

```text
NAME                   READY   STATUS    RESTARTS   AGE   NODE
db-0                   1/1     Running   0          40s   tally-worker2
web-6f8d7c9b5d-2kqzx   1/1     Running   0          40s   tally-worker
web-6f8d7c9b5d-8wm4n   1/1     Running   0          40s   tally-worker2
web-6f8d7c9b5d-lt7cp   1/1     Running   0          40s   tally-worker
```

Web pods may briefly show `0/1` until Postgres is ready: that's the readiness probe holding traffic back, exactly as designed.

#### Step 5: Reach It

```bash
kubectl get ingress -n tally                # ADDRESS is filled in by cloud-provider-kind
```

- **On Linux:** `curl http://<ADDRESS>/` works directly.
- **On macOS and Windows,** kind's nodes live inside Docker's VM, so that address isn't reachable from your host. cloud-provider-kind publishes it on a `localhost` port instead: find it with `docker ps --filter name=kindccm --format '{{.Names}} {{.Ports}}'` and `curl http://localhost:<port>/`.
- **Anywhere, as a fallback:** `kubectl -n tally port-forward svc/web 8080:80`, then `curl localhost:8080/`.

```bash
for i in 1 2 3 4 5 6; do curl -s http://<ADDRESS>/; echo; done
```

```text
{"message":"Hello from Tally!","served_by":"web-6f8d7c9b5d-2kqzx","version":"1.0","visits":1}
{"message":"Hello from Tally!","served_by":"web-6f8d7c9b5d-lt7cp","version":"1.0","visits":2}
{"message":"Hello from Tally!","served_by":"web-6f8d7c9b5d-8wm4n","version":"1.0","visits":3}
```

Three pods, one shared database, load-balanced by the Service. Now delete a pod and keep curling: `kubectl delete pod -n tally -l app=web --wait=false` and the replacements appear within seconds, with the count unbroken. *(If you curl through `port-forward`, you'll always hit one pod: port-forward picks a single pod rather than load-balancing.)*

---

### 38. Shipping Changes: A Rolling Update and a Rollback

**The problem:** You need to ship version 1.1 and change the greeting, without any downtime, and with an undo button.

#### A Config Change
Edit `GREETING: Hello` to `GREETING: Howdy` in `k8s/10-config.yaml`, then:

```bash
kubectl apply -f k8s/10-config.yaml
kubectl rollout restart deployment/web -n tally   # Env vars are read at startup (Section 29)
```

#### A Rolling Update to 1.1
Build and load a new image, then point the Deployment at it:

```bash
docker build --build-arg APP_VERSION=1.1 -t tally:1.1 .
kind load docker-image tally:1.1 --name tally
kubectl -n tally set image deployment/web web=tally:1.1
kubectl -n tally annotate deployment/web kubernetes.io/change-cause="Release 1.1" --overwrite
kubectl -n tally rollout status deployment/web
```

```text
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
deployment "web" successfully rolled out
```

In a second terminal, run a loop during the rollout to watch zero-downtime traffic shift (use your `cloud-provider-kind` address; `port-forward` won't work here because it pins to one pod and drops as soon as that pod terminates — if you skipped `cloud-provider-kind`, run the loop inside the cluster with `kubectl -n tally run curl --rm -it --image=curlimages/curl --restart=Never -- sh -c 'while true; do curl -s http://web/; echo; sleep 0.5; done'`):

```bash
while true; do curl -s http://<ADDRESS>/ | grep -o '"version":"[0-9.]*"'; sleep 0.5; done
```

You'll see `1.0` and `1.1` interleave, then only `1.1`, because `maxUnavailable: 0` plus the readiness probe means an old pod only leaves after a new one is ready. *(Under heavy production traffic, also add a short `lifecycle.preStop` delay such as `sleep 5`: Kubernetes removes the pod from Service endpoints and sends `SIGTERM` in parallel, so a brief pause lets load balancers finish updating before the app stops accepting connections.)*

#### A Bad Release, and the Undo Button
Now ship a mistake: a tag that was never built.

```bash
kubectl -n tally set image deployment/web web=tally:1.2
kubectl -n tally annotate deployment/web kubernetes.io/change-cause="Release 1.2 (oops)" --overwrite
kubectl -n tally get pods
```

```text
NAME                   READY   STATUS             RESTARTS   AGE
web-5b7f9d8c6-q2x9z    0/1     ImagePullBackOff   0          45s
web-7d9c4f6b8-4hz2k    1/1     Running            0          6m
web-7d9c4f6b8-9tqvn    1/1     Running            0          6m
web-7d9c4f6b8-xk3lp    1/1     Running            0          6m
```

The new pod can't pull its image (`kubectl describe pod` shows why), so it never becomes ready, so the rollout stalls, and **the three 1.1 pods keep serving traffic.** Your curl loop never noticed. Roll back:

```bash
kubectl -n tally rollout history deployment/web
kubectl -n tally rollout undo deployment/web
kubectl -n tally rollout status deployment/web
```

```text
REVISION  CHANGE-CAUSE
1         Initial release 1.0
2         Initial release 1.0
3         Release 1.1
4         Release 1.2 (oops)
deployment.apps/web rolled back
```

Revision 2 is the earlier `rollout restart` (it reused the old change-cause). The broken ReplicaSet scales to zero and you're back on 1.1, which now shows up as revision 5.

> **Try It Yourself (5 mins):** Scale up and break things: `kubectl -n tally scale deployment/web --replicas=5`, then `docker stop tally-worker` to "lose" a node. Watch `kubectl get pods -n tally -o wide -w` for a few minutes as Kubernetes marks the node NotReady and reschedules its pods. `docker start tally-worker` brings it back. When you're done, `kind delete cluster --name tally` removes everything, and you can stop cloud-provider-kind with `Ctrl+C`.

---

## Part 6: Operations — Keeping It Running

### 39. Day-2 Operations: A Pro Enough Checklist

"Day 1" is getting it running. "Day 2" is everything after: patches, backups, upgrades and the bill. These habits separate a demo from a service.

| Area | Habit | Why |
| :--- | :--- | :--- |
| **Images** | Rebuild on a schedule (weekly is common), even with no code change; scan in CI | Base images get security fixes only if you rebuild |
| **Config** | Everything in Git: Dockerfiles, Compose, manifests, Helm values | The cluster can be rebuilt from the repo |
| **Secrets** | Out of Git and out of images; rotate them | Leaked secrets are the most common real-world breach |
| **Backups** | Database dumps off the cluster; etcd snapshots if you run the control plane; VM backups to another disk; **test a restore** | An untested backup is a hope, not a backup |
| **Upgrades** | Keep Kubernetes within its supported versions; upgrade one minor version at a time; read the deprecation notes | Skipping versions isn't supported and removed APIs break manifests |
| **Observability** | Metrics, central logs and an alert that actually pages someone | You should hear about outages before your users tell you |
| **Cost** | Delete idle clusters, unattached disks and old snapshots; right-size requests | Cloud bills grow quietly |

> [!TIP]
> **Upgrading a local cluster is easy: don't.** kind and k3d clusters are disposable. Delete and recreate them with a newer node image, and reapply your manifests. If that's painful, your manifests aren't really your source of truth yet.

---

### 40. The "Something Broke, Now What?" Playbook

When a container or pod misbehaves, resist the urge to randomly restart things. Work outside-in: **status → events → logs → inside.**

```mermaid
flowchart TD
    S["kubectl get pods: what is the STATUS?"] --> P{"Pending?"}
    P -- "yes" --> PE["describe pod: scheduling events (resources, PVC, taints)"]
    P -- "no" --> I{"ImagePullBackOff or ErrImagePull?"}
    I -- "yes" --> IE["Check image name, tag, registry auth, architecture"]
    I -- "no" --> C{"CrashLoopBackOff or restarts climbing?"}
    C -- "yes" --> CE["logs --previous; describe: exit code, OOMKilled, probes"]
    C -- "no" --> R{"Running but not working?"}
    R -- "yes" --> RE["READY 0/1? Service selector, endpoints, ports, DNS"]
```

The four commands that solve most problems:

```bash
kubectl get pods -n tally -o wide                        # Status, restarts, node
kubectl describe pod <pod> -n tally                      # Read the Events at the bottom!
kubectl logs <pod> -n tally --previous                   # Logs from the crashed run
kubectl get events -n tally --sort-by=.lastTimestamp     # Everything that happened recently
```

#### CrashLoopBackOff
**What it means:** The container starts, exits, and Kubernetes restarts it with growing delays (up to five minutes). It's a symptom, not a cause.
**Look at:** `kubectl logs <pod> --previous` (the current run may have no logs yet) and the **Last State** and exit code in `describe` (the table in Section 22 applies).
**Usual causes:** missing env var or Secret, can't reach the database, bad command or entrypoint, a liveness probe that fails too early (so Kubernetes kills a healthy-but-slow app; add a `startupProbe` or raise `initialDelaySeconds`), or the app exiting because it was written as a one-shot script.

#### ImagePullBackOff / ErrImagePull
**What it means:** The kubelet can't download the image.
**Look at:** the `Failed to pull image` event in `describe`.
**Usual causes:** a typo in the name or tag; a tag that was never pushed (Section 38); a private registry with no `imagePullSecrets`; Docker Hub rate limits; on kind, forgetting `kind load docker-image` or using `:latest`, which defaults `imagePullPolicy` to `Always` and makes Kubernetes ignore the loaded copy.

#### Pending
**What it means:** The scheduler can't place the pod anywhere.
**Look at:** the `FailedScheduling` event, which says exactly why ("0/3 nodes are available: 3 Insufficient memory").
**Usual causes:** requests bigger than any node's free capacity (lower them, or add nodes); a PVC that can't bind (`kubectl get pvc`; no default StorageClass, or the wrong access mode); node selectors, affinity or taints that no node satisfies; a ResourceQuota that's full.

#### OOMKilled
**What it means:** The container used more memory than its limit, and the kernel killed it (exit code `137`, Section 22).
**Look at:** `Last State: Terminated, Reason: OOMKilled` in `describe`; `kubectl top pod` for real usage.
**Fixes:** raise the memory limit to fit real usage plus headroom; make the runtime respect the limit (JVM `-XX:MaxRAMPercentage`, fewer Gunicorn workers, Node's `--max-old-space-size`); then look for an actual leak.

#### Port and DNS Problems
**Symptoms:** "connection refused," timeouts, or `could not translate host name`.
**Work through the chain:**
1. **Is the app listening on `0.0.0.0` and the right port?** `kubectl exec <pod> -- ss -tlnp` (or use netshoot, Section 22). An app bound to `127.0.0.1` is unreachable from outside its pod.
2. **Do the ports line up?** containerPort = Service `targetPort`; Ingress backend port = Service `port`.
3. **Does the Service find the pods?** `kubectl get endpointslices -n tally -l kubernetes.io/service-name=web`. Empty means the selector doesn't match the pod labels, or the pods aren't ready.
4. **Does DNS resolve?** `kubectl run tmp -n tally --rm -it --image=busybox:1.37 --restart=Never -- nslookup db`. Across namespaces, use `db.tally`.
5. **Is a NetworkPolicy blocking it?** `kubectl get networkpolicy -n tally`.

The Docker equivalents: same network? Using the service name rather than `localhost`? `-p` in the right order? Bound to `0.0.0.0` inside the container?

#### "Works on My Machine"
Containers shrink this problem, but don't erase it. Compare, in order:
- **Same image?** Compare registry manifest digests (`docker image inspect --format '{{.RepoDigests}}'` — or `docker buildx imagetools inspect <image>` — against `imageID` in `kubectl get pod -o yaml`), not tags. *(Don't use Docker's `{{.Id}}`: on the classic image store that's the local config hash, which won't match the manifest digest in Kubernetes `imageID`.)*
- **Same architecture?** `exec format error` means an arm64 image on amd64 or vice versa; build multi-platform (Section 17).
- **Same config?** Diff the environment: `docker exec web env` versus `kubectl exec <pod> -- env`. Missing Secrets and ConfigMap keys are common.
- **Same dependencies?** A database version, an external API, a feature flag.
- **Same resources and permissions?** A laptop has no memory limit and runs as you; the cluster has a 256Mi limit, a read-only filesystem and a non-root user.
- **Same data?** An empty dev database hides bugs a full production one reveals.

> [!CAUTION]
> **The golden rule for fixes from the internet or an AI: never apply a command you can't explain**, especially anything with `--privileged`, `cluster-admin`, `delete --all`, `--force --grace-period=0`, or a `curl ... | sh` installer. AI assistants are great Kubernetes tutors, but they can be confidently wrong, and the cluster won't double-check for you. Ask "what does each part of this do?" first.

> **Try It Yourself (15 mins):** On your kind cluster from Part 5, cause and fix each failure on purpose: set a nonexistent image tag (ImagePullBackOff); set `PGHOST` to `nope` in the ConfigMap and restart (pods stay `0/1` because `/readyz` fails; what do the logs say?); set the web memory request to `64Gi` (Pending); and change the Service selector to `app: webb` (empty endpoints). Use only the four commands above to diagnose each one.

---

## Appendix A: The "Pro Enough" VMs, Docker & Kubernetes Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Virtual Machines
| Task | Command | Notes |
| :--- | :--- | :--- |
| Is hardware virtualization on? | `lscpu` (look for the Virtualization line) | VT-x or AMD-V = yes (Section 4) |
| List / start / stop a libvirt VM | `virsh list --all` / `virsh start vm` / `virsh shutdown vm` | `destroy` = power off, not delete |
| Snapshot and revert | `virsh snapshot-create-as vm name` / `virsh snapshot-revert vm name` | Not a backup (Section 9) |
| Inspect or convert a disk | `qemu-img info d.qcow2` / `qemu-img convert -O qcow2 a.vmdk b.qcow2` | |
| Quick Ubuntu VM | `multipass launch lts --name x --cloud-init ci.yaml` | `multipass delete --purge x` |
| Vagrant lifecycle | `vagrant up` / `vagrant ssh` / `vagrant destroy -f` | |

### Containers: Running and Debugging
| Task | Command | Notes |
| :--- | :--- | :--- |
| Run in background, publish a port | `docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.29` | host:container |
| Throwaway interactive shell | `docker run --rm -it alpine sh` | |
| List / logs / shell | `docker ps -a` / `docker logs -f web` / `docker exec -it web sh` | |
| Exit code and OOM flag | `docker inspect web --format '{{.State.ExitCode}} {{.State.OOMKilled}}'` | 137 = killed |
| Live resource use | `docker stats` | |
| Borrow a toolbox | `docker run --rm -it --network container:web nicolaka/netshoot` | Section 22 |
| Which engine am I using? | `docker context ls` | Section 21 |

### Images and Registries
| Task | Command | Notes |
| :--- | :--- | :--- |
| Build with a tag | `docker build -t app:1.0 .` | Add `--build-arg K=V` |
| Lint the Dockerfile | `docker build --check .` / `hadolint Dockerfile` | |
| See layers | `docker image history app:1.0` | |
| Multi-arch build and push | `docker buildx build --platform linux/amd64,linux/arm64 -t REG/app:1.0 --push .` | Section 17 |
| Inspect a remote image | `docker buildx imagetools inspect REG/app:1.0` | Shows digest and platforms |
| Tag, log in, push | `docker tag app:1.0 ghcr.io/alex/app:1.0` / `docker push ...` | `--password-stdin` for login |
| Scan | `docker scout cves app:1.0` / `trivy image app:1.0` | Section 23 |

### Kubernetes: Clusters and Contexts
| Task | Command | Notes |
| :--- | :--- | :--- |
| Create / delete a kind cluster | `kind create cluster --name lab` / `kind delete cluster --name lab` | `--config` for multi-node |
| Load a local image into kind | `kind load docker-image app:1.0 --name lab` | Don't use `:latest` |
| Which cluster am I on? | `kubectl config get-contexts` | `use-context` to switch |

### Kubernetes: Everyday kubectl
| Task | Command | Notes |
| :--- | :--- | :--- |
| Apply / preview / delete | `kubectl apply -f dir/` / `kubectl diff -f dir/` / `kubectl delete -f dir/` | `-k` for Kustomize |
| List with detail | `kubectl get pods -o wide -w` | `-A` all namespaces |
| Why isn't it working? | `kubectl describe pod p` | Read the Events |
| Logs | `kubectl logs p -f` / `kubectl logs p --previous` | `-l app=web` for many |
| Shell / port-forward | `kubectl exec -it p -- sh` / `kubectl port-forward svc/web 8080:80` | |
| Recent events | `kubectl get events --sort-by=.lastTimestamp` | |
| Field docs | `kubectl explain deploy.spec.strategy` | |
| Starter YAML | `kubectl create deploy web --image=nginx:1.29 --dry-run=client -o yaml` | |
| Resource use | `kubectl top pods` | Needs metrics-server |
| Permissions check | `kubectl auth can-i delete pods --as alex` | Section 31 |

### Kubernetes: Rollouts and Packaging
| Task | Command | Notes |
| :--- | :--- | :--- |
| Update image / watch | `kubectl set image deploy/web web=app:1.1` / `kubectl rollout status deploy/web` | |
| History / undo | `kubectl rollout history deploy/web` / `kubectl rollout undo deploy/web` | `--to-revision=N` |
| Restart pods (pick up config) | `kubectl rollout restart deploy/web` | |
| Scale | `kubectl scale deploy/web --replicas=5` | Or an HPA |
| Run a CronJob now | `kubectl create job --from=cronjob/nightly manual-1` | |
| Helm install / upgrade / rollback | `helm upgrade --install rel repo/chart -n ns --create-namespace` / `helm rollback rel 1` | `helm template` to preview |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool in this guide, in plain English.

### A
- **AKS (Azure Kubernetes Service):** Microsoft Azure's managed Kubernetes.
- **Alpine:** A tiny Linux distribution popular as a container base; uses musl instead of glibc.
- **AMD-V / SVM:** AMD's hardware virtualization extensions.
- **AMI (Amazon Machine Image):** AWS's name for a VM image.
- **AppArmor / SELinux:** Linux security modules that restrict what a process may access.
- **Apple `container`:** Apple's open-source tool for running Linux containers on macOS, each in its own lightweight VM.
- **Argo CD:** A GitOps tool with a web UI that syncs a cluster to manifests in Git.
- **ARM64 / AArch64:** The 64-bit ARM CPU architecture used by Apple Silicon, Graviton and Raspberry Pi.

### B
- **Backing file:** A read-only base disk that a qcow2 file stores only its changes against.
- **Bind mount:** Mounting a host folder into a container.
- **Borg:** Google's internal cluster manager and Kubernetes' ancestor.
- **Bridge network:** A virtual switch connecting containers or VMs; also "bridged mode," which puts a VM on the physical LAN.
- **Build context:** The files sent to the builder by `docker build`.
- **BuildKit:** Docker's modern build engine (parallel stages, cache and secret mounts).
- **buildx:** The Docker CLI plugin for BuildKit features such as multi-platform builds.

### C
- **Caddy:** A web server and reverse proxy with automatic HTTPS.
- **Calico / Cilium / Flannel:** Popular CNI plugins; Calico and Cilium also enforce NetworkPolicies, and Cilium uses eBPF.
- **Capabilities:** Fine-grained slices of root's power that containers can drop.
- **cgroups (control groups):** The kernel feature that limits and meters CPU, memory, I/O and process counts.
- **Chainguard Images:** Minimal, frequently rebuilt container base images.
- **chroot:** A 1979 Unix call that changes a process's root directory; the ancestor of container filesystems.
- **cloud-init:** The first-boot configuration tool built into most cloud images.
- **cloud-provider-kind:** A host-side helper that gives kind clusters LoadBalancer, Ingress and Gateway support.
- **Cluster:** A set of machines managed together by Kubernetes.
- **Cluster Autoscaler / Karpenter:** Tools that add and remove nodes based on pending pods.
- **ClusterIP:** The default Service type, reachable only inside the cluster.
- **CNCF (Cloud Native Computing Foundation):** The Linux Foundation group that hosts Kubernetes and related projects.
- **CNI (Container Network Interface):** The plugin standard that gives pods networking (Calico, Cilium, Flannel, kindnet).
- **Cockpit:** A web UI for managing Linux servers and their VMs.
- **Colima:** A free CLI tool that runs a Docker or containerd VM on macOS and Linux.
- **ConfigMap:** A Kubernetes object holding non-secret configuration.
- **Container:** An isolated process tree sharing the host kernel, built from an image.
- **containerd:** The container runtime daemon under Docker and most Kubernetes nodes.
- **Context (kubectl / Docker):** A named target cluster or engine plus credentials.
- **Control plane:** The Kubernetes components that store state and make decisions.
- **Controller:** A loop that reconciles actual state toward desired state.
- **CoreDNS:** The DNS server inside Kubernetes clusters.
- **cosign:** Sigstore's tool for signing and verifying container images.
- **CrashLoopBackOff:** A pod status meaning a container keeps crashing and being restarted with growing delays.
- **CRI (Container Runtime Interface):** The API between the kubelet and container runtimes.
- **CRI-O:** A lightweight Kubernetes-only container runtime.
- **CronJob:** Runs Jobs on a schedule.
- **CVE (Common Vulnerabilities and Exposures):** A public ID for a known security flaw.

### D
- **DaemonSet:** Runs one pod per node.
- **Declarative:** Describing the desired end state rather than the steps.
- **Deployment:** Manages ReplicaSets and rolling updates for stateless apps.
- **Desired state:** What your manifests say should exist.
- **Digest:** An immutable `sha256:` hash identifying exact image contents.
- **Distroless:** Base images with only the runtime, no shell or package manager.
- **Docker Desktop:** Docker's app for macOS, Windows and Linux, including a Linux VM and optional Kubernetes.
- **Docker Engine / dockerd:** The Docker daemon and API.
- **Docker Hardened Images:** Docker's free, minimal, security-focused base images.
- **Docker Hub:** The default public image registry.
- **Docker Scout:** Docker's image vulnerability scanner.
- **Docker:** The company and toolset that popularized containers.
- **Dockerfile:** The recipe for building an image.
- **.dockerignore:** A file listing paths to exclude from the build context.
- **dockershim:** The removed adapter that let Kubernetes use Docker Engine directly.

### E
- **eBPF:** A Linux feature for running small sandboxed programs in the kernel, used for fast networking and observability.
- **ECR / Artifact Registry / ACR:** Container registries from AWS, Google Cloud and Azure.
- **ECS (Elastic Container Service):** AWS's own container orchestrator.
- **EKS (Elastic Kubernetes Service):** AWS's managed Kubernetes.
- **Elasticsearch / OpenSearch:** Search engines often used to store and query logs.
- **EndpointSlice:** The list of ready pod addresses behind a Service.
- **EPT / NPT:** Intel and AMD hardware support for fast VM memory translation.
- **etcd:** The consistent key-value store that holds all Kubernetes state.
- **Events:** Kubernetes' short-lived log of what happened to objects.
- **Exec form:** Writing `CMD`/`ENTRYPOINT` as a JSON array so the app runs as PID 1.
- **Exit code:** The number a process returns when it ends; 0 means success.
- **External Secrets Operator:** Syncs secrets from an external vault into Kubernetes Secrets.

### F
- **Fargate / Cloud Run / Container Apps / App Runner:** Cloud services that run containers without managing servers or clusters.
- **Firecracker:** AWS's microVM monitor used by Lambda and Fargate.
- **Flask / Gunicorn:** A small Python web framework, and the production web server that runs it (used by Tally).
- **Fluent Bit / Grafana Alloy:** Lightweight agents that collect and ship logs and metrics.
- **Flux:** A CNCF GitOps toolkit driven by YAML and a CLI.

### G
- **Gateway API:** The successor to Ingress (GatewayClass, Gateway, HTTPRoute).
- **GHCR (GitHub Container Registry):** GitHub's registry at `ghcr.io`.
- **GitOps:** Using Git as the source of truth, with an in-cluster agent applying changes.
- **GKE (Google Kubernetes Engine):** Google Cloud's managed Kubernetes; Autopilot mode manages nodes too.
- **Grafana:** A dashboard tool for metrics and logs.
- **Grype / Syft:** Anchore's open-source vulnerability scanner and SBOM generator.
- **gVisor:** A user-space kernel that sandboxes containers more strongly.

### H
- **glibc / musl:** Two implementations of the C standard library; most distros use glibc, Alpine uses musl.
- **Hadolint:** A Dockerfile linter.
- **Headless Service:** A Service with `clusterIP: None` whose DNS returns pod IPs.
- **HEALTHCHECK:** A Dockerfile instruction defining a container health command.
- **Helm / chart / release:** Kubernetes' package manager, its packages, and an installed instance.
- **Host / guest:** The machine running a hypervisor, and a VM running on it.
- **Host-only network:** A private network between a host and its VMs.
- **HPA (HorizontalPodAutoscaler):** Scales replicas based on metrics.
- **Hyper-V:** Microsoft's type 1 hypervisor built into Windows Pro and up.
- **Hypervisor / VMM:** Software that creates and runs virtual machines.

### I
- **Image:** A read-only, layered template for containers (or a disk template for VMs).
- **Image index / manifest list:** One tag pointing to per-architecture image variants.
- **ImagePullBackOff:** A pod status meaning the image can't be downloaded.
- **imagePullPolicy:** When the kubelet pulls an image (`Always`, `IfNotPresent`, `Never`).
- **Imperative:** Giving step-by-step commands rather than describing an end state.
- **Ingress / ingress controller:** HTTP routing rules into a cluster, and the proxy that implements them.
- **ingress-nginx:** The community NGINX ingress controller, retired in March 2026.
- **Init container:** A container that runs to completion before a pod's app starts.
- **Instance / instance type:** A cloud VM and its size preset.
- **iptables / IPVS / nftables:** Linux packet-filtering and load-balancing systems that kube-proxy programs.

### J–K
- **Jails:** FreeBSD's OS-level isolation (2000).
- **Job:** Runs pods until a task completes.
- **k3s / k3d:** A lightweight Kubernetes distribution, and a tool to run it in Docker.
- **k9s:** A terminal UI for Kubernetes.
- **Kata Containers:** Runs each container inside a lightweight VM.
- **KEDA:** Event-driven autoscaling for Kubernetes.
- **kind (Kubernetes IN Docker):** Runs Kubernetes nodes as containers.
- **kindnet:** kind's default CNI plugin.
- **kube-apiserver:** The API front door of Kubernetes.
- **kubeconfig:** The file (`~/.kube/config`) listing clusters, users and contexts.
- **kube-controller-manager:** Runs the built-in controllers.
- **kubectl:** The Kubernetes command-line client.
- **kubelet:** The agent on each node that runs pods.
- **kube-prometheus-stack:** A Helm chart bundling Prometheus, Grafana and alerting.
- **kube-proxy:** Programs node networking so Services route to pods.
- **kube-ps1 / Starship:** Shell prompt add-ons that can show your current Kubernetes context.
- **Kubernetes (K8s):** The leading open-source container orchestrator.
- **kube-scheduler:** Assigns pods to nodes.
- **Kustomize / overlay:** Patch-based YAML customization built into kubectl, and an environment-specific layer.
- **KVM (Kernel-based Virtual Machine):** Linux's built-in hypervisor module.

### L
- **Labels / selectors:** Key-value tags on objects, and queries that match them.
- **Lambda / Workers:** Serverless function platforms from AWS and Cloudflare.
- **Layer:** One filesystem diff in an image.
- **libvirt:** The Linux virtualization management API behind virsh and virt-manager.
- **Lima:** A tool for Linux VMs on macOS, used by Colima.
- **LimitRange / ResourceQuota:** Per-namespace default and maximum resource rules.
- **Liveness / readiness / startup probe:** Health checks that restart a container, gate its traffic, or wait for it to start.
- **LoadBalancer (Service):** A Service type with an external IP from the cloud or a local helper.
- **Loki:** Grafana's log aggregation system.
- **LXC (Linux Containers):** Early (2008) Linux system containers; also used by Proxmox.

### M
- **Manifest:** A YAML (or JSON) file describing Kubernetes objects; also an image's metadata document.
- **metrics-server:** Collects CPU and memory usage for `kubectl top` and the HPA.
- **microVM:** A minimal, fast-booting VM for running containers or functions.
- **minikube:** A local single-cluster Kubernetes tool with many add-ons.
- **Multipass:** Canonical's tool for quick Ubuntu VMs.
- **Multi-stage build:** A Dockerfile with separate build and runtime stages.

### N
- **Namespace (kernel):** A private view of a system resource (PID, network, mounts...).
- **Namespace (Kubernetes):** A folder-like scope for cluster objects.
- **NAT (Network Address Translation):** Sharing one address among many machines; the default VM network mode.
- **Nested virtualization:** Running a hypervisor inside a VM.
- **NetworkPolicy:** A per-pod firewall rule in Kubernetes.
- **nginx:** A popular web server and reverse proxy.
- **Node:** A machine (often a VM) in a Kubernetes cluster.
- **NodePort:** A Service exposed on a high port on every node.
- **Nomad / Docker Swarm:** Simpler alternative orchestrators from HashiCorp and Docker.

### O
- **OCI (Open Container Initiative):** Standards for container images, runtimes and registries.
- **OOMKilled:** Killed by the kernel for exceeding a memory limit (exit code 137).
- **OpenTelemetry:** The open standard for traces, metrics and logs.
- **OrbStack:** A fast macOS app for containers, Linux VMs and local Kubernetes.
- **Orchestrator:** A system that schedules and manages containers across machines.
- **OverlayFS:** The union filesystem that stacks image layers.

### P
- **PaaS (Platform as a Service):** Hosting that runs your app without you managing servers (Fly.io, Render, Railway, Heroku).
- **Packer:** A tool that builds VM and cloud images from code.
- **Parallels Desktop:** A commercial macOS hypervisor.
- **Paravirtualization / virtio:** Guest drivers that cooperate with the hypervisor for speed.
- **Pending:** A pod status meaning it hasn't been scheduled to a node.
- **PID 1:** The first process in a container; must handle signals.
- **Pod Security Admission:** Enforces the privileged, baseline or restricted profiles per namespace.
- **Pod:** The smallest Kubernetes unit: one or more containers sharing a network namespace.
- **Podman / Podman Desktop:** A daemonless, rootless Docker-compatible engine, and its GUI.
- **Port forward / publish:** Mapping a host port to a VM, container or pod port.
- **PostgreSQL (Postgres):** A popular open-source relational database, used by Tally.
- **Prometheus:** The standard metrics collection and alerting system.
- **Proxmox VE:** A Debian-based type 1 hypervisor with a web UI.
- **psycopg:** The PostgreSQL driver for Python.
- **PV / PVC (PersistentVolume / Claim):** A piece of storage, and a pod's request for one.

### Q
- **qcow2:** QEMU's copy-on-write disk image format.
- **QEMU / qemu-img:** The machine emulator and virtualizer behind KVM and UTM, and its disk tool.
- **QoS class:** Guaranteed, Burstable or BestEffort, derived from requests and limits.
- **Quadlet:** Runs Podman containers as systemd services.

### R
- **Rancher Desktop:** A free desktop app for containers and k3s.
- **RBAC (Role-Based Access Control):** Roles, ClusterRoles and their bindings.
- **Reconciliation loop:** Observe, compare, act, repeat.
- **Redis:** An in-memory key-value store often used as a cache.
- **Registry:** A server that stores and serves images.
- **ReplicaSet:** Keeps N identical pods running.
- **Requests / limits:** The resources a container reserves, and its hard ceiling.
- **Rolling update / rollback:** Gradually replacing pods with a new version, and returning to an old one.
- **Rootless containers:** Containers run by an unprivileged user via user namespaces.
- **Rosetta:** Apple's x86-to-ARM translation layer.
- **runc:** The reference low-level OCI runtime.

### S
- **SBOM (Software Bill of Materials):** An inventory of what's inside an image.
- **Sealed Secrets / SOPS:** Tools for storing encrypted secrets safely in Git.
- **seccomp:** A kernel filter on which system calls a process may make.
- **Secret:** A Kubernetes object for sensitive values (base64, not encrypted by default).
- **Security group:** A cloud firewall attached to VMs.
- **Service:** A stable virtual IP and DNS name for a set of pods.
- **ServiceAccount:** An identity for pods to use with the Kubernetes API.
- **setuid:** A file permission that makes a program run as its owner (often root).
- **Sidecar:** A helper container running alongside the app in a pod.
- **SIGTERM / SIGKILL:** The polite "please stop" signal, and the one that can't be ignored.
- **Snapshot:** A point-in-time copy of a VM's state; not a backup.
- **StatefulSet:** Pods with stable names and their own persistent volumes.
- **StorageClass:** Defines how volumes are dynamically provisioned.

### T
- **Tag:** A movable, human-friendly image label.
- **Tart:** A macOS tool for Apple Silicon VMs, popular for CI.
- **Thin provisioning:** Disks that only consume space as data is written.
- **tmpfs:** A RAM-backed filesystem mount.
- **Traefik / Contour / HAProxy:** Maintained proxies that can act as ingress controllers.
- **Trivy:** A popular open-source vulnerability scanner.
- **Type 1 / type 2 hypervisor:** Runs directly on hardware, or as an app on a host OS.

### U–V
- **Union filesystem:** A filesystem that stacks layers into one view.
- **User data:** The cloud-init configuration passed to a new VM.
- **UTM:** A free macOS app for virtualizing and emulating VMs.
- **Vagrant / Vagrantfile / box:** HashiCorp's reproducible dev-VM tool, its config, and its base images.
- **VDI / VMDK / VHDX:** The native disk image formats of VirtualBox, VMware and Hyper-V.
- **virsh / virt-install / virt-manager:** libvirt's CLI, scripted installer and GUI.
- **VirtualBox:** Oracle's free, cross-platform type 2 hypervisor.
- **Virtualization.framework / Hypervisor.framework:** Apple's high- and low-level virtualization APIs.
- **VM (virtual machine):** A software-defined computer with its own kernel.
- **VMware Workstation / Fusion / ESXi:** Broadcom's desktop and bare-metal hypervisors.
- **Volume:** Docker-managed persistent storage for containers.
- **VT-x:** Intel's hardware virtualization extensions.
- **YAML:** The indentation-based text format used for Compose files and Kubernetes manifests.

### W–X
- **WSL2 (Windows Subsystem for Linux 2):** A real Linux kernel in a lightweight VM on Windows.
- **Xen:** An early open-source type 1 hypervisor that powered the first public clouds.

---

## Appendix C: Where to Learn More

### Books
- ***Docker Deep Dive* (Nigel Poulton):** The friendliest complete tour of Docker, updated regularly.
- ***The Kubernetes Book* (Nigel Poulton):** A companion volume that builds Kubernetes intuition from zero.
- ***Kubernetes Up & Running* (Burns, Beda, Villalba and Evenson, O'Reilly):** Written partly by Kubernetes' co-creators; the classic introduction.
- ***Kubernetes in Action* (Marko Lukša, Manning):** The deep, thorough explanation of how everything actually works.
- ***Container Security* (Liz Rice, O'Reilly):** Namespaces, cgroups and attack surfaces explained with real code.
- ***How Linux Works* (Brian Ward, No Starch Press):** The OS foundations underneath every container.

### Official Docs
- **Kubernetes docs (`kubernetes.io/docs`):** Concepts, tasks and the interactive tutorials. The "Concepts" section is excellent.
- **Docker docs (`docs.docker.com`):** Dockerfile reference, Compose spec and build best practices.
- **kind (`kind.sigs.k8s.io`):** Quick start, configuration and Ingress/LoadBalancer guides.
- **Gateway API (`gateway-api.sigs.k8s.io`):** The spec, guides and implementation list.
- **Podman (`podman.io`), Helm (`helm.sh`), Argo CD (`argo-cd.readthedocs.io`), Flux (`fluxcd.io`):** Each project's own getting-started guides.
- **libvirt (`libvirt.org`) and Proxmox (`pve.proxmox.com/wiki`):** Reference for the VM side.

### Sites and Communities
- **CNCF Landscape (`landscape.cncf.io`):** A map of the entire cloud-native ecosystem, for when someone names a tool you've never heard of.
- **Kubernetes Slack (`slack.k8s.io`):** Friendly channels for kind, Helm, newcomers and every SIG.
- **r/kubernetes, r/docker and r/homelab:** Real-world questions, setups and war stories.

### YouTube
- **TechWorld with Nana:** Structured, beginner-friendly Docker and Kubernetes courses.
- **That DevOps Guy (Marcel Dempers):** Practical Kubernetes and container walk-throughs.
- **Jeff Geerling:** Home labs, Raspberry Pi clusters and Ansible.
- **Learn Linux TV:** Proxmox and Linux server fundamentals.

### Hands-On Practice
- **Killercoda (`killercoda.com`):** Free in-browser Kubernetes and Linux scenarios; no install needed.
- **Play with Docker (`labs.play-with-docker.com`):** A free, temporary Docker playground in the browser.
- **Kubernetes the Hard Way (Kelsey Hightower, on GitHub):** Build a cluster component by component to truly understand it.
- **CKAD and CKA certifications (Linux Foundation):** Hands-on exams that reward exactly the `kubectl` fluency in this guide.

---

### One Final Rule of Being "Pro Enough"
You're going to break things: a container that won't start, a VM that won't boot, a cluster where every pod is `Pending`. **That's the job.** Every engineer you admire has deleted the wrong volume or rolled out a broken tag. Read the status, read the events, read the logs, change one thing, and try again. And then delete the whole lab and rebuild it from your files, just to prove you can.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
