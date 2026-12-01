# Omani Reed

**Cloud security engineer. Azure, infrastructure as code, and compliance work that holds up to an audit.**

I build Azure environments where the security properties are asserted by code, not described
in a document. Private-only network boundaries, managed identities instead of secrets, and
policy checks that fail the build when a change reopens something that was supposed to stay
closed.

Most of what I know about securing Azure came from configuring it, breaking it, then writing
the check that catches the break next time.

Secret clearance. CySA+, PenTest+, SC-900, AI-900, AZ-900.

---

## Featured work

### [cmmc-to-az104](https://github.com/Oreedtech/cmmc-to-az104) · [browse the site](https://oreedtech.github.io/cmmc-to-az104/)

All 125 CMMC 2.0 practices, 15 at Level 1 and 110 at Level 2, mapped to the Azure resources
that implement them, the evidence that proves each one is met, and the Azure CLI to configure
it. Built for three readers at once. Assessors get a fillable tracker and a POA&M template.
GRC teams get the evidence requirements per control. Administrators get the commands.

A CI validator enforces the practice counts, rejects malformed IDs, requires a NIST SP
800-171 reference for every entry, and fails if the assessment tracker drifts out of sync
with the source CSVs.

`CMMC 2.0` · `NIST SP 800-171` · `Azure Policy` · `Python` · `DoD / CUI`

### [ai-governance-starter-kit](https://github.com/Oreedtech/ai-governance-starter-kit)

A complete AI governance engagement for a simulated 12-person tax firm, from "what AI are we
even using" through a 90-day remediation plan. Shadow-AI inventory, a NIST AI RMF and ISO
42001 risk register, an acceptable use policy, a vendor review, plus a Copilot audit script
for GCC High and a connector and MCP security guide.

The firm is a sample, not a client. Every artifact is one I would hand to a real small office.

`NIST AI RMF` · `ISO/IEC 42001` · `CMMC` · `Microsoft 365` · `PowerShell`

### [sentinel-secure-ingestion](https://github.com/Oreedtech/sentinel-secure-ingestion)
[![verify](https://github.com/Oreedtech/sentinel-secure-ingestion/actions/workflows/verify.yml/badge.svg)](https://github.com/Oreedtech/sentinel-secure-ingestion/actions/workflows/verify.yml)

A private-only log ingestion pipeline for Microsoft Sentinel, written in Terraform. Event Hubs
behind a private endpoint with SAS auth disabled, a VNet-integrated function consuming the
stream under a managed identity, and delivery to Log Analytics over Azure Monitor Private Link.
**No component is reachable from the internet and no credential exists anywhere in the
configuration.**

Seven custom Checkov policies assert those properties on every commit, so a change that
reopens the boundary fails CI instead of shipping. Where a built-in check conflicts with a
deliberate decision, the exception is suppressed inline with a written reason.

Clone it and run the policy suite yourself. No Azure subscription or credentials needed.

`Terraform` · `Checkov` · `Private Link` · `Managed Identity` · `KQL` · `GitHub Actions`

---

## Under construction

A few repos are private while I finish them, including an SC-500 hands-on lab series and a
non-human identity governance lab. I would rather show three things I can walk through line by
line than ten I cannot. Ask me and I will walk you through any of them.

---

## Working with

**Cloud** Azure · Entra ID · Sentinel · Log Analytics · Key Vault · Private Link · Intune · Defender
**IaC and policy** Terraform · Checkov · Azure Policy · GitHub Actions · PowerShell
**Security** Threat modeling · detection engineering (KQL) · CMMC 2.0 · NIST SP 800-171 · NIST AI RMF
**Languages** Python · HCL · PowerShell · Bash

---

## Currently

- Working toward SC-500, building the labs out in public once they hold up
- Extending the CMMC to Azure mapping toward Level 3 and NIST SP 800-172

[LinkedIn](https://www.linkedin.com/in/omaireed/)
