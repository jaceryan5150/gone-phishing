---
name: Playbook Contribution
about: Contribute a new IRP playbook for an incident type or vertical
title: "[PLAYBOOK] "
labels: playbook
assignees: ''
---

## Playbook category

<!--
Which incident type does this cover?
Examples: ransomware, phishing, business-email-compromise, supply-chain,
insider-threat, ddos, data-breach, account-takeover, malware-detection
-->

## Vertical / framework

<!--
Is this generic NIST 800-61 aligned, or vertical-specific?
Examples: healthcare-HIPAA, finance-PCI-DSS, legal-attorney-client,
manufacturing-CMMC, retail-state-breach-laws
-->

## Source / attribution

<!--
Where does this content come from? Mark all that apply:
- Original work by you (default)
- Adapted from a public NIST template (link required)
- Adapted from a vendor template (vendor name + permission required)
- Adapted from a previous engagement (must be scrubbed of client-specific details)

If adapted, confirm the source license is compatible with MIT.
-->

## Content checklist

The playbook follows the structure documented in the README's *"Adding playbooks"* section:

- [ ] Title with incident type
- [ ] Severity Indicators section
- [ ] Containment Steps (numbered)
- [ ] Investigation Steps (numbered)
- [ ] Notification Requirements (regulatory frameworks listed)
- [ ] Recovery Steps (numbered)
- [ ] (Optional) Communications template
- [ ] (Optional) Lessons-learned prompts

## Testing

- [ ] I've added the playbook to my local `playbooks/` directory and confirmed it ingests cleanly via `POST /api/ingest`
- [ ] I've tested at least 3 representative incident descriptions against the playbook and confirmed semantic search ranks it appropriately
- [ ] I've not introduced any client-identifying details (company names, IPs, technician names, etc.)

## Anything else

<!-- Context, references, examples of incidents this playbook would cover. -->
