# One pager - Asha, voice agent for the Acko motor claim line

Updated 13:25 IST, 23 Dec 2026. Every number below is either measured from my own Bolna calls today or marked as an estimate.

## The problem

A customer who has just had an accident calls the claim line. Today a human agent verifies them, takes four details and reads out a claim number, or looks up a status. It is a short, scripted call, and it still waits in a queue.

## What Asha does

She answers at once in English or Hindi, verifies the caller with policy number and date of birth, then either registers a new claim or reads the status of an existing one. She reads the details back and files only on a clear yes. Anything outside that goes to a human: injury, a dispute, two failed checks, a request for a person, or a failed tool.

Rules decide, the model talks. Verification, claim ownership, the yes before filing and the transfer triggers are written as fixed rules in the prompt and enforced by three API tools plus Transfer Call. The model never supplies a fact: every date, status and ID it says comes from a tool result.

## Proof so far (test_log.md has every run)

| Measure | Value | Basis |
|---|---|---|
| Eval cases passed | 8 of 15 | Seen passing on a call or in chat |
| Partly seen | 5 of 15 | One half of the case seen, the other not run |
| Not run | 2 of 15 | E-H5 and E-A5 |
| Calls made | 21 executions, 21 min 5 s talk time | Bolna Call History |
| Transfer to a human | Works on a phone call, confirmed by the second phone ringing | Run 11 |
| Transfer on a web call | Not possible, Bolna refuses it | Runs 9, 12, 13, 16 |

## Speed

| Step | Measured | Basis |
|---|---|---|
| Reply with no tool | 0.25 s median after the caller stops | 2 execution logs, 11:28 and 11:30 |
| Mesa sandbox API | 0.53 to 0.56 s | 4 tool calls in runs 20 and 21 |
| Turn with a tool, to the real answer | about 4.6 s, with a filler line starting in about 0.2 s | Same 2 logs. About 3.3 s of this is Bolna's own delay before it fires the API call. |
| Wait before she answers | 500 ms endpointing | Setting, not a measurement |

The tool turn is the slow part and I could not remove Bolna's delay. The filler line covers it.

## Cost

| Item | Value | Basis |
|---|---|---|
| Bolna rate | 0.04 USD per minute | Shown on the agent page |
| Actual spend today | 1.01 USD for 21 min 5 s, about 0.048 USD per minute | Bolna Call History, includes pulse rounding |
| Average call | 1 min 30 s, 0.07 USD | Bolna Call History |
| In rupees | about 4 rupees per minute, about 6 rupees per call | Estimate, at 85 rupees per USD |

The business case against a human-handled call is in the pitch deck and is an estimate, not a measurement.

## Three risks

Mishearing an ID. Speech recognition wrote P O L as pol, pole and B O L today. The prompt now accepts these, and two failed checks go to a human.

A silent turn. One caller sentence got no reply in run 15. Temperature is now 0.2 and it has not come back in two calls. That is not proof.

Web calls cannot transfer. Any judge testing a handover on the web call will see the tool fire and fail. It works on a phone call.

## What stays human

Injury, disputes, renewals, surveyor changes, and every claim decision and amount. Asha never promises money.

## Pilot I would run

One city, status calls only, for two weeks. Pass mark: 60 percent of status calls finished without a human, zero wrong-policy disclosures, zero amounts promised. The 60 percent is my target, not a measured number.
