# MinIO Operator

[![Slack](https://slack.min.io/slack?type=snapshot)](https://slack.min.io)
[![Docker Pulls](https://img.shields.io/docker/pulls/minio/operator.svg?maxAge=604800)](https://hub.docker.com/r/minio/operator/)

The MinIO Kubernetes Operator provides a declarative custom resource definition interface for creating and managing MinIO tenants on Kubernetes clusters.

Maintained fork of [minio/operator](https://github.com/minio/operator) (archived upstream). It applies security patches and maintenance fixes on top of upstream. Part of the [Dark Gravity](https://github.com/lgcorzo/rust_CACD_autonomous_factory) factory. License: AGPLv3.

> [!NOTE]
> This repository is maintained under the **@lgcorzo** sovereign ecosystem as part of the **Dark Gravity** autonomous AI factory infrastructure.

---

## Dark Gravity Autonomous AI Infrastructure & Sovereign Maintenance

This repository (`lgcorzo/operator`) is actively maintained as a core component of the sovereign MinIO ecosystem.

### Key Maintenance Principles

1. **Full Supply-Chain Autonomy:** Complete independence from upstream licensing shifts or unannounced deprecation notices, ensuring perpetual operational stability.
2. **Dark Gravity AI Integration:** Core component powering high-throughput declarative storage orchestration, tenant CRD automation, and secure AI pipeline storage.
3. **Auditability & Security Maintenance:** Ongoing vulnerability scanning, security patching, and signed builds designed to facilitate auditing and traceability.
4. **Ecosystem Interoperability:** Direct compatibility across the `@lgcorzo` Sovereign Storage & Dark Gravity ecosystem (MinIO Server, MC, KES, Operator, DirectPV, Console, SIMD libraries, etc.).

---

<!--DG:ECOSYSTEM-POINTER-->
## Dark Gravity & Sovereign Storage Ecosystem

This repository is an actively maintained component of the **@lgcorzo Sovereign Storage & Dark Gravity Portfolio** (`63` public repositories: `61` active + `2` archived; `22` non-fork + `41` forks, with `lgcorzo/kes` archived `FROZEN_READONLY`).

Rather than duplicating the full multi-repository catalog inside each fork, the canonical, CI-verified repository map and fork governance policy are maintained in one place:
- **Canonical Repository Map**: <https://lgcorzo.github.io/REPOSITORIES.md>
- **Fork Governance & Policy**: <https://lgcorzo.github.io/fork-policy.html>
- **Unified Ecosystem Portal**: <https://lgcorzo.github.io/start-here/>
<!--/DG:ECOSYSTEM-POINTER-->

---

## Automated CI/CD Pipeline Architecture

```mermaid
graph TD
    A[Code Push / PR] --> B[GitHub Actions Runner]
    B --> C[Go Build & Unit Tests]
    B --> D[Golangci-lint Analysis]
    B --> E[Govulncheck Vulnerability Scan]
    B --> F[Integration & Kind Kubernetes Tests]
    C --> G{All Passed?}
    D --> G
    E --> G
    F --> G
    G -- Yes --> H[Docker Image Build & Quay.io Publish]
    G -- No --> I[Build Failure Alert & Block Merge]
```

---

## Quickstart

Refer to the [MinIO Operator Documentation](https://min.io/docs/minio/kubernetes/upstream/index.html) for detailed deployment guides and CRD specifications.

### Install via Helm

```bash
helm repo add minio https://operator.min.io/
helm install operator minio/operator
```

---

## License

GNU AGPLv3 - see [LICENSE](LICENSE) for details.

---

### Fork Maintenance & Agent Transparency

- **Changes vs. Upstream:** Security dependency updates, CI/CD workflow fixes, and CodeQL remediation are tracked in the [commit history](https://github.com/lgcorzo/operator/commits) and [Pull Requests](https://github.com/lgcorzo/operator/pulls?q=is%3Apr).
- **Agent Tagging (`[agent]`):** Commits and pull requests generated automatically by agents in the Dark Gravity pipeline are prefixed with `[agent]` to distinguish automated maintenance from manual work.
