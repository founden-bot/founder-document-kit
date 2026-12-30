# Automated Form/CRM-to-Signed-PDF Workflow Spec

> **Customize your merge-variable spec locally and start DocsAutomator (free tier + built-in e-signing) or Fillout ($0 Free Forever):** https://startupperks.co/tools/document-workflow?task=automated-pdf-intake&utm_source=github&utm_medium=doc-kit&utm_campaign=founder-doc-workflow

## Standard Template Merge Variables
```
{{company_legal_name}}
{{client_legal_name}}
{{client_signer_name}}
{{client_signer_email}}
{{effective_date}}
{{contract_amount_usd}}
{{billing_terms}}
{{scope_summary}}
```

## Rollout Checklist
- [ ] Standardize every `{{merge_tag}}` in your Google Doc or form template.
- [ ] Enforce required field validation at form intake so blank fields never produce malformed PDFs.
- [ ] Run one end-to-end test record and verify page breaks, currency formatting, and signature field placement.
- [ ] Archive every executed PDF back to your CRM record or client Drive folder automatically.
