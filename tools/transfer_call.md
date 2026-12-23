# Transfer Call (Bolna built-in tool)

The human handoff for this agent. Configured in Bolna under Tools, Transfer Call.

| Field | Value as saved in Bolna |
|---|---|
| Destination | Human team number (a phone number, not published in this repo) |
| Pre-tool message, English | I am connecting you to a colleague right now. Please stay on the line. |
| Pre-tool message, Hindi | मैं आपको अभी हमारे सहयोगी से जोड़ रही हूँ। कृपया लाइन पर बने रहें। |
| Pre-call webhook | Off |

## Transfer rule (the tool description, as saved)

Transfer the call to a human colleague at once when: anyone is hurt or injured; the caller disputes a past decision or says a claim was rejected unfairly; verification has failed twice; the caller asks for a human; a tool failed and the caller agreed to speak to a colleague; or the caller needs something about their insurance that the other tools cannot do, such as renewal. Do not ask more questions first.

## Where each trigger comes from

| Trigger | Source |
|---|---|
| Injury, dispute, two failed checks | Problem statement rule 8: "Transfer to a human for an injury, a dispute, or two failed checks." |
| Tool failed and the caller said yes | Test plan row 16: "Says the failure line. Offers a human." |
| Caller asks for a human; out-of-scope insurance needs such as renewal | Our design choice: the agent has no tool for these, so it hands over instead of guessing |

## Status

Not yet proven on a voice call. In Bolna text chat the agent said it would transfer but no call leg exists there. See test_log.md.
