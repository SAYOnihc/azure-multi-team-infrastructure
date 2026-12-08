# Azure Infrastructure Build: Secure, Team-Segmented Cloud Environment

**Summary:** I designed and deployed a secure Microsoft Azure environment for a fictional three-team company: identity and access, role-restricted storage, six VMs, isolated networks, and a tiered backup and monitoring plan. Screenshots below show the working environment.

*Class project for IT330, Ensign College (February 2025).*

## At a Glance

| | |
|---|---|
| **Teams** | Sales & Marketing, Engineering, Customer Success |
| **Identity** | Microsoft Entra ID users and security groups for every employee and department |
| **Storage** | 3 storage accounts, each restricted to its own team's Entra group with Azure RBAC (Storage Blob Data Contributor) |
| **Compute** | 6 Windows Server VMs (2 per team, Standard B1ms) in 3 regions, reached over RDP, each mounting its team's file share |
| **Networking** | 3 virtual networks with per-team subnets and NSGs; internet access works and cross-team pings time out |
| **Resilience** | VM metrics pinned to the Azure dashboard; tiered backup policies and CPU alerting designed in the portal (see Project Status) |

## Architecture

```mermaid
flowchart LR
    E[Microsoft Entra ID<br/>users + security groups] --> S1 & S2 & S3
    subgraph S1[Sales & Marketing]
      A1[Storage account<br/>East US] --- V1[2 VMs<br/>West US]
      B1[Backup policy: daily]
    end
    subgraph S2[Engineering]
      A2[Storage account<br/>East US] --- V2[2 VMs<br/>Mexico Central]
      B2[Backup policy: weekly]
    end
    subgraph S3[Customer Success]
      A3[Storage account<br/>East US] --- V3[2 VMs<br/>Australia Central]
      B3[Backup policy: weekly]
    end
```

Each team has its own group, storage account, VMs, virtual network and subnet, and NSG, all in one resource group. Teams cannot reach each other.

## Screenshots

**Team access is driven by Entra ID groups.** The Sales & Marketing security group and its members:

<img src="images/02-entra-group-members.png" alt="Sales & Marketing Team security group in Microsoft Entra ID with 10 members" width="800">

**Storage is locked to the matching team.** The same group is the only non-owner on the Sales & Marketing storage account, with the Storage Blob Data Contributor role scoped to that resource:

<img src="images/03-storage-iam.png" alt="Access control (IAM) role assignments for the Sales & Marketing storage account" width="800">

**Six VMs, three regions.** Two Windows VMs per team, size Standard_B1ms:

<img src="images/04-virtual-machines.png" alt="Virtual machines list showing six running Windows VMs in Mexico Central, West US, and Australia Central" width="800">

**Networking tests from a Sales VM.** The VM has a private address and reaches the internet:

<img src="images/01a-ipconfig-and-internet-ping.png" alt="ipconfig output and a successful ping to google.com" width="600">

A ping to an address on another team's network times out with 100% loss:

<img src="images/01b-ping-cross-team-timeout.png" alt="Ping to 10.1.1.100 timing out with 100 percent packet loss" width="600">

## Key Design Decisions

- **Least privilege:** Storage and VM access is granted to Entra groups, not individuals. A new hire gets access by joining a group.
- **Segmentation:** Each team has its own virtual network, subnet, and NSG. From a Sales VM, internet pings succeed while a ping to another team's address (`10.1.1.100`) times out with 100% loss.
- **Backups matched to data criticality:** Sales data changes fastest, so the design backs it up daily. Engineering and Customer Success are weekly, on different days, with monthly points kept for 3 and 6 months.
- **Built for handoff:** VM metrics (CPU, memory, network) are pinned to the Azure dashboard, with an alert designed to notify IT administrators when CPU exceeds 90%.

## Competencies Demonstrated

| Skill | Evidence in this project |
|---|---|
| Identity and access management | Entra users and groups, password resets, group-based access |
| Cloud security | Azure RBAC, NSG rules, team isolation, access-controlled VMs |
| Azure compute and storage | Provisioned VMs and storage accounts, mounted file shares by script |
| Networking | VNets, subnets, and private IP addressing, tested with `ipconfig` and `ping` |
| Backup and recovery design | Tiered backup schedules and retention (daily, weekly, and monthly points, instant restore) configured in a Recovery Services vault, with a restore scenario explained |
| Monitoring | Azure Monitor metrics pinned to a dashboard; CPU alert thresholds designed |
| Troubleshooting and verification | Tested every control instead of assuming it worked |
| Communication | Wrote executive-style progress summaries and a walkthrough for a non-technical stakeholder |

## Project Status

**Built:** Entra users and groups, storage accounts with RBAC, 6 VMs with mounted file shares over RDP, virtual networks and NSGs (tested with `ping`), and Azure Monitor metrics for Sales-VM1 pinned to the dashboard.

**Designed, not deployed:** Backup policies and alert rules. A Recovery Services vault exists and the policy settings below were configured in the portal (screenshot at the end of this section), but backups were not enabled and alert rules were not created.

## Backup Policy Design

| Team | VM region | Schedule | Retention |
|---|---|---|---|
| Sales & Marketing | West US | Daily, 2:00 AM UTC | Daily points 30 days |
| Engineering | Mexico Central | Weekly, Sundays 8:00 AM UTC | Weekly points 12 weeks, monthly points 3 months |
| Customer Success | Australia Central | Weekly, Wednesdays 8:00 AM UTC | Weekly points 12 weeks, monthly points 6 months |

All three policies keep instant-restore snapshots for 7 days.

The Engineering policy form:

<img src="images/05-backup-policy-engineering.png" alt="Azure Backup policy form for the Engineering team: weekly on Sundays at 8:00 AM UTC, weekly points kept 12 weeks, monthly points kept 3 months" width="600">
