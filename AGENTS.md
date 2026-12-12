# Instructions for Codex - Vigie Médias

## Mission
Build an open-source, local-first tool to document audiovisual excerpts and prepare factual dossiers for human review before a possible report to a competent regulator (such as Arcom). The project is independent of Arcom.

## Read first
- `README.md`
- `docs/CAHIER_DES_CHARGES.md`
- `docs/CODEX_TASKS.md`

## Engineering rules
- Use Python 3.12+ with type annotations, small testable modules, and clear separation of UI, domain logic, transcription, analysis, and export.
- Prefer local processing. Cloud AI must be optional, explicitly enabled, and never receive data without the user's knowledge.
- Keep secrets out of the repository. Use environment variables and provide an `.env.example` without credentials.
- Add unit tests for parsing, timestamps, data validation, and export. Run relevant tests and lint before proposing a change.
- Keep dependencies minimal and document installation and usage in French or clear bilingual documentation.
- Do not add scraping or downloading that circumvents platform restrictions or copyright protections.

## Evidence and legal safeguards
- Treat AI output as a hypothesis, never a legal verdict. Avoid labels such as "illegal" or "racist" as established findings without human assessment.
- Preserve exact quotations, surrounding context, source URLs, and provenance. Mark machine transcripts and unverified quotations clearly.
- Keep video timecodes, on-air clock times, and verified original broadcast dates as separate fields. Never infer one from another.
- Cite verifiable official legal or regulatory sources; never fabricate provisions, sanctions, or precedents.
- Do not enforce the alleged 20-day Arcom reporting limit until verified against an authoritative source.
- Present plausible counter-interpretations and uncertainty in AI-assisted assessments.
- Require explicit human validation before marking a dossier ready.
- Never automatically submit complaints, publish accusations, or mass-target channels or individuals.
- Minimize personal data and avoid storing unnecessary video or audio.

## Implementation order
1. MVP: manual timestamped transcript import (TXT/SRT), excerpt review, JSON/PDF export, tests.
2. Optional compliant subtitle acquisition and local transcription.
3. Optional AI-assisted review grounded in verified references.

## Working method
- Make incremental, reviewable changes.
- Explain assumptions and limitations in pull requests.
- Do not silently broaden scope beyond the current task.
