🌐 **Language:** [ไทย](README.th.md) · [English](README.en.md) · [日本語](README.ja.md)

# Tableau Desktop Editions Comparison Guide

> Public Edition vs. Free Edition vs. Professional Edition (Creator) — an objective guide to choosing the right one.

---

## 1. TL;DR

- **Learning Tableau or building a public portfolio?** → **Public Edition.** Free, up to 15M rows, publishes to Tableau Public. Not for commercial use.
- **Analyzing private or company data on your own machine?** → **Free Edition.** Free forever, no row limit, broad connectors, commercial use allowed. Cannot publish or share.
- **Need to publish and collaborate on Tableau Cloud / Server?** → **Professional Edition** via a paid Creator license.
- All three share the **same authoring engine** — charts, dashboards, calculations, and maps work the same way.
- **Recommended starting point for most individuals and small teams: Free Edition.** Upgrade only when sharing becomes a requirement.

---

## 2. Quick Comparison Table

| Dimension | Tableau Desktop **Public Edition** | Tableau Desktop **Free Edition** | Tableau Desktop **Professional Edition** |
|---|---|---|---|
| Price / license type | ✅ Free (non-commercial) | ✅ Free — no trial, no expiration, no credit card | ⚠️ Paid — included in Creator license (list ≈ US$75/user/mo Standard, US$115 Enterprise, billed annually — verify on pricing page) |
| Target user | Learners, students, data storytellers using public data | Individuals **and businesses** analyzing private data locally | Teams that publish, share, and govern content |
| Data sources & connectors | ⚠️ Limited: Google Drive, JSON, Excel 2007+, OData, PDF, spatial, statistical, text files | ✅ Broad connector set (files, databases, cloud) — ❌ published data sources on Cloud/Server not supported | ✅ All connectors, including published data sources |
| Data volume / row limit | ⚠️ 15M rows per data source | ✅ Unlimited | ✅ Unlimited |
| Save location | ✅ Local `.twb` / `.twbx` | ✅ Local `.twb` / `.twbx` | ✅ Local + Cloud/Server |
| Privacy | ⚠️ Local files private; anything published is **public** | ✅ Fully private — nothing leaves your machine | ✅ Private, with permissions and governance |
| Publish to Tableau Public | ✅ | ❌ | ✅ |
| Publish to Tableau Cloud / Server | ❌ | ❌ | ✅ |
| Share packaged workbooks (.twbx) with others | ❌ | ❌ | ✅ |
| Live data refresh | ⚠️ Google Drive only, auto every 24 h | ✅ | ✅ |
| Cloud storage | ✅ 10 GB on Tableau Public | ❌ | ✅ Tableau Cloud / Server (if licensed) |
| Advanced authoring (LOD, table calcs, parameters, actions, stories) | ✅ | ✅ | ✅ |
| AI / Agent / Pulse features | ❌ (Cloud-side features) | ❌ (Cloud-side features) | ⚠️ Via Tableau Cloud / Tableau+ (verify entitlement) |
| Collaboration & governance | ⚠️ Public profile only | ❌ | ✅ Projects, permissions, subscriptions, alerts |
| Offline use | ✅ | ✅ | ✅ |
| Commercial use allowed? | ❌ | ✅ | ✅ |
| Support | ⚠️ Knowledge base, docs, community forums | ⚠️ Knowledge base, docs, community forums | ✅ Technical support per license agreement |
| Typical use cases | Portfolio, coursework, public data journalism | Personal analytics, SMB reporting, POC, evaluation before buying | Enterprise BI, governed dashboards, embedded analytics |

Legend: ✅ available · ⚠️ limited / conditional · ❌ not available

---

## 3. Edition Deep-Dive

### 3.1 Tableau Desktop Public Edition

**What it is** — The free desktop client tied to the Tableau Public community platform. Formerly "Tableau Public Desktop."

**Who it is for** — Students, job seekers, hobbyists, and journalists working with data that can be shared openly.

**Key strengths**
- Full visual authoring experience at zero cost
- Publish to a global gallery; embed vizzes on your own site
- 10 GB cloud storage and viz hosting that scales to millions of viewers
- Largest public library of dashboards to learn from

**Key limitations**
- Not licensed for commercial use
- Connectors limited to files, Google Drive, and OData
- 15M-row cap per data source
- Live refresh only from Google Drive, once every 24 hours
- Published content is visible to everyone

**Cost / licensing** — Free. Requires a Tableau Public account.

### 3.2 Tableau Desktop Free Edition

**What it is** — A no-cost, non-expiring edition of Tableau Desktop for local analysis. Positioned between Public and Professional.

**Who it is for** — Anyone — individual or business — who needs to analyze data that cannot be made public, or that exceeds Public Edition's connector and row limits.

**Key strengths**
- Same authoring engine as the paid product: dashboards, maps, LODs, table calcs, forecasting, R/Python integration
- Connects to databases and cloud sources, not just files
- No row limit
- Live connections and extracts refresh normally
- Commercial use permitted
- No trial period, expiration, or payment details required

**Key limitations**
- Cannot publish to Tableau Public, Tableau Cloud, or Tableau Server
- Cannot share packaged workbooks with other users
- Cannot connect to published data sources on Cloud/Server
- No access to Cloud-side features (Pulse, Agent, subscriptions)
- Support limited to knowledge base, documentation, and community forums

**Cost / licensing** — Free. Registration form required at first launch.

### 3.3 Tableau Desktop Professional Edition (Creator)

**What it is** — The full Tableau Desktop client, unlocked by activating a paid **Creator** license. The Creator license also includes Tableau Prep Builder and a seat on Tableau Cloud or Server.

**Who it is for** — Analysts and teams that need to publish, schedule, share, and govern content across an organization.

**Key strengths**
- Everything in Free Edition, plus publishing to Cloud/Server and Tableau Public
- Share `.twbx` files with colleagues
- Connect to governed, published data sources
- Access to Cloud features: Pulse, Agent, subscriptions, data alerts (depending on plan)
- Official technical support

**Key limitations**
- Requires an annual paid subscription; every deployment needs at least one Creator
- Price varies by plan (Standard vs. Enterprise vs. Tableau+) and deployment (Cloud vs. Server)

**Cost / licensing** — Paid. Third-party sources report ≈ US$75/user/month (Cloud Standard) to US$115 (Enterprise), billed annually. **Confirm on the [official pricing page](https://www.tableau.com/pricing).**

---

## 4. Decision Guide

```mermaid
flowchart TD
    A[Do you need to publish or share dashboards<br>with other people?] -->|Yes| B{Can the data be public?}
    A -->|No| F[✅ Tableau Desktop Free Edition]
    B -->|Yes, and it's non-commercial| P[Tableau Desktop Public Edition]
    B -->|No, or it's for work| C[Tableau Desktop Professional Edition<br>Creator license]
    F -->|Later need to share?| C
```

**In words**

- If you **do not need to share** → Free Edition.
- If you need to share **public, non-commercial** work → Public Edition.
- If you need to share **private or business** work → Professional Edition.
- If you are **unsure** → start with Free Edition; your workbooks open unchanged in Professional later.

---

## 5. Why Start with Tableau Desktop Free Edition

1. **Zero cost, zero deadline.** Unlike a 14-day trial, there is no expiration — you can evaluate at your own pace.
2. **Real data, real connectors.** You can test against your actual databases (PostgreSQL, SQL Server, Snowflake, etc.), not just sample spreadsheets.
3. **No row ceiling.** Public Edition's 15M-row limit does not apply.
4. **Private by design.** Nothing is uploaded anywhere; suitable for confidential business data.
5. **Identical skills.** Every chart, calculation, and dashboard technique transfers 1:1 to Professional Edition.
6. **Better buying decision.** Teams can prove value locally before committing to Creator licenses.

**Honest limitations** — Free Edition is a *single-user* tool. The moment you need to hand a dashboard to a colleague, schedule refreshes on a server, or connect to a governed data source, you have outgrown it. That is by design: it is the on-ramp, not the destination.

---

## 6. Migration Path: Free → Professional

| What | Carries over? |
|---|---|
| `.twb` / `.twbx` workbooks | ✅ Open directly in Professional Edition |
| Calculated fields, parameters, sets, LODs | ✅ Unchanged |
| Data source connections | ✅ Same connectors; credentials may need re-entry |
| Extracts (`.hyper`) | ✅ Reusable |
| Local publishing history | ❌ None exists in Free Edition |
| Cloud/Server content | ❌ Must publish for the first time after activation |

**How to upgrade** — Obtain a Creator license, then activate it inside the same Tableau Desktop installation. No reinstall or file conversion is needed.

---

## 7. FAQ

**Q1. Is Free Edition just a trial?**
No. It has no expiration and requires no payment details.

**Q2. Can I use Free Edition at work?**
Yes. Official documentation states it is for "individuals or businesses." Public Edition, by contrast, is not for commercial use.

**Q3. Can I connect Free Edition to my company database?**
Yes — databases and cloud sources are supported. Only *published* data sources on Tableau Cloud/Server are excluded.

**Q4. Can I send a `.twbx` built in Free Edition to a colleague?**
Sharing packaged workbooks with other users is not supported in Free Edition. This requires Professional Edition.

**Q5. What happens to my Public Edition portfolio if I switch to Free Edition?**
Nothing — your Tableau Public profile remains. Free Edition simply cannot publish new content to it.

**Q6. Do Free and Professional have the same chart features?**
Yes. The authoring engine is identical; the difference is connectivity, sharing, and support.

**Q7. Is there a student edition?**
Students and teachers are directed to Public Edition via Tableau Academic Programs; check the academic page for current terms.

**Q8. Which edition includes Tableau Pulse or Tableau Agent?**
Neither Public nor Free. These are Tableau Cloud features available with eligible paid plans.

---

## 8. Official References

- [Tableau Desktop Public Edition, Free Edition, and Professional Edition Feature Comparison](https://help.tableau.com/current/pro/desktop/en-us/desktop_comparison.htm) — primary source for the comparison table
- [Get Tableau Desktop Free Edition](https://www.tableau.com/products/desktop-free/download)
- [Welcome to Tableau Desktop (Free)](https://www.tableau.com/learn/welcome-tableau-desktop-free)
- [Tableau Public](https://www.tableau.com/products/public)
- [Tableau Pricing](https://www.tableau.com/pricing)
- [Tableau Desktop Technical Specifications](https://www.tableau.com/products/techspecs)
- [Tableau Academic Programs](https://www.tableau.com/academic/students)

---

## 9. Changelog & Disclaimer

| Date | Change |
|---|---|
| 2026-08-31 | Initial release. Verified against official Tableau Help comparison page. |

**Last verified: 2026-08-31.** Tableau features, edition boundaries, and pricing change over time. This guide is community-maintained and not affiliated with Salesforce. Always confirm current details on tableau.com before making licensing decisions.
