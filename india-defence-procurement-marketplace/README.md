# India Defence Procurement — Plugin Marketplace

This repository is a **Cowork / Claude Code plugin marketplace** hosting one
plugin: `india-defence-procurement`, a reference tool for navigating India's
defence procurement framework (GFR 2017, DAP 2020, DFPDS-2026, DPM 2025, and
GeM), built from official public documents.

**Disclaimer**: this is an independent, unofficial reference tool built by
Manas Verma from publicly available government documents. It is **not**
endorsed by, affiliated with, or published by the Ministry of Defence, DDP,
GeM, or any Government of India body. Every answer it gives is designed to
cite its source and remind you to verify against the current official text
or your Acquisition Wing/IFA before acting on it for a real case — treat it
as a fast starting point, not a substitute for official channels.

## Install

You need [Claude Code](https://claude.com/product/claude-code) or
[Cowork](https://claude.com/cowork) (the plugin works the same way in both).

**In Cowork (desktop app)**:
1. Open **Customize** in the sidebar → **Plugins**
2. Select **Add marketplace** and enter: `verma-manas/india-defence-procurement-marketplace`
   *(replace with your actual GitHub username/repo once published — see note below)*
3. Find `india-defence-procurement` in the list and click **Install**

**In Claude Code (CLI)**:
```
/plugin marketplace add <your-username>/india-defence-procurement-marketplace
/plugin install india-defence-procurement@india-defence-procurement-marketplace
```

Once installed, just ask naturally — e.g. "What category should a fighter
jet upgrade fall under?", "Who needs to approve a ₹150 crore capital case
for the Navy?", "What's the exact GFR rule on post-tender negotiation?" — and
the relevant skill activates automatically.

## Updating

When this repo is updated with new source documents or corrections, users
who already installed the plugin get the update by clicking **Update** on
the marketplace in Customize → Plugins (or running `/plugin marketplace
update` in Claude Code). No need to reinstall from scratch.

## What's inside

See [`plugins/india-defence-procurement/README.md`](./plugins/india-defence-procurement/README.md)
for the full breakdown of the seven skills and thirteen bundled primary-source
PDFs (GFR 2017, DAP 2020, draft DAP 2026 + Handbook, DFPDS-2026, DPM 2025
Volumes I & II, and six GeM operational documents).

## Contributing / suggesting a document

Found an official document that should be added (a newer GFR revision, the
finalised DAP 2026 once it's out, an updated DFPDS schedule)? Open an issue
or a pull request adding the PDF to the relevant skill's `sources/` folder —
each skill's SKILL.md already instructs Claude to treat a bundled PDF as
authoritative over the curated notes, so no other changes are usually
needed.

## License / attribution

The bundled primary-source documents (GFR 2017, DAP 2020, DFPDS-2026, DPM
2025, GeM manuals and OMs) are official Government of India publications,
included here for reference/informational purposes. The curated skill
content (the `references/*.md` files and skill instructions) was written by
Manas Verma with Claude's assistance, extracted from those primary sources.
