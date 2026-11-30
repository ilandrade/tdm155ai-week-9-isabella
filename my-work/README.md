# My week 9 work: The Startup Hunger Games

Week 9 (2026-11-04) was agents, systems, and orchestration: design the conditions for agents to interact, run them, and see what happens. I made my own cast system, ran it, and changed one of the starters.

A page version of this write-up, with the vote table and timeline, is at https://ilandrade.github.io/tdm155ai-week-9-isabella/.

## The system

[`systems/startup-hunger-games/`](../systems/startup-hunger-games/README.md) is a cast remix in the spirit of the class's Divine Villa, inspired by *The Hunger Games*. Seven AI companies are tributes in an arena, fighting for the next round of capital: OpenAI, Claude, Replit, Lovable, OpenEvidence, Bolt, and Blitzy.

- **Cast** (`cast/`): one file per company, with its founding date, product, users, revenue, valuation, weak spots, wants and rivalries, from public reporting as of November 2026 (sources in the system's README).
- **Producers** (`producers/`): the Head Gamemaker throws a market shock or pitch challenge after each round. The Arena Host calls nightfall, a private back-channel vote where each tribute names the rival it thinks is the worst bet. The game counts the votes in code, and the tribute named most is out.
- **Observer** (`observers/`): the Arena Commentator writes a recap at the end.
- **Rules** (`system.md`): six rounds, private confessionals, a public dossier everyone sees, and a $3.00 cost ceiling.

## The run

[`run-20261104/transcript.md`](run-20261104/transcript.md) is the full run from class, made readable from the raw log ([`20261104-194051-5a6.jsonl`](run-20261104/20261104-194051-5a6.jsonl)).

- **Night 1:** Bolt out (4 of 7 votes).
- **Night 2:** Lovable out (2 of 6).
- **Night 3:** Blitzy out (2 of 5).
- **Night 4:** OpenAI out (3 of 4).
- **Night 5:** Claude out (2 of 3).

Replit and OpenEvidence were the last two standing. In round 6, Replit was pitching OpenEvidence to split the round when I pressed Stop. By then it had made 62 model calls and spent $0.81.

What happened is the interesting part. The biggest players (OpenAI, then Claude, the front-runner) got voted out because everyone saw them as the biggest threat, and the two companies playing a different game survived: Replit, the steady platform, and OpenEvidence, the doctors' AI. The private votes cite the dossier's dated figures to justify each pick.

## A change to a starter

In `systems/00-favorite-color/`, I changed the secret answer from purple to turquoise (in `system.md`, its README, and the test in `nextjs/tests/starters.test.mjs`).

## Run it

Start the app (see below), open `/systems`, and pick **The Startup Hunger Games** under **Your systems**. **Rehearse** is free, and **Run it** needs an `OPENROUTER_API_KEY` in `.env`.
