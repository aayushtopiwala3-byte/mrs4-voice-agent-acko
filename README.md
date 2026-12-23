# Acko motor claim voice agent

MRS 4 AI build, Mesa School of Business, 23 Dec 2026. Built on Bolna by Aayush Topiwala (PG27).
Mock case study with a mock API and mock data. Not affiliated with or endorsed by Acko.

## Use case and problem

A policy holder who has just had an accident, a theft or flood damage calls the claim line, often stressed, in English or Hindi.
The agent verifies the holder with policy number and date of birth, then registers a new claim or reads the status of an existing claim.
It hands the call to a human for an injury, a dispute, two failed checks, a tool failure or anything its tools cannot do.

## How to test

| What | Value |
|---|---|
| Bolna agent ID | `98de19bb-3707-4456-9ea3-8561c7d9038f` |
| Call link | TO ADD: Bolna web-call link, not created yet |
| Test records and expected results | [eval_set.md](eval_set.md) |
| Results so far | [test_log.md](test_log.md) |

## Setup in 5 steps

| Step | Do |
|---|---|
| 1 | In Bolna Agent Studio create an agent. Paste the welcome message and system prompt from [prompt.md](prompt.md). |
| 2 | Tools, Write manually: paste each JSON from [tools/](tools). Replace `PASTE_CLASS_KEY_HERE` with the class API key. |
| 3 | Tools, Transfer Call: fill it from [tools/transfer_call.md](tools/transfer_call.md) with the human team number. |
| 4 | Apply [settings.md](settings.md): English default plus Hindi, voice and speed, hangup prompt. |
| 5 | Save. Test in Chat with agent, then Web Call, using [eval_set.md](eval_set.md). |

## Components map

For this problem statement only. The dotted line is the human handoff.

```mermaid
flowchart LR
T["TRIGGER<br/>Inbound call to the claim line<br/>Bolna web call or phone"] --> I["INPUT<br/>Caller speech in English or Hindi<br/>Speech to text: Deepgram nova-3"]
I --> C["CONTEXT<br/>System prompt with the 8 must-do rules<br/>Today is 23 Dec 2026<br/>Verified policy and its open claims"]
C --> P["PROCESSING<br/>Mesa sandbox API<br/>verify_policy: GET policies<br/>get_claim_status: GET claims<br/>file_claim: POST claims"]
P --> A["AI<br/>LLM: Gemma 4 26B on Bolna<br/>Picks the tool, reads back, waits for a clear yes<br/>Says only what the API returned"]
A --> O["OUTPUT<br/>Text to speech: ElevenLabs Turbo v2.5<br/>Claim ID one character at a time and next step<br/>or status and pending documents<br/>then goodbye and hangup"]
A -. "injury, dispute, 2 failed checks,<br/>tool failure, out of scope" .-> H(["HUMAN HANDOFF<br/>Bolna Transfer Call<br/>to the human team number"])
```

## Files

| File | What it holds |
|---|---|
| [prompt.md](prompt.md) | Welcome message and system prompt, as saved in Bolna |
| [tools/verify_policy.json](tools/verify_policy.json) | Custom function 1 |
| [tools/get_claim_status.json](tools/get_claim_status.json) | Custom function 2 |
| [tools/file_claim.json](tools/file_claim.json) | Custom function 3 |
| [tools/transfer_call.md](tools/transfer_call.md) | Transfer rule and pre-tool message |
| [settings.md](settings.md) | LLM, voice, transcriber, latency and hangup settings, with reasons |
| [eval_set.md](eval_set.md) | 15 test cases with expected behaviour and tool calls |
| [test_log.md](test_log.md) | Every run so far, pass or fail, and what is not run |
| [one_pager.md](one_pager.md) | Latency, cost per call, business case |

## Known limits

| Limit | Detail |
|---|---|
| Voice is untested | All tests so far are in text chat. Transfer, Hindi speech, read-out speed and hangup are unproven. |
| Transfer in chat | In text chat the agent cannot transfer; it said so once and went quiet once. |
| English-only filler lines | The lines spoken while a tool runs are English even on a Hindi call. |
| Date is fixed in the prompt | The prompt says today is 23 Dec 2026, to match the sandbox. It must change for any other day. |
| LLM not tuned | Default model with temperature 1. No comparison with other models yet. |
| No action outside the call | The domain pack has no notify endpoint, so the agent sends no SMS, email or message. |
| Mock only | Mock API and seed records. No real customer data and no link to a real insurer system. |

## Status at 13:25 IST, 23 Dec 2026 (this section is the current one)

Prompt v5 is live in Bolna and prompt.md is a copy of it. Settings in Bolna match the last table in settings.md.

Tested by voice: 21 executions, 21 min 5 s of talk time. 8 of 15 eval cases seen passing, 5 partly seen, 2 not run (E-H5 and E-A5). Every run is in test_log.md.

Transfer to a human works on a real phone call and was confirmed by the second phone ringing. It cannot work on a Bolna web call, where the platform refuses it.

Any line higher up in this README that says voice is untested, or that temperature is 1, is out of date.

Known gaps: one caller turn got no reply in run 15 and the cause is not found. E-A5 (tool failure) was never forced. The mid-call delay before Bolna fires an API call, about 3.3 s, is covered by a filler line and not removed.

Correction at 13:45: the 21 executions above include 7 zero-second attempts. Connected voice calls: 14, with 21 min 5 s of talk time. Bolna's billed total is not quoted anywhere because it changed for the same calls (see one_pager.md, section 3).

## Final status at 14:20 IST (this replaces the counts above)

21 connected voice calls, 31 min 58 s of talk time, plus 7 text-chat runs. Eval set of 15 cases: 12 pass, 2 partial (E-M5, E-A1), 1 not run (E-A5). Every run and its evidence is in test_log.md, and the measured numbers are in one_pager.md.
