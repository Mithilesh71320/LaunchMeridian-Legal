# LaunchMeridian Privacy Policy

**Effective Date:** December 20, 2026  
**Application Operator:** LaunchMeridian  
**Support & Privacy Contact:** mithileshubale71320@gmail.com  
**Platform:** Atlassian Forge (`nodejs24.x`, eligible for Runs on Atlassian)

---

## 1. Purpose of LaunchMeridian

LaunchMeridian is an Atlassian Forge application for global launch readiness governance inside Jira. It helps teams configure markets and requirements, bind Jira and Confluence evidence sources, detect material source changes on demand via SHA-256 content fingerprinting, compute selective market impact across confirmed dependencies, record version-bound human approvals and launch sign-offs, create user-confirmed Jira remediation tasks, and query read-only summaries via Teamwork Graph and Meridian Assistant (Rovo).

LaunchMeridian tracks operational readiness based on configured requirements and confirmed evidence. It does **not** perform legal compliance certification, statutory assessment, automatic release authorization, or continuous background monitoring.

---

## 2. Information Processed and Stored

LaunchMeridian **does store personal data** (specifically Atlassian account identifiers and display names) inside **Atlassian Forge-hosted storage** (`storage:app`, Custom Entity Store). We distinguish **persistently stored data** from **temporarily processed data**:

### A. Persistently Stored Data (Forge Custom Entity Store)

All persisted records are scoped strictly to each Atlassian site installation (`site + environment`) and stored within Atlassian's Forge infrastructure:

- **Atlassian Account IDs & Display Names:**
  - `accountId` values for launch creators, launch managers, market owners, requirement owners, assigned reviewers, sign-off actors, evidence observers, dependency confirmers, remediation initiators, and audit actors.
  - Display names (`ownerLabel`, `approverLabel`, `reviewerLabel`, `decidedByLabel`) resolved from Atlassian Jira at assignment/decision time.
  - **Email addresses are NOT stored.** When querying assignable Jira users (`read:jira-user`), LaunchMeridian strips `emailAddress` and retains only `accountId`, `displayName`, and `accountType`.
- **Launch Configurations, Markets & Requirements:** Launch names, descriptions, target dates, Jira project ID/key/name, optional Jira release ID/name, template ID/name, lifecycle state, market names/codes/regions, requirement titles/descriptions/categories, mandatory flags, revisions, and timestamps.
- **Evidence Metadata, Observations & Fingerprints:** Canonical source identifiers (`jira:issue:{id}`, `confluence:page:{id}`), display keys, revision IDs/numbers, source updated timestamps, versioned SHA-256 material content fingerprints (`launchmeridian-sha256-v1`), per-component digests, changed field names, verification status, and provenance.
  - **Raw Confluence page storage bodies are NOT persisted.** Full page content is read in memory strictly to compute SHA-256 fingerprints and discarded immediately.
- **Confirmed Dependency Relationships & Impact Snapshots:** Source-to-requirement-to-market edges, relationship types (`depends_on`, `blocks`, `informed_by`, `contextual`), confirmation state, immutable historical impact event classifications, directed paths, independent source metadata, and separate blocker summaries.
- **Approvals, Sign-Offs, Remediations & Audit History:** Immutable version-bound approval/rejection decisions and optional review notes, launch/market sign-off decisions and optional notes, remediation intents (summary, issue type, assignee `accountId`, Jira issue key/ID/URL, state, sanitized error category), idempotency keys/request hashes, and operational audit event summaries.

### B. Temporarily Processed Data (Not Persisted)

- **Confluence Page Bodies:** Read via `api.asUser()` solely in memory during evidence binding or user-triggered refresh to compute deterministic SHA-256 digests.
- **Jira User Search Results:** Fetched via `api.asUser()` (`GET /rest/api/3/user/assignable/search`) strictly for active accounts (`active === true`), with `emailAddress` stripped before returning to the UI.
- **Teamwork Graph Context:** `jira_assignedWork` and `team_teamMembership` relationships are queried on demand during onboarding and diagnostics and are **not** stored as persistent relationship graphs (only user-confirmed launch dependencies are persisted).
- **Rovo Assistant Queries:** Read-only summaries are assembled on demand for the invoking user (`actionVerb: GET`) and returned to Atlassian Rovo. Prompts and model-generated payloads are not persisted by LaunchMeridian.

---

## 3. Atlassian API Permissions & Product Access

LaunchMeridian declares **9 Atlassian-hosted Forge scopes**:

- `read:jira-work` — Read accessible projects, releases, issues, issue links, and blocker status.
- `write:jira-work` — Create Jira remediation tasks **only** after explicit human confirmation (`POST /rest/api/3/issue`).
- `read:jira-user` — Search and verify active assignable Jira users (`emailAddress` is stripped and never stored).
- `read:space:confluence` — Discover accessible Confluence spaces (optional).
- `read:page:confluence` — Read Confluence page metadata, versions, and storage bodies for in-memory hashing (optional).
- `read:graph:user:atlassian`, `read:graph:issue:jira`, `read:graph:team:atlassian` — Read-only Teamwork Graph connectivity, assigned-work, and team-membership queries.
- `storage:app` — Persist LaunchMeridian records in Atlassian Forge Custom Entity Store.

All Atlassian API calls execute strictly as the invoking user (`api.asUser()`). LaunchMeridian contains **zero `asApp()` fallback calls**.

---

## 4. Forge-Hosted Execution, External Egress & Remotes

- **100% Atlassian-hosted:** LaunchMeridian runs entirely on Atlassian Forge (`nodejs24.x`) and stores data exclusively in Forge Custom Entity Store.
- **No external egress or remote backends:** `manifest.yml` declares **zero** external egress URLs, **zero** remote servers, **zero** external databases, and **zero** third-party LLM providers.
- **Runs on Atlassian eligibility:** LaunchMeridian production version `2.0.0` is reported eligible for the Runs on Atlassian program.
- **Platform boundary:** Underlying Forge runtime, CDN hosting, EFS wrappers, Atlassian Rovo model execution, and Atlassian cloud storage infrastructure are operated by Atlassian under Atlassian's own security and privacy terms.

---

## 5. Installation Isolation, Authorization & Source-Level Redaction

- **Per-installation isolation:** Forge `storage:app` isolates data per Atlassian site installation (`site + environment`). Different sites never share stored launches.
- **Server-side authorization:** Trusted caller identity comes exclusively from Forge's server runtime context (`context.accountId` / `context.principal.accountId`). Browser-supplied and model-supplied identity fields are ignored.
  - Reading launches requires Jira `BROWSE_PROJECTS` (or `ADMINISTER_PROJECTS`).
  - Creating/editing launches, binding evidence, signing off, and creating Jira remediations require `ADMINISTER_PROJECTS` (or authorized manager role where applicable).
  - Recording requirement approvals requires the currently assigned active reviewer.
- **Permission-aware source redaction:** If a viewer lacks access to a bound Jira issue or Confluence page, LaunchMeridian redacts source titles, identifiers, links, fingerprints, derived impact explanations, audit summaries, and Rovo responses (e.g., `"Restricted source"`, `"Restricted source activity recorded"`) without modifying or erasing authorized teammates' observations.

---

## 6. Diagnostic Logging

LaunchMeridian emits minimal, allowlisted structured logs solely for operational troubleshooting:

- Teamwork Graph diagnostics (`teamwork_graph_diagnostic`): operation name, correlation ID, duration, stage, HTTP status, category, and validation/error flags.
- Rovo input validation diagnostics (`rovo_action_diagnostic`): action name, error category, reason, input shape type, declared field-presence booleans, declared field types, extra-key count, and invalid declared field names.

Logs do **not** include raw payloads, user prompts, Confluence/Jira content, credentials, unknown key names, or Atlassian account/cloud IDs. (Standard Atlassian Forge platform execution metadata is managed by Atlassian.)

---

## 7. Data Retention, Uninstallation & Deletion

- **In-app retention:** LaunchMeridian does not define automated background TTL deletion jobs; records remain stored inside the site's Forge Custom Entity Store partition while the app is installed so audit history and version-bound approval records remain traceable. There is currently no self-service in-app bulk purge UI.
- **Uninstallation lifecycle (per Atlassian Forge platform documentation):** When a site administrator uninstalls LaunchMeridian, Atlassian **soft deletes** its Forge-hosted storage data and retains it for **28 days** before permanent destruction. Recovery requests to Atlassian Support must be submitted within **21 days** of uninstallation. Reinstalling LaunchMeridian creates a new, empty installation ID and does **not** automatically restore prior data.
- **Data-access & deletion requests:** Site administrators or users with privacy, access, correction, or deletion enquiries should contact **mithileshubale71320@gmail.com** with their site context (do not send passwords or tokens). Because LaunchMeridian has no remote database outside Forge, deletion of site-level app data is performed by uninstalling the app from the Atlassian site (subject to Atlassian's 28-day purge cycle).

---

## 8. Security Limitations & Updates

- While LaunchMeridian applies strict server-side authorization, input validation, per-viewer source redaction, and SHA-256 content fingerprinting, no software system can guarantee absolute security or zero defects.
- Atlassian manages the underlying Forge platform runtime and minified fallback wrapper, whose complete upstream software bill of materials is outside developer inspection.
- LaunchMeridian is an operational governance tool; it does not provide legal advice or regulatory certification.
- We may update this Privacy Policy as the application evolves. Changes will be reflected in this repository with an updated **Effective Date**.

---

## 9. Contact

For privacy enquiries, support, or data-handling questions:

- **Email:** mithileshubale71320@gmail.com
- **Operator:** LaunchMeridian (Codegeist 2026 application)
