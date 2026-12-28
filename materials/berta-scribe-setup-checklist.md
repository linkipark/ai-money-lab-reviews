# Berta Setup Checklist — run your own open-source AI scribe

One page. Everything below is from the peer-reviewed JMIR implementation report (2026;14:e105385) and the public repo. Berta is a documentation support tool, not a medical device; a clinician must review every note.

## What you are getting
- Berta: open-source modular AI scribe (Next.js + FastAPI), Apache 2.0, free: https://github.com/phairlab/berta-ai-scribe
- Workflow: record visit (with verbal consent) → transcribe → LLM drafts structured note from your template → clinician reviews/edits → copy into the EHR.
- Honest label: Alberta Health Services runs a related closed-source implementation ("Jenkins"); Berta is the open-source sibling with shared design/code.

## Deploy (pick one)
- [ ] AWS from the prebuilt template, inside your own VPC
- [ ] Single workstation / on-prem GPU server for a small pilot
- [ ] Enterprise cloud you already govern (Alberta used Snowflake AI Data Cloud)

## Pick your engines (swappable by config)
- Speech: WhisperX, NVIDIA Parakeet, OpenAI Whisper (local) or Amazon Transcribe (cloud)
- Model: Ollama / vLLM / LM Studio (local) or OpenAI API / Amazon Bedrock (cloud)
- Alberta pilot: WhisperX + GPT-4o in a private cloud; later mainly Claude, changed by configuration

## Before the first patient
- [ ] Consent script ready: "I have a new tool that records our conversation and uses AI to help me write my notes. I review everything before it's added to your chart. Saying no won't affect your care. Are you okay if I turn it on?"
- [ ] Note templates set (full visit, narrative, handover, your specialty) — 42% of pilot doctors customized at least one
- [ ] Privacy/security review done for your jurisdiction; data retention + deletion policy written (17% of pilot sessions were deleted by physicians)
- [ ] One named technical owner for maintenance (Alberta ran largely on 1 developer — plan shared ownership)
- [ ] Pilot small: a handful of doctors, weekly feedback, then scale (Alberta: 197 ER physicians, 105 facilities, 21,548 sessions in 9 months)

## Budget lines nobody puts in the brochure
- License: $0. Operating consumption in Alberta: under US $30/physician/month (excludes people)
- People: ~13 person-months to build the original; maintenance, monitoring, cybersecurity, privacy review, QA are on you
- Compare: commercial scribes US $99 to >$600/physician/month (paper); Freed $39–$119, Heidi Clinician $110/mo annual, Heidi Max $299/mo annual ($409 monthly)

## Known gaps (from the paper)
- No direct EHR integration in the Alberta deployment — copy-paste into Epic by hand
- Documentation quality was the lowest-rated survey item (median 2/5); workflow integration 2.5/5
- Median self-reported saving: 16–30 minutes per shift; note quality not formally evaluated
- No known sustained deployment outside Alberta yet (repo ~33 stars, Dec 2026) — you would be early

## Want this built for you?
Custom workflow or custom skills for your clinic or business: lindaksbsjdhdjdb72@gmail.com
