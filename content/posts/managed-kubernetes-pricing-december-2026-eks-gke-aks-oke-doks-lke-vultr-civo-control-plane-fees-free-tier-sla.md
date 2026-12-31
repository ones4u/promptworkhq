---
title: "Managed Kubernetes pricing December 2026: what EKS, GKE, AKS, OKE, DOKS, LKE, Vultr and Civo charge for the control plane"
description: "Every major managed Kubernetes service compared on its control-plane fee, free tier, SLA and extended-support surcharge: Amazon EKS $0.10 per cluster-hour ($0.60 in extended support), GKE $0.10 with a $74.40 monthly credit, AKS Free/$0.10/$0.60 and $0.16 Automatic, OKE free/$0.10, DigitalOcean DOKS free with $40 HA, Akamai LKE free with $60 HA and $300 Enterprise, Vultr VKE free and Civo free."
seo_title: "Managed Kubernetes pricing December 2026: EKS, GKE, AKS, OKE"
seo_desc: "Control-plane fees Dec 2026: EKS and GKE $0.10/hr, AKS free/$0.10/$0.60, OKE free/$0.10, DOKS free (HA $40), LKE free (HA $60), Vultr and Civo free."
slug: managed-kubernetes-pricing-december-2026-eks-gke-aks-oke-doks-lke-vultr-civo-control-plane-fees-free-tier-sla
date: 2026-12-31
tags: kubernetes, cloud, amazon eks, google kubernetes engine, azure aks, docker, pricing, 2026
---

## Quick Summary (TL;DR)

- **The control plane costs $0.10 per cluster per hour at Amazon EKS, Google GKE and Azure AKS Standard — about $73 a month at 730 hours — and the same $0.10 at Oracle OKE Enhanced.** The difference is what you get around it: GKE gives a **$74.40 monthly credit per billing account** (roughly one free zonal Standard or Autopilot cluster), AKS Standard includes a financially backed SLA, and EKS has no free allowance at all.
- **Six options charge nothing for a standard control plane: Azure AKS Free, Oracle OKE Basic, DigitalOcean DOKS, Akamai LKE, Vultr VKE and Civo.** But the free tiers are not equal: AKS Free and OKE Basic carry no financially backed SLA, DOKS's SLA is tied to its **$40-a-month HA** control plane, LKE HA starts at **$60 a month** per cluster and LKE Enterprise costs **$300 a month**; Vultr and Civo simply bill worker nodes and add-ons.
- **The most expensive mistake is staying on an old Kubernetes version.** EKS charges **$0.60 per cluster-hour** once a version is in extended support (14 months standard, then 12 months extended) — $438 a month against $73 — and GKE adds $0.50 an hour on the extended release channel; AKS Premium charges $0.60 an hour for Long Term Support, and AKS Automatic adds a $0.16-an-hour hosted component plus per-vCPU compute. All figures are from the providers' own pricing pages, checked on 31 December 2026.

Kubernetes control-plane pricing looks simple — "$0.10 an hour, or free" — and then the bill arrives with six clusters, two of them on versions no longer in standard support, a load balancer per namespace and an egress line from the image registry. This guide compares the eight managed Kubernetes services a small team is most likely to consider — **Amazon EKS, Google GKE, Azure AKS, Oracle OKE, DigitalOcean DOKS, Akamai LKE, Vultr VKE and Civo** — on the part prices are easiest to quote and hardest to compare: the cluster management fee, free tier, SLA, node limits and extended-support charges.

Every figure is from the providers' own pricing, documentation or price list pages, checked on <time datetime="2026-12-31">31 December 2026</time>. **Checked 2026-12-31.** Worker-node compute is billed separately by all eight and is not compared here.

## Control-plane fees side by side

| Provider and tier | Control-plane fee | Free allowance | SLA | Node limit and notes |
| --- | --- | --- | --- | --- |
| **Amazon EKS — standard support** | **$0.10 per cluster per hour** (~$73/mo at 730 h) | None | 99.95% monthly uptime (standard tier) | Fee is flat whatever the node count; worker nodes, load balancers and storage billed separately |
| **Amazon EKS — extended support** | **$0.60 per cluster per hour** (standard $0.10 + $0.50) | — | Same | Applies for the 12 months after the 14-month standard-support window for a Kubernetes version |
| **Google GKE — Standard and Autopilot** | **$0.10 per cluster per hour** in all modes | **$74.40 monthly credit per billing account** — one zonal Standard or Autopilot cluster; no roll-over; regional Standard clusters not covered | 99.95% Autopilot and regional Standard control plane; 99.5% zonal Standard | Up to 65,000 nodes (Standard) or 5,000 (Autopilot); extended release channel adds $0.50/hr when a version leaves standard support |
| **Azure AKS — Free** | **$0** | Whole tier is free | **No financially backed SLA** | Up to 1,000 nodes; Microsoft recommends fewer than 10; pay for VMs and resources |
| **Azure AKS — Standard** | **$0.10 per cluster per hour** | None | 99.95% with availability zones; 99.9% without | Up to 5,000 nodes |
| **Azure AKS — Premium** | **$0.60 per cluster per hour** | None | Same as Standard | Adds 24-month Long Term Support (LTS) |
| **Azure AKS Automatic** | **$0.16 per cluster per hour** hosted component, plus a per-vCPU Automatic compute charge on top of the VMs | None | Standard API server SLA plus a pod-readiness SLA | Nodes managed for you; recommended default for most production workloads |
| **Oracle OKE — Basic** | **$0** | Whole tier is free | Service level objective only, no financially backed SLA | Up to 1,000 managed nodes; core features only |
| **Oracle OKE — Enhanced** | **$0.10 per cluster per hour**; virtual nodes **$0.015 per node per hour** | None | Financially backed SLA | Up to 5,000 nodes with Flannel (2,000 with VCN-native pod networking); required for virtual nodes, workload identity, managed add-ons and node cycling |
| **DigitalOcean DOKS** | **$0** for the standard control plane; **$40 per month** (prorated hourly) for HA | Standard control plane free | SLA only with HA enabled (99.95%) | Up to 1,024 nodes; nodes are Droplets billed at Droplet rates |
| **Akamai LKE** | **$0** for the shared standard control plane; **HA from $60 per cluster per month** (varies by region); **LKE Enterprise $300 per cluster per month** | Standard control plane free | Stated 99.9% on the HA option; Enterprise includes a dedicated HA control plane | Up to 250 nodes (LKE) or 500 (Enterprise); HA cannot be switched off once enabled |
| **Vultr VKE** | **$0** | Control plane free | Not stated on the pricing page | Pay only for worker nodes (2 GB RAM and up), load balancers and block storage |
| **Civo** | **$0** | Control plane free; new customers get $250 of credit for the first month | Not stated on the pricing page | Pay only for worker nodes and paid add-ons; ingress and egress free and unlimited |

## What the numbers turn into over a year

| Item | Monthly | A year |
| --- | --- | --- |
| One EKS, GKE, AKS Standard or OKE Enhanced cluster at $0.10/hr | ~$73 | ~$876 |
| EKS or AKS Premium cluster in extended support / LTS at $0.60/hr | ~$438 | ~$5,256 |
| GKE zonal cluster covered by the $74.40 credit | $0 | $0 |
| AKS Automatic hosted component at $0.16/hr | ~$116.80 | ~$1,402 |
| DigitalOcean DOKS high-availability control plane | $40 | $480 |
| Akamai LKE HA control plane (from) | $60 | $720 |
| Akamai LKE Enterprise control plane | $300 | $3,600 |

Monthly figures are 730 hours at the hourly list rate; the GKE credit is $74.40 a month, which is what Google quotes. These are our calculations on the published rates above.

## Amazon EKS: $0.10, or $0.60 if you fall behind on versions

EKS charges **$0.10 per cluster per hour** on a Kubernetes version in standard support, with no free allowance and no minimum fee or upfront commitment. A version stays in standard support for **14 months** after its release in EKS, then enters **extended support for 12 months** at **$0.60 per cluster per hour** — the $0.10 base plus a $0.50 extended-support charge. On a 26-month lifetime at one version that averages $0.33 an hour, but the last 12 months cost six times the first 14. Nodes are EC2 instances billed separately, and load balancers, storage and support plans come on top.

## Google GKE: $0.10, but one cluster a month is effectively free

GKE charges the same **$0.10 per cluster per hour** in Standard and Autopilot, in any topology, with a flat fee per cluster. The **GKE free tier** gives **$74.40 of credit per billing account per month** — enough for one zonal Standard or Autopilot cluster; the credit does not roll over and cannot be used for regional clusters or compute. Regional Standard clusters carry no credit. A version on the extended release channel accrues an additional cluster management fee during its extended-support period (reported as $0.50 an hour, taking the total to $0.60). The SLA is 99.95% for Autopilot and regional Standard control planes and 99.5% for zonal Standard.

## Azure AKS: free in name, $0.10 for the SLA

AKS splits control-plane pricing four ways:

- **Free** — no cluster management fee, up to 1,000 nodes, no financially backed SLA; Microsoft recommends it for development and test clusters with fewer than 10 nodes.
- **Standard** — **$0.10 per cluster per hour**, up to 5,000 nodes, uptime SLA of 99.95% with availability zones and 99.9% without.
- **Premium** — **$0.60 per cluster per hour**, adding 24-month Long Term Support beyond the Kubernetes community window.
- **AKS Automatic** — the managed-node mode is preconfigured with Standard tier management and adds a **$0.16 per cluster per hour** hosted component plus a per-vCPU Automatic charge on top of the virtual machines.

## Oracle OKE: Basic free, Enhanced $0.10

OKE's **Basic** clusters have no cluster fee, support up to 1,000 managed nodes and come with a service level objective but not a financially backed SLA. **Enhanced** clusters cost **$0.10 per cluster per hour** and bring the SLA and the features most teams eventually need — virtual nodes ($0.015 per virtual node per hour), workload identity, managed add-ons, node cycling during upgrades and up to 5,000 nodes with Flannel. A basic cluster can be upgraded to enhanced if it is VCN-native; an enhanced cluster cannot be downgraded. The Console creates enhanced clusters by default, while the CLI and API create basic unless you specify otherwise.

## DigitalOcean DOKS and Akamai LKE: free control plane, paid HA

**DOKS** includes the managed control plane at no cost and supports up to 1,024 nodes; the control plane's high-availability option costs **$40 a month, prorated hourly**, and is what carries the 99.95% SLA. Worker nodes are Droplets billed at normal Droplet prices.

**Akamai LKE** includes a shared control plane at no cost. An HA control plane starts at **$60 per cluster per month** (it varies by region and cannot be reversed once enabled), and **LKE Enterprise** costs **$300 per cluster per month** with a dedicated, highly available control plane and up to 500 nodes. NodeBalancers and block storage are extra.

## Vultr VKE and Civo: nodes only

**Vultr's VKE** has a free managed control plane; you pay for worker nodes (2 GB RAM and above), Vultr load balancers and block storage at their normal rates. **Civo** likewise charges nothing for the control plane and bills only worker nodes and add-ons, with ingress and egress free and unlimited. Civo's London Standard node prices are $0.014881 an hour for 1 core/2 GB, $0.029762 for 2 cores/4 GB and $0.059524 for 4 cores/8 GB, and new accounts get $250 of credit for the first month. Neither pricing page states an uptime SLA.

## What the control-plane fee does not include

Whichever provider you pick, the line on the bill is a fraction of the total. Every service here bills separately for:

- **worker nodes** (VMs, or vCPU-based pricing on AKS Automatic and GKE Autopilot pods);
- **load balancers** — one per exposed service is the classic surprise;
- **block storage and snapshots** for persistent volumes;
- **egress** (free and unlimited on Civo; metered on the hyperscalers);
- **logging and monitoring** beyond the included tiers;
- **support plans** on AWS, Azure, Google Cloud and Oracle.

A cluster with a free control plane and three mid-size nodes can cost more per month than a $73 control plane with one small node, so price the whole stack, not the headline fee.

## Which one fits which team

- **Already on AWS, or need the widest managed add-on ecosystem:** EKS. Budget for the $0.10 cluster fee per cluster — running one cluster per environment is what drives EKS bills.
- **Small number of clusters on Google Cloud:** GKE, where the $74.40 monthly credit covers one zonal Standard or Autopilot cluster per billing account, and Autopilot moves the cost to pods.
- **Microsoft-heavy shop:** AKS Standard at $0.10, or AKS Automatic for managed nodes; use AKS Free only for development.
- **Oracle Cloud tenancies, or an Always Free-adjacent budget:** OKE Basic is free, but plan for Enhanced if you need virtual nodes or workload identity.
- **A simple, cheap production cluster without a hyperscaler:** DOKS with the $40 HA control plane, LKE HA from $60, or Vultr/Civo at $0 for the control plane — just accept there is no SLA unless you buy the HA tier.

## Frequently Asked Questions

### How much does a managed Kubernetes control plane cost in December 2026?

**$0.10 per cluster per hour** at Amazon EKS (standard support), Google GKE, Azure AKS Standard and Oracle OKE Enhanced — about $73 a month at 730 hours. Azure AKS Free, Oracle OKE Basic, DigitalOcean DOKS, Akamai LKE (standard), Vultr VKE and Civo charge **$0** for the standard control plane. AKS Premium and EKS extended support cost **$0.60** per cluster per hour; Akamai LKE Enterprise is $300 per cluster per month.

### Which managed Kubernetes service has the best free tier?

**Google GKE** gives the clearest one: a **$74.40 monthly credit per billing account**, enough to cover one zonal Standard or Autopilot cluster, with the SLA intact. **AKS Free** and **OKE Basic** cost nothing but carry no financially backed SLA (OKE Basic has an SLO only). **DOKS, LKE, Vultr VKE and Civo** give a free control plane, but DOKS and LKE charge for high availability ($40 and from $60 a month) and neither Vultr nor Civo states an SLA.

### What is extended support and how much does it cost?

Extended support is what you pay when a cluster runs a Kubernetes version after its standard support window has ended. On **Amazon EKS**, standard support lasts 14 months and extended support 12 months at **$0.60 per cluster per hour** ($0.10 base plus $0.50) — about **$438 a month** instead of $73. **Azure AKS Premium** charges **$0.60** an hour for 24-month Long Term Support, and **GKE** adds a fee on the extended release channel (reported as $0.50 an hour). Upgrading on time is the cheapest cost control there is.

### What does AKS Automatic cost?

AKS Automatic is preconfigured with Standard-tier cluster management plus a **$0.16 per cluster per hour** hosted component (about $116.80 a month at 730 hours) and a per-vCPU Automatic compute charge on top of the virtual machines. It includes the Standard API-server SLA and a pod-readiness SLA.

### Is the DigitalOcean or Akamai control plane really free?

Yes, the standard control plane is **$0** on DigitalOcean DOKS and Akamai LKE — you pay for worker nodes, load balancers and storage. The SLA is the paid part: DOKS high availability is **$40 a month** and Akamai LKE HA starts at **$60 per cluster per month**; without HA the DOKS control plane has no SLA.

### What is not included in the control-plane fee?

Worker nodes, load balancers, block storage, egress, extended logging and monitoring, snapshots and support plans are all billed separately on every provider in this comparison. The control-plane fee is only the managed API server and etcd layer.

## Sources (all checked 2026-12-31)

- Amazon Web Services, [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/) — standard Kubernetes version support $0.10 per cluster per hour; extended support $0.60 per cluster per hour (standard $0.10 plus $0.50), 14 months standard support then 12 months extended, 26-month example averaging $0.33/hr; no minimum fee or upfront commitment; checked 2026-12-31.
- Google Cloud, [Google Kubernetes Engine pricing](https://cloud.google.com/kubernetes-engine/pricing) — flat cluster management fee $0.10 per cluster per hour in all modes; GKE free tier $74.40 monthly credit per billing account covering one zonal Standard or Autopilot cluster, no roll-over, not applicable to regional clusters or compute; additional fee on the extended release channel during extended support; SLA 99.95% Autopilot and regional Standard, 99.5% zonal Standard; checked 2026-12-31.
- Microsoft Azure, [Azure Kubernetes Service pricing](https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/) and Microsoft Learn, [AKS Free, Standard, and Premium pricing tiers](https://learn.microsoft.com/en-us/azure/aks/free-standard-pricing-tiers) (1 September 2026) — Free tier free with no financially backed SLA, up to 1,000 nodes and recommended for fewer than 10; Standard and Premium terms, 5,000-node limit, SLA 99.95% with availability zones and 99.9% without; AKS Automatic preconfigured with Standard tier and pod readiness SLA; East US list rates of $0.10 Standard, $0.60 Premium and $0.16 Automatic hosted component as read from the pricing page on 15 December 2026; checked 2026-12-31.
- Oracle, [OCI price list — Kubernetes Engine](https://www.oracle.com/europe/cloud/cloud-native/kubernetes-engine/pricing/) and Oracle Docs, [Working with Enhanced Clusters and Basic Clusters](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengworkingwithenhancedclusters.htm) — Basic cluster free, Enhanced cluster $0.10 per cluster per hour, virtual node $0.015 per hour (price list read November 2026); enhanced-only features (virtual nodes, workload identity, managed add-ons, node cycling), basic-to-enhanced upgrade conditions, node limits 1,000 basic / 5,000 Flannel enhanced / 2,000 VCN-native; checked 2026-12-31.
- DigitalOcean, [Kubernetes pricing](https://docs.digitalocean.com/products/kubernetes/details/pricing/) (last verified 17 November 2026) — fully managed control plane included at no cost; high availability $40.00 per month, prorated hourly; worker nodes billed at Droplet rates; up to 1,024 nodes; checked 2026-12-31.
- Akamai, [LKE: Managed Kubernetes Engine plans and pricing](https://www.akamai.com/cloud/pricing/kubernetes) — standard control plane included at no additional cost; HA control plane starting at US$60 per cluster per month, varies by region; LKE Enterprise US$300 per cluster per month with dedicated HA control plane; node limits 250 (LKE) and 500 (Enterprise); NodeBalancers and storage billed separately; checked 2026-12-31.
- Vultr, [Kubernetes pricing](https://www.vultr.com/pricing/kubernetes/) and Vultr Docs, [How much does the Vultr Kubernetes Engine cost?](https://docs.vultr.com/support/products/compute/kubernetes/how-much-does-the-vultr-kubernetes-engine-cost) (updated 26 October 2026) — free managed control plane, charges only for worker nodes (2 GB RAM and up), load balancers and block storage; checked 2026-12-31.
- Civo, [Pricing](https://www.civo.com/pricing) — free control plane, charges only for worker nodes and paid add-ons; Standard nodes 1 core/2 GB $0.014881/hr, 2 cores/4 GB $0.029762/hr, 4 cores/8 GB $0.059524/hr (London); ingress and egress free and unlimited; $250 first-month credit for new customers; checked 2026-12-31.
- Control Plane, [Managed Kubernetes fees, SLAs and support](https://controlplane.com/blog/post/managed-kubernetes-fees-sla-support-windows) (23 December 2026) — third-party comparison of control-plane fees, node limits and SLAs read from provider pages on 22 December 2026, including the EKS and GKE extended-support rates; used only where the provider pages load prices dynamically; checked 2026-12-31.
- Tierloo, [Amazon EKS pricing](https://tierloo.com/tools/amazon-eks) and [Azure Kubernetes Service pricing](https://tierloo.com/tools/azure-kubernetes-service) — price readings from the vendor pricing pages on 15 December 2026 used to confirm the AKS Automatic and tier figures; checked 2026-12-31.
