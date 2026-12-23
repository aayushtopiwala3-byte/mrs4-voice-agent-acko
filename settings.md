# Settings, as configured in Bolna

Read from the agent's tabs in Bolna on 23 Dec 2026. "Default" means Bolna's value for a new agent that we left unchanged.

| Setting | Value | Why |
|---|---|---|
| Voice engine | Cascaded: speech-to-text, LLM and text-to-speech as separate hops | Default. Each hop shows its own latency in the execution log |
| LLM | bolna / Gemma 4 26B (default) | It made every tool call correctly in our chat tests. Not compared against other models |
| Temperature | 1 (default) | Not tuned yet. A lower value is the safer choice for a rule-bound agent; to review after the first voice test |
| Tokens per LLM output | 250 (default) | Enough for a two-sentence turn plus a tool call |
| Agent languages | English (default) and Hindi. Bolna: "Starts in English, can move to Hindi when requested or auto detected" | Problem statement rule 7: English and Hindi |
| Voice, English | ElevenLabs, Eleven Turbo v2.5, voice "Tripti - Calm and Experienced" | A calm Indian female voice that fits the name Asha and a stressed caller |
| Voice speed, English | 0.9 | The default speed was too fast in the practice build; IDs must be heard one character at a time |
| Voice, Hindi | ElevenLabs, Eleven Turbo v2.5, voice "Tripti - Calm and Clear", speed 1 (default) | Same voice family in both languages. Hindi speed not tuned yet |
| Other voice settings | Buffer size 40, similarity boost 0.75, stability 0.5, style exaggeration 0 (defaults) | Not tuned |
| Transcriber, English | Deepgram nova-3 | Set by Bolna when English became the default language |
| Transcriber, Hindi | Not checked since English became the default | To confirm in the voice test |
| Transcriber keywords | Acko, policy number, POL, claim, CLM, date of birth, surveyor, RC copy, collision, theft, flood, windscreen, bumper, haan, nahi | Helps the transcriber with the words this call depends on |
| Endpointing | 200 ms (default) | Not tuned |
| Linear delay | 300 ms (default) | Not tuned |
| Words before interrupting | 2 (default) | A single "haan" or cough does not cut the agent off mid ID |
| User online detection | On: "Hello, are you still on the line?" after 10 s (default) | Covers a silent caller |
| Hangup on user silence | 15 s (default) | Ends dead calls |
| Total call timeout | 300 s (default) | Not tuned. A slow new-claim call could come close to this |
| Final call message | "The call will now disconnect. Goodbye!" (default) | Not tuned |
| Hangup using a prompt | On, with our own prompt (below) | In the practice build the call never ended after goodbye; the default prompt would also end the call on a bare "thank you" |
| Welcome message delay | 0 ms (default) | The caller hears the greeting at once |
| Telephony | Vobiz, ambient noise "office-ambience", noise cancellation off (defaults) | Not tuned. Tests so far use Bolna text chat |

## Hangup prompt, as saved

```
You decide if a phone call on a motor insurance claim line is complete. The call is complete only if one of these is true: 1. The agent asked if there is anything else, the caller said no or said goodbye, and the agent has said goodbye. 2. The caller clearly says they want to end the call, such as goodbye or bye. The call is not complete if the caller only says thank you or okay, if the agent has just asked a question, if a claim number or status is still being read out, or if a transfer to a colleague is in progress. If unsure, the call is not complete.
```

## Not configured

The transcription Context field did not accept text, so it is empty. Tool filler lines (pre_call_message) are English only; only the Transfer Call message has a Hindi version.
## Changes after the first voice calls (11:50 IST)

| Setting | Old | New | Why |
|---|---|---|---|
| Final call message, English | "The call will now disconnect. Goodbye!" | "I am sorry, I am not able to continue this call. Please call the claim line again to speak to a colleague. Goodbye." | On a web call the transfer tool fails and the caller heard only silence, then the default line. This tells them what to do. The row in the table above is the old value. |
| Final call message, Hindi | Empty | The same message in Hindi | Hindi callers hear it in Hindi |

Seen in the execution log: Bolna runs its own language detector on every caller turn and adds a note to the prompt telling the model which language to answer in. That note can override the prompt's "stay in Hindi" rule if the caller goes back to English. Not yet tested.

## Update 13:20 IST - settings as saved in Bolna now

Where this table and anything above disagree, this table is the current one.

| Setting | Value now | Earlier values | Why it changed |
|---|---|---|---|
| LLM | Gemma 4 26B via Bolna, 250 tokens | same | not changed |
| LLM temperature | 0.2 | 1 | Same input should give the same behaviour. One caller turn got no reply at temperature 1 (test_log run 15). |
| Endpointing | 500 ms | 200 ms, then 900 ms | 200 ms cut callers off in the middle of a policy number. 900 ms made every reply feel slow. |
| Linear delay | 300 ms | 300 ms, then 600 ms | Back to 300 with the endpointing change. |
| Words before interrupting | 2 | same | not changed |
| Still-there message | after 8 s of silence: Sorry, I did not catch that. Please say it again when you are ready. | none | Caller asked for a prompt only after a real silence. |
| Hang up on silence | 25 s | default | Gives two still-there prompts before hanging up. |
| Total call timeout | 600 s | default | Cost ceiling per call. |
| Final call message | Neutral thank-you and goodbye in English and Hindi | A line saying the agent could not continue | The old line also played after a successful transfer. |
| Hangup using a prompt | On, custom prompt: if unsure, the call is not complete | same | not changed |
| Languages | English default, Hindi on request or auto detect | same | not changed |
| Voice | ElevenLabs Turbo v2.5, Tripti, speed 0.9 English and 1 Hindi | same | not changed |
| Transcriber | Deepgram nova-3 with keywords | same | not changed |
