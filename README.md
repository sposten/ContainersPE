# ContainersPE — The "Pro Enough" Guide to VMs, Docker & Kubernetes

A friendly, practical, zero-gatekeeping guide to the three layers of modern infrastructure (virtual machines, containers and Kubernetes), built for students and new software engineers.

## Files in This Repository

- **[`pro-enough-vms-docker-kubernetes-guide.md`](pro-enough-vms-docker-kubernetes-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-vms-docker-kubernetes-guide.html`](pro-enough-vms-docker-kubernetes-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-vms-docker-kubernetes-guide.pdf`](pro-enough-vms-docker-kubernetes-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: Foundations** — Why isolation and packaging matter ("works on my machine"), a 90-second history from IBM VM/370 and `chroot` through VMware, Xen/KVM, jails, zones, LXC, Docker (2013) and Kubernetes (2014, from Borg), the houses/apartments/harbor-master mental model, and setting up your lab.
2. **Part 2: Virtual Machines** — VT-x/AMD-V and type 1 vs. type 2 hypervisors, KVM/QEMU/libvirt (virt-manager, virsh, virt-install), VirtualBox, VMware, Hyper-V and WSL2, UTM and Apple's Virtualization framework (ARM vs. x86 guests), Proxmox VE home labs, disk images and snapshots, NAT/bridged/host-only networking, cloud VMs and cloud-init, Vagrant and Packer, and when a VM is still the right answer.
3. **Part 3: Docker** — What a container really is (namespaces, cgroups, OverlayFS, OCI specs), everyday commands, images/layers/tags/digests and registries (Docker Hub, GHCR), good Dockerfiles (caching, multi-stage, small/distroless bases, non-root, `.dockerignore`, HEALTHCHECK), BuildKit and multi-arch `buildx`, volumes, networks, Compose, Podman and the Docker Desktop alternatives (OrbStack, Colima, Rancher Desktop, Apple `container`), debugging, and security basics.
4. **Part 4: Kubernetes** — Orchestration and reconciliation loops, control plane and node architecture, kind/k3d/minikube and `kubectl` fluency, Pods/ReplicaSets/Deployments with rollouts and rollbacks, Services, Ingress (and the ingress-nginx retirement) and the Gateway API, ConfigMaps/Secrets/probes/requests/limits/QoS, HPA, storage and StatefulSets, Jobs/CronJobs/DaemonSets, namespaces/RBAC/NetworkPolicies, Helm, Kustomize, GitOps with Argo CD or Flux, observability, managed Kubernetes, and when you don't need Kubernetes at all.
5. **Part 5: The Running Scenario** — One small Flask + PostgreSQL app ("Tally") taken from a hand-built VM, to a Docker image, to Compose, to a three-node kind cluster with a StatefulSet, Deployment, Service, Ingress, ConfigMap/Secret and probes, then a zero-downtime rolling update and a rollback, with full working YAML.
6. **Part 6: Operations** — A day-2 checklist and the "Something Broke, Now What?" playbook (CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, port/DNS problems, "works on my machine").
7. **Appendix A:** The "Pro Enough" cheat sheet, grouped by job.
8. **Appendix B:** A–Z glossary of every term and tool in the guide.
9. **Appendix C:** Where to learn more (books, official docs, communities, YouTube, hands-on labs).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-vms-docker-kubernetes-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/ContainersPE/pro-enough-vms-docker-kubernetes-guide.md
```

Writes the `.html` and `.pdf` next to the `.md` (needs headless Chromium for the PDF and Mermaid diagrams).

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
