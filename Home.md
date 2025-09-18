AKS ADO Agent — Guardrails (Detailed)

1) Repos & Branching

What: One trunk (master) with PRs. Keep build assets and manifests in the same repo but separate folders.
Why: Fewer repos to coordinate; fast reviews; single source of truth.
How:
	•	Structure: build/ (Dockerfile, scripts) and kustomize/ (base → env → regions).
	•	Protect master: 1–2 reviewers, required checks (kustomize build, kubeconform), disallow force-push.
	•	CODEOWNERS for build/** and kustomize/** to route reviews.
	•	Commit signing optional; do record image version ↔ digest ↔ SBOM in release notes.
	•	Ban mutable tags (reject latest in CI).

2) Image Build, Scan, Sign

What: Build in ACR Build; best-effort fallback to Podman on Windows agent. Scan, generate SBOM, sign.
Why: Reproducible, policy-aligned builds; you keep shipping even if a scanner hiccups.
How:
	•	Base image pinned by digest, mirrored to your registry; refresh monthly.
	•	Bake tools (psql/pg_dump/pg_restore, az, jq) into the image; avoid runtime installs.
	•	Scans: Trivy (CRITICAL/HIGH), SBOM: Syft (SPDX/CycloneDX), Sign: Cosign (keyless/KMS).
	•	Fail policy: for MVP, scanner/signing failures warn but do not block; flip to blocking later.
	•	Keep SBOM + scan reports + digest as pipeline artifacts.

3) Kustomize & Flux (GitOps)

What: Kustomize base + per-env overlays + per-region overlays; Flux reconciles per region.
Why: Minimal diffs per region; reliable rollouts; easy rollback.
How:
	•	Flux Kustomization per region path (kustomize/env/<env>/regions/<region>), wait=true, prune=true, timeout=5m.
	•	Health checks on both Deployments (ado-agent-std, ado-agent-heavy); block rollout if not Available.
	•	Keep overlays tiny: image repo/tag, pool names/IDs, KEDA maxReplicas.
	•	Image updates = manual PR bump (MVP). Consider Flux Image Automation later.

4) Namespaces, Quotas & Defaults

What: One namespace per region (e.g., ado-agents), with ResourceQuota and LimitRange.
Why: Prevents noisy neighbors, enforces predictable sizing.
How (starting defaults):
	•	std pool: requests 1 vCPU / 2Gi, limits 2 vCPU / 4Gi, emptyDir ~ 15Gi.
	•	heavy pool: requests 4 vCPU / 8Gi, limits 6 vCPU / 12Gi, emptyDir ~ 60Gi; keep minReplicas=1.
	•	Capacity ask per region (adjust after two weeks telemetry): Dev 8 vCPU/16Gi · Test 14/28Gi · Prod MVP 20/40Gi (+20–30% headroom if platform asks one number).
	•	PSA: baseline→restricted; deny privileged.

5) Autoscaling (KEDA)

What: One ScaledObject per pool using Azure Pipelines scaler.
Why: Match capacity to queue; keep costs and wait times under control.
How (defaults):
	•	Poll 30s, cooldown 120s, targetQueue=1.
	•	std: min=0, max=12; heavy: min=1, max=4 (warm 1 heavy replica to avoid long start times).
	•	Pools are region-qualified: pool-<region>-std|heavy; store numeric poolIDs in overlays.
	•	Watch for edge cases: sudden bursts, scaler RBAC, PAT/ADO API throttling.

6) Security Posture (Pod & Supply Chain)

What: Strong container defaults and signed images.
Why: Reduce blast radius; satisfy audit controls.
How:
	•	Pod securityContext: runAsNonRoot, allowPrivilegeEscalation=false, capabilities.drop=ALL, seccomp=RuntimeDefault, readOnlyRootFilesystem if toolchain allows.
	•	Minimal RBAC: namespace-scoped SA/Role/RoleBinding (get/list/watch pods & logs).
	•	Supply chain: scan + sign + SBOM every image. Prepare for admission verification later (Gatekeeper/Kyverno).

7) Secrets & Identity

What: PAT only for agent registration; jobs use OIDC/Workload Identity for Azure.
Why: Short-lived secrets and least-privilege access.
How:
	•	Mount PAT from the platform secret store (Key Vault CSI / External Secrets / Vault) at /var/run/secrets/ado/token.
	•	PAT TTL ≤ 7 days, minimum scope; rotate monthly or on staff change; zero-downtime rotation via rolling update.
	•	No secrets in Git or pipeline vars; no SP client secrets for runtime—use OIDC service connection.

8) Networking / Egress

What: Deny-all egress with allowlist.
Why: Security + predictable behavior.
How:
	•	Allow: dev.azure.com/*, your ACR/Nexus endpoints, NTP/time, corporate proxy.
	•	If TLS interception: mount the corporate CA, and set NO_PROXY for cluster-local (.svc, API server, node CIDRs).
	•	Provide an egress probe job in runbooks to test endpoints.

9) Observability & Alerts

What: Dashboards per region and actionable alerts linked to runbooks.
Why: Faster MTTR, proves SLOs.
How (minimum panels):
	•	ADO queue P95 latency, job success/failure rate, pod restarts/OOM, CPU throttle, image pull latency, KEDA replicas.
	•	Alerts (start gentle, tune later):
	•	P95 queue > 60s for 5m
	•	ImagePullBackOff > 0
	•	OOMKilled > 0
	•	KEDA scale failure / replicas stuck
	•	Every alert links to a short runbook.

10) Runbooks & Ops

What: Short, copy-pasteable runbooks for the top 5 issues.
Why: Lower on-call cognitive load.
How (must-have topics):
	•	Agent registration failures (PAT/URL/pool).
	•	ImagePullBackOff (registry/DNS/CA/proxy).
	•	KEDA/HPA not scaling (RBAC/CRD/queue API).
	•	OOM/throttle (sizing fixes, pool selection).
	•	Proxy/DNS diagnostics (CA bundle, NO_PROXY).
	•	Include commands and screenshots so juniors can follow.

11) Release & Rollout

What: Dev first, then region waves to Test→Prod; VM fallback for infra errors only.
Why: Reduce blast radius; maintain delivery despite hiccups.
How:
	•	Promotion: ACR import by digest to Prod (no rebuild); bump prod overlays to the promoted SemVer tag.
	•	Pipelines: probe stage; if infra error (pull/egress/K8s) then rerun on VM once; never rerun functional failures.
	•	Approvals: 1 approver Dev/Test; 2 in Prod; change log in PR.

12) Naming & Conventions

What: Predictable names for everything.
Why: Greppability and fewer mistakes.
How:
	•	Repo: ado-aks-agent-fleet.
	•	Namespace: ado-agents.
	•	Pools: pool-<region>-std / pool-<region>-heavy.
	•	Image: <acr>.azurecr.io/ado/agent:<SemVer>; always record the digest.
	•	Labels: app.kubernetes.io/part-of=ado-agents, app.kubernetes.io/name=ado-agent-{std|heavy}.
	•	Secrets: ado-pat (mounted via CSI/ESO—not stored in Git).

13) Windows Agents (Future)

What: Not in MVP; revisit if tasks truly require Windows.
Why: Heavier images, slower pulls, special nodepools.
How (when/if):
	•	Need Windows nodepool (Azure CNI), OS version aligned with base image (2019/2022).
	•	Expect longer cold starts and larger registries; isolate windows pools and set expectations with app teams.

⸻

Enforcement & Verification (quick hooks)
	•	Pre-merge checks:
	•	kustomize build + kubeconform on overlays changed in the PR.
	•	Grep to forbid :latest tags.
	•	Simple yq check for securityContext keys on Deployments.
	•	Cluster gates (later): Kyverno/Gatekeeper for runAsNonRoot, noPrivilegeEscalation, cosign.verified=true.
	•	Post-deploy smoke: small job per region that curls dev.azure.com/registry and records latency.
