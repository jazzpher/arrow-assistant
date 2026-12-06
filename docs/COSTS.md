# Will this cost me money?

**This tracker does not enforce a dollar spending cap.** Gemini/Groq account billing must
be checked in the provider dashboard before use, including the project linked to an existing
key. The app cannot determine that billing state from the key. Keep billing disabled and
use free accounts only. OpenRouter models not ending in `:free` are blocked before sending.
No payment or billing changes are made by Arrow.

What each provider actually does (checked against their docs on 2026-10-11; providers change
their terms, so re-check the linked pages):

- **Gemini (Google AI Studio key).** New accounts begin on the **Free tier**, but a key on an existing project inherits
  that project's billing state; a new key alone does not prove free access. Google's billing page
  lists the Free tier with "N/A" spend cap and says paid tiers start only when you "link a
  billing account and Prepay"; you can "unlink a project from its billing account to return to
  the free tier". On the free tier, going over the limits gives **HTTP 429
  `RESOURCE_EXHAUSTED`** (requests per day reset at midnight Pacific time), not a bill.
  Charges only happen on a project with billing enabled. Check the *Plan* column on
  [aistudio.google.com/api-keys](https://aistudio.google.com/api-keys): if it says *Paid*, that
  key can cost money. (Trade-off: Google notes free-tier prompts may be used to improve its
  products; paid-tier ones are not.) Sources: [Billing](https://ai.google.dev/gemini-api/docs/billing),
  [Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) (your live per-model limits:
  [aistudio.google.com/rate-limit](https://aistudio.google.com/rate-limit)).
- **Groq (speech-to-text).** The Free plan is rate-limited (HTTP 429 when you go over). You are
  only billed after you upgrade to the Developer plan and add a payment method.
  Sources: [Rate limits](https://console.groq.com/docs/rate-limits),
  [Billing FAQs](https://console.groq.com/docs/billing-faqs).
- **OpenRouter.** Models whose id ends in `:free` (the default,
  `google/gemma-4-31b-it:free`) don't spend credits; they have per-day request caps and return
  429 when you hit them. Paid models spend prepaid credits you bought; with no credits they fail
  (HTTP 402) instead of charging a card (unless you turned on auto top-up). Source:
  [Limits](https://openrouter.ai/docs/api-reference/limits).
- **NVIDIA Build.** Hosted endpoints on build.nvidia.com are free for prototyping and
  rate-limited (about 40 requests/minute for most models, per their FAQ), with no per-token
  billing. Source: [build.nvidia.com](https://build.nvidia.com) FAQ.
- **edge-tts** and the local fallbacks need no key at all.

## The usage guard

Arrow counts its own API calls per provider and model, per day (your PC's local date), in
`%APPDATA%\Arrow\usage.json`: requests, prompt/answer tokens (from the provider's usage data),
HTTP 429s, and seconds of audio sent to Groq. Tray icon → **Usage today...** shows the numbers.

- At **80%** and again at **100%** of a provider's daily *warn* budget you get one tray
  notification and one short spoken line ("Heads up: malapit na sa daily limit ang Gemini").
  Each fires once per day.
- When a provider answers **429 / `RESOURCE_EXHAUSTED`** you get one "free-tier quota reached
  for <provider>, resets later" notice per day. A **402** (payment required) gets its own notice.
- At startup, with an OpenRouter key, Arrow asks `GET https://openrouter.ai/api/v1/key` and
  warns if the key spent credits today, if the model isn't a `:free` one, or if the account has
  bought credits. If the check fails, it warns that account status is unknown; it never certifies billing safety.
- Optional **request limits** reserve attempts atomically before the network call, including
  concurrent app instances. An unreadable/corrupt counter stops calls until reviewed.
  **Token limits are next-call thresholds**, not hard token caps: a single request can overshoot.
  Unknown token usage (interrupted streams or missing metadata) blocks subsequent calls when
  a token threshold is enabled. It is shown as unknown, not zero. These are not dollar caps. In agent
  mode the planner just moves on to the next provider (gemini → nvidia → openrouter).

The budgets are **Arrow's own conservative defaults, not the providers' limits.** Free-tier
numbers change often, so look up your real limits (links above) and set your own. (In this
repo's CI in October 2026, a free AI Studio key on `gemini-3.8-flash` hit runs of 429s after
about 20 requests within an hour; they cleared a few minutes later. Short-window limits like
that show up as the once-a-day "quota reached" notice, not as a budget warning.)

| Variable | Default | Meaning |
| --- | --- | --- |
| `ARROW_DAILY_REQUEST_WARN` | gemini 50, openrouter 40, nvidia 300, groq 500 | requests/day before the 80%/100% warnings |
| `ARROW_DAILY_TOKEN_WARN` | 1,000,000 (LLMs; Groq off) | tokens/day before the warnings |
| `ARROW_DAILY_REQUEST_LIMIT` | off | hard stop, requests/day |
| `ARROW_DAILY_TOKEN_LIMIT` | off | next-call token threshold (may overshoot) |
| `ARROW_USAGE_ALERTS` | 1 | `0` keeps counting but shows/says nothing |

Add `_GEMINI`, `_OPENROUTER`, `_NVIDIA` or `_GROQ` to any of them for one provider, e.g.
`ARROW_DAILY_REQUEST_WARN_GEMINI=200`. `0`/`off` turns that budget off. Arrow's day starts at
local midnight, while Gemini's daily quota resets at midnight Pacific, so the two counters
won't line up exactly.

See also `.env.example` for the same settings with comments.
