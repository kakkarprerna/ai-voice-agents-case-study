# Architecture and decision log

Owner: Prerna
Scope: product-level view of how the Jinn Live voice agent stack was put together and why. Engineering owned the implementation; this records the decisions a product manager had to make or arbitrate, with the trade-offs as they looked at the time.

## The pipeline, in one paragraph

A call flows through telephony, speech-to-text, an LLM layer (intent handling plus translation for regional languages), text-to-speech, and back to the caller, with every turn logged. Call outcomes are written to the client's CRM (Salesforce, HubSpot, Kylas, HighLevel and custom integrations) so that "the agent qualified this lead" appears in the same system the human sales team already works in. WhatsApp and email follow-ups hang off the same outcome data.

## Decision 1: build translation LLMs for regional languages

**The problem.** Commercially available translation and speech quality for Marathi, Odia and Telugu was below what a paying customer would accept on a live call. In a voice product, language quality is not a feature, it is the product; a mispronounced dealer name or a stilted sentence ends the call.

**Options considered.** (a) Restrict to Hindi and English and grow the language list later. (b) Use the best available third-party models and accept the quality ceiling. (c) Build custom translation models for the languages where the gap was worst.

**Decision and cost.** We built. It delayed other roadmap items and consumed scarce ML capacity. The return was the ability to switch on 10+ Indian languages for a new client with zero ramp-up time, and 12 languages running in production for the largest automotive client. Recruiting, training and retaining human agents in 12 languages is the alternative, and it is slower and more expensive every single time it is repeated.

**What I would examine before repeating it.** The market for Indic language models is improving quickly. This decision was right at the time it was made; it needs re-testing against commercial options every couple of quarters, and the honest version of this log admits the moat has a half-life.

## Decision 2: staged deployment over self-serve

Every client went through the same five stages: plan and freeze measurable goals, set up persona, tone, telephony and integrations, internal dry runs, soft launch to a small slice of real users, then full launch with KPI monitoring.

Two reasons this was a product decision rather than an operations preference. First, a voice agent's failure mode is public: it happens on a live call to the client's own customer, so the cost of skipping the dry run stage is borne by the client's brand. Second, the "plan and freeze" stage forced clients to agree what success meant in numbers before launch. The client results in the README are auditable because the targets predate the calls.

The trade-off accepted: this process caps how fast the client base can grow and rules out a self-serve funnel in the near term. For enterprise clients running tens of thousands of calls a month, that was the right trade.

## Decision 3: point the stack at in-store conversations

Clients kept using call transcripts for a second purpose: coaching their human sales teams. That behaviour, not a strategy document, prompted the retail intelligence line: capture retailer-customer conversations in offline shops, transcribe and classify them, surface missed cross-sell and upsell opportunities, and package the output as training material and store-level insight.

Product-wise this reused the existing listening, transcription and classification stack against a new input source, which kept the marginal build small relative to a new product line. It also changed what the company sells: from automated calls to conversation intelligence wherever selling happens.

## Economics, at the client level

The commercial argument was made in the client's own numbers rather than ours: cost per lead fell 76% for the automotive client and 75% for the solar client, both against their pre-agent baselines. Because the deployment process froze targets before launch, these are before-and-after comparisons the client's finance team could verify, not projections.

The product discipline this imposed: any pipeline change was evaluated on what it did to client-side outcomes, not model quality alone. A better model had to earn its place in conversion or cost per lead, measurably.

## Open items at the time of writing

- A failure taxonomy for unconverted calls (wrong number, language mismatch, AI mistrust, timing), instrumented rather than read from transcripts by hand
- Quarterly re-test of the build-versus-buy position on Indic language models
