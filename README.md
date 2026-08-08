# Murat Can Ümit

Solutions architect and founder, based in Istanbul, relocating to the United Kingdom.

I design, build and operate production AI systems alone: architecture, inference, entitlement, release and on-call. Two products are live or close to it, both mine end to end. Twelve years before that across banking, aviation, telecoms and consulting.

The code for both is private. The reasoning is not, and that is what this page is for.

**[muratcanumit.com](https://muratcanumit.com)** · [LinkedIn](https://www.linkedin.com/in/muratcanumit) · [McVibe Apps](https://www.mcvibeapps.com)

---

## Tactiq, live

AI football match analysis. Pre-match and live tactical reasoning, outcome probabilities and supporting statistics for individual fixtures, for people who want the argument rather than a single number.

One Flutter codebase across iOS, iPadOS, Android and macOS. 32 interface languages. Subscriptions priced per country from World Bank purchasing-power data across 175 countries. 20,000+ users.

Every figure below says what it counts, because a number that does not is a number nobody can check.

| | |
|---|---|
| 176 | Lambda functions in production, across three AWS regions |
| 43 | distinct functions replicated to all three, active-active |
| 41 | DynamoDB tables, of which 36 are Global Tables |
| 5 | tables held outside replication on purpose |
| 80 | scheduled jobs, from every-minute to monthly |
| 65 | CloudWatch alarms, 16 Route 53 health checks |

The rest of the functions are deliberately single-region scheduled and backfill jobs, because running a cron in three regions produces three writers competing over the same state.

### Nothing the model says is trusted on the way out

```mermaid
flowchart TD
    A[Request] --> B{Three fail-closed checks}
    B -- any fails --> R[Refused at the edge]
    B -- all pass --> C[Tier decision, server-side]
    C --> D[Cheaper model, free tier]
    C --> E[Stronger model, paid tiers]
    D --> F[Output checks]
    E --> F
    F --> G{Grounding, schema, language}
    G -- fails --> H[Discarded, never cached]
    G -- passes --> I[Cached, then served]
```

The three checks before a model is reached are app attestation, an HMAC signature over the request, and a signed short-lived token. After generation, names and statistics are injected from verified data rather than read out of the model, because the model biases toward famous clubs and invents plausible entities. A result that fails validation is thrown away rather than patched, since a bad cached result is served to every later reader of that key.

### Decisions I would make again

**Consistency is not a uniform property of a system.** Almost all state is multi-region. Paid entitlement deliberately is not: it lives in a single-region authority with one writer and atomic conditional writes, because multi-region last-writer-wins is fine right up until it silently drops a tier change, and a customer losing paid access is a failure you hear about from an angry message rather than from an alert.

**Entitlement is derived state, not a system of record.** The stores hold the truth about who paid, so losing the authority region is a rebuild rather than a failover: existing access keeps being served from the tables propagation has already written, while new tier changes are refused until the region returns. The mechanism exists. A measured recovery time does not, and I do not claim one.

**Detection is automated, the response is not.** Drift detection runs on calibration error and per-league accuracy, with a minimum sample size on every alarm so a thin window cannot trigger one. A breached hit-rate floor raises an alarm and the rollback is performed from a runbook. An automated response is designed and staged, and its first stage deliberately holds no write authority: a system that can revert itself on a signal it may have measured badly can take itself down on a bad week.

**I switched off two features that worked.** They were among the most used in the product and nobody was complaining, but graded against real outcomes they carried measured negative skill. They were not deleted: they sit behind a flag whose documented state is off, with a deterministic calculation over real data as the default. Revenue fell the month after and retention went up, and the flag remains, so the decision is reversible without a deploy.

**I ignored an alarm, correctly.** A calibration alarm fired off-season on roughly 80 graded events, 10 of them in the high-confidence bucket. Refitting on 10 events teaches a model the shape of a fortnight rather than the shape of the game. Two weeks later, at around 400 events, calibration measured as healthy. Knowing when an evaluation is not yet telling you anything matters as much as knowing what it says.

**The ceiling came before the scaling, and it decided the architecture.** Two hard budget caps sit on the account with alarms attached. They are not forecasts. Setting them first forced the two-tier model routing, the caching rules and the decision about which requests justify a stronger model, and it is the same instinct that kept the learning layer in plain Python rather than a framework: serverless functions need small memory footprints and fast cold starts, and a transparent model correctable per league beats an opaque one that is hard to debug when a single league drifts. Choosing the cheaper, smaller, inspectable option is a habit rather than a compromise. A generative product without a ceiling discovers its unit economics in a billing email.

---

## Naryu, pre-launch

Daily personal guidance from one birth record, across Western astrology, Vedic astrology, numerology, Human Design, BaZi and feng shui.

| | |
|---|---|
| 35 | reading types the reader can request, plus a daily piece |
| 20 | languages, across 24 locales |
| ~3,400 | assertions across backend and client |
| 10 | Lambda functions, 17 function deployments, two AWS regions |
| 12 | DynamoDB tables |

### The model is not allowed to compute the thing that can be checked

```mermaid
flowchart TD
    A[One birth record] --> B[Deterministic engine, Python]
    B --> C[Planetary positions from JPL ephemeris]
    C --> D[Houses, progressions, solar returns, transits]
    C --> E[Dasha periods, BaZi pillars, feng shui grids]
    D --> F[Validated against published reference charts]
    E --> F
    F --> G[Ground truth, fixed]
    G --> H[Generative layer on Amazon Bedrock]
    H --> I{Conforms to the schema}
    I -- no --> J[Discarded, not cached]
    I -- yes --> K[Reading delivered]
```

The generative layer computes nothing at all. It receives a chart that has already been established and interprets it, and it cannot introduce a value the engine did not produce. An interpretation built on a wrong degree is wrong however well it reads.

This is the same decision as Tactiq's server-authoritative grounding, reached twice in two unrelated domains.

### No vector carries a reader

There are no per-user vectors. Any embedding index Naryu builds is over content we wrote, never over a reader's chart, readings, journal or feedback.

A natal chart is a fingerprint. A sun sign, moon, ascendant and a few aspects narrow a person to a birth window minutes wide and a location. An embedding derived from a chart is therefore a pseudonymous identifier, one you cannot read a birth date out of but can use to match two records as the same person. Under GDPR that is personal data rather than anonymous data. And a vector store is the component where selective deletion is hardest.

---

## Before this

Twelve years across banking, aviation, telecoms and consulting, most of it where being wrong at volume is expensive: 38 million customer records at BBVA Garanti Technology, loyalty backends in aviation at Amadeus, telecom platforms at Orion Innovation. I co-founded Tosia Tech and, when funding for its blockchain payments product was withdrawn, ran the change rather than the wind-down. At BlockchainIST Center I led a unit of seven engineers for three and a half years. Most recently Vodafone, on solution design across initiatives spanning more than twenty engineering and business teams, and as one of the technical architects on an internal enterprise AI product.

Full history on [LinkedIn](https://www.linkedin.com/in/muratcanumit). BSc in Information Technologies, Kadir Has University, on a full merit scholarship.

---

## Talking about it

I am glad to walk through either system in detail in an interview or a technical conversation: the architecture, the trade-offs, the parts that went wrong, and what the measurement actually said afterwards. That includes the decisions above and the ones that did not work out, which are usually the more useful half.

Open to conversations about architecture, principal engineering, and teams building AI systems that have to survive contact with real users.

**[muratcanumit.com](https://muratcanumit.com)** · [Full Tactiq technical document](https://muratcanumit.com/en/tactiq-technical/) · [LinkedIn](https://www.linkedin.com/in/muratcanumit)
