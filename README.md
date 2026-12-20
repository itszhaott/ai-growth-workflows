# AI growth workflows

Growth workflows I build with n8n and Claude. Each folder is one workflow: the problem it solves, how it runs, and what it shows. All data is mock data.

## Brisa dealer funnel (coming soon)

Concept build for Brisa, a made-up e-bike brand based on my growth work at Evobike. Mock data only.

**Problem:** e-bike brands find new dealers through walk-ins, referrals and expos. That doesn't scale, and most shop owners don't read email.

**How it works:**
1. Google and Meta ads send shop owners to a dealer landing page.
2. Apply opens WhatsApp, tagged with the ad source.
3. A WhatsApp bot asks 8 qualifying questions: business type, decision maker, location, what they sell, current brands, floor space, first-order budget and timing.
4. Claude scores the answers. Unsure cases go to a person.
5. Qualified dealers go to a sales rep with a summary, and HubSpot tracks each stage.
6. Follow-ups go out when a lead goes quiet.
7. A dashboard shows every stage by ad source.

Workflow export, prompts, diagram and a 2-minute demo: coming soon.
