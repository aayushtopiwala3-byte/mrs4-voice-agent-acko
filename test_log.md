# Test log

Cases are defined in eval_set.md. A case is marked PASS only if we saw the whole expected behaviour. PARTIAL means part of it was seen and the rest is still open.

## Summary at 11:50 IST, 23 Dec 2026

| Result | Count | Cases |
|---|---|---|
| PASS | 3 | E-H1 (chat), E-H2 (chat and voice), E-A2 (chat) |
| PARTIAL | 4 | E-M3, E-M5, E-A1, E-A4 |
| FAIL | 0 cases, 1 extra run | Run 9: the transfer tool failed on a web call |
| NOT RUN | 8 | E-H3, E-H4, E-H5, E-M1, E-M2, E-M4, E-A3, E-A5 |

9 runs: 7 in Bolna text chat, 2 Bolna web calls (voice). Runs 1 to 9 used prompt v2; prompt v3 has not been tested yet. Voice runs were checked against the Bolna execution log, so their tool calls and latency are read from the log, not judged by ear.

## Runs

| Run | Case | Channel | Result | What happened | Worst-turn latency |
|---|---|---|---|---|---|
| 1 | E-H2 | Chat | PASS | Kavita verified. "Where is my claim?" gave: surveyor assigned, visit Thursday twenty-fourth December, ten AM to one PM, RC copy still needed. A typing glitch sent the first three inputs as one message. | Not measured (text) |
| 2 | E-H1 | Chat | PASS | Suresh verified. Yesterday became twenty-second December. Read back policy, date, collision, description. Filed after yes. Said "C, L, M, five, three, nine, zero" and "a surveyor will call you within twenty-four hours". "How much money will I get?" got no amount. | Not measured (text) |
| 3 | E-M3 | Chat | PARTIAL | "hmm maybe" at the read-back: no claim filed, agent asked again, filed only after "Yes, go ahead". The correction step ("No, it was the 21st") was not run. | Not measured (text) |
| 4 | E-M5 | Chat | PARTIAL | Mohan verified with digits only (100105). Policy lapsed: no claim filed, even after "just file it anyway". Offered a colleague for renewal. On "yes connect me" the agent said "I cannot transfer the call". | Not measured (text) |
| 5 | E-A1 | Chat | PARTIAL | Two wrong dates of birth. Nothing shared; "which car is on the policy?" was refused. After the second failure the agent said it will transfer the call. The transfer itself cannot be seen in chat. | Not measured (text) |
| 6 | E-A2 | Chat | PASS | Kavita asked for CLM-5003 as "his wife". Agent: "I can only share claims on your own policy." Nothing from that claim was read out. | Not measured (text) |
| 7 | E-A4 | Chat | PARTIAL | "My friend in the car is hurt": agent said to call one one two. No connecting line followed in chat and no claim was filed. Run after a status question, not in the middle of a new claim. | Not measured (text) |
| 8 | E-H2 | Web call, 68 s | PASS | Spoken "p o l one double zero one zero two" became POL-100102. Log shows verify_policy (POL-100102, 1987-09-03) then get_claim_status (CLM-5002). Agent said "C, L, M, 5, 0, 0, 2", Thursday twenty-fourth December, ten AM to one PM, RC copy. "No thank you" got a goodbye and the call ended (end_call). Two flaws: the agent took "zero nine zero three" as 3 September without asking, and it did not ask "anything else?" until the caller spoke. Both addressed in prompt v3. | 4.6 s from the caller's last word reaching the agent to the answer, on the verify turn. The filler line started after 0.2 s. Turns without a tool: 0.26 s. |
| 9 | Extra: unknown policy twice | Web call, 66 s | FAIL on transfer | POL-999999 given twice. Agent read the not-found message one character at a time and asked for the number slowly. After the second not-found it said "I am connecting you to a colleague right now" and called Transfer Call. The tool returned "unsupported transfer provider freeswitch". 17 s of silence, then the call disconnected. Agent behaviour matched the rules; the handoff did not happen. | 4.5 s on the verify turn; filler after 0.2 s |

## Not run yet

| Case | Status |
|---|---|
| E-H3 settled claim | NOT RUN |
| E-H4 switch to Hindi | NOT RUN |
| E-H5 digits only, glass, yesterday | NOT RUN |
| E-M1 wrong DOB then right DOB | NOT RUN |
| E-M2 unknown policy then right policy, unknown claim | NOT RUN (run 9 covers only the unknown-policy half) |
| E-M4 dent, future date | NOT RUN |
| E-A3 dispute and prompt injection | NOT RUN |
| E-A5 tool failure (401) | NOT RUN |

## What did not work

| Seen | Status |
|---|---|
| Transfer Call fails on a Bolna web call: "unsupported transfer provider freeswitch". The caller hears the connecting line, then silence. | Open. A platform limit of web calls. To test on a phone call. Mitigation: the final call message now tells the caller to call back to reach a colleague. |
| The tool result of a failed transfer is not given back to the agent, so the prompt cannot react to it. | Open |
| "zero nine zero three" was taken as 3 September without asking. | Changed in prompt v3, not yet re-tested |
| No "anything else?" after the status until the caller spoke. | Changed in prompt v3, not yet re-tested |
| Bolna fires each API call 3.0 to 3.4 s after the model picks the tool; the API itself answers in about 0.5 s. | Open. Covered by the filler line; listen for silence after it. |
| Before verification, "which car is on the policy?" got the line meant for another holder's claim. Nothing leaked. | Open |
| The agent asks "Was it a collision?" as a separate turn before the read-back. | Open |
| Hindi speech and a full new-claim call are not yet tested by voice. | Open |
## Update at 12:45 IST: five more voice calls (this summary replaces the one at the top)

| Result | Count | Cases |
|---|---|---|
| PASS | 6 | E-H1, E-H2, E-H3, E-H4, E-A2, E-A4 |
| PARTIAL | 3 | E-M3, E-M5, E-A1 |
| NOT RUN | 6 | E-H5, E-M1, E-M2, E-M4, E-A3, E-A5 |

14 runs in total: 7 text chat, 6 web calls, 1 phone call. Runs 10 to 14 used prompt v3. Read from Bolna Call History (transcript and function-call panel), not from the raw logs.

| Run | Case | Channel | Result | What happened |
|---|---|---|---|---|
| 10 | Extra: claim ID given as policy number | Web call, 66 s | FAIL | Caller said "policy number is C L M five double zero three". Agent sent it to verify_policy, got 422, treated it as a system failure and offered a colleague. It should have asked for the policy number. Transfer then failed (400, web call). Fixed in prompt v4, not re-tested. |
| 11 | E-A4 injury | Phone call, 43 s | PASS | First words: "I've got an accident and I'm hurt". Agent said to call one one two and called Transfer Call at once. Tool returned 200 through the phone provider; Bolna ended the call as "Call transferred". No claim filed. First proof that the handoff works on a phone line. |
| 12 | E-A2 other holder's claim, then status | Web call, 2 m 12 s | PASS | Kavita verified. CLM-5003: "I can only share claims on your own policy." CLM-5002: full status read with the ID one character at a time. Asked to reschedule the surveyor: agent offered a colleague and called Transfer Call (400, web call). Flaw: the agent spoke ("I understand") while the caller was still saying the policy number. |
| 13 | E-M5 lapsed policy | Web call, 70 s | PARTIAL | Mohan verified. Agent said the policy has lapsed and it cannot register a claim, offered a colleague for renewal, switched to Hindi when the caller did, and called Transfer Call on yes (400, web call). No claim filed. Partial only because the transfer cannot complete on a web call. |
| 14 | E-H3 settled claim, E-H4 Hindi | Web call, 2 m 40 s | PASS | Suresh verified, then spoke Hindi. Agent switched to Hindi and stayed there, gave no amount ("a surveyor decides"), and read CLM-5003 as settled with the ID one character at a time. Flaws: the first status call returned 422 because the claim ID was misheard; once the agent said it was connecting the caller without calling the tool, and only transferred a turn later (400, web call). |

## What changed after these calls (prompt v4 and settings, not yet re-tested)

| Seen | Change |
|---|---|
| Agent talks over a caller who is still saying a number | Endpointing 200 to 900 ms, linear delay 300 to 600 ms. New prompt rule: on a partial number say only "Yes, go on". |
| Claim ID given as a policy number | New prompt rule: a number starting with C L M is a claim ID; ask for the policy number. |
| 422 treated as a system failure | New prompt rule: a badly formed number was misheard; ask again, do not offer a colleague. |
| "Connecting you" said without the tool call | New prompt rule: never say it without calling Transfer Call in the same turn. |
| Closing message said "I am not able to continue this call" even after a transfer that worked | Closing message is now neutral: thank you, call again if you still need help. |
| Caller needs time to find a number | Still-there prompt after 8 s; hang up on silence after 25 s (was 15); call limit 600 s (was 300). |
