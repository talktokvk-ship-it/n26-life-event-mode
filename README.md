# Life Event Mode — Contextual Banking Concept 🏡👶

**An unofficial product concept exploring contextual banking triggered by major life events, mocked up in the visual style of N26.**

🔗 Live prototype: [kvk-n26-life-event-mode-spaces.netlify.app](https://kvk-n26-life-event-mode-spaces.netlify.app/)

> ⚠️ **Note:** This is an independent concept exploration built for my own product-thinking practice and portfolio. It is not affiliated with, endorsed by, or built using any internal N26 materials — it's a design/PRD exercise using N26's public app as visual inspiration.

---

## The idea

Most banking apps treat every user the same, regardless of what's happening in their life. But a few major life events — moving to a new city, having a baby — create predictable, high-stakes financial moments where a bank could actually help rather than stay passive.

Life Event Mode is a concept for **contextual banking**: when a user signals a life event, the app shifts to show relevant tools, savings prompts, and guidance for that moment — instead of the same generic dashboard for everyone.

**v1 scope (intentionally narrow):** two life events only — *Moving to a New City* and *Pregnancy* — to prove the pattern before expanding it.

## What this prototype is

This is an **early-stage clickable mockup** — a tap-through screen flow, not a functioning app. It walks through the intended user journey screen by screen:

- Home screen with a contextual nudge ("Moved to Berlin recently?")
- Life event selection (New City / Pregnancy)
- Space setup — monthly debit amount, duration, target savings goal
- Confirmation screen once the Space is created
- Push notification examples (auto-debit confirmations, spend-threshold alerts)
- Space detail view — progress toward goal, day-count, linked spend alerts, and a first-month expense guide (e.g. Kaution, Rundfunkbeitrag, health insurance gap — relocation costs specific to moving to Germany)

There's no live backend — values and notifications are illustrative, built to communicate the intended experience rather than a working transaction engine. This was one of my earliest AI-assisted builds, so the fidelity is closer to a clickable wireframe than a production-style prototype.

## Product thinking behind it

This started as a full PRD exercise, not just a UI mockup. I worked through:

- **Business goal:** drive deposit growth by giving users a reason to actively fund a Space (target: 25% deposit increase within 2 quarters for users who activate a life event)
- **User goal:** reach a meaningful savings milestone within 60 days without their main balance suffering
- **Non-goals:** deliberately scoped out cross-Space fund movement, tax calculations, and loan integrations for v1 — keeping the first release narrow and shippable rather than trying to solve everything at once
- **Prioritization:** only one feature was locked as P1 for v1 (spend-threshold push notifications) — everything else was sequenced for later phases

## How it's built

- Single-page HTML mockup, no framework, no build step, no backend
- Built entirely through conversational prompting with Claude — I don't have a traditional engineering background; this was AI-assisted UX/product prototyping from PRD to clickable screens

## About me

I'm a Senior Agile Coach (13 years, fintech/banking/telecom/e-commerce) based in Berlin. Exercises like this one are part of how I explore product thinking and AI-assisted building — not a shift away from coaching, but an extension of it: understanding what teams build helps me coach them better.

- 🌐 [Agile Coaching Portfolio](https://kvk-agilecoaching-portfolio.netlify.app/)
- 💼 [LinkedIn](https://linkedin.com/in/agility-kvk)
