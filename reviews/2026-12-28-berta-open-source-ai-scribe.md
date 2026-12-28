# EP131 - Doctors Pay $300/Month for This AI Workflow. A Hospital Just Made It Free

Key facts:
- Berta is an open-source, modular AI medical scribe (Next.js front end, FastAPI back end) from a University of Alberta team working with Alberta Health Services (AHS), released under Apache 2.0: https://github.com/phairlab/berta-ai-scribe
- Honest label: AHS runs a related closed-source implementation in production ("Jenkins" / AHS Digital Scribe); Berta is the open-source sibling sharing design and portions of code, maintained separately.
- Pilot (Nov 2024–Jul 2025): 197 emergency physicians at 105 urban and rural facilities (13% of AHS emergency physicians), 21,548 clinical sessions, 2,700+ hours of audio, mean session 7.6 minutes, monthly volume 675 → 5,463 sessions.
- After the pilot: opened to other departments; ~2,000 registered users by 2026-09-30; ~25,000 sessions in Aug 2026; 157,000+ sessions by 2026-08-31.
- Operating cost: under US $30 per physician per month (Snowflake consumption; excludes development and personnel), a 70–95% reduction vs commercial subscriptions of US $99 to more than US $600 per physician per month.
- Price check (Dec 2026): Freed $39/mo (40 notes), $79 unlimited, $119 Premier; Heidi Clinician $110/user/mo billed annually ($150 monthly), Heidi Max seat $299/user/mo billed annually ($409 monthly). Enterprise scribes are mostly quote-based.
- Workflow: record in browser after verbal consent → ASR (WhisperX/Parakeet/Amazon Transcribe) → LLM (Ollama/vLLM/LM Studio local, or OpenAI/Bedrock cloud) drafts a structured note from configurable templates → clinician reviews and copies into the EHR. 42% of pilot doctors customized a template.
- Survey: user-friendliness median 5/7 ("good"), median self-reported saving 16–30 minutes per shift; documentation quality lowest-rated (median 2/5), workflow integration 2.5/5.
- Deploy: AWS prebuilt template or a single workstation; Alberta ran inside its own Snowflake cloud (WhisperX + GPT-4o pilot, later mainly Claude by configuration).
- Build cost: ~13 person-months of engineering, CAD $1M Health Care Unburdened grant, maintenance largely 1 developer. Repo ~33 stars (Dec 2026); no known sustained deployment outside Alberta yet.

What's good: the code is free and auditable; patient audio can stay inside your own infrastructure (data sovereignty); ASR and LLM are swappable by configuration, so no vendor lock-in; evidence comes from a real health-system deployment, not a demo.
The flaw: no direct EHR integration in the Alberta deployment (copy-paste into Epic); documentation quality was the lowest-rated item and was not formally evaluated; privacy, security and governance become your job; free code is not a free system — people costs are real and excluded from the <$30 figure.
Verdict: for hospitals and clinic groups with any technical capacity, Berta proves the per-seat scribe subscription is mostly rent. Solo doctors without IT support should still start with a commercial tool (or Heidi's free plan) and steal the record → transcribe → structure → review workflow. Either way, own the workflow and the vendor's pricing power evaporates.

Want a custom workflow or custom skills built for your own work? Contact us: lindaksbsjdhdjdb72@gmail.com

Try it: comment SCRIBE on the video for the one-page Berta setup checklist, or go straight to the repo: https://github.com/phairlab/berta-ai-scribe
Sources: JMIR Medical Informatics 2026;14:e105385 (doi:10.2196/105385); vendor pricing pages checked Dec 2026.
