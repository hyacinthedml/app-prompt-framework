I am building a web application called [APP NAME].
The core problem it solves: [One or two sentences. What pain exists in the market right now, and why do current solutions fail to address it?]
The core insight / edge: [What does this app understand that others don't? What's the gap it exploits?]
What it needs to do:
[Describe the primary functions. Be specific about inputs, outputs, and the logic connecting them. For each major feature, explain what it does, what data it needs, and what the user sees or receives as a result.]
The user experience and interface:
[Describe the feeling and aesthetic. Not just colors — the energy of the product. How should someone feel using it? What does the layout prioritize?]
Tech stack:
[Frontend, backend, database, hosting, APIs, and any AI layers. If unknown, state what constraints exist — budget, solo builder, no-code preference, etc.]
Build approach:
[How will this be built? Solo or team? Staged builds or full build? What's the MVP and what comes after?]
Constraints:
[This is non-negotiable. State clearly:

Budget limit (build cost + monthly running cost)
Time limit (when does this need to work by)
Skill level (complete beginner, some coding experience, etc.)
Tooling limits (what you have access to, what you don't)
Data/API limits (what sources are accessible, what's too expensive)
Scope limits (what this app is NOT trying to do)
Platform limits (mobile only, web only, desktop, etc.)]

The end goal:
[One paragraph. Not features — outcome. What does success look like for the person using this? What does it give them that they don't currently have?]




example

I am building a web application called Alpha Radar — a memecoin trend intelligence tool designed to scan cultural signals across the internet and identify tokenizable trends before the market acts on them.
The core problem it solves: most memecoin traders react to trends after tokens already exist. Alpha Radar detects the gap between a trend going viral and the first token launching on pump.fun — that 2–4 hour window is where the alpha lives.
What it needs to do:
Continuously scan multiple data sources including Twitter/X, Reddit, Google Trends, TikTok hashtags, Telegram public channels, news wires, and Crypto Twitter KOL (Key Opinion Leader) mentions. It should detect trending topics, memes, geopolitical events, sports events, celebrity drama, financial narratives, and anything with cultural momentum that could be tokenized as a memecoin on Solana.
For every trend detected, it should output: the trend name, a suggested ticker symbol, a Trend Velocity Score measuring how fast it's accelerating per hour, a Tokenizability Score rating how cleanly it maps to a memecoin, an estimated lifespan, a risk level, and an AI-generated analysis explaining why it has memecoin potential.
It should cross-reference every trend against existing and dead tokens on pump.fun using Helius API — flagging whether a trend is untokenized (opportunity), already live (late), or previously tokenized and dead (possible revival play).
It should have an Upcoming Events Calendar that tracks scheduled events like UFC cards, elections, Fed rate decisions, sports finals, major concerts and film releases — with AI scoring each event's memecoin potential and countdown timers so users can position early before the normie wave arrives.
It should send real-time alerts via Telegram when a breakout is detected across multiple sources simultaneously with no active token found — the alert should include trend name, velocity, sources detected on, and suggested ticker.
It should have an AI Alpha Brief — a synthesized summary updated every 30 minutes explaining the top plays, what to watch, and time-sensitive windows.
The UI should feel like a war room terminal — dark, data-dense, fast. Not a clean SaaS dashboard. Think Bloomberg Terminal meets crypto alpha tool. Three-panel layout: signal sources and filters on the left, main trend feed in the center, AI brief and events calendar on the right. Live ticker bar at the bottom. Every trend card shows all scores, platform sources, tokenization status, and AI reasoning.
Tech stack: React frontend, Python backend, Supabase database, Vercel for frontend hosting, Railway for backend hosting, Claude API for AI analysis and scoring, Helius API for Solana on-chain data, pytrends for Google Trends, Reddit API for social signals.
Build approach: Solo vibe coded by one person using Claude as the primary coding assistant. Must be built in stages — each stage independently functional before moving to the next. Starting with the UI shell, then layering in real data sources one at a time, then the AI brain, then pump.fun cross-reference, then events calendar, then Telegram alerts.
The end goal: A tool that gives a solo memecoin trader a genuine information edge — spotting cultural moments 2–4 hours before they become tokens, with AI explaining exactly why each trend has potential and how long the window lasts
