Life Event Mode — Contextual Banking Concept 🏡👶

An unofficial product concept exploring contextual banking triggered by major life events, built as an interactive prototype in the visual style of N26.

🔗 Live prototype: https://kvk-agile.github.io/n26-life-event-mode/ 📄 Full PRD (all 7 sections): View the PRD

⚠️ Note: This is an independent concept exploration built for my own product-thinking practice and portfolio. It is not affiliated with, endorsed by, or built using any internal N26 materials — it's a design/PRD exercise using N26's public app as visual inspiration.

The idea

Most banking apps treat every user the same, regardless of what's happening in their life. But a few major life events — moving to a new city, having a baby — create predictable, high-stakes financial moments where a bank could actually help rather than stay passive.

Life Event Mode is a concept for contextual banking: when a user signals a life event, the app shifts to show relevant tools, savings prompts, and guidance for that moment — instead of the same generic dashboard for everyone.

v1 scope (intentionally narrow): two life events only — Moving to a New City and Pregnancy — to prove the pattern before expanding it.

What this prototype does

This is a fully interactive, working simulation — not just a click-through mockup. Everything runs in the browser using simulated data, so you can actually use the feature end to end:

Create a real Life Event Space — choose Moving or Pregnancy, see event-specific guidance content update live, set monthly amount, duration, debit timing, and a target — with real validation (the app blocks you if your monthly plan mathematically can't reach your target in time, exactly as specified in the PRD)
Watch salary-triggered debits actually happen — trigger a simulated debit cycle and see the Space balance, progress bar, and day counter update in real time, with a genuine push notification generated for it
Hit the Main-account fallback flow — debits sometimes simulate a "salary not yet detected" scenario, surfacing the exact consent prompt from the PRD before offering to debit your Main account instead
Trigger spend alerts — simulate a ≥€100 transaction from a Space and see a real-time alert notification appear, with merchant and category detail
Delete a Space — with the confirmation prompt and balance-sweep-back-to-Main behavior specified in the PRD
Product thinking behind it

This started as a full PRD exercise, not just a UI mockup. I worked through:

Business goal: drive deposit growth by giving users a reason to actively fund a Space (target: 25% deposit increase within 2 quarters for users who activate a life event)
User goal: reach a meaningful savings milestone within 60 days without their main balance suffering
Non-goals: deliberately scoped out cross-Space fund movement, tax calculations, and loan integrations for v1 — keeping the first release narrow and shippable rather than trying to solve everything at once
Prioritization: P0/P1/P2 requirements were locked deliberately — for example, spend alerts and the Main-account fallback flow are P1 (should have), while Space deletion is P2 (nice to have)
Metrics with honest caveats: each success metric in the PRD is paired with a note on its own limitations — e.g. the Business Goal metric is an observational comparison, not a randomized test, so some of the measured lift could be self-selection rather than the feature itself

The full PRD — problem statement, goals, non-goals, user stories, requirements, success metrics, and open questions — is published as its own page, linked from the live prototype.

How it's built
Single-page HTML app, no framework, no build step, no backend — all state (balances, notifications, Space progress) lives in-browser and resets on refresh
Built entirely through conversational prompting with Claude — I don't have a traditional engineering background; this was AI-assisted product prototyping from PRD to functioning simulation
Hosted on GitHub Pages, deployed directly from this repo
About me

I'm a Senior Agile Coach (13 years, fintech/banking/telecom/e-commerce) based in Berlin. Exercises like this one are part of how I explore product thinking and AI-assisted building — not a shift away from coaching, but an extension of it: understanding what teams build helps me coach them better.

🌐 Agile Coaching Portfolio
💼 LinkedIn
