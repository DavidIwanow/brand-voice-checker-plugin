# Brand Voice Checker for Claude

Check marketing copy and web pages against your brand voice guide and 17 advertising-claims
rules without leaving Claude, run site content audits, and rewrite or draft copy in your brand's
voice. This plugin connects Claude to your [Brand Voice](https://brandvoice.thelostagency.com)
account and adds a skill that tells Claude when to use the checks and what they cost.

## Getting it

Add Brand Voice Checker from the Claude plugin directory. The first time Claude uses a Brand
Voice tool, it asks you to sign in to your Brand Voice account.

## What it includes

- **Connector:** the remote MCP server at `https://brandvoice.thelostagency.com/mcp`. You sign
  in with your own Brand Voice account the first time Claude uses it.
- **Skill:** `brand-voice-checker` — read the brand's approved claims and house rules before
  writing, run the free quick scan, ask before any tool that spends credits, and offer the full
  compliance check before copy is published, and the evidence check for factual claims.

## Tools and costs

| Tool | Cost |
| --- | --- |
| `quick_scan`, `explain_rules`, `get_balance`, `list_register`, `get_brand`, `list_audits`, `get_audit_report` | Free |
| `check_url_status`, `get_page_content`, `add_to_next_audit`, `detect_site`, `get_guide`, `get_inbox`, `compare_audits`, `add_never_say`, `plan_site_audit`, `plan_full_checks`, `scan_page`, `track_page` | Free (daily limit per account) |
| `check_compliance`, `check_brand_voice`, `check_and_track`, `check_evidence` | 1 credit |
| `rewrite_copy`, `draft_copy` | 1 credit per 2,000 characters |
| `start_site_audit` | 1 credit per 25 pages (pages not read are refunded) |
| `start_full_checks` | 1 credit per page |

Credits are bought on the Brand Voice website; the plugin cannot buy anything. `add_never_say` adds
banned phrases to your claims register (paid accounts); it cannot approve or remove anything.
`start_site_audit` and `start_full_checks` are priced first by their plan tools and take the agreed
price as `max_credits`: anything costing more is refused without a charge.
`check_evidence` checks the claims in copy against the brand's own content library documents and
approved claims; nothing is charged when it holds no evidence that mentions the copy.
The paid checks take `save_report` to also save the result as a report page you can share (no
extra cost); nothing is saved unless you ask.

The free page, site, guide and inbox tools need a verified account and have a daily allowance
per account (live page reads and site detection: 20 a day, 100 after buying credits). The
limits, including the quick scan's from Claude (50 a day, 300 after buying credits), are listed
in the [guide](https://brandvoice.thelostagency.com/guide-claude-connector.html#daily-limits).

## What it sends and stores

The plugin runs no code on your machine. When a tool is used, Claude sends the copy and the
options you chose (brand domain, markets, language) to Brand Voice. That copy is processed and
returned, not kept. `get_page_content` and `detect_site` read public web pages from Brand
Voice's server when asked (nothing stored). Brand Voice keeps a record of each connection (app
name and dates) and a usage record of each paid check. Details:
[privacy policy](https://brandvoice.thelostagency.com/privacy.html), section 6.

## Requirements

- A Brand Voice account with a verified email address.
- Credits for the paid tools.
- A voice guide for each brand you want scored, created on the Brand Voice website.

## Help

Guide: <https://brandvoice.thelostagency.com/guide-claude-connector.html> ·
Troubleshooting and support: <https://brandvoice.thelostagency.com/guide-claude-connector.html#troubleshooting> · You can disconnect
Claude at any time from your Brand Voice account page.
