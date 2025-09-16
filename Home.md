Welcome to the ado-k8s wiki!
AKS ADO Agent — Guardrails (One-Pager)

1) Repos & Branching

Single trunk (master) with PRs; protect branch (reviews + checks).

Two logical areas in one repo:
build/ (image + scripts) and kustomize/ (manifests).

No mutable tags (ban latest). Use SemVer (X.Y.Z), optional pre-release -rc.N.

Commit image digest and release notes (version ↔ digest ↔ SBOM).


2) Image Build, Scan, Sign

Build in ACR Build; fallback to Podman if ACR Build fails (best-effort).

Scan with Trivy (critical/high) + generate SBOM (Syft). If scanners fail, don’t block the build (warn + artifact).

Sign every image with Cosign (keyless or KMS key). Keep signatures + SBOMs as build artifacts.

Pin base images by digest; mirror bases to org registry; refresh on schedule.


3) Kustomize & Flux (GitOps)

Structure: kustomize/base/ → kustomize/env/{dev,prod}/regions/<region>/.

Flux: one Kustomization per region (wait=true, prune=true, health checks on both deployments).

Sync cadence: GitRepository interval ~1 min; keep overlays minimal (pool IDs, image tag, max replicas).

Image updates: manual PR bump for MVP; enable Flux Image Automation later.


4) Namespaces, Quotas & Defaults

One namespace per region (e.g., ado-agents), provided by platform.

Ask for ResourceQuota (per region) and LimitRange defaults:

std pool: requests 1 vCPU/2Gi, limits 2 vCPU/4Gi, emptyDir ~ 15Gi

heavy pool: requests 4 vCPU/8Gi, limits 6 vCPU/12Gi, emptyDir ~ 60Gi


Capacity templates (starting point; add 20–30% headroom):
Dev 8 vCPU/16Gi · Test 14 vCPU/28Gi · Prod MVP 20 vCPU/40Gi.


5) Autoscaling (KEDA)

1 ScaledObject per pool using Azure Pipelines trigger.

Defaults: poll 30s, cooldown 120s, targetQueue=1; std: min=0, max=12 · heavy: min=1, max=4 (keep 1 warm).

Pool names: pool-<region>-std / pool-<region>-heavy. Record numeric pool IDs in overlays.


6) Security Posture (Pod & Supply Chain)

Pod security (via Kustomize patches): runAsNonRoot, no privilege escalation, drop ALL caps, seccomp=RuntimeDefault, read-only rootfs when tools allow.

RBAC: namespace-scoped SA + Role (get/list/watch pods & logs). No cluster-admin for day-to-day.

Admission: prepare for signature-verification policy (Gatekeeper/Kyverno) later; keep images signed from day one.


7) Secrets & Identity

PAT only for agent registration, mounted from platform secret store (Key Vault CSI / External Secrets / Vault).
Scope minimal; TTL ≤ 7 days; rotate monthly or on change.

No secrets in Git or pipeline variables; mount at /var/run/secrets/ado.

Runtime Azure auth for jobs via Workload Identity (OIDC) (no SP client secrets).


8) Networking / Egress

Deny-all egress with allowlist: dev.azure.com/*, registry endpoints (ACR/Nexus), NTP/time, corporate proxy.

If TLS interception: mount corporate CA and set NO_PROXY for cluster-local.

Add a tiny egress probe job in runbooks to validate endpoints.


9) Observability & Alerts

Use platform Grafana/Alerting; one dashboard per region.

Panels: ADO queue P95 latency, job success rate, pod restarts/OOM, CPU throttle, image pull latency, KEDA replicas.

Alerts (actionable, link runbooks): P95 queue > 60s (5m), OOMKilled > 0, ImagePullBackOff > 0, KEDA scale failure.


10) Runbooks & Ops

Graceful deregistration on SIGTERM in entrypoint (config remove).

Runbooks with copy-paste commands for: registration fail, image-pull fail, KEDA/HPA not scaling, OOM/throttle, proxy/DNS.

Access: SRE has namespace-level kubectl + read dashboards; break-glass documented.


11) Release & Rollout

Dev first region, then Test → Prod in waves; region per Kustomization.

VM fallback in pipelines for infra errors only (not functional test failures).

Promotion to Prod via ACR import by digest (no rebuild). Bump prod overlay tag to promoted SemVer.


12) Naming & Conventions

Repo: e.g., ado-aks-agent-fleet.

Images: acr.io/ado/agent:<SemVer> (digest recorded).

Pools: pool-<region>-std|heavy; Namespace: ado-agents.

Labels: app.kubernetes.io/part-of=ado-agents, app.kubernetes.io/name=ado-agent-{std|heavy}.


13) Windows Agents (Future)

Not in MVP. If needed later: require Windows nodepool, Azure CNI, base OS match (2019/2022), bigger images → expect slower cold starts.



---

Success criteria (pilot): ≥N consecutive green runs, P95 queue ≤ 60s, 0 Sev-1 in 2 weeks, and an SRE says “I can operate this using the runbooks.”

