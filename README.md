# AI voice agents at scale: a product case study

Status: shipped and in production. This is a retrospective case study of product work I did at Jinn Live, an AI voice agent and retail intelligence platform. Written from the product seat, not the engineering one: the decisions here are about what to build, for whom, and what to say no to.

Company reference: [jinn.live](https://jinn.live)

## Context

Jinn Live builds AI voice agents that make and receive customer calls for businesses: lead qualification, cold calling, presales data gathering, customer queries, admission enquiries for colleges, course sales funnels and product launch campaigns. Customers spanned education, ecommerce, real estate, automotive and both B2B and B2C enterprises.

The numbers at the point this was written: 15+ clients in pilot or live phase, over 800,000 calls placed and 200,000+ minutes of conversation automated across the customer base, with roughly 150,000 calls per month at peak. The largest single client, an automotive company, ran up to 100,000 calls a month across 12 Indian regional languages.

## The problem

Outbound calling in India is a volume business with a language problem. A commercial vehicle brand wanting to reach dealers and buyers across states needs agents fluent in Marathi, Odia, Telugu and more, and human call centres solve this with headcount, ramp-up time and inconsistent scripts. Inbound is no better: leads that wait hours for a callback go cold, and the business never learns why.

The bet was that a voice agent which speaks the customer's language, calls within minutes and logs every conversation as structured data could beat the human baseline on cost and response time without losing conversions. That bet had to be proven per client, per language, per use case, because a script that qualifies solar leads says nothing about booking property tours in Austin.

## Product decisions I owned

**Building our own translation models for regional languages instead of buying.** Off-the-shelf translation and speech quality for Marathi, Odia and Telugu was not good enough to put in front of customers, and language quality is the product in a voice call. We built custom translation LLMs for these languages. This was the single most contested build-versus-buy call, because it slowed the roadmap in exchange for a moat: 10+ Indian languages deployable for a new client with zero ramp-up time, which no call centre can match.

**A five-step deployment process instead of self-serve onboarding.** Plan and freeze goals, configure the agent persona and telephony, internal dry runs, soft launch to a small user group, then full launch against agreed KPIs. Voice agents fail in embarrassing ways when launched cold, and one bad pilot call to a client's real customer costs more than two weeks of staged rollout. Making the process explicit also forced clients to commit to measurable goals before launch, which is what made the results below auditable rather than anecdotal.

**Extending from calls to in-store retail intelligence.** The same listening and classification stack that powered phone agents was pointed at conversations between retailers and customers in offline shops: transcribe, find missed cross-sell and upsell moments, and feed that back as coaching material for sales teams. This turned a calling product into a conversation intelligence product, and it came directly from watching what clients did with call transcripts.

## Results

Across the customer base, the average conversion lift attributable to the agents was 38%.

Client-level outcomes, published with each client anonymised by sector:

**Commercial vehicle provider (automotive).** 170,000+ cold calls completed with zero human agents, 752+ hours of talk time automated, cost per lead reduced by 76%, and 10+ regional languages deployed with no ramp-up period.

**Solar installation provider (energy).** 22% lead qualification rate, lead response time cut by 85%, cost per lead down 75%, and CRM updates automated end to end so no call outcome was logged by hand.

**US real estate brokerage (Austin, Texas).** Property tour bookings tripled, average lead response time fell under 4 minutes, weekend conversion rates rose 61%, and 38% of closed deals had the AI agent as the first point of contact. The agent also recovered value from dead inventory: a 1.26% qualification rate on leads aged 90+ days that no human team was going to call back.

## What I would do differently

**Fewer sectors, sooner.** Fifteen-plus clients across six or more sectors meant every new client taught us something, but it also meant script libraries, evaluation sets and language coverage fragmented. Concentrating on two sectors until the playbook was boringly repeatable would have compounded faster.

**Instrument the "why" behind failed calls from day one.** We knew conversion and cost per lead early; we understood drop-off reasons (wrong number, wrong language guess, mistrust of AI callers) much later, from manual transcript reading. A failure taxonomy is cheap to build at the start and expensive to backfill.

## Docs

See [/docs](./docs) for the architecture and decision log: pipeline design, the build-versus-buy analysis for regional language models, and the deployment playbook.
