# Plan and execute an Azure migration — without moving the mess

**The Endpoint Admin cheat sheet · Dec 31, 2026**
Original wording. Inspired by a vendor ad Farhan saw; no Datadog endorsement, claim, or copied content.
Honest scope: Farhan — Azure 10 years, AVD administration except FSLogix (did not manage), Intune/Autopilot/Entra/M365. Pilot first; verify licensing/preview status on Microsoft Learn before production.

## 1. Start with why (CAF Strategy/Plan)
- Driver in one sentence: datacenter exit date, cost, scale, resilience, app modernization — pick primary, measure it.
- Owner per workload, criticality, data classification, dependencies, license position.
- Per workload decision: retire / retain / replace (SaaS) / rehost / replatform / refactor / rearchitect. Don't lift-and-shift a dead app.
- Skills + operating model: who runs it after cutover, on-call, support hours.

## 2. Discover, don't guess (Azure Migrate, now Azure Catalyst)
Microsoft Learn (Nov 2026 update): Azure Migrate is evolving into **Azure Catalyst** — Discover, Decide, Plan, Execute; wave grouping supported, direct replication also possible. Wave planning was public preview Sep 2026 — label preview, verify current status.
- Appliance/Collector/import inventory; performance-based sizing beats as-on-prem sizing for cost.
- Dependency map: app + DB + middleware move together or latency teaches you why.
- Assessment output: readiness blockers, right-sized SKU, monthly estimate — estimate, not quote.
- End-of-support OS/SQL, unsupported configs = modernize/retire decision before wave 1.

## 3. Landing zone before workloads (CAF Ready)
Platform first, workload subscriptions inherit guardrails:
- Management groups: Platform (Identity/Management/Connectivity), Landing Zones (Corp/Online), Sandbox, Decommissioned.
- Identity: Entra ID, RBAC least privilege, PIM for elevation, break-glass tested, Conditional Access/MFA.
- Network: hub-spoke, firewall/NSG, private DNS/endpoints, VPN/ExpressRoute sizing, IP plan no overlap.
- Security: Defender, Key Vault, disk encryption, backup/DR policy, log centralization (Log Analytics/Sentinel if licensed).
- Governance: Azure Policy audit→deny staged, allowed regions/SKUs, required tags (owner/cost center/env/workload), naming standard.
- Cost: budgets + alerts day one, Cost Management views by tag/subscription, Advisor right-size review cadence. Reservations after stable usage, not day one guess.

## 4. Waves, pilot, cutover, rollback
- Wave 0 pilot: non-critical, proves identity/network/backup/monitoring/support path.
- Then low→high criticality, dependencies grouped, freeze windows respected.
- Per wave runbook: pre-checks, replication health, test cutover in isolated network, DNS/TTL plan, validation checklist (app owner signs), comms, hypercare.
- Rollback criteria written before cutover: trigger, decision owner, time limit, data-sync-back plan. "We'll figure it out" is not rollback.
- Decommission source only after validation + backup retention decision; archive evidence.

## 5. Endpoint / AVD / Intune angle (Farhan lane)
- AVD: host pools, images, session hosts/scaling, sessions/troubleshooting — profile solution ownership explicit (FSLogix not claimed).
- Devices: Entra join/hybrid decision, Intune compliance + Conditional Access consume answer, Autopilot/Device Prep readiness, app packaging/detection tested pilot ring.
- Identity lifecycle joiner/mover/leaver, group licensing, stale device cleanup gate before delete.
- Help desk warned before policy enforcement: report-only/What If first, pilot group, comms.

## 6. Cost/governance traps
Rehost carries old sizing/architecture problems into Azure bill. Right-size, auto-shutdown non-prod, delete orphan disks/snapshots/IPs, review Advisor + Cost Management weekly first month.
Policy ≠ RBAC: RBAC who can act, Policy what can exist/how configured. Budgets alert, they don't cap spend by themselves.

## Copyable wave record
Workload / owner / strategy / dependencies / target / wave / cutover window / validation owner / rollback trigger+owner / DNS change / backup verified / cost estimate / decommission date / lessons.

## Sources (Microsoft Learn, checked Dec 31, 2026)
- Azure Catalyst (formerly Azure Migrate) what's new — rename Nov 2026, Discover/Decide/Plan/Execute, waves: https://learn.microsoft.com/en-us/azure/migrate/whats-new?view=migrate
- CAF landing zone transition / audit-only policy approach: https://learn.microsoft.com/lt-lt/azure/cloud-adoption-framework/ready/landing-zone/align-approach-duplicate-brownfield-audit-only
- Landing zones, Policy/RBAC/Advisor/Cost Management roles: https://learn.microsoft.com/en-us/training/modules/architect-scalable-ai-agent-solutions/1-reference-architecture/
- Policy cost guardrails (SKU/tags/regions): https://learn.microsoft.com/en-us/training/modules/architect-scalable-ai-agent-solutions/4-design-principles

I turn fixes like this into runbooks your team can actually follow — Intune, Autopilot, Entra ID, Microsoft 365, Azure. Fixed scope, quoted per project. Message me and tell me what's undocumented. Pricing on request.
