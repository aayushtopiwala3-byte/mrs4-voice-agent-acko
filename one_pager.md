# One-pager: latency, cost, business case

Status at 11:50 IST, 23 Dec 2026. Anything we have not measured says TO MEASURE.

## Latency per turn

Source: Bolna execution logs of 2 web calls (runs 8 and 9 in test_log.md), 13 agent turns in total. Small sample; to be extended as more calls are made.

| Hop | Median | Worst | Samples |
|---|---|---|---|
| LLM first reply (Gemma 4 26B) | 78 ms | 98 ms | 8 |
| TTS first audio (ElevenLabs Turbo v2.5) | 95 ms | 188 ms | 14 |
| Turn without a tool: transcript ready to first audio | 0.25 s | 0.26 s | 5 |
| Sandbox API reply per tool call | 0.52 s | 0.67 s | 4 |
| Bolna delay from tool chosen to API call fired | 3.35 s | 3.42 s | 4 |
| Turn with a tool: filler line starts after | 0.2 s | 0.2 s | 4 |
| Turn with a tool: transcript ready to the real answer | 4.6 s | 4.6 s | 3 |

How to read it: without a tool the agent answers in about a quarter of a second after the transcript is ready. With a tool the caller hears the filler line almost at once and the answer about 4.6 s after speaking. Most of that wait is Bolna's own 3 s delay before it fires the API call, not the API (about 0.5 s) or the model (under 0.1 s).

Not in the log: transcriber and endpointing delay (endpointing is set to 200 ms), so the true gap from the caller's last word is a little longer than these numbers.

## Cost per call

| Item | Value | Source |
|---|---|---|
| Cost per minute of this agent | $0.04 | Shown by Bolna on the agent page for this configuration |
| Call length | 68 s and 66 s, average 67 s | The 2 web calls: one status call, one failed-verification call |
| Cost per call | about $0.045 | 67 s x $0.04 per minute. Computed, not read from a bill |
| Length and cost of a new-claim call | TO MEASURE | No new-claim call by voice yet; it will be longer |
| Cost of one human-handled claim call | TO MEASURE | Needs a sourced figure or a clearly marked estimate |

## Business case

Buyer: the head of customer support at the insurer.

What the agent takes over: identity check (policy number and date of birth), status of an existing claim with the next step and pending documents, and first notice of loss with a read-back and a claim number. These are rule-bound and API-backed, so the agent says only what the API returns.

What stays human: injuries, disputes, callers who fail verification twice, lapsed-policy renewal, and anything about amounts or approval. A surveyor decides the amount; the agent never states one.

What happens when the tool is wrong or down: the agent says a fixed failure line, offers a colleague and transfers. It does not retry in silence and does not invent a result.

| Number for the pitch | Value |
|---|---|
| Claim calls per month | TO MEASURE (research, with source) |
| Share of calls the agent can finish without a human | TO MEASURE (from the eval set and a pilot) |
| Monthly saving | TO MEASURE: calls x share finished x (human cost per call - agent cost per call) |
| Payback | TO MEASURE |

## Limits we know about

The human transfer does not work on a Bolna web call: the tool returns "unsupported transfer provider freeswitch". It needs a phone call to prove. Hindi speech and a full new-claim call are untested by voice. Filler lines are English only. Mock API and mock data: not connected to any real insurer system.
