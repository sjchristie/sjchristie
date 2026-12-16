### Hi, I'm Stephen Christie 👋
**DevOps, Platform & SRE Engineer** | Brisbane, Australia  
*20+ years running mission-critical enterprise production systems—now building declarative, GitOps-driven Kubernetes and cloud-native infrastructure.*

🔗 **Architecture Runbooks & Blog:** [blog.christiehome.work](https://blog.christiehome.work)  
💼 **Connect:** [LinkedIn](https://www.linkedin.com/in/YOUR_LINKEDIN_HANDLE) · **Status:** Open to DevOps, Platform Engineering & SRE roles

---

### 🚀 What I'm Building

Every repository follows a **zero-manual-drift** philosophy and is paired with a phase-by-phase build log, architecture diagram, and troubleshooting runbook on **[blog.christiehome.work](https://blog.christiehome.work)**.

* **Declarative K3s GitOps Platform** *(Current Focus)*  
  Single-node K3s cluster on Raspberry Pi 5 where Git is the sole source of truth (`kubectl apply` is never run manually). Built from scratch with **Argo CD (App-of-Apps)**, **Cilium eBPF CNI**, **Gateway API**, **cert-manager** wildcard TLS, **OpenEBS/NFS**, and **Cloudflare Tunnels**.  
  👉 [Read the build & teardown runbooks →](https://blog.christiehome.work)

* **[humor-memory-game-kubernetes](https://github.com/sjchristie/humor-memory-game-kubernetes)** — *Multi-Node K3s + GitOps + Observability*  
  Full-stack application deployed across a two-node Raspberry Pi K3s cluster using **Argo CD**, automated multi-arch **GitHub Actions** builds, and full **Prometheus & Grafana** monitoring.  
  👉 [Read the deployment breakdown →](https://blog.christiehome.work)

* **[humor-memory-game-devops](https://github.com/sjchristie/humor-memory-game-devops)** — *CI/CD & Container Engineering*  
  Containerized Node.js, PostgreSQL, and Redis stack with multi-stage Docker builds, automated test gates, and CI pipelines.

* **Production-Grade Homelab Infrastructure**  
  Proxmox virtualization and VLAN-segmented network hosting self-hosted services (**Forgejo**, **Uptime Kuma**, **Paperless-ngx**, **Immich**) via Docker Compose—enforcing pinned image versions, isolated persistent volumes, nightly automated backups with alerting, and incident logs.

---

### 🛠️ Core Stack & Tooling

| Domain | Technologies |
| :--- | :--- |
| **Containers & Orchestration** | Kubernetes (K3s), Docker, Docker Compose, Helm, Kustomize |
| **GitOps & CI/CD** | Argo CD, GitHub Actions, Git, Declarative Dotfiles / DevContainers |
| **Networking & Security** | Cilium (eBPF), Kubernetes Gateway API, cert-manager, Cloudflare Tunnels, VLANs |
| **Observability & Storage** | Prometheus, Grafana, Loki, Uptime Kuma, OpenEBS, NFS |
| **Infrastructure & Scripting** | Linux (Arch, Debian, Ubuntu, Fedora), Terraform, Python, Bash |

---

### 💡 Enterprise Production Background
Previously **Solution Architect & Technical Lead at TCS**, owning Level 3 production reliability, integration architecture, and WebSphere/database performance tuning for an IBM Maximo platform serving 250+ enterprise users. I bring deep incident-response discipline, root-cause diagnostics, and Python/Jython automation to modern platform engineering.

📖 **Explore full architecture guides and post-mortems at [blog.christiehome.work](https://blog.christiehome.work)**
