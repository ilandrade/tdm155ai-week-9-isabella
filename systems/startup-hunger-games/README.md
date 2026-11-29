# The Startup Hunger Games

A cast remix in the spirit of the Divine Villa, inspired by *The Hunger Games*. Seven AI companies are tributes in an arena, fighting to win **the next round of capital**: the investors have one round to give out, and only the tributes still standing at the end get it. It's an invented satire, and the companies' figures are from public reporting as of November 2026.

## The tributes

Each company has its own file in `cast/` with its founding date, product, users, revenue, valuation, weak spots, wants and rivalries.

| Tribute | File | In one line |
|---|---|---|
| OpenAI | `cast/01-openai.md` | the famous incumbent, 1B+ weekly users, under pressure |
| Claude | `cast/02-claude.md` | Anthropic's tribute, the new front-runner and everyone's target |
| Replit | `cast/03-replit.md` | the veteran coding platform |
| Lovable | `cast/04-lovable.md` | the fastest-growing vibe-coding tribute |
| OpenEvidence | `cast/05-openevidence.md` | the doctors' AI, playing a different game |
| Bolt | `cast/06-bolt.md` | the small comeback kid |
| Blitzy | `cast/07-blitzy.md` | the enterprise dark horse |

The public dossier in `system.md` gives every tribute (and the audience) the headline numbers for all seven.

## How it plays

- **Six rounds.** Every tribute still standing pitches once a round, with an optional private **CONFESSIONAL** to the camera.
- **Head Gamemaker** (`producers/01-head-gamemaker.md`): after each round, a market shock or a pitch challenge. Cannot knock anyone out.
- **Arena Host** (`producers/02-arena-host.md`): after each of rounds 1–5, nightfall. Each tribute privately tells the investors which rival is the worst bet; the tribute named most loses its term sheet and is out. A tie keeps everyone in. The game counts the votes, not a model.
- **Arena Commentator** (`observers/01-arena-commentator.md`): writes the recap at the end, including who won the round.

With no ties, five nights take seven tributes down to two, who split the round. Ties leave more standing. The engine doesn't allow a vote with fewer than three left, so it can't get below two.

## Sources and caveats

Figures come from press reports and company announcements: Anthropic's Series H announcement, Bloomberg and CNBC (OpenAI, October 2026), TechCrunch and tech.eu (Lovable, Replit), Business Wire and SiliconANGLE (Blitzy), Wikipedia and HLTH (OpenEvidence), and Sacra, Lenny's Newsletter and Fortune (Bolt). Many are estimates or company-reported, not audited. Bolt's latest public figures are from 2025, and Blitzy's revenue isn't public.

## Running it

Pick **The Startup Hunger Games** under **Your systems**. **Rehearse** first (free stand-in lines) to check the flow, then **Run it**. It makes about 60 model calls, more than the starters, so the cost ceiling is $3.00. Stop is always available.
