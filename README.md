# Michele Campi

**Platform Engineer · Kubernetes & GPU inference · FinOps**

I design and operate Kubernetes platforms for LLM inference on AWS and Google Cloud, from VPC and IAM
to GitOps delivery and zero-downtime upgrades, and I put a measured price on them.
Every number on this page links to the evidence behind it.

**How I deliver: AI-native, human in the loop.** I work with an AI coding agent as the implementer
and own everything around it: the design and acceptance criteria before any code, the CI gates it
must pass, the review and merge of every pull request, the cost approval and the live proof. I don't write the code by hand; I own whether it is right. [How I work with AI](https://github.com/MicheleCampi/llm-inference-platform/blob/main/docs/how-i-work-with-ai.md).

**Based in Italy (CET) · EU citizen · looking for a full-time employee role, fully remote, EMEA** · async-first · Italian (native), English (professional) · [LinkedIn](https://www.linkedin.com/in/michele-campi)

## At a glance

- **Open source:** 8 pull requests merged by the maintainers of vLLM, llm-d, NVIDIA AIPerf and mistral.rs ([list](#upstream)).
- **AWS EKS, live:** zero-downtime Kubernetes upgrade and rollout, 0 of 350 requests failed ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md)).
- **Disaster recovery, live:** full rebuild from nothing to first response in 21 min 28 s, against a 45-minute target ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md)).
- **GPU on Google Cloud, live:** one NVIDIA L4 serves 2 requests/s within the latency target at 0.76 EUR per million output tokens ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md)); an injected GPU fault is fenced through Kubernetes DRA in 5 s, with no human action ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a033-2026-12-13.md)).
- **GPU energy:** +69% tokens per joule on an H100 from KV-cache reuse ([experiment](https://github.com/MicheleCampi/agentic-kv-energy-experiment)).
- **Own Kubernetes operator (Rust) and controller (Go):** signed Helm chart on Artifact Hub; signed model weights checked before they load.

## How I work remotely

- **Decisions in writing.** 37 architecture decision records in the operator, each stating its evidence; a STRIDE threat model whose counts CI checks.
- **Budget first, bill after.** Every paid GPU session has a cap approved before it starts and is reconciled against the real bill afterwards.
- **Incidents reviewed in writing.** Three blameless [postmortems](https://github.com/MicheleCampi/llm-inference-platform/blob/main/docs/postmortems/README.md) of real incidents (GPU stockouts in two regions, a billing line nobody estimated, a CI apply that failed halfway), each fix a merged PR; a [platform runbook](https://github.com/MicheleCampi/llm-inference-platform/blob/main/docs/runbook.md) and a [production readiness review](https://github.com/MicheleCampi/llm-inference-platform/blob/main/docs/prr.md) with what is still open.
- **Reproducible by default.** Protocols are fixed before data is collected, results ship with the command that regenerates them, negative results are published.
- **Gaps stated, not hidden.** Every repository lists what is not done yet.
- **End to end.** From Terraform and CI to a Rust operator, a Go controller and fixes merged upstream.

## Selected work

| Repository | What it shows |
|---|---|
| [eks-llm-inference-platform](https://github.com/MicheleCampi/eks-llm-inference-platform) | EKS 1.37 with Terraform, Argo CD, Karpenter, Kyverno and External Secrets; `terraform test` in CI with pinned tools. **Zero-downtime upgrades, proven live:** the operator's rolling update and an in-place Kubernetes 1.36 → 1.37 upgrade under an SLO probe, 0 of 350 requests failed, p95 unchanged ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md)). A [game day](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/gameday-2026-11-20.md) with three injected failures, all within SLO (1 failed request of 455); its refuted hypothesis became a [blameless postmortem](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/gameday/postmortem-2026-11-20-s3.md), fixes in code and a [live re-run](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/gameday-rerun-2026-11-21.md) that proved them. Prefix-aware routing with llm-d-router on EKS in two zones: time to first token p50 from 1.43 s to 0.43 s, CPU only ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a025-2026-11-25.md)). **Disaster recovery measured:** RTO and RPO written first ([ADR 0004](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0004-disaster-recovery.md)); a monthly drill rebuilds serving from Git and the weights bucket, empty cluster to first HTTP 200 in 298–310 s on kind ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/dr-rebuild-2026-12-05.md)); timed live on EKS, from nothing to first HTTP 200 in 21 min 28 s against a 45 min RTO, serving model weights whose signature was verified in the pod ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md), one sample). The operator is admitted only with SLSA provenance signed by its own release (Kyverno + Sigstore, [7 of 7 cases](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/provenance-2026-11-29.md) on kind). |
| [aws-ecs-delivery-platform](https://github.com/MicheleCampi/aws-ecs-delivery-platform) | ECS Fargate behind an ALB with Cognito, DEV/QA/PROD image promotion, Terraform apply gated through GitHub OIDC. Measured: the same prod image, by digest, answered [60/60 health checks at 200 on EKS](https://github.com/MicheleCampi/aws-ecs-delivery-platform/blob/main/docs/evidence/A-016-eks-healthz.txt) (output published); cut-over in 158 s with 83/83 and rollback in 174 s with 91/91 (session notes, raw log not retained). [Case study](https://github.com/MicheleCampi/aws-ecs-delivery-platform/blob/main/docs/case-study.md). |
| [gke-llm-inference-platform](https://github.com/MicheleCampi/gke-llm-inference-platform) | Terraform and Argo CD on GKE: scale-to-zero L4 pool, keyless `terraform plan` on every PR, signed release tags; installs the operator from its signed chart, signature checked in CI. **Current vLLM on a real L4, measured live:** vLLM v0.34.0 under the operator, hypotheses written first; at the SLO (TTFT p95 ≤ 1 s, TPOT p95 ≤ 100 ms) one L4 holds 2 req/s of 512-in/128-out requests at 0.76 EUR per million output tokens, 821 requests, 0 failed; the driver that CUDA 13 needs was found and fixed before any spend ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md)). **GPU fault to eviction with no human action, live:** the L4 handed out through Dynamic Resource Allocation; an Xid 79 injected into DCGM reached the exporter in 2 s, a remediator fenced the device with a NoExecute DeviceTaintRule, Kubernetes requested the pod's eviction at 3 s and the service read Ready=False 1 s later; repair to HTTP 200 in 204 s, 110 s of it a drain a faulty GPU does not need ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a033-2026-12-13.md)); failover to a second GPU proven on kind. |
| [vllm-coldstart-operator](https://github.com/MicheleCampi/vllm-coldstart-operator) | Kubernetes operator in Rust: placement, preemption, per-team objectives and cost. Ready means warm: one real completion runs before Ready, so the first request on EKS dropped from 17–19 s to 5.8 s. Pods leave the Service as soon as their node starts shutting down: 0 of 98 requests lost when a node was shut down live on EKS. Exclusive cores on request cut a good rollout's error-budget burn from 5.6–6.6× to 0.75–1.0× its baseline ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/zero-downtime-operator-v0.19.0-2026-12-03.md), kind). **Installable by others:** a signed, attested OCI Helm chart on [Artifact Hub](https://artifacthub.io/packages/helm/vllm-coldstart-operator/vllm-coldstart-operator) (verified publisher); the quickstart runs as written in CI, zero to first completion in 151–291 s; Kubernetes 1.34–1.37 × Helm 3 and 4 ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/distribution-2026-12-06.md)). **Signed weights:** model files signed at staging with OpenSSF Model Signing and verified in the pod before vLLM loads them; 7 of 7 unsigned, tampered, wrong-signer and offline cases refused before load ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/model-signature-2026-12-06.md), kind). **Current Kubernetes APIs:** GPUs through DRA claims, where a tainted device moves the replica to a healthy one ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/dra-2026-12-13.md), kind, v0.27.0); standard status conditions for `kubectl wait`; non-root pods admitted under Pod Security `restricted`, tested in CI. |
| [model-promotion-bridge](https://github.com/MicheleCampi/model-promotion-bridge) | Kubernetes controller in Go (controller-runtime): keeps a served model on the exact revision MLflow promoted, by server-side apply on the operator's resources; a registry outage is never read as "nothing promoted". Run end to end on kind in CI with a real MLflow and the operator serving signed weights ([evidence](https://github.com/MicheleCampi/model-promotion-bridge/blob/main/docs/evidence/e2e-kind-2026-12-07.md)): a tampered revision is stopped by its signature check while the previous one serves, 0 of 314 requests failed through promotion, rollback and a registry outage; envtest on Kubernetes 1.34 and 1.37; v0.4.0 image signed with cosign and SLSA provenance. |
| [inferscope](https://github.com/MicheleCampi/inferscope) | Rust profiler: per-token timing correlated with /proc and NVML; validated on A10, A40 and H100. |
| [llm-inference-platform](https://github.com/MicheleCampi/llm-inference-platform) | Entry point: how the pieces fit, threat model, status checked in CI. |

## Stack

- **AWS:** ECS Fargate, ALB, Cognito, ECR, IAM, CodeBuild/CodePipeline, CloudWatch, EKS
- **Google Cloud:** GKE, Workload Identity, billing export
- **Kubernetes platform:** EKS, GKE, Karpenter, Kyverno, External Secrets, Helm, KEDA, Kueue, llm-d-router (Gateway API Inference Extension), Dynamic Resource Allocation (DRA)
- **Delivery:** Terraform with `terraform test`, Argo CD, Argo Rollouts (SLO-based canary rollback), GitHub Actions with OIDC, signed releases and OCI Helm charts, SLSA provenance verified at admission, model weights signed with OpenSSF Model Signing, CodeQL and OpenSSF Scorecard
- **Reliability:** SLOs with burn-rate alerts, game days, blameless postmortems, runbooks
- **Observability:** Prometheus, Grafana, OpenTelemetry [tracing](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/tracing-2026-12-12.md) (Envoy → llm-d router → vLLM), NVIDIA DCGM exporter, multiwindow burn-rate alerts tested with promtool
- **Code I read, review and own (written with an AI agent):** Rust, Go, Python, HCL, Bash
- **GPU inference:** vLLM, NVIDIA Dynamo, multi-tenant LoRA, eBPF, NVML

## Measurements behind the design decisions

Every result has a protocol fixed before the data was collected, and negative results are published as results.

- **Cost per token:** one L4 at its SLO knee (2 req/s, vLLM v0.34.0) costs [0.76 EUR per million output tokens](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md) on short 512-in/128-out requests, 4.38–8.07 EUR on a load derived from a production trace with long prompts; every paid GPU session is reconciled against the real bill.
- **Warmth-aware failover** on 3×A10: zero errors on the unaffected service, replacement Ready in 57 s before the old pod drained.
- **Autoscaling that counts warming replicas:** 5.85× fewer replica-seconds than a naive autoscaler (kind + simulator).
- **Agentic workloads:** [+69% tokens/joule at high KV-cache reuse (18 cells); across 15 tool-latency cells generation cost stays flat, and the +56% per million tokens is time spent waiting](https://github.com/MicheleCampi/agentic-kv-energy-experiment).
- **Multi-tenant LoRA:** [8 adapters use +6–7% energy per token, and traffic skew costs nothing measurable](https://github.com/MicheleCampi/lora-multitenancy-experiment).
- **Instruments:** [inferscope](https://github.com/MicheleCampi/inferscope) (Rust, NVML energy, KV hit rate) and an eBPF [cold-start probe](https://github.com/MicheleCampi/vllm-coldstart-probe).

## Upstream

Eight pull requests merged by the maintainers. **llm-d** ([#2037](https://github.com/llm-d/llm-d-router/pull/2037), [#2393](https://github.com/llm-d/llm-d-router/pull/2393), [#4560](https://github.com/llm-d/llm-d-router/pull/4560), [#5232](https://github.com/llm-d/llm-d-router/pull/5232) (Go, scheduler: endpoint-attribute scorer and filter promoted to Beta), plus [#2822](https://github.com/llm-d/llm-d-router/issues/2822) reported, fixed upstream in [#2848](https://github.com/llm-d/llm-d-router/pull/2848)), **vLLM** ([#55016](https://github.com/vllm-project/vllm/pull/55016), [#54990](https://github.com/vllm-project/vllm/pull/54990)), **NVIDIA AIPerf** ([#1020](https://github.com/ai-dynamo/aiperf/pull/1020)) and **mistral.rs** ([#2189](https://github.com/EricLBuehler/mistral.rs/pull/2189)).

## Not yet

On-call for a production service with real users. Closest so far: game days with real pages, and a 14-day soak running since 11 December, results on 25 December (hypotheses written first, burn-rate alerts to a real pager, public status page).

## Background

Eight years building cost and capacity models for manufacturers; Finance and Risk Management degree. That is why my infrastructure starts from the budget.
