# Project Context

> Fill in every section before running any plan rule. Empty / placeholder sections will cause the rules to stop and ask.

## Client / Organization
- **Org name:** _[fill in]_
- **Industry:** _[e.g., financial services, retail, government, healthcare, manufacturing]_
- **Salesforce edition:** _[Enterprise / Unlimited / Government Cloud / Performance / etc.]_
- **Active Clouds:** _[Sales / Service / Experience / Marketing / Industries-specific — list all in scope]_
- **License count:** _[active user count by license type]_

## Integration Landscape
- **Integration platform:** _[Workato / MuleSoft / Boomi / native / custom — be specific]_
- **External systems in scope:** _[ERP, marketing automation, data warehouse, legacy CRM, etc.]_
- **Inbound integration patterns:** _[API-led / event-driven / batch / file-based / SFTP]_
- **Outbound integration patterns:** _[Platform Events / Change Data Capture / outbound messages / Apex callouts]_

## Scale (3-year horizon)
- Active users at launch / year 3: _[N / N]_
- Major object record counts at year 3: _[Account: X, Contact: Y, Case: Z, Custom__c: W]_
- Daily transaction volume: _[Cases/day, Orders/day, Leads/day, etc.]_
- Peak API calls per hour: _[N — informs governor-limit headroom]_
- Average DML rows per transaction: _[informs trigger framework design]_

## NFR Constraints
- Application availability target: _[e.g., 99.5% — excludes Salesforce infra SLA of 99.9%]_
- RPO (recovery point objective): _[hours]_
- RTO (recovery time objective): _[hours]_
- p95 Lightning page load: _[e.g., < 3s in Full sandbox]_
- Governor-limit headroom requirement: _[e.g., ≥ 50% against any limit scaling with data]_
- Batch window: _[e.g., overnight 02:00–05:00 UTC]_
- Max fields per layout (cognitive load): _[≤ 30 default for end users, ≤ 50 for power users]_

## Compliance / Regulation
- Regulations applicable: _[GDPR / HIPAA / PCI-DSS / SOX / FedRAMP / none]_
- Data residency: _[e.g., EU-only, US-only, no restriction]_
- Audit requirements: _[Event Monitoring required? Field History Tracking scope? Shield Platform Encryption?]_
- BAA / DPA in place with Salesforce: _[yes/no]_

## Stage
- Current phase: _[Discovery / Plan / POC / Build / UAT / Production]_
- Org connected to AI tooling: _[yes/no — MCP integration, CLI, etc.]_
- Source control: _[Git provider, branching model]_
- Deployment tool: _[SFDX / Copado / Gearset / Flosum / custom]_

## Stakeholder Decisions Already Made
- _[List binding decisions: chosen products, vetoed options, contractual constraints, deadlines]_

## Known Unknowns
- _[List what is still open and may shift the plan — call these out so the AI flags them rather than assuming]_

---

## Notes for the AI
- Treat every value above as binding for planning artifacts.
- If a section contains placeholder text (`_[fill in]_`), **stop** and ask the user before producing planning output.
- If a planning recommendation would violate a constraint listed here, raise it explicitly with the option to either (a) revise the recommendation or (b) revise the constraint.
- This file is the single source of truth for project context. Do not duplicate its content into other plan files — reference it.
