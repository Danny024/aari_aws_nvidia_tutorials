# Rebuild Guide — Restoring OSMO After a Network-Layer Teardown

Between class days the OSMO **network layer** (NAT gateway, ALBs, Elastic IPs) and
all compute may be torn down to stop idle AWS spend while **keeping the cluster,
RDS, Redis, and S3 data intact**. This guide brings it back.

> Companion to [`TEARDOWN.md`](./TEARDOWN.md): teardown removes, this restores.
>
> **No local terraform state:** if the deployment's terraform state is reachable
> (e.g. the GitLab backend), prefer `terraform apply` — it recreates the NAT,
> routes, and everything else in one step. These manual AWS CLI steps are the
> fallback for when the state is not available on the machine you're working from.

## What you restore vs. what self-heals

| Must recreate manually | Self-heals once the cluster scales up |
|---|---|
| **NAT gateway + private default route** (Step 1) | The 2 ALBs — the AWS LB Controller reconciles the `Ingress` objects |
| Node group capacity (Step 2) | Route53 records — `external-dns` repoints them to the new ALB DNS names |
| GPU advertisement (Step 3) | |

The ALBs and DNS come back on their own with **new** addresses — nothing to do
there. The NAT gateway does **not** come back on its own.

## Prerequisites

```bash
# AWS CLI authenticated to the OSMO account, region us-east-1.
# Point kubectl at the cluster (control plane is up even with 0 nodes):
aws eks update-kubeconfig --region us-east-1 --name osmoe
```

## Step 1 — Recreate the NAT gateway (private-subnet egress)

**Why this is step 1:** after a network teardown the private route table's default
route is a **blackhole** (it points at the deleted NAT). Nodes in private subnets
will come up `Ready` but **cannot reach the internet**, so image pulls from
`nvcr.io`, Docker Hub, etc. fail and student GPU jobs hang at `ImagePullBackOff`.

OSMO uses a **single shared NAT** for all private/db/cache subnets across both
AZs, so one NAT gateway plus one route update fully restores egress.

Run this shortly **before** class — it re-incurs ~**$33/mo** (NAT) + ~**$3.6/mo**
(EIP), so don't run it days early.

```bash
#!/usr/bin/env bash
set -euo pipefail

REGION=us-east-1
PREFIX=osmoe-dev-a2      # terraform name prefix; change if your deployment differs
NAT_AZ=us-east-1a        # AZ whose public subnet hosts the single NAT

# --- Discover the public subnet (NAT lives here) and the private route table ---
PUBLIC_SUBNET=$(aws ec2 describe-subnets --region "$REGION" \
  --filters "Name=tag:Name,Values=${PREFIX}-vpc-public-${NAT_AZ}" \
  --query 'Subnets[0].SubnetId' --output text)
PRIVATE_RT=$(aws ec2 describe-route-tables --region "$REGION" \
  --filters "Name=tag:Name,Values=${PREFIX}-vpc-private" \
  --query 'RouteTables[0].RouteTableId' --output text)
echo "public subnet = $PUBLIC_SUBNET   private route table = $PRIVATE_RT"
# Expected (verified 2026-07-23):
#   public subnet = subnet-0b650de77e3dfcde6   private route table = rtb-09dcf3cdc1a225f55
# If either prints 'None', the VPC was rebuilt with different tags — re-check names.

# --- 1) Allocate a fresh Elastic IP for the NAT ---
ALLOC_ID=$(aws ec2 allocate-address --region "$REGION" --domain vpc \
  --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=${PREFIX}-vpc-${NAT_AZ}}]" \
  --query AllocationId --output text)

# --- 2) Create the NAT gateway in the public subnet ---
NAT_ID=$(aws ec2 create-nat-gateway --region "$REGION" \
  --subnet-id "$PUBLIC_SUBNET" --allocation-id "$ALLOC_ID" \
  --tag-specifications "ResourceType=natgateway,Tags=[{Key=Name,Value=${PREFIX}-vpc-${NAT_AZ}}]" \
  --query 'NatGateway.NatGatewayId' --output text)
echo "new NAT gateway = $NAT_ID   (EIP allocation = $ALLOC_ID)"

# --- 3) Wait until it is available (~1-2 min) ---
aws ec2 wait nat-gateway-available --region "$REGION" --nat-gateway-ids "$NAT_ID"
echo "NAT gateway is available"

# --- 4) Repoint the private route table's default route to the new NAT.
#        The route exists as a blackhole entry, so replace-route is correct;
#        create-route is the fallback if the route was fully removed. ---
aws ec2 replace-route --region "$REGION" --route-table-id "$PRIVATE_RT" \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_ID" \
  || aws ec2 create-route --region "$REGION" --route-table-id "$PRIVATE_RT" \
       --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_ID"

# --- 5) Verify: default route should be state=active -> the new NAT ---
aws ec2 describe-route-tables --region "$REGION" --route-table-ids "$PRIVATE_RT" \
  --query "RouteTables[0].Routes[?DestinationCidrBlock=='0.0.0.0/0'].{NAT:NatGatewayId,State:State}" \
  --output table
```

## Step 2 — Scale the node groups back up

Bring the **system** node group up first — it revives `kai-scheduler` and the AWS
LB Controller (which then recreates the ALBs) — then the **GPU** node group.

> GPU ceiling: the account's "Running On-Demand G and VT instances" quota is
> **16 vCPU = exactly 2 `g5.2xlarge` nodes**. Keep the GPU node group at
> `desired=max=2`; a higher max just thrashes against a quota it cannot win.

```bash
REGION=us-east-1; CLUSTER=osmoe

SYS_NG=$(aws eks list-nodegroups --cluster-name "$CLUSTER" --region "$REGION" \
  --query "nodegroups[?contains(@,'system')] | [0]" --output text)
GPU_NG=$(aws eks list-nodegroups --cluster-name "$CLUSTER" --region "$REGION" \
  --query "nodegroups[?contains(@,'gpu-nvidia-test')] | [0]" --output text)
echo "system NG = $SYS_NG   gpu NG = $GPU_NG"

# System first, then wait for it to be ACTIVE before the GPU group.
aws eks update-nodegroup-config --cluster-name "$CLUSTER" --nodegroup-name "$SYS_NG" \
  --region "$REGION" --scaling-config minSize=1,maxSize=4,desiredSize=2
aws eks wait nodegroup-active --cluster-name "$CLUSTER" --nodegroup-name "$SYS_NG" --region "$REGION"

aws eks update-nodegroup-config --cluster-name "$CLUSTER" --nodegroup-name "$GPU_NG" \
  --region "$REGION" --scaling-config minSize=2,maxSize=2,desiredSize=2
aws eks wait nodegroup-active --cluster-name "$CLUSTER" --nodegroup-name "$GPU_NG" --region "$REGION"
```

> Do **not** start the standalone `aari-isaac-sim` `g5.2xlarge` instances during
> class — each is 8 vCPU and starting one exhausts the GPU quota, blocking a class
> GPU node from launching.

## Step 3 — Fix GPU advertisement (NFD / kai-scheduler deadlock)

Scaling up from zero does **not** restore GPUs on its own. The
`kai-scheduler` admission webhook comes back without endpoints during the
scale-up window, which leaves `node-feature-discovery-master` stuck at 0 replicas
in ReplicaSet backoff — so no `pci-10de` label is applied and **no NVIDIA
daemonset ever schedules**. Nodes look `Ready`; GPUs are simply never advertised.

Fix (a plain `kubectl scale` is not enough — the backoff makes it a no-op; the
rollout restart creates a fresh ReplicaSet that retries immediately):

```bash
kubectl rollout restart deploy/gpu-operator-node-feature-discovery-master -n gpu-operator
```

## Step 4 — Verify before telling students to log in

```bash
# GPUs advertised on the GPU nodes (expect nvidia.com/gpu = 1 on each g5.2xlarge)
kubectl get nodes -o custom-columns='NODE:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'

# ALBs recreated by the LB Controller (expect k8s-osmo-* and k8s-keycloak-*)
aws elbv2 describe-load-balancers --region us-east-1 \
  --query "LoadBalancers[].LoadBalancerName" --output text

# NAT egress works from a node (should reach the internet, not blackhole)
#   kubectl run egress-test --rm -it --restart=Never --image=busybox -- wget -qO- https://nvcr.io >/dev/null && echo OK

# Then confirm the OSMO UI and Keycloak return HTTP 200 once external-dns
# has repointed Route53 to the new ALB DNS names (can take a few minutes).
```

## Tearing it back down after class

To return to the cheap resting state (this is what removed it on 2026-07-23):

```bash
# Delete the 2 ALBs (they'll auto-recreate next scale-up); delete the NAT gateway;
# then release its Elastic IP once disassociated. The 4 ALB EIPs release
# automatically with the ALBs.
aws ec2 delete-nat-gateway  --region us-east-1 --nat-gateway-id <NAT_ID>
aws ec2 wait nat-gateway-deleted --region us-east-1 --nat-gateway-ids <NAT_ID>
aws ec2 release-address     --region us-east-1 --allocation-id <NAT_EIP_ALLOC_ID>
# Scale node groups to desiredSize=0 (system + gpu) to drop all compute.
```

For a full platform teardown (cluster + RDS + Redis + S3, ~$0 bill, full
rebuild required), see [`TEARDOWN.md`](./TEARDOWN.md).
