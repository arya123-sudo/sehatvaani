# SehatVaani — Voice-first visit records for ASHA workers

**Scaler × Wispr Flow — "India Runs on Voice" · Round 2 · Healthcare access theme**
**Team Vibe and Theme** — Arya Yaligar, Sanjana T D, Sanika

SehatVaani lets an ASHA worker speak a home-visit record in Kannada, Hindi or English and get a structured, doctor-ready visit record — without typing.

## The flow

1. Pick a language (Kannada / Hindi / English), tap the big mic, speak the visit.
2. The app transcribes live (Voice → Text) and auto-fills: patient name, village, age, pregnancy month, BP, haemoglobin, symptoms, visit type, notes.
3. **Risk check runs live:** BP 140/90 or higher, haemoglobin below 10, or swelling together with high BP (plus bleeding/fits) fires a **HIGH RISK — Refer to PHC today** banner with the exact reasons.
4. **Safety loop:** "Hear the numbers read back" speaks the extracted BP / haemoglobin / month / age aloud, then the worker says YES to confirm and save (a spoken No blocks the save).
5. Every record gets a doctor-ready English summary; high-risk records also get a referral note in the worker's language.

## Try it — demo sentence

> "Sunita, age 26, 7th month pregnancy, BP 150/95 hai, pairon mein soojan hai, pichli baar haemoglobin 9 tha"

Expected result: all clinical fields filled, **HIGH RISK** with all three reasons (high BP, swelling with high BP, low haemoglobin), summary ending "Action: Refer to PHC today".

A normal antenatal case (e.g. BP 110/70, Hb 11.5) must **not** fire HIGH RISK.

## Screenshots

**Voice → Text is the main flow** — speak the visit, SehatVaani types it:

![Voice to Text hero](screenshots/01-voice-to-text-hero.png)

**Second input path — dictate with Wispr Flow** (Wispr types into the box, SehatVaani fills the record and runs the risk check):

![Dictate with Wispr Flow](screenshots/02-wispr-flow-dictation.png)

**Clinical form + the safety loop** — hear the numbers read back, say YES to confirm & save:

![Clinical form and voice confirmation](screenshots/03-clinical-form-and-confirm.png)

**A HIGH RISK record** — doctor summary, referral note, and **Send to PHC**:

![HIGH RISK record with Send to PHC](screenshots/04-high-risk-record-send-to-phc.png)

## How to run

No API keys. No server. No build step.

Open `index.html` in Chrome (desktop or Android) and allow microphone access. Voice typing needs Chrome + mic permission; if it is unavailable the app shows a banner and a typing backup is available.

All data stays on the device (localStorage). The two seeded records are clearly labelled SAMPLE — no real person's health data is in this repo.

## Risk rules (exactly as submitted in Round 1)

- BP ≥ 140/90 → high risk
- Haemoglobin < 10 → high risk
- Swelling + high BP → high risk
- Bleeding / fits → high risk

These are simple, explainable rules in code — not an LLM judgement.

## Stack

- Browser Web Speech API (SpeechRecognition for voice → text, SpeechSynthesis for read-back)
- Plain HTML / CSS / JavaScript, single file (`index.html`)
- Works in Kannada (kn-IN), Hindi (hi-IN) and English (en-IN), including code-mixed speech

## Submission (Round 2, due Mon 30 Nov 2026, 11:59 PM IST)

- Public GitHub repo (this repo) — runs without secret keys
- YouTube demo video, up to 3 minutes, showing the voice flow actually working
- Pitch deck PDF (in the team submission pack)
- Live link (optional)

## Note

Prototype for a hackathon, not a medical device. Risk flags are a prompt to refer to a PHC, never a diagnosis.

## Risk rules — sources

The risk rules are simple, explainable rules in code (see `computeRisk` in `index.html`) — not an LLM judgment:

- **BP ≥ 140/90 mmHg** — the hypertension-in-pregnancy referral threshold (WHO / FOGSI guidance).
- **Haemoglobin below 10 g/dL** — anaemia in pregnancy starts below 11 g/dL per India's **Anemia Mukt Bharat** programme grading (mild 10–10.9, moderate 7–9.9); SehatVaani flags below 10 as a same-day referral trigger. It is a referral trigger, not a diagnosis.
- **Swelling together with high BP**, and danger signs such as bleeding or fits, also fire HIGH RISK. The swelling reason is worded by visit type: pre-eclampsia language only for Antenatal visits; a generic cardiac/renal danger-sign wording otherwise.
- **General / Follow-up (elderly) visits:** BP ≥ 180/120 or chest pain → HIGH RISK, seek care now. This is a deliberately minimal second rule set; newborn rules are roadmap, not implemented. Negated symptoms ("no swelling", "सूजन नहीं", "ಊತ ಇಲ್ಲ") are detected and never flagged.

## Closing the loop

Every saved record has **Send to PHC / Share with doctor** (Web Share sheet, with a WhatsApp pre-filled fallback) and **Copy**, so the doctor-ready summary can actually reach the PHC from the worker's phone.

## Honest limits

- Voice typing uses Chrome's built-in speech recognition, which sends audio to Google's servers — it is **not** offline. Saved records stay on the device (localStorage). Wispr Flow dictation is the second input path and runs under Wispr Flow's own terms.
- The built-in mic needs Chrome on Android or desktop; on other browsers the app points you to the Wispr Flow dictation box instead.
- Extraction is regex/keyword-based and tuned to common phrasings (including number words and phrases like "six months along"); a free-form paraphrase can still miss — the worker can always correct any field by typing or per-field mic before saving.
- The app runs a visible **self-test suite on load** (22 assertions against its own parser and risk engine — Sunita, normal, negation in English/Hindi/Kannada, wording gate, elderly rules), also callable via `window.__sv.runTests`.
- Prototype for a hackathon — sample data only; do not enter any real person's health data.

## License

MIT — see `LICENSE`.
