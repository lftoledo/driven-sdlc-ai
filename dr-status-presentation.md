---
marp: true
theme: default
paginate: true
backgroundColor: #ffffff
color: #1a1a2e
style: |
  section {
    font-family: 'Segoe UI', Arial, sans-serif;
    font-size: 22px;
  }
  h1 {
    color: #0d47a1;
    border-bottom: 3px solid #1976d2;
    padding-bottom: 8px;
  }
  h2 {
    color: #1565c0;
  }
  h3 {
    color: #1976d2;
  }
  section.cover {
    background: linear-gradient(135deg, #0d47a1 0%, #1976d2 60%, #42a5f5 100%);
    color: white;
    text-align: center;
    justify-content: center;
  }
  section.cover h1 {
    color: white;
    border-bottom: 2px solid rgba(255,255,255,0.4);
    font-size: 2em;
  }
  section.cover h2 {
    color: rgba(255,255,255,0.85);
    font-weight: 300;
  }
  section.cover p {
    color: rgba(255,255,255,0.7);
  }
  section.divider {
    background: #e3f2fd;
    text-align: center;
    justify-content: center;
  }
  section.divider h1 {
    font-size: 2em;
    color: #0d47a1;
  }
  .status-ok { color: #2e7d32; font-weight: bold; }
  .status-warn { color: #f57f17; font-weight: bold; }
  .status-crit { color: #c62828; font-weight: bold; }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.85em;
  }
  th {
    background: #1976d2;
    color: white;
    padding: 8px 12px;
  }
  td {
    padding: 6px 12px;
    border-bottom: 1px solid #e0e0e0;
  }
  tr:nth-child(even) td { background: #f5f5f5; }
---

<!-- _class: cover -->

# Disaster Recovery Status
## Conference Technology Platform
### Next Steps & Roadmap

---
Presented by: Engineering & Infrastructure Team
Date: March 2026

---

# Agenda

1. **Executive Summary** — Where we stand today
2. **Conference Tech Stack** — Systems & DR posture
3. **Current DR Status** — RTO/RPO targets vs. actuals
4. **Incident History** — What happened, what we learned
5. **Gaps & Risks** — Honest assessment
6. **Next Steps & Roadmap** — What we're doing about it
7. **Ownership & Timeline** — Who does what, by when

---

<!-- _class: divider -->

# 1. Executive Summary

---

# Executive Summary

| Dimension | Status | Notes |
|---|---|---|
| Overall DR Readiness | 🟡 **Partial** | Core systems covered; edge cases remain |
| Last DR Test | ✅ Jan 2026 | Full failover test completed |
| RTO (target) | 4 hours | Critical systems only |
| RPO (target) | 1 hour | Transaction data |
| Critical gaps | 2 open | Streaming CDN, on-site A/V control |
| Next scheduled test | Jun 2026 | Full stack simulation |

> **Bottom line:** Core registration and content delivery have solid DR coverage. Live streaming failover and on-site A/V systems need immediate attention before the next major event.

---

<!-- _class: divider -->

# 2. Conference Tech Stack

---

# Conference Technology — System Map

```
┌─────────────────────────────────────────────────────────────┐
│                    CONFERENCE PLATFORM                      │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  Registration│  │  Schedule /  │  │  Mobile App      │  │
│  │  & Ticketing │  │  Agenda Mgmt │  │  (iOS / Android) │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         └─────────────────┼───────────────────┘            │
│                    ┌──────▼───────┐                         │
│                    │   API Layer  │                         │
│                    └──────┬───────┘                         │
│         ┌─────────────────┼────────────────────┐           │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌────────▼────────┐  │
│  │  Live Stream │  │  On-Site A/V │  │  Content / CMS  │  │
│  │  (CDN/RTMP)  │  │  Control     │  │  & Recordings   │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

# System DR Posture Overview

| System | Primary Region | DR Region | DR Type | Last Tested |
|---|---|---|---|---|
| Registration & Ticketing | us-east-1 | us-west-2 | Active-Active | Jan 2026 ✅ |
| Schedule / Agenda Mgmt | us-east-1 | us-west-2 | Active-Passive | Jan 2026 ✅ |
| Mobile App Backend | us-east-1 | us-west-2 | Active-Passive | Jan 2026 ✅ |
| API Layer | us-east-1 | us-west-2 | Active-Active | Jan 2026 ✅ |
| Live Streaming (CDN) | Multi-CDN | ⚠️ Single CDN | Manual failover | Never ❌ |
| On-Site A/V Control | On-Premise | ❌ None | No DR | N/A ❌ |
| Content / CMS | us-east-1 | us-west-2 | Active-Passive | Jan 2026 ✅ |

---

<!-- _class: divider -->

# 3. Current DR Status

---

# RTO / RPO — Targets vs. Actuals

| System | RTO Target | RTO Actual | RPO Target | RPO Actual | Status |
|---|---|---|---|---|---|
| Registration | 1 hr | 45 min | 15 min | 10 min | ✅ Met |
| Schedule Mgmt | 2 hr | 1.5 hr | 30 min | 20 min | ✅ Met |
| Mobile App | 2 hr | 2 hr | 30 min | 30 min | ✅ Met |
| API Layer | 30 min | 25 min | 5 min | 3 min | ✅ Met |
| Live Streaming | 30 min | **Unknown** | 0 min | **Unknown** | ❌ Untested |
| A/V Control | N/A | N/A | N/A | N/A | ❌ No DR |
| CMS / Content | 4 hr | 3 hr | 1 hr | 45 min | ✅ Met |

---

# DR Coverage by Component

```
Registration     ████████████████████ 100%  ✅ Active-Active
API Layer        ████████████████████ 100%  ✅ Active-Active
Schedule Mgmt    ████████████████░░░░  80%  ✅ Tested, passive
Mobile Backend   ████████████████░░░░  80%  ✅ Tested, passive
CMS / Content    ██████████████░░░░░░  70%  ✅ Tested, passive
Live Streaming   ████████░░░░░░░░░░░░  40%  ⚠️ Partial, untested
On-Site A/V      ░░░░░░░░░░░░░░░░░░░░   0%  ❌ No coverage
```

**Weighted average DR coverage: ~67%** — Room for significant improvement.

---

# Backup Strategy Summary

| Data Type | Backup Frequency | Retention | Offsite | Restore Tested |
|---|---|---|---|---|
| Registration DB | Every 15 min | 30 days | ✅ Yes | ✅ Jan 2026 |
| User profiles | Hourly | 90 days | ✅ Yes | ✅ Jan 2026 |
| Schedule / agenda | Every 30 min | 90 days | ✅ Yes | ✅ Jan 2026 |
| Session recordings | On completion | 1 year | ✅ Yes | ⚠️ Partial |
| A/V configs | Manual / ad-hoc | None | ❌ No | ❌ No |
| CDN configs | Weekly | 14 days | ✅ Yes | ❌ No |

---

<!-- _class: divider -->

# 4. Incident History

---

# Incident History — Overview (2024–2025)

| Date | Severity | System | Duration | Root Cause |
|---|---|---|---|---|
| Feb 2024 | P1 🔴 | Live Streaming | 47 min | CDN provider outage |
| May 2024 | P2 🟠 | Registration | 12 min | DB connection pool exhaustion |
| Sep 2024 | P2 🟠 | Mobile App | 28 min | Config deploy error |
| Dec 2024 | P1 🔴 | On-Site A/V | 90 min | Hardware failure (no backup) |
| Mar 2025 | P3 🟡 | CMS | 8 min | Cache invalidation bug |
| Oct 2025 | P2 🟠 | API Layer | 15 min | Dependency service timeout |

**Total P1/P2 downtime in 2024–2025: ~3 hours 12 minutes**

---

# Incident Deep Dive — Feb 2024 Streaming Outage

**What happened:**
> Primary CDN provider (Provider A) suffered a regional outage affecting all RTMP ingest points. Live streams for 3 simultaneous conference tracks went dark for 47 minutes.

**Impact:**
- ~4,200 remote attendees lost access
- 3 keynote streams interrupted
- Estimated revenue impact: moderate (partial refunds issued)

**What we did:**
- Manual DNS re-route to backup CDN (Provider B) — took ~35 min
- On-call escalation chain worked correctly
- Communication to attendees delayed by 12 minutes

**Lessons learned:**
- No automated CDN failover existed
- Runbook was outdated (referenced deprecated API)
- Status page update was manual and slow

---

# Incident Deep Dive — Dec 2024 A/V Hardware Failure

**What happened:**
> On-site audio/visual control hardware failed during a major plenary session. No redundant hardware was available on-site. Replacement required sourcing equipment from a vendor 2 hours away.

**Impact:**
- Main stage session paused for 90 minutes
- ~1,800 in-person attendees affected
- Session rescheduled, disrupting entire afternoon agenda

**What we did:**
- Improvised with presenter laptops + portable speakers
- Contacted vendor for emergency equipment delivery
- Partial audio/visual restored at ~60 min mark

**Lessons learned:**
- No spare hardware inventory policy existed
- Vendor SLA for emergency support was undefined
- No documented fallback procedure for A/V failure

---

# What We Fixed After Incidents

| Incident | Fix Implemented | Status |
|---|---|---|
| Feb 2024 CDN | Added Provider B as configured secondary | ✅ Done |
| Feb 2024 CDN | Updated streaming runbook | ✅ Done |
| Feb 2024 CDN | Automated status page updates | ✅ Done |
| May 2024 DB | Connection pool auto-scaling | ✅ Done |
| Sep 2024 Mobile | Staged deploy + canary rollout | ✅ Done |
| Dec 2024 A/V | Spare hardware inventory started | 🟡 In progress |
| Dec 2024 A/V | Vendor emergency SLA defined | 🟡 In progress |
| Mar 2025 CMS | Cache TTL + invalidation fix | ✅ Done |
| Oct 2025 API | Circuit breaker on dependencies | ✅ Done |

---

<!-- _class: divider -->

# 5. Gaps & Risks

---

# Critical Gaps — Priority Matrix

```
HIGH IMPACT
     │
     │  ┌────────────────────┐     ┌────────────────────┐
     │  │  Live Streaming    │     │  On-Site A/V       │
     │  │  CDN Failover      │     │  Redundancy        │
     │  │  (Automated)       │     │                    │
     │  └────────────────────┘     └────────────────────┘
     │
     │         ┌─────────────────────┐
     │         │  CDN Config         │
     │         │  Backup & Restore   │
     │         │  Testing            │
     │         └─────────────────────┘
     │
LOW  │──────────────────────────────────────────────────────
              LOW LIKELIHOOD          HIGH LIKELIHOOD
```

---

# Gap Details

### Gap 1: No Automated CDN Failover 🔴 Critical
- **Risk:** Manual failover takes 30–45 min; unacceptable for live events
- **Current state:** Secondary CDN configured but requires manual DNS switch
- **Target state:** Health-check-based automated failover < 2 min

### Gap 2: On-Site A/V Has Zero DR 🔴 Critical
- **Risk:** Single hardware failure = total session disruption (proven in Dec 2024)
- **Current state:** Spare hardware procurement started but incomplete
- **Target state:** N+1 hardware redundancy + documented fallback procedure

### Gap 3: CDN Config Never Tested for Restore ⚠️ High
- **Risk:** Backup exists but ability to restore is unverified
- **Target state:** Quarterly restore test, documented and signed off

---

<!-- _class: divider -->

# 6. Next Steps & Roadmap

---

# Roadmap — Q2 2026 (Apr–Jun)

| Priority | Initiative | Owner | Target | Investment |
|---|---|---|---|---|
| P0 🔴 | Automated CDN failover (streaming) | Platform Eng | Apr 30 | Medium |
| P0 🔴 | A/V spare hardware inventory complete | Events Tech | May 15 | Low |
| P1 🟠 | A/V DR runbook + drills | Events Tech | May 31 | Low |
| P1 🟠 | CDN config restore test | Platform Eng | May 31 | Low |
| P2 🟡 | Full DR test (all systems) | SRE | Jun 30 | High |

---

# Roadmap — Q3 2026 (Jul–Sep)

| Priority | Initiative | Owner | Target | Investment |
|---|---|---|---|---|
| P1 🟠 | Streaming RTO/RPO formal targets | SRE + Platform | Jul 15 | Low |
| P1 🟠 | A/V vendor emergency SLA signed | Procurement | Jul 31 | Low |
| P2 🟡 | On-site A/V active-passive DR design | Events Tech | Aug 31 | High |
| P2 🟡 | DR runbook audit (all systems) | SRE | Sep 30 | Medium |
| P3 🟢 | Chaos engineering pilot (registration) | Platform Eng | Sep 30 | Medium |

---

# Roadmap — Q4 2026 & Beyond

| Priority | Initiative | Owner | Target |
|---|---|---|---|
| P1 🟠 | On-site A/V DR solution deployed | Events Tech | Oct 2026 |
| P2 🟡 | Automated DR test suite | SRE | Nov 2026 |
| P2 🟡 | Full stack DR test (inc. A/V) | SRE | Dec 2026 |
| P3 🟢 | 99.9% availability SLA commitment | Engineering | 2027 |
| P3 🟢 | Observability / alerting improvements | Platform Eng | 2027 |

---

# Automated CDN Failover — Technical Plan

```
Current State:
  Stream → Primary CDN ──────────────────→ Viewers
                              (manual failover only)

Target State:
  Stream → Primary CDN ──[ Health Check ]─→ Viewers
              ↓ (auto on failure)
           Backup CDN  ──────────────────→ Viewers
           (< 2 min RTO)

Implementation:
  1. Configure CDN health probes on ingest + edge endpoints
  2. DNS failover via Route53 health-check routing policies
  3. Alerting + PagerDuty integration on failover event
  4. Automated runbook execution via incident.io
  5. Monthly failover drill (automated, non-impacting)
```

---

# A/V Redundancy — Technical Plan

**Short term (Q2 2026):**
- Purchase N+1 spare hardware (switchers, audio mixers, cables)
- Store spares on-site in locked, labeled equipment rack
- Write and rehearse A/V failure runbook with events team

**Medium term (Q3 2026):**
- Define and sign vendor emergency SLA (4-hour response)
- Train 2nd on-site operator on A/V fallback procedures
- Integrate A/V status into central monitoring dashboard

**Long term (Q4 2026+):**
- Software-defined A/V control with cloud backup config
- Remote management capability for on-site hardware
- Automated pre-event hardware health checks

---

<!-- _class: divider -->

# 7. Ownership & Timeline

---

# RACI Matrix

| Initiative | Engineering | SRE | Events Tech | Procurement | Exec |
|---|---|---|---|---|---|
| Automated CDN failover | **R/A** | C | I | I | I |
| A/V spare inventory | I | I | **R/A** | C | I |
| A/V DR runbook | C | C | **R/A** | I | I |
| Vendor SLA | I | I | C | **R/A** | C |
| CDN restore test | **R** | **A** | I | I | I |
| Full DR test | C | **R/A** | C | I | I |
| DR runbook audit | C | **R/A** | C | I | I |

> R = Responsible, A = Accountable, C = Consulted, I = Informed

---

# Summary Timeline

```
2026
 APR │ ▓▓ Automated CDN failover (P0)
     │ ▓▓ A/V spare hardware order
 MAY │    ▓▓ A/V spare hardware complete (P0)
     │    ▓▓▓ A/V DR runbook + drills (P1)
     │    ▓▓▓ CDN config restore test (P1)
 JUN │          ▓▓▓▓▓ Full DR test — all systems (P1)
     │
 JUL │ ▓▓ Streaming RTO/RPO targets (P1)
     │ ▓▓▓ A/V vendor SLA signed (P1)
 AUG │       ▓▓▓▓▓▓▓▓ A/V passive DR design (P2)
 SEP │                ▓▓▓▓▓ DR runbook audit (P2)
     │                ▓▓▓▓▓ Chaos eng. pilot (P3)
     │
 OCT │ ▓▓▓▓▓▓▓▓▓▓▓ A/V DR deployed (P1)
 NOV │              ▓▓▓▓ Automated DR tests (P2)
 DEC │                    ▓▓▓▓ Full stack DR test (P2)
```

---

# Budget & Investment Summary

| Initiative | Effort | Cost Estimate | Priority |
|---|---|---|---|
| Automated CDN failover | 3 weeks eng. | ~$5K/yr (Route53 + tooling) | P0 |
| A/V spare hardware | 1 week procurement | ~$15–25K one-time | P0 |
| A/V DR runbook & drills | 2 weeks events tech | Internal only | P1 |
| Vendor emergency SLA | 1 week procurement | TBD per vendor | P1 |
| CDN config restore test | 2 days SRE | Internal only | P1 |
| Full DR test (Jun) | 1 week cross-team | Internal only | P1 |
| A/V DR design & deploy | 8 weeks | ~$30–50K one-time | P2 |

**Total estimated investment: ~$55–80K + internal engineering time**

---

# Success Metrics

| Metric | Current | Target (EOY 2026) |
|---|---|---|
| Overall DR coverage | 67% | **95%** |
| Systems with tested DR | 5/7 | **7/7** |
| Streaming failover time | ~35 min (manual) | **< 2 min (auto)** |
| A/V DR coverage | 0% | **80%** |
| Annual DR test frequency | 1x | **2x** |
| Mean time to detect (MTTD) | ~8 min | **< 3 min** |
| Mean time to recover (MTTR) | ~32 min | **< 15 min** |

---

<!-- _class: cover -->

# Thank You

## Questions & Discussion

---

**Key asks from this session:**
- ✅ Approve P0 CDN failover work to begin in April
- ✅ Approve A/V spare hardware procurement budget (~$20K)
- ✅ Align on Jun 2026 full DR test date & cross-team participation

---
*DR Status Presentation — Conference Technology Platform*
*Engineering & Infrastructure Team — March 2026*
