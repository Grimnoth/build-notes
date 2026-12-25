# What coding agents decide before line one

There's an ongoing argument that vibe coding fills a codebase with slop. A lot of what people call slop comes from piling new features onto old code without stopping to reshape what's already there. Disciplined refactoring workflows, like Lauren Tan's poteto mode, clean up a ton of that by forcing subtraction and simpler structure.

I kept bumping into a different kind of mess though. Refactoring cleans up code inside an architecture. It can't rescue you when the agent quietly guessed the wrong architecture on line one.

On December 24 I ran a small probe out of curiosity. I gave three coding agents, Claude Opus, OpenAI Codex, and Grok, the same one-line brief for a live collaborative workspace with AI agents, and a second one-line brief for a multiplayer 3D island game. None of the prompts named a framework or a vendor. All three agents reached for Next.js, Supabase, and Vercel on the app, and all three reached for browser Three.js, React Three Fiber, Rapier, and Colyseus on the game. A fourth agent, Gemini, got an earlier version of my app brief without connection targets and picked React, Fastify, and Postgres. I ran each scenario once, so treat it as a rough probe, not a benchmark.

Then I kept the collaborative app's visible features the same and answered twelve plain operating questions two opposite ways. In one version, people edited offline on airplanes for hours while long agent runs enforced hard spend caps mid-run. In the other, a single 45-minute live incident room locked inputs on disconnect and wiped itself when the call closed. Every agent threw out the default stack for both versions, in opposite directions: one needed local device storage, durable workflows, draft branches for AI edits, and live credit leases, while the other needed no permanent SQL database at all.

## The guess that split three ways

Even after I answered all twelve of my initial questions on that 45-minute incident room, the agents still hit a product decision I forgot to mention. What happens if the server restarts forty minutes into a live incident?

- Codex held the room in plain server memory and noted a crash wipes the active incident.
- Claude Opus quietly added a per-room SQLite log inside a Durable Object so the room survives.
- Grok quietly added a temporary Redis Stream just to replay a restart.

Same features on screen. Three different calls on what you're allowed to lose, made in silence because nobody asked.

## Situations beat fake numbers

When engineers try to prevent this, we usually ask founders and builders for hard numbers, like concurrent sockets or p99 milliseconds. Non-engineers don't know those numbers, so they guess vanity targets like a hundred thousand concurrent users and ten milliseconds, and accidentally ask the AI for an overpriced monster.

Real architecture doesn't flip between 400 and 700 users. It flips on everyday situations that any builder already knows about their own idea:

- Is one live screen solo work, a small meeting table, or a packed stadium sharing one room?
- When Wi-Fi drops on an airplane, should the screen freeze, go read-only, or let people keep editing for hours?
- Do jobs finish in ten seconds while you watch, or keep running while your laptop is shut and alert your phone?
- Is this a throwaway sitting wiped on close, or a permanent home across devices?
- When an AI edits shared work, can it overwrite rows in place, or must its changes sit on a draft branch until a human signs off?
- Are all users friendly teammates, or could rival companies, cheaters, or untrusted AI scripts cause real harm?
- Can data sit in one US cloud database, or do country borders, customer servers, installed app binaries, or mid-run spend caps rule that out?

I turned the fourteen situations that came out of that probe into a free, zero-login checker at [Before line one](/before-line-one/). You can tap the five situations that matter most (or leave them on "Not sure yet") and copy a prompt that makes your agent either interview you before writing code or run a read-only audit on an existing repo first. It sits right alongside [the three kinds of decisions my own agents still hand back to me](/how-i-run-ai/questions/).
