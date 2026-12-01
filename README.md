# Pedro Célestin

**Head of Platforms & Infrastructure | AI/GPU & Kubernetes Architecture | CNCF Ambassador & Golden Kubestronaut**

<p>
  <a href="https://www.linkedin.com/in/pedrocrc/"><img src="https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://medium.com/@pedrocrc"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="mailto:pedrocrc@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I lead infrastructure, platform architecture, and site reliability at scale, working from bare-metal hardware and storage fabrics up through Kubernetes, observability, data platforms, and AI compute.

Over 12 years across legislative government infrastructure (CLDF) and Tier-1 banking (Banco do Brasil), my work has centered on architecture decisions, technical governance, and engineering management rather than product feature coding. I step in where platforms hit hard operational ceilings: migrating legacy estates off proprietary bottlenecks, consolidating fragmented observability, sizing multi-GPU clusters, and building reliable platforms under compliance pressure.

---

## Core Architecture & Platform Focus

- **AI Compute & Agent Platforms:** On-premises multi-GPU Kubernetes inference (`vLLM`, `KServe`, `FP8` quantization, Tensor Parallelism, CUDA graphs, OTLP token-latency tracing) and air-gapped agent infrastructure (`agentgateway` MCP routing, `kagent`, `gVisor`/`SPIFFE` sandboxing, OCI-packaged skills).
- **Kubernetes, Edge & Developer Platforms:** Multi-cluster bare-metal and hybrid Kubernetes (`VKS`, custom Carvel `Cilium` eBPF packaging, `Gateway API` + `kgateway`/`Envoy` migrated off legacy Istio, `Kyverno` CEL guardrails), GitOps (`Argo CD`, `Kargo`, `Crossplane`), event-driven scaling (`KEDA`, `Knative`), and `Backstage` IDP (`100%` TechDocs coverage).
- **Core Datacenter, Storage & Security:** `Dell PowerEdge`, `VMware vSphere` (`VCHA`), `Pure Storage FlashArray` (`NVMe-oFC 32/64 Gb/s`, `ActiveDR` NAS), `NetApp StorageGRID`, `Veritas Flex 5260` WORM backup, `25GbE`-to-`100GbE` LACP fabrics, `FortiSwitch`/`FortiGate` HA, `BeyondTrust` PAM, `Smallstep` PKI, and Zero-Trust mTLS / `802.1X` EAP-TLS.
- **Observability, SRE & Data:** `OpenTelemetry`, `Kafka` mTLS, `Elastic Enterprise`, `Prometheus`, `Thanos`, `Grafana`, SLO-driven autonomous capacity loops, `80+` blameless postmortems, `42` ADR series, and `Trino` / `Apache Iceberg` / `Polaris`-`Gravitino` / `Apache NiFi` lakehouse architecture.
- **Cloud & Governance:** `AWS Control Tower` Landing Zone (`SCIM`/`ABAC`), `GCP`, `Terraform`, `Ansible`, and FinOps governance.

---

## KubeCon Talks & Technical Writing

| Format | Title |
| :--- | :--- |
| **KubeCon NA 2026 (YouTube)** | [Automated Resource Allocation Driven by Service Level Objectives](https://www.youtube.com/watch?v=6FzTYfz2Dx4) |
| **KubeCon NA 2025 (YouTube)** | [Integrating Data Center Observability Into Cloud Native Environment](https://www.youtube.com/watch?v=TsNfSKppiPU) |
| **Medium Essay (2026)** | [Why Raw LLMs Fail at Capacity Planning (And How GitOps Fixes It)](https://medium.com/@pedrocrc/why-raw-llms-fail-at-capacity-planning-and-how-gitops-fixes-it-8064f5be1785) |
| **Medium Essay (2025)** | [Integrating data center observability into cloud-native environment](https://medium.com/@pedrocrc/integrating-data-center-observability-into-cloud-native-environment-c9bdd3b4156d) |
| **Medium Essay** | [Companies shall no longer ignore SRE](https://medium.com/@pedrocrc/companies-shall-no-longer-ignore-sre-164ea90f5593) |
| **Medium Essay** | [Reliability management is about embracing the infinite game](https://medium.com/@pedrocrc/reliability-management-is-about-embracing-the-infinite-game-65676a08dcba) |

---

## Selected Public Repositories

| Repository | Focus |
| :--- | :--- |
| [platform-laboratory-001](https://github.com/pedrocrc/platform-laboratory-001) | Declarative Kubernetes lab (`Argo CD`, `Backstage`, `Cilium` Gateway, `Kyverno`, `OpenTelemetry`, `ECK`, `cert-manager`) |
| [observability-architecture](https://github.com/pedrocrc/observability-architecture) | Enterprise hardware-to-Kubernetes observability reference blueprints |
| [unity2promgo](https://github.com/pedrocrc/unity2promgo) | Prometheus exporter for Dell EMC Unity storage telemetry in Go |

---

## Community & Credentials

- **CNCF Ambassador**, **Golden Kubestronaut** (`15` CNCF certifications), and **Cloud Native Brasilia Organizer**
- **Official CNCF Exam Contributor** (`OTCA` OpenTelemetry Certified Associate and Platform Engineering)
- **36+ cloud and Linux certifications:** `10x AWS` (including SA Pro & DevOps Pro), `6x GCP Professional`, `Terraform Associate`, `LFCS`
- **Education:** B.Sc. Computer Science (UnB), LL.B. Law (UniCEUB), MBA (FDC), Executive Education (Cornell Tech)
