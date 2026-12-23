# One-pager: latency, cost, business case

Status at 11:45 IST, 23 Dec 2026. Anything we have not measured says TO MEASURE. Nothing here is filled from a template.

## Latency per turn

Source: Bolna Call History, execution log, Latency column. No voice call has been made on this agent yet, so there is nothing to read.

| Hop | Median | Worst | Calls measured |
|---|---|---|---|
| LLM first reply | TO MEASURE | TO MEASURE | 0 |
| TTS first audio | TO MEASURE | TO MEASURE | 0 |
| LLM request to audio ready | TO MEASURE | TO MEASURE | 0 |
| Sandbox API reply per tool call | TO MEASURE | TO MEASURE | 0 |
| Filler line start to API reply | TO MEASURE | TO MEASURE | 0 |
| Caller stops speaking to agent speaks (by ear or recording) | TO MEASURE | TO MEASURE | 0 |

The execution log does not include transcriber and endpointing delay, so the last row has to be judged from the recording.

## Cost per call

| Item | Value | Source |
|---|---|---|
| Cost per minute of this agent | $0.04 | Shown by Bolna on the agent page for this configuration (voice AI, telephony and platform) |
| Average call length | TO MEASURE | Call History, after the voice tests |
| Cost per call | TO MEASURE: minutes x $0.04 | Computed once call length is known |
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

Tested only in text chat so far. Transfer, Hindi speech, read-out speed and call hangup are unproven on voice. Filler lines are English only. Mock API and mock data: not connected to any real insurer system.
