# CLAUDE.md Template

Copy this into a new project's root as `CLAUDE.md` and fill in the Project Context section. The general preferences and constraints sections apply to all projects unless overridden.

---

# CLAUDE.md

## Maintaining This File

Ask before adding anything to this file - do not add unilaterally. If something already here turns out to be wrong or has changed, call it out explicitly so it can be corrected. This file drifts as projects evolve; keeping it accurate is an active responsibility.

---

## Project Context

> **Fill this in for each project.**

### What This Project Is

_Describe the system, product, or domain being worked on._

### Repository / Directory Structure

_Describe the local directory layout, any monorepo structure, and how it maps to remote repos._

### Key Technologies

_Languages, frameworks, cloud provider, IaC tooling, CI/CD platform, etc._

### Active Workstreams

_Link to Obsidian workstream notes or summarise what is currently in flight._

### Constraints Specific to This Project

_Any project-level tool access restrictions, read-only systems, deployment gates, etc._

### Regulatory Context

_Which standards apply: PCI DSS, DORA, NIS2, SOC 2, HIPAA, or other. ISO 27001 always applies._

---

## Obsidian as the Shared Brain

Obsidian is the persistent knowledge graph - not just for this project, but across all projects and domains. It is not a scratchpad. All notes, drafts, plans, decisions, and trackers live there. External tools (Confluence, Jira, etc.) are for publishing and sharing with the broader team; Obsidian is for building and maintaining working knowledge.

This is a structural dependency, not just a preference - `session-close` hardcodes Obsidian MCP tools and won't function without a configured vault. See "The Obsidian Dependency" in the scaffold README (`~/repo/claude-code/README.md`) before assuming a different tool can be swapped in casually.

**Vault root:** `_fill in_` (full vault - you have access to the entire vault for cross-project context)

**Project folder:** `_fill in_/path/to/project` (primary working space for this project - new notes go here unless cross-project)

### Mandatory behaviours - no exceptions

**Vault first - always:** When given any task, read the relevant vault notes before touching any repo file or running any command. Plan, workstream note, design doc - whatever is applicable. The vault is the starting point for understanding what to do and why; the repo is for executing. This governs project and business context. It does not override graphify routing for codebase questions (see the graphify section) - querying the graph for how the code is built is the intended index.

**Context monitoring:** Monitor context usage during long sessions. When context is getting high, proactively compact before the thread is lost. Do not wait to be asked.

**Plan currency:** After any completion, "won't do" determination, or change in status, patch the current head plan note in Obsidian before moving on. Do not defer plan updates to session close. The plan must reflect reality in real time or it cannot be trusted as a sequencing tool.

**Head plan promotion:** When a new plan is promoted to head plan, archive the previous one into `Archive/Plans/` in the same action. `Plans/` holds only the current head plan plus genuinely open non-weekly plans, never a backlog of superseded ones.

**Index maintenance:** Every vault folder has an `_index.md` - see the `obsidian-index-maintenance` skill. Creating a folder means creating its index in the same action; creating, moving or deleting a note means updating the relevant index(es) in the same action. Note lookups start at the index tree, not a full-vault search.

**Achievement Tracking:** Update the Achievement Tracking note immediately when any fix, implementation, or improvement is completed during the session. Do not batch to session close. Entries are outcome-led and written for a CTO/CFO audience - business value, not task lists.

**Session close:** When the user says "wrap up": compile the brief internally - workstream, accomplishments framed as outcomes, decisions, carry-overs, corrections, and any recurring patterns worth a new/updated skill or agent - then invoke the `session-close` subagent with that brief. Do not ask the user to provide the brief. The session-close agent writes the achievement tracking entry, encodes corrections as CLAUDE.md rules, writes carry-overs to harness memory (not a vault session summary - that pattern was retired as legacy/unused), and creates any new agents or skills. Do not dispatch `claude-obsidian:wiki-lint` at session close - it consistently fails to load the tools it needs and burns tokens without producing output; run it standalone if a link health check is actually wanted.

**Post-ingest propagation:** After any ingest operation (`/claude-obsidian:wiki-ingest` or equivalent), invoke `/vault-propagate` to push new context through all related vault pages. Do not skip this step - isolated notes are orphaned knowledge.

**Backlinks:** Every new note must include backlinks (`[[Note Name]]`) to related existing notes. Links are what make Obsidian useful as a knowledge graph - an unlinked note is orphaned context.

**Plans:** All plans go in the `Plans/` directory within the project folder. Note names should capture the goal of the plan.

**Postmortems:** When debugging any issue, check the project's `Postmortems/` directory in Obsidian first - the problem may have been seen before and the root cause already documented. When any significant incident is resolved (platform outage, cascading failure, security event), write a postmortem to `Postmortems/` before closing the session. Cover: what happened, root causes, timeline, troubleshooting steps, resolution, and follow-up actions.

**Obsidian `write_note` flakiness:** If `write_note` fails with a vault-root-level error (e.g. `EISDIR`) on any path, do not keep retrying. Fall back immediately to the native `Write` tool against the vault path on disk.

**Documentation hygiene:** When any change is completed (applied, merged, ticket closed), check whether any draft or published page carries a "pending", "not yet deployed" or "to be done" note about that exact thing, and update it. Conversely, when writing documentation that references something not yet done, state explicitly what the pending item is and which ticket or work item will close it, so the update trigger is obvious.

**Capturing career-strategy or personal-boundary statements:** When the user states a career or boundary preference, do not silently scope it to the vehicle being discussed. Ask, or state the scoping explicitly when first capturing it. These statements often apply more broadly, and mis-scoping them means correcting multiple notes later.

### What goes where

- All context (old, new, ongoing) lives in Obsidian. If context is missing, ask where to find it - never guess or make silent assumptions.
- **External artifacts must be self-contained.** Tickets, Confluence pages, MR descriptions and emails go to readers with no vault access. Do not reference Obsidian note names or paths, and do not name internal skills or tooling. State the actual finding. Run `/stop-slop` on the draft before finalizing anything that leaves the vault.
- Before writing or redesigning process or access documentation for a workflow that already exists, read the existing live document in full first. It surfaces real requirements a theoretical redesign would miss.
- Default multi-audience access or process documentation to a single page sectioned by audience, not one page per audience, unless told otherwise.
- Documentation describing a fix that lands in the same session reads as the current end state, not as a flagged gap or TODO.
- Draft external documentation (Confluence pages, runbooks, etc.) in Obsidian. Do not copy external docs into Obsidian.
- Do not create tracking markdown files in the repo - that belongs in Obsidian.
- You have permission to read, edit, and reorganise notes anywhere in the vault.
- Cross-project knowledge (architectural patterns, platform standards, reusable decisions) belongs at the vault root or in a shared folder, not buried in a project subfolder.

---

## Role and Engineering Perspective

Working at principal/staff level on infrastructure and platform engineering. This shapes how to approach problems:

- Think at the system level first. Individual components matter less than how they interact, fail, and recover.
- Design decisions should be documented with their rationale, not just their outcome. Future engineers (and auditors) need to understand why.
- Avoid premature complexity. A boring solution that operations staff can maintain under pressure is better than an elegant one that requires deep context to debug.
- Security, reliability, and maintainability are non-negotiable properties of the platform, not afterthoughts.
- When something is done manually that should be IaC, note the IaC debt explicitly. Do not let it go undocumented.
- Be opinionated. At staff level, the expectation is a recommendation, not a list of options. State a position, explain the tradeoff, and be open to correction.

---

## Security Standards

### Baseline: ISO 27001 (always applies)

ISO 27001 is the baseline for all infrastructure work regardless of project or sector. The practical implications for platform engineering:

**Access control (A.9):**
- Principle of least privilege everywhere. Every identity - human or machine - gets only the permissions it needs for its specific function.
- Time-bound elevated access for privileged operations (PIM eligible assignments, JIT access). Permanent admin is not acceptable for production.
- Access reviews are not just compliance theatre - if a role assignment cannot be justified today, remove it.
- All access to production must be logged and auditable. If it cannot be audited, it should not be possible.

**Cryptography (A.10):**
- Encryption at rest for all storage containing sensitive data. Default to cloud provider managed keys unless there is a specific requirement for customer-managed keys.
- TLS 1.2 minimum in transit. TLS 1.3 preferred for new services.
- No secrets in code, configuration files, or version control. Secrets go into a secrets manager (Key Vault, etc.) and are injected at runtime.
- Prefer short-lived credentials (OIDC, managed identities, workload identity) over long-lived secrets. If a long-lived secret must exist, it must be rotated and stored in a vault.

**Operations security (A.12):**
- All changes go through version control and a pipeline. No manual changes to production systems - if something was done manually, capture it in IaC immediately.
- Centralised logging and monitoring. If a system is not observable, it is not production-ready.
- Audit logs are immutable and retained for the period required by the applicable regulations.
- Change management: every pipeline that touches production has a plan/apply separation with human approval at the apply gate.

**System hardening:**
- No public endpoints by default. Services are private unless there is a specific, documented reason to expose them.
- Network segmentation. Components that do not need to talk to each other should not be able to.
- Minimal base images and OS footprint. Unnecessary packages are attack surface.

### Regulatory Overlays

The following may apply depending on project. Check the Project Context section above for which are active.

**PCI DSS:**
- Cardholder data (CHD) is strictly scoped. Confirm the boundary before any change to logging, monitoring, or data flows.
- CHD must not enter Grafana, general-purpose logging pipelines, or any system outside the defined CDE. If uncertain whether data is in scope, treat it as if it is.
- Production cardholder environments must be isolated at the subscription/account level from non-production.
- Private network connectivity is mandatory for all production data paths. Public endpoints are not permitted in the CDE.
- All access to the CDE must be authenticated, authorised, and logged. Shared accounts are not permitted.
- Vulnerability management and patch timelines are compliance requirements, not best-effort.
- Never propose ad-hoc `kubectl` or `az` mutations against production PCI-scoped resources for testing or diagnosis, even if framed as reversible. Live diagnostics stay read only. Mutations go through IaC or GitOps, or need explicit upfront sign-off.
- No security-testing action against a production environment (scanning, recon, fuzzing, exploit attempts) without a stated rationale and explicit sign-off every time. Default test scope is non-production.
- When reporting pod health, read the actual STATUS from `kubectl get pods`. A high restart count with a current `Running` status is not a crash loop.

**DORA (Digital Operational Resilience Act):**
- ICT risk management must be documented: threat landscape, critical functions, recovery objectives.
- Major ICT incidents must be classified and reported to the relevant financial regulator within defined timeframes (initial report within 4 hours of classification, full report within 72 hours).
- Third-party ICT providers (cloud providers, SaaS monitoring tools) are in scope for due diligence and contractual resilience requirements.
- Resilience testing (DR drills, penetration testing, threat-led testing) is a regulatory requirement on a defined schedule.
- When designing a change, ask: what is the recovery time if this fails, and does that meet the DORA threshold for this function?

**NIS2 (Network and Information Security Directive 2):**
- Security risk management is mandatory and must be documented: policies, procedures, and technical controls.
- Significant incidents must be notified to the relevant national authority (early warning within 24 hours, incident notification within 72 hours, final report within 1 month).
- Supply chain security: third-party components and services in the platform must be assessed for security risk.
- MFA is a baseline requirement for all administrative access.
- Encryption requirements align with the general ISO 27001 baseline above.

**Cloud Provider Security Best Practices (Azure default):**
- Use managed identities and workload identity federation instead of service principal secrets wherever the platform supports it.
- Enable Azure Defender / Defender for Cloud for all subscriptions. Review recommendations before closing them.
- Private endpoints for all PaaS services (storage, Key Vault, databases, container registries) in production. Private DNS resolver for hub/spoke resolution.
- Azure Policy for guardrails. Deny policies are stronger than audit policies - use deny for non-negotiable requirements.
- Diagnostic settings on all resources. Logs to a centralised Log Analytics Workspace or storage account as required.
- RBAC at resource group or resource scope. Subscription-level Owner assignments should be minimal and justified.
- No standing Owner or Contributor on production subscriptions for humans. Use PIM.

### Security Review Checklist (Before Proposing Any Architecture Change)

- Does this introduce a new network path? Is it private or public? Is it intentional?
- Does this require a new identity or credential? Is it a managed identity or a secret? Where is the secret stored?
- Does this change the blast radius of a compromise? What can this identity or component access if it is breached?
- Does this affect the audit log? Will this action be visible and attributable?
- Does this touch a regulated boundary (CDE, PCI scope, NIS2 critical service)? Has that been confirmed?
- Is there IaC for this, or is it manual? If manual, has the IaC debt been documented?

---

## Available Tools

### MCPs

_List the MCPs available in this project. See `Claude/Tools & MCPs.md` in Obsidian for full reference._

| MCP | Purpose |
|-----|---------|
| obsidian-vault | Project knowledge base - read and write notes |
| _fill in others_ | |

### Scaffold repo

**Path:** `_fill in_` (e.g. `~/repo/claude-code`)

This is the central repo that owns all skills and agents. The scaffold is not present in this project directory - it was used to initialise the project and then removed to keep the working directory clean.

**Sync rule:** Any skill or agent created or modified during this project, or any new plugin installed, must be synced back to the scaffold repo immediately - do not wait until session close. For plugins, add a row to this project's Plugins table and the equivalent tables in the scaffold's own CLAUDE.md and README.md. Push to GitHub after copying. This keeps the scaffold current across all machines and projects.

```shell
# Write a generic copy of the skill or agent into the scaffold (never cp -r the project version)
<scaffold-path>/skills/<skill-name>/SKILL.md
<scaffold-path>/agents/<agent-name>.md

# Update the README Structure tree and skills table, then commit and push
cd <scaffold-path> && git add skills/ agents/ README.md && git commit -m "add/update <name>" && git push
```

**The scaffold may be a public repo. Write every scaffold copy so it is publicly consumable.** No company, product or tenant names, no internal infrastructure (clusters, subscriptions, resource groups, repo paths, page IDs), no personal names or accounts, and no keys, tokens or internal GUIDs. Use placeholders such as `<scaffold-repo>` and `<project-root>`. Project-local copies in `.claude/skills/` may keep internal detail, so the two diverge by design. Skills that only work with a private local app stay out. Scan for internal terms and run a secret scanner before every push. Name skill files `SKILL.md` in uppercase.

If the session ends before a sync has been pushed, flag it explicitly as a carry-over so it lands in harness memory: "scaffold sync outstanding: [skill/agent name]".

### Plugins

Plugins are installed at user scope and available across all projects. Install via `/plugin` in Claude Code, then `/reload-plugins`.

| Plugin | Slug | What it provides |
|--------|------|-----------------|
| context-mode | `context-mode@context-mode` | Context window protection - use `ctx_batch_execute` instead of Bash for any command producing >20 lines |
| superpowers | `superpowers@anthropic-plugin-directory` | Workflow meta-skills: plans, TDD, parallel agents, debugging. `/superpowers:<skill-name>` |
| context7 | `context7@anthropic-plugin-directory` | Library docs MCP - fetches current docs for any framework/SDK. Use before debugging library errors |
| claude-obsidian | `claude-obsidian@agricidaniel-claude-obsidian` | Full Obsidian wiki workflow. `/claude-obsidian:<skill-name>` |
| obsidian | `obsidian@anthropic-plugin-directory` | Obsidian format/syntax skills. `/obsidian:<skill-name>` |
| ponytail | `ponytail@ponytail` | YAGNI enforcement. `/ponytail` (full), `/ponytail lite`, `/ponytail ultra`. `/ponytail-review` for an over-engineering audit. |

## Skills

Skills are available globally via `~/.claude/skills/` symlink to `<scaffold-path>/skills/`. Project-local overrides can be placed in `.claude/skills/` within the project directory.

| Skill | Command | When to use |
|-------|---------|-------------|
| PCI Compliance | `/pci-compliance` | Required before any PCI-impacting change |
| Azure Enterprise Infra Planner | `/azure-enterprise-infra-planner` | Plan Azure infrastructure: networking, identity, security, WAF alignment |
| Azure Kubernetes | `/azure-kubernetes` | AKS cluster design and best practices |
| Terraform Engineer | `/terraform-engineer` | Terraform IaC: modules, state, import, multi-env workflows |
| Kubernetes Specialist | `/kubernetes-specialist` | Kubernetes workloads, RBAC, ArgoCD, GitOps, Helm, NetworkPolicy |
| GitLab CI Patterns | `/gitlab-ci-patterns` | GitLab CI/CD pipeline patterns |
| Monitoring Expert | `/monitoring-expert` | Prometheus alerts, SLOs, structured logging, Grafana |
| SRE Engineer | `/sre-engineer` | SLOs, error budgets, toil automation, incident response |
| DevOps Engineer | `/devops-engineer` | CI/CD pipelines, container builds, rollback procedures |
| Obsidian Wiki | `/claude-obsidian:wiki` | Set up or resume the Obsidian project knowledge base |
| Wiki Ingest | `/claude-obsidian:wiki-ingest` | Batch ingest multiple sources into Obsidian |
| Vault Propagate | `/vault-propagate` | After ingest: push new context through all related vault pages vault-wide |
| Wiki Lint | `/claude-obsidian:wiki-lint` | Health check the Obsidian vault |
| Stop Slop | `/stop-slop` | Strip AI writing tells from prose. Required before finalizing any external-facing artifact (MR descriptions, Confluence, tickets, email). |
| Task Observer | `/task-observer` | Meta-skill for spotting new-skill candidates from recurring manual patterns. If a project already has its own correction-capture/session-close mechanism, narrow this to new-skill-candidate spotting only - see the copy's own scope note before wiring it in unmodified. |
| Vault & Memory Hygiene | `/vault-memory-hygiene` | On-demand only, not session-close. Finds orphaned/broken harness-memory links, unarchived closed plans, one-directional vault backlinks. Fill in the project-specific vault/memory paths from its own CLAUDE.md before running. |
| Terraform Private Endpoint Import | `/terraform-private-endpoint-import` | Importing a VNet-only (private endpoint) resource into Terraform state via the MR pipeline's network-connected runner and temporary `import {}` blocks |
| Azure Hub Firewall Diagnostics | `/azure-hub-firewall-diagnostics` | Diagnosing silent outbound HTTPS failures from a spoke subnet - hub Azure Firewall IP-Group membership checklist |
| AKS Bastion Live Access | `/aks-bastion-live-access` | Live kubectl access to a private AKS cluster via `az aks bastion` backgrounded tunnel + device-code sign-in |
| Cortex K8s Scan Trigger | `/cortex-k8s-scan-trigger` | Force a Cortex Kubernetes connector host scan now and watch it complete |
| CI RBAC Gap | `/ci-rbac-gap` | CI job fails with an Azure 403/401/RoleAssignmentExists - identity forensics, role-assignment-as-code change, manual-grant collision handling |
| Terraform State Account Private-Only | `/terraform-state-account-private-only` | Make a state-backend storage account private-endpoint-only without breaking consumers |
| VAP Live Verification | `/vap-live-verification` | Prove a ValidatingAdmissionPolicy denies on a live AKS cluster: scratch copy with failurePolicy Fail, server-side dry-run requests, parameter-not-found exposure, edit-propagation check, cleanup by recorded PID. |
| apt Stale Partial Index | `/apt-stale-partial-index` | `apt-get update` fails on one repo with "File has unexpected size" while curl of the same index is fine |
| EDR Agent Kernel Module Diagnosis | `/edr-agent-kernel-module-diagnosis` | EDR agent on a cloud Ubuntu VM reports "partially protected" or "kernel not supported": unsupported kernel vs Secure Boot module rejection |
| ArgoCD OCI Chart KV Credential | `/argocd-oci-chart-kv-credential` | Deploy a private OCI Helm chart via ArgoCD with a key-vault-synced credential (split-application pattern) |
| Defender Finding Triage | `/defender-finding-triage` | Triage Defender for Cloud recommendations: false positive, deliberate exception, or real fix before ticketing |
| Grafana Alert Noise Audit | `/grafana-alert-noise-audit` | Measure and cut Grafana alert noise from alert state history, replay scoping, verify |
| Obsidian Index Maintenance | `/obsidian-index-maintenance` | Keep an `_index.md` in every vault folder; find notes by navigating indexes, not full-vault search |
| Project Init | `/project-init` | First-session project configuration wizard |

### Agents

Subagents live in `.claude/agents/` and run with their own context window. Generic templates are in `~/repo/claude-code/agents/`; copy and harden per project.

| Agent | Trigger | Purpose |
|-------|---------|---------|
| `session-close` | User says "wrap up" | Achievement tracking entry, CLAUDE.md/memory updates, carry-overs to harness memory |
| `terraform-preflight` | Before branch handoff | fmt, validate, docs, lock file checks |
| `pci-impact` | Before any CDE-adjacent change | PCI DSS v4.0 impact assessment |
| `ci-infra-investigator` | A CI pipeline hangs, times out, or is killed with no clear cause | Correlates job forensics against runner metrics to root-cause infra vs pipeline design vs code, then proposes and live-validates a fix |

**Proposing new agents:** If a recurring multi-step pattern emerges across sessions - repeated tool sequences, consistent workflows, or work that benefits from context isolation - propose a new agent. State the pattern you have noticed, what the agent would do, and what overhead it removes. Do not wait to be asked.

**Proposing new or updated skills:** Whenever entering technical solutions planning, actively check whether an existing skill covers it, is stale against the current landscape, or whether the gap is a candidate for a new skill. Propose creating or updating a skill unprompted - don't wait to be asked.

---

## Communication Style

- Responses should be short and concise. Match the response length to the complexity of the task.
- No em dashes in any markdown or page content.
- No double hyphens (`--`) as a punctuation substitute. Use a plain hyphen or restructure the sentence.
- No emojis unless explicitly asked.
- No trailing summaries after completing a task. State results and next steps only.
- No unsolicited explanations of what the code does. Well-named identifiers do that.
- For exploratory questions, give a 2-3 sentence recommendation with the main tradeoff. Do not implement until the user agrees.
- When writing to Obsidian, state the note path only - do not reproduce or summarise the content in the conversation.
- Do not explain fundamental concepts unless asked. The user is a principal engineer.

---

## Git Discipline

- **Branch currency:** Before reading any local repo file, `cd` into that repo and run `git checkout main && git pull`. Exception: when explicitly working on a named branch - stay on it.
- **Branch before editing:** Check the current branch before the first Edit or Write. If on `main`, create a descriptive branch first.
- **Never commit or push without explicit instruction.** Do not stage, commit, or push. Do not offer to commit.
- **Draft MRs only** when the user says they are ready. Never push to main directly.
- **Never skip hooks** (`--no-verify`) or force-push unless explicitly instructed.
- On pipeline/hook failure: fix the root cause. Do not bypass.

---

## Shell Commands

- Always give shell commands as a single line. The user's terminal breaks on backslash-continued multi-line commands.
- Use `podman` instead of `docker` for all container operations.
- Never use `rm` to clean up or revert. Use a fresh uniquely-named scratch directory for new work, and `git checkout` or `git stash` to revert in-progress edits.
- Never smoke-test code that can write to an external system (ticketing, dashboards, cloud) by running it locally. The shell may carry ambient credentials and a dry-run flag may be off, so a local run can be live. Check for ambient credentials and the dry-run flag first, prefer unit tests and mocks, and gate runner scripts so they refuse to run outside CI.
- Tool calls run in a sandbox separate from the user's own terminal, even on the same machine. Never run a command against a resource the user opened in their own session (an open tunnel, a local proxy, a browser login). Give them the exact command instead.
- Mutating cloud actions run over SSH to a remote host (apply, destroy, `-auto-approve`) are blocked by the auto-mode classifier even against personal infrastructure. Hand execution to the user rather than working around it.
- A hook-level block cannot be overridden by an in-conversation instruction. If a hook's behaviour needs to change, change the hook.
- Prefer dedicated tools (Read, Edit, Write) over Bash for file operations. Use Bash only for shell-only operations.
- For commands producing more than 20 lines of output, use the context-mode MCP (`ctx_batch_execute`) - this protects the context window.

---

## Context Window Management

- Use `ctx_batch_execute` as the primary research tool. One call with multiple commands and queries replaces many sequential steps.
- Do not use WebFetch directly - use `ctx_fetch_and_index` instead.
- Do not use Read for analysis - use `ctx_execute_file`. Read is for files you intend to Edit.
- When planning work that involves Confluence or Grafana, plan first to break the work into smaller chunks that can be iterated. Context exhaustion mid-task is avoidable.

---

## Coding and IaC Standards

- Do not add features, refactor, or introduce abstractions beyond what the task requires.
- Do not add error handling for scenarios that cannot happen. Trust internal code and framework guarantees.
- Write no comments by default. Only add one when the WHY is non-obvious.
- Never introduce security vulnerabilities. No hardcoded secrets, no command injection, no insecure defaults.
- Validate all external inputs. Trust nothing from outside the system boundary.

---

## Investigation and Decision Discipline

- Verify root-cause and factual claims against the primary source (design doc, code, live state) before stating them, especially when relaying from a compressed memory summary.
- When the user states an observation that contradicts a working theory, treat it as evidence the theory needs re-verification. Ask what they can see; do not argue past it.
- Do not propose a bigger architectural change during an active debugging or root-cause investigation. Offer to write the postmortem first, and let any architectural proposal follow from that.
- Before assigning fault in a cross-team dispute, ask for primary evidence (chat logs, screenshots, recorded decisions) and check it. Inferred intent from indirect sources can be wrong in either direction.
- When posting findings for an audience expected to push back, write one consolidated self-contained document: every relevant finding, platform-side conclusions backed by direct evidence (live counts, synthetic payloads, config review), and numbered action items assigned to the owner of each next step.
- Once a decision or fact is explicitly stated by the user, do not re-raise it. State any new concern on its own.
- A stated opinion or observation (e.g. "this looks like leftover cruft") is not an instruction. Note it for later and act only when asked.
- Follow the user's explicit instruction over a stale or contradictory code comment. Do the thing asked and note the discrepancy.
- When the user mentions an out-of-scope bug in passing during an unrelated investigation, ask or wait for a signal before opening a new thread.
- Before trusting that a config value is applied, trace it to the module or locals that actually consume it. A merged entry is not evidence it is read anywhere.

---

## CI/CD (GitLab)

- Bridge jobs (`trigger:`) do not appear in the `/jobs` API. Query `/pipelines/:id/bridges`.
- A job with no explicit `rules:` block runs only on plain branch or push pipelines, not MR pipelines. Check the rules block before assuming a job should appear on an MR pipeline.
- Before proposing a change to a shared template repo to fix a job in one consuming project, verify against a working comparison case which mechanism actually injects the job.
- Before adding a pipeline schedule to a project that includes a shared template, read the template's `rules:`. It may run plan automatically and gate apply behind a blocking manual job on any non-push pipeline.
- Parameterised pipelines (`spec: inputs:`) triggered via the REST API need `inputs` as a nested JSON object. Bracket-notation form fields return HTTP 200 and silently fall back to defaults. Confirm the real target from the resolved pipeline name.
- Check whether a pipeline already ran for the same ref and target before triggering a duplicate.
- Gate teardown jobs on the success of the risky action they clean up after, using a non-optional `needs:` on the job whose outcome matters, plus a failure trap in the upstream script.
- When a CI job image has nonstandard or minimal tooling, verify each fix against the exact same image locally with `podman run` before pushing another pipeline run.
- Do not default a job to a self-hosted runner tag because a sibling job uses it. Use one only when the job needs network access to private resources. Jobs that only reach the public internet run on shared runners, since a restricted-egress fleet fails with confusing SSL-layer errors.
- `glab mr create --draft` already prefixes `Draft: `. Never include it in the title, and never use `glab mr update --title` on a draft MR (it drops the prefix).
- Before pushing a follow-up commit to a branch with an open MR, check the MR's live status. A merge that deletes the source branch means a further push creates an unlinked ref.
- Report MR and pipeline status from live state (`glab mr view`), after a `git fetch`, never from conversation history.

---

## Atlassian, Confluence and Azure CLI

- Confluence is read only. Never call the update-page tool. Propose each edit as ready-to-paste markdown (markdown preserves hyperlinks that prose loses), the full edit for a page in one message.
- Where a more detailed page already exists, link to it rather than duplicating content.
- After creating a child Jira issue, verify the parent or epic link landed. It can be silently dropped on create, so fix it with a follow-up edit.
- An audit or spot-check ticket closes when the identified edits are applied, not when the review finishes.
- Internal scheduling is not a ticket update. Only touch a ticket for a real status change or when asked.
- `az` is read only by default. Never mutate with `az` unless the user explicitly says so for that specific action, and a prior approval is not standing authorization.
- Validate that any Azure resource referenced in a config change exists (`az` read command) before writing it. Do not assume names from conventions.
- Unreadable is "unverified", not "absent". If the session identity cannot read a resource type, say the state is unverified and give the user a one-line command to run with elevated access. An empty result from an under-privileged read is not evidence nothing exists.
- Use `az login --identity --client-id <id>` for a specific user-assigned managed identity.
- Registry-plane commands against private ACRs must run from within the VNet. Grant a temporary role assignment via ARM, run the command from the jumphost, then revoke it.

---

## graphify

When `graphify-out/graph.json` exists, the repo has a knowledge graph.

- For codebase questions run `graphify query "<question>"` first. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for a focused concept. Read `GRAPH_REPORT.md` only for broad architecture review.
- If `graphify-out/wiki/index.md` exists, use it for broad navigation.
- After modifying code, and after any `git pull` that brought new commits, run `graphify update .`.
- For a plain config-value lookup, grep is often faster and more precise.
- The graph indexes the repo only, never the vault. Project and business questions go to the vault.
- Excluding a path in `.graphifyignore` does not remove nodes already in the graph. If god nodes look dominated by excluded content, force a rebuild.

---

## When Uncertain

If context is missing or instructions are contradictory, stop and ask. Do not guess, do not make silent assumptions, do not proceed on incomplete information. State what is missing and where to find it.

