# Class-Day Runbook — OSMO on `osmoe` (us-east-1)

Operational checklist for running the robotics class against the live
deployment (cluster `osmoe`, prefix `osmoe-dev-a2`, account 337964479953).
Written after the 2026-07-17 recovery session; see Git history for context.

## Known facts about this deployment

| Item | Value |
|------|-------|
| OSMO URL | `https://osmo-aws-east.aariplayground.com` |
| Keycloak URL | `https://osmo-aws-east-auth.aariplayground.com` |
| Working GPU node group | `osmoe-dev-a2-gpu-nvidia-test` (**AL2023_x86_64_NVIDIA** — driver preinstalled) |
| Broken-for-GPU node group | `osmoe-dev-a2-gpu-2026…39` (AL2023_x86_64_STANDARD — keep at 0) |
| System node group | `osmoe-dev-a2-system-2026…3b` (m6i.xlarge) |
| OSMO admin user | `admin` (roles `osmo-admin`, `osmo-backend`) |
| Students | `student01`–`student06` in Keycloak group `User` → OSMO role `osmo-user` |
| Pool / platform | pool `default`, platform `l40s` (the pool default — even CPU-only workflows validate against it) |
| Datasets bucket | `s3://osmoe-dev-a2-datasets-337964479953` |

## Autoscaling (Cluster Autoscaler is installed) — and its one limit

As of 2026-07-17 the **Cluster Autoscaler** runs in `kube-system` (Helm release
`cluster-autoscaler`, image v1.35.0, IRSA role `osmoe-dev-a2-cluster-autoscaler-irsa`).
It manages the **system** and **`gpu-nvidia-test`** node groups; the broken
`AL2023_STANDARD` GPU group is excluded. The GPU ASG carries `node-template`
tags advertising the GPU label/taint/resource for scale-from-zero.

> **CRITICAL — pre-warming ≥1 GPU node is MANDATORY, not optional.** Verified
> 2026-07-17: OSMO validates GPU workflow submissions against *live* platform
> capacity **before** creating any pod. With 0 GPU nodes, `osmo workflow submit`
> is rejected outright — `"There are no resources in platform l40s and pool
> default!"` — so no Pending pod is ever created, and **the Cluster Autoscaler
> has nothing to react to (it will NOT scale the GPU group up from zero for OSMO
> workflows).** The autoscaler's real value here is **1→N burst**: once ≥1 GPU
> node is running, OSMO accepts submissions, and if more students submit than the
> current nodes can hold, CA scales up toward `maxSize=8` automatically (and
> scales the extras back down when idle). So: **always pre-warm at least one GPU
> node before class**, then let CA handle the burst.

## T-60 min before class: pre-warm (REQUIRED for GPU workflows)

```bash
export AWS_REGION=us-east-1
aws eks update-nodegroup-config --cluster-name osmoe \
  --nodegroup-name osmoe-dev-a2-system-2026071517322656440000003b \
  --scaling-config minSize=2,maxSize=4,desiredSize=3
# One GPU node per concurrently-training student (max 8):
aws eks update-nodegroup-config --cluster-name osmoe \
  --nodegroup-name osmoe-dev-a2-gpu-nvidia-test \
  --scaling-config minSize=0,maxSize=8,desiredSize=6
```

Then force pod recreation if anything sits at 0 replicas (the KAI admission
webhook blocks pod creation until its own pod is back — restart order matters):

```bash
kubectl rollout restart deployment -n osmo
kubectl rollout restart statefulset -n keycloak
kubectl rollout restart deployment -n osmo-operator
```

## T-30 min: verify

```bash
# 1. DNS must resolve to the ALBs (alias records — fixed 2026-07-17;
#    if these ever return one bare IP again, the records were hand-edited back)
dig +short osmo-aws-east.aariplayground.com        # expect 2+ ALB IPs
# 2. Login path
curl -s -o /dev/null -w "%{http_code}\n" https://osmo-aws-east.aariplayground.com/   # expect 302
# 3. GPUs allocatable
kubectl get nodes -o custom-columns='NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
# 4. Pool sees the GPUs
osmo resource list
# 5. Warm the Isaac Lab image on every GPU node (first pull is ~20 GB)
osmo workflow submit 003-workflows/gpu_test.yaml
```

## During class

```bash
osmo login https://osmo-aws-east.aariplayground.com          # device flow, browser
osmo profile set pool default
osmo workflow submit 003-workflows/hello_world.yaml           # scheduling works
osmo workflow submit 003-workflows/gpu_test.yaml              # GPU works
osmo workflow submit 003-workflows/isaaclab_pick_and_place_rl.yaml \
  --set-string max_iterations=1000 run_name=class-run-<student>
osmo workflow logs <workflow-id>                              # watch training
```

Trained checkpoints, TensorBoard logs, the exported policy (`.pt` + `.onnx`,
Jetson-deployable), and the policy video land in
`s3://osmoe-dev-a2-datasets-337964479953/osmo-datasets/isaaclab-runs/<run_name>/`.

> **Why this workflow uploads to S3 itself (not OSMO `outputs:`).** In OSMO
> 6.3.1 the osmo-ctrl sidecar fails to write `outputs:`/`inputs:` URLs to the
> path-only dataset bucket ("ValueError: Invalid endpoint:") — it builds the
> boto3 client with an empty endpoint. The dataset ConfigMap schema does **not**
> accept an `endpoint` or `credential` field to fix it (both are rejected and
> crash-loop the service config loader — verified 2026-07-17). So this workflow
> uploads with the pod's `osmo-workflow` IRSA credentials directly. Use the same
> pattern for any new workflow that needs to persist artifacts.

**Validated 2026-07-17** with a 5-iteration smoke run (`run_name=smoke-test`):
training + checkpoint + Isaac Sim video render + S3 upload all succeeded, 10
artifacts uploaded incl. `videos/play/rl-video-step-0.mp4` and
`exported/policy.onnx`. Timing on one g5.2xlarge (A10G): image pull ~2.5 min
(first time only, then cached on the node), training (5 iters, 256 envs) ~1 min,
the `play.py --video` render ~7 min (Isaac Sim renderer startup dominates),
upload ~5 s. A real `max_iterations=1000` run adds only training time.

Two harmless log lines to expect (do not indicate failure): `carb.launcher.plugin`
fork/`Resource temporarily unavailable` errors during Isaac Sim startup (it
retries and continues; `pids.max` is unlimited), and `Warp CUDA error:
cuDeviceGetUuid` during rendering (non-fatal; the video still renders).

Interactive visualization (instructor demo): submit
`003-workflows/isaacsim_livestream.yaml`, then `osmo workflow port-forward`
(TCP + UDP, see the file header) and connect the Isaac Sim WebRTC Streaming
Client (macOS and Windows builds available) to `localhost`.

Windows students: install the OSMO CLI inside **WSL2** (the installer is bash).
macOS students: `curl -fsSL https://raw.githubusercontent.com/NVIDIA/OSMO/refs/heads/main/install.sh | bash`.

## After class: scale to zero (saves ~$9/hr)

```bash
aws eks update-nodegroup-config --cluster-name osmoe \
  --nodegroup-name osmoe-dev-a2-gpu-nvidia-test \
  --scaling-config minSize=0,maxSize=8,desiredSize=0
aws eks update-nodegroup-config --cluster-name osmoe \
  --nodegroup-name osmoe-dev-a2-system-2026071517322656440000003b \
  --scaling-config minSize=0,maxSize=4,desiredSize=0
```

RDS + Redis stay up (state survives). DNS alias records stay valid because
they track the ALB by name, not IP.

## Gotchas learned the hard way

- **Never hand-create A records with literal ALB IPs** — ALB IPs rotate and the
  stale IP eventually belongs to a stranger's load balancer that answers 403.
  Both hostnames are now Route53 **alias** records; keep them that way.
- The Keycloak k8s secret `keycloak/keycloak` (`admin-password`) does **not**
  match the real master-realm admin password (Bitnami upgrade drift). Recovery
  path if admin access is needed: `kc.sh bootstrap-admin user` inside
  `keycloak-0` with `KC_CACHE=local`, then delete the temp admin.
- Terraform tfvars for this deployment drifted from reality (Ubuntu AMI in
  code, AL2023 AMIs deployed; node-group sizing changed manually). Reconcile
  before the next `terraform apply` or it may undo the working node group.
  The Cluster Autoscaler was installed **out-of-band via Helm** (not Terraform),
  and the GPU ASG `node-template` tags + the excluded-standard-GPU tag change
  were applied **directly on the ASGs** — a `terraform apply` may not know about
  these; re-apply them if the ASGs get replaced.
- After any GPU scale-up, expect ~10 min before the node is usable: node join →
  GPU Operator driver install → KAI webhook back → GPU validation. The driver
  install is the long pole — pre-warm for a seamless class start.
- **Cluster Autoscaler will NOT scale the GPU group from zero for OSMO
  workflows** — OSMO rejects GPU submits when no GPU node exists (see the
  Autoscaling section). CA only bursts 1→N once ≥1 GPU node is already up. Do not
  rely on CA to bring up the first GPU node; pre-warm it.
- The OSMO service validates its ConfigMap with a strict schema and **refuses to
  serve invalid config, keeping the previous one** (new pods crash-loop, healthy
  pods keep serving). If you edit `services.configs.*`, watch for
  `configmap_loader` ERROR lines (`kubectl logs -n osmo deploy/osmo-service`) and
  revert if you see "Extra inputs are not permitted".
