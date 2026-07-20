# Class-Day Runbook — OSMO on `osmoe` (us-east-1)

Operational checklist for running the robotics class against the live
deployment (cluster `osmoe`, prefix `osmoe-dev-a2`, account <ACCOUNT_ID>).
Written after the 2026-07-17 recovery session; see Git history for context.

> **Redacted for the public repo.** `<OSMO_HOST>` and `<KEYCLOAK_HOST>` stand in
> for the OSMO and Keycloak hostnames, and `<ACCOUNT_ID>` for the AWS account
> number. The instructor/operator has the real values; students receive the login
> URL together with their credentials.

## Known facts about this deployment

| Item | Value |
|------|-------|
| OSMO URL | `https://<OSMO_HOST>` |
| Keycloak URL | `https://<KEYCLOAK_HOST>` |
| Working GPU node group | `osmoe-dev-a2-gpu-nvidia-test` (**AL2023_x86_64_NVIDIA** — driver preinstalled) |
| Broken-for-GPU node group | `osmoe-dev-a2-gpu-2026…39` (AL2023_x86_64_STANDARD — keep at 0) |
| System node group | `osmoe-dev-a2-system-2026…3b` (m6i.xlarge) |
| OSMO admin user | `admin` (roles `osmo-admin`, `osmo-backend`) |
| Students | `student01`–`student06` in Keycloak group `User` → OSMO role `osmo-user` |
| Pool / platform | pool `default`, platform `l40s` (the pool default — even CPU-only workflows validate against it) |
| Datasets bucket | `s3://osmoe-dev-a2-datasets-<ACCOUNT_ID>` |

---

# Student Guide — Step by Step

**Do these steps in order.** You only need the **OSMO CLI** and a web browser —
no AWS account, no `kubectl`, nothing else installed on your laptop. Setup is
~10 minutes and you do it once.

## Step 0 — What you need
- A laptop (**macOS** or **Windows**) with a web browser.
- Your login from the instructor: a username like `student03` and a temporary
  password.
- **Windows users:** you'll run the CLI inside WSL2 (Linux on Windows). Set it up
  once in Step 1.

## Step 1 — Install the OSMO CLI

**macOS / Linux** — open Terminal and run:
```bash
curl -fsSL https://raw.githubusercontent.com/NVIDIA/OSMO/refs/heads/main/install.sh | bash
```

**Windows** — the installer is a Linux script, so use WSL2:
1. Open **PowerShell as Administrator**, run `wsl --install`, then reboot.
2. Launch the **Ubuntu** app, then run the same `curl … | bash` command above.

**Verify:**
```bash
osmo --help
```
You should see the OSMO usage text. If you get `osmo: command not found`, close
and reopen your terminal (the installer updates your PATH) and try again.

## Step 2 — Get the class workflow files
The submit commands below reference workflow files from the class repo. Get them:
```bash
git clone https://github.com/Danny024/aari_aws_nvidia_tutorials.git
cd aari_aws_nvidia_tutorials/osmo-on-aws
```
(If you don't have access to the repo, ask your instructor for the
`003-workflows/` folder and `cd` into the directory that contains it.) **Run every
`osmo workflow submit …` command below from this `osmo-on-aws/` directory.**

## Step 3 — Log in
```bash
osmo login https://<OSMO_HOST>
```
- The CLI prints a URL + a short code and opens your browser.
- Sign in with your **studentNN** username and temporary password.
- **First login only:** you'll be prompted to set your own new password.
- When the browser confirms, return to the terminal — it prints
  `Successfully logged in`.

> If the browser shows **403 Forbidden** or won't load, **stop and tell your
> instructor.** That's a server-side DNS/config issue, not something you did.

## Step 4 — Point at the class compute pool
```bash
osmo profile set pool default
```

## Step 5 — Confirm you're connected
```bash
osmo resource list
```
You should see at least one node in **pool `default`, platform `l40s`** with a
GPU. If the list is empty, the GPU node is still starting — wait a minute and
re-run, or ask the instructor to pre-warm it.

## Step 6 — Warm-up: prove the pipeline works (run these first)
```bash
osmo workflow submit 003-workflows/hello_world.yaml   # scheduling works (~30 s, no GPU)
osmo workflow submit 003-workflows/gpu_test.yaml      # GPU works, runs nvidia-smi (~1-2 min)
```
Each submit prints a **workflow ID**. Track them:
```bash
osmo workflow list            # all your workflows + status
osmo workflow logs <id>       # live logs for one workflow
```
Wait until both show **COMPLETED** before continuing.

## Step 7 — Train your construction robot (reinforcement learning)
Use a **unique run name** (your own name) so your files don't collide with
classmates':
```bash
osmo workflow submit 003-workflows/isaaclab_pick_and_place_rl.yaml \
  --set-string run_name=class-run-alice max_iterations=1000 \
    storage_url=s3://<DATASETS_BUCKET>/osmo-datasets/isaaclab-runs
```
> Your instructor gives you the real `<DATASETS_BUCKET>` (the class datasets
> bucket) — paste it into the command above.

This trains a Franka arm to pick up and lift a cube — the base pick-and-place
skill — using reinforcement learning (RSL-RL PPO) in Isaac Lab, then replays the
trained policy in Isaac Sim and records a video. Everything saves to cloud
storage automatically.

Watch it learn:
```bash
osmo workflow logs <workflow-id>
```
Look for `Learning iteration N/1000` and the reward climbing / position-error
falling. A 1000-iteration run is roughly **10–20 minutes** on one GPU.

> **Normal log lines, not errors** (ignore them): `carb.launcher.plugin …
> Resource temporarily unavailable` during Isaac Sim startup, and `Warp CUDA
> error: cuDeviceGetUuid` during rendering. Training and the video still succeed.

## Step 8 — Watch your trained robot live (Isaac Sim)

This streams a live 3D Isaac Sim view to your laptop — **no GPU needed locally**.

### 8a — Install the Isaac Sim WebRTC Streaming Client (one time)

Download it from the **"Latest Release"** section of the Isaac Sim download page:
<https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html>
(look for **"Isaac Sim WebRTC Streaming Client"** — current version ~1.0.6).
There are native builds for **Windows, macOS, and Linux** — pick yours:

**Windows** — installer is a `.exe`:
1. Download the `.exe` from the Latest Release section and run it.
2. Launch **Isaac Sim WebRTC Streaming Client** from the Start menu.
3. If it later won't connect, allow the app (and `kit.exe`) through **Windows
   Firewall** (Control Panel → System and Security → Windows Defender Firewall →
   Allow an app). Ports it uses: **UDP 47998** and **TCP 49100**.

**macOS** — a `.dmg`:
1. Download the `.dmg`, open it, and **drag the app onto the Applications
   folder** icon.
2. Launch it from **Applications**.
3. If macOS blocks it as from an "unidentified developer", go to **System
   Settings → Privacy & Security**, scroll down, and click **Open Anyway** (or
   right-click the app → **Open** the first time).

**Linux** — an `.AppImage` (or `.deb`):
```bash
# AppImage
chmod +x isaacsim-webrtc-streaming-client-*.AppImage
sudo apt install -y libfuse2          # required on Ubuntu 22.04+
./isaacsim-webrtc-streaming-client-*.AppImage
# or Debian package:  sudo dpkg -i ./isaacsim-webrtc-streaming-client-*-linux-*.deb && sudo apt -f install
```

### 8b — Start the stream and connect

1. Launch the streaming workflow and note its `<workflow-id>`:
   ```bash
   osmo workflow submit 003-workflows/isaacsim_livestream.yaml
   ```
2. Wait until the logs show Isaac Sim is up:
   ```bash
   osmo workflow logs <workflow-id>   # wait for "Isaac Sim ... Streaming App is loaded"
   ```
3. Open **two** terminals and forward the streaming ports (TCP in one, UDP in the
   other — exact ports are in the header of that YAML):
   ```bash
   osmo workflow port-forward <workflow-id> stream --port 47995-48012,49000-49007,49100 --connect-timeout 300
   osmo workflow port-forward <workflow-id> stream --port 47995-48012,49000-49007 --udp --connect-timeout 300
   ```
4. Open the client, leave the server address as the default **`127.0.0.1`**, and
   click **Connect**. (The port-forward tunnels the remote Isaac Sim to your
   localhost, so you connect to `127.0.0.1`, not a remote IP.) It may take a few
   seconds; if you get a blank screen, use **View → Reload** in the client.

> **Windows note:** you run `osmo` and the port-forward inside WSL2, but the
> WebRTC client is a native Windows app. WSL2 forwards TCP to Windows `localhost`
> automatically; UDP across that boundary can be flaky. If the video won't start
> on Windows, that's the usual cause — the instructor's macOS/Linux demo is the
> reliable fallback, or run the streaming client inside the same WSL2 (Linux
> AppImage) if you have a GUI there.

Your training outputs — the recorded **policy video** (`videos/play/…mp4`), the
deployable **`policy.onnx`**, and TensorBoard logs — are stored in the class S3
bucket under your `run_name`. Your instructor can share the video or a
TensorBoard view.

## Student troubleshooting
| Symptom | What to do |
|---|---|
| `osmo login` → 403, or the page won't load | Server-side DNS/config — tell the instructor (not your fault). |
| Logged in but **"Access Denied"** | Your account needs a role — tell the instructor. |
| Submit rejected: **"no resources in platform l40s"** | No GPU node is running — ask the instructor to pre-warm one. |
| Workflow stuck **PENDING** for minutes | A GPU node is spinning up (~2–10 min). Wait; it will run. |
| `osmo: command not found` | Reopen your terminal (PATH update), or re-run the install command. |
| Workflow **FAILED** immediately | Run `osmo workflow logs <id>`; if unclear, share the last ~20 lines with the instructor. |
| `port-forward` → **500 "Backend default has no router"** | Server-side, not your command — tell the instructor. (Fix: restart `osmo-router` then `osmo-service`; see the cold-start section.) |

---

# Instructor / Operator Playbook

Everything below is for whoever runs the cluster (not the students).

## Instructor: full class setup checklist

Do these before class. Each item links to its detailed section below.

0. **Cluster access** (one time) — you need AWS credentials for account
   `<ACCOUNT_ID>`, then:
   ```bash
   aws eks update-kubeconfig --name osmoe --region us-east-1
   kubectl get nodes    # confirm you can reach the cluster
   ```
1. **Student accounts + passwords** — ensure `student01`–`student06` exist in the
   `osmo` realm in group `User`, and set each a password → see *Student accounts
   & passwords* below. Distribute credentials privately.
2. **Repo access** — grant students read on the GitHub repo (**Settings →
   Collaborators and teams → Add people**), or hand them the `003-workflows/`
   folder. (The Student Guide's Step 2 has them `git clone` it.)
3. **Pre-warm nodes** (T-60) — REQUIRED for GPU workflows → see *T-60 pre-warm*.
4. **Verify** (T-30) → see *T-30 verify*.
5. **Smoke check** — run the whole student path once yourself → see *Instructor
   smoke check*.
6. **Hand out** the Student Guide (top of this doc) + each student's credentials.

## Student accounts & passwords (Keycloak)

Students authenticate against Keycloak (realm `osmo`). Membership in the `User`
group maps to the OSMO `osmo-user` role, which is what lets them submit
workflows. `student01`–`student06` already exist in that group.

### Option A — Keycloak Admin Console (click-through, easiest)

1. Open **`https://<KEYCLOAK_HOST>/admin/`** and sign in to
   the **master** realm as `admin` (the password you set when running
   `03-deploy-keycloak.sh --admin-password …`; if you don't have it, see
   *Recover admin access* below).
2. Top-left **realm selector → `osmo`**.
3. **Users →** click `studentNN` **→ Credentials tab → Set password**.
4. Enter the password. Leave **Temporary = On** to force the student to choose
   their own password at first login (recommended), or Off for a fixed one. Save.
5. To **create** a missing student: **Users → Add user** (username `studentNN`,
   Email verified On, Enabled On) → **Create → Credentials → Set password →**
   then **Groups → Join Group → `User`**.

### Option B — set all six at once via the Admin API

```bash
KC=https://<KEYCLOAK_HOST>
read -rsp 'Keycloak admin password: ' PW; echo
TOK=$(curl -s "$KC/realms/master/protocol/openid-connect/token" \
  -d client_id=admin-cli -d grant_type=password -d username=admin \
  --data-urlencode "password=$PW" | jq -r .access_token)
for i in 01 02 03 04 05 06; do
  U="student$i"
  UID=$(curl -s "$KC/admin/realms/osmo/users?username=$U&exact=true" \
        -H "Authorization: Bearer $TOK" | jq -r '.[0].id')
  SPW=$(openssl rand -base64 12 | tr '+/' 'Aa')          # random per student
  curl -s -X PUT "$KC/admin/realms/osmo/users/$UID/reset-password" \
    -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' \
    -d "{\"type\":\"password\",\"value\":\"$SPW\",\"temporary\":true}"
  echo "$U  $SPW"                                          # give to the student privately
done
```

Prints `studentNN  <password>` for each. **Distribute privately** (DM/email) and
do **not** commit these anywhere. `temporary:true` forces a reset at first login.

### Recover admin access (if the Keycloak admin password is unknown)

The stored k8s secret `keycloak/keycloak` does **not** match the real master-realm
admin password (Bitnami image drift). Mint a temporary admin inside the pod:

```bash
TMPPW='ChooseAStrongTempPassword!'
kubectl exec -n keycloak keycloak-0 -- env KC_CACHE=local \
  KC_BOOTSTRAP_ADMIN_USERNAME=tmpadmin KC_BOOTSTRAP_ADMIN_PASSWORD="$TMPPW" \
  /opt/bitnami/keycloak/bin/kc.sh bootstrap-admin user \
  --username:env KC_BOOTSTRAP_ADMIN_USERNAME --password:env KC_BOOTSTRAP_ADMIN_PASSWORD
# Log into the console (or the API above) as tmpadmin / $TMPPW, do your work,
# then delete tmpadmin from the master realm when done.
```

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

> **Account quota caps GPU nodes at 2 today (verified 2026-07-20).** The account's
> *Running On-Demand G and VT instances* quota (Service Quotas `L-DB2E81BA`) is
> **16 vCPUs**; each `g5.2xlarge` is 8 vCPU, so **only 2 GPU nodes launch**.
> Requesting `desiredSize=6` brings up 2 and the ASG logs `VcpuLimitExceeded` for
> the rest (the Spot-G quota is 0, so Spot is not a fallback). So **>2 students can
> submit, but only 2 train at once** — the extra jobs sit `PENDING` and OSMO/KAI
> start them as GPUs free up. To lift the cap, request an increase *first* (48
> vCPU = 6 nodes, 64 = 8) and wait for approval before class:
> ```bash
> aws service-quotas request-service-quota-increase \
>   --service-code ec2 --quota-code L-DB2E81BA --desired-value 64
> ```
> Until then, pre-warm 2 with `--scaling-config minSize=2,maxSize=8,desiredSize=2`.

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
dig +short <OSMO_HOST>        # expect 2+ ALB IPs
# 2. Login path
curl -s -o /dev/null -w "%{http_code}\n" https://<OSMO_HOST>/   # expect 302
# 3. GPUs allocatable
kubectl get nodes -o custom-columns='NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
# 4. Pool sees the GPUs
osmo resource list
# 5. Warm the Isaac Lab image on every GPU node (first pull is ~20 GB)
osmo workflow submit 003-workflows/gpu_test.yaml
```

## Instructor smoke check (run once before students join)

Walk the exact student path yourself first, so class starts on a known-good
system. Students then follow the **Student Guide** above.

```bash
osmo login https://<OSMO_HOST>          # device flow, browser
osmo profile set pool default
osmo resource list                                            # GPU visible in pool 'default' / 'l40s'?
osmo workflow submit 003-workflows/hello_world.yaml           # scheduling works
osmo workflow submit 003-workflows/gpu_test.yaml              # GPU works
osmo workflow submit 003-workflows/isaaclab_pick_and_place_rl.yaml \
  --set-string max_iterations=1000 run_name=class-run-<student> \
    storage_url=s3://<DATASETS_BUCKET>/osmo-datasets/isaaclab-runs
osmo workflow logs <workflow-id>                              # watch training
```

Trained checkpoints, TensorBoard logs, the exported policy (`.pt` + `.onnx`,
Jetson-deployable), and the policy video land in
`s3://osmoe-dev-a2-datasets-<ACCOUNT_ID>/osmo-datasets/isaaclab-runs/<run_name>/`.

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

## Bringing the cluster back from zero (startup after a park)

Run this **~60 min before class** after the node groups have been parked at 0.
Scaling the nodes back up restores the hardware, but the control plane does
**not** fully self-heal from a cold start — so this sequence also un-sticks it and
verifies end-to-end. Nothing was lost while parked (state is in RDS/Redis/S3).

```bash
export AWS_REGION=us-east-1
CLUSTER=osmoe
SYS_NG=osmoe-dev-a2-system-2026071517322656440000003b
GPU_NG=osmoe-dev-a2-gpu-nvidia-test
```

**1. Scale the node groups back up**
```bash
aws eks update-nodegroup-config --cluster-name $CLUSTER --nodegroup-name $SYS_NG \
  --scaling-config minSize=2,maxSize=4,desiredSize=3
# GPU: one node per concurrently-training student (up to 8). REQUIRED — OSMO
# rejects GPU submits when 0 GPU nodes exist; the autoscaler can't cover node #1.
# NOTE: only 2 GPU nodes launch until the On-Demand G quota is raised — see the
# "Account quota caps GPU nodes at 2" note in the T-60 section above.
aws eks update-nodegroup-config --cluster-name $CLUSTER --nodegroup-name $GPU_NG \
  --scaling-config minSize=1,maxSize=8,desiredSize=6
```

**2. Wait for the nodes to join and go Ready**
```bash
kubectl wait --for=condition=Ready nodes --all --timeout=600s
kubectl get nodes -o wide
```

**3. Confirm the GPU scheduler (KAI) + GPU operator are back BEFORE restarting OSMO**
The KAI admission webhook blocks OSMO pod creation until KAI's own pods run — a
cold-start ordering trap. Wait for these to be all-Running first:
```bash
kubectl get pods -n kai-scheduler                     # all Running
kubectl get pods -n gpu-operator | grep -v Running    # wait until nothing but Running remains
```

**4. Restart the control-plane pods (they don't self-heal from zero)**
```bash
kubectl rollout restart deployment  -n osmo
kubectl rollout restart statefulset -n keycloak
kubectl rollout restart deployment  -n osmo-operator
kubectl rollout restart deployment  -n external-secrets
kubectl rollout status  deployment/osmo-service       -n osmo     --timeout=300s
kubectl rollout status  deployment/osmo-gateway-envoy -n osmo     --timeout=300s
kubectl rollout status  statefulset/keycloak          -n keycloak --timeout=300s
```

> **Interactive router (port-forward / exec).** The `rollout restart deployment -n
> osmo` above bounces `osmo-router` and `osmo-service` together, and the router can
> fail to register against backend `default`. Then `osmo workflow port-forward`
> (the livestream demo, Step 8) returns `500 "Backend default has no router!"` even
> though workflows schedule and run fine. Fix by restarting the router **first**,
> then the service, so the service re-discovers it:
> ```bash
> kubectl rollout restart deploy/osmo-router  -n osmo
> kubectl rollout status  deploy/osmo-router  -n osmo --timeout=180s
> kubectl rollout restart deploy/osmo-service -n osmo
> kubectl rollout status  deploy/osmo-service -n osmo --timeout=240s
> ```
> Verified 2026-07-21. Quick check: `osmo workflow port-forward <any-finished-wf>
> stream --port 49100 --connect-timeout 5` should return `410 "not running"`
> (router lookup passed), not the 500.

**5. Wait for the GPU to be allocatable** (~2 min — driver is baked into the AL2023_NVIDIA AMI)
```bash
kubectl get nodes -l nvidia.com/gpu.present=true \
  -o custom-columns='NODE:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
# the GPU column should read 1, not <none>
```

**6. Verify end-to-end** (run from a machine on the ALB allow-list)
```bash
curl -s -o /dev/null -w "OSMO UI:  %{http_code}\n" https://<OSMO_HOST>/                                                    # expect 302
curl -s -o /dev/null -w "Keycloak: %{http_code}\n" https://<KEYCLOAK_HOST>/realms/osmo/.well-known/openid-configuration   # expect 200
osmo login https://<OSMO_HOST>
osmo profile set pool default
osmo resource list                                    # GPU visible under pool 'default' / platform 'l40s'
osmo workflow submit 003-workflows/hello_world.yaml   # scheduling works
osmo workflow submit 003-workflows/gpu_test.yaml      # GPU works
```

If OSMO pods are stuck (e.g. `FailedCreate … admission webhook "admission.kai-scheduler.svc"`),
re-check step 3, then re-run the step-4 rollout restart. See *Gotchas* below.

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
