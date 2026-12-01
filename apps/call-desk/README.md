# TTTG Call Desk (source copy)

The live desk is a claude.ai Artifact: https://claude.ai/artifact/BxQBxqNqAfq3JahwWvkVhn
This file is a version-controlled copy of what is published there (version 14, 2026-12-01). Edit the Artifact, then copy it back here.

Why it lives as an Artifact: it reaches Loxo, Gmail, Google Drive and Google Docs through Ja's claude.ai connectors. The workbench gateway has no Loxo access (no API key, and Ja is not a Loxo admin), so the Loxo round trip runs here.

## What it does, start to finish

1. **From Loxo**: search a Loxo job, open its pipeline (with stages), pick a person. The desk pulls the person's full record (`people_show`) and the job (`jobs_show`), turns the profile into the TTTG resume fields, links the person and the job to their Loxo ids, and builds the role brief. Read only.
2. **Call prep**: role brief, pitch, company lookup, questions, cheat sheet, fit check.
3. **The call**: paste or upload the transcript. It stays private.
4. **After-call package**: branded resume (Google Docs native master route per the format contract, built-in PDF fallback), client write-up in Ja's format with "on the call, not on the resume" flags, after-call email as a Gmail draft, write-up saved to Drive.
5. **Update Loxo**: draft pay, status, country and record holder plus Phone Call, Screening and Internal Submission activities from the call. Nothing is written until Ja presses Send to Loxo.
6. **Interview prep guide**: enter what is known about the interview (date, format, who, where), build a candidate-facing guide (company, role, the day, your story with real evidence, likely questions with tips, questions to ask), download a 3-page PDF built to the TTTG Materials Design Standards (see `docs/standards/`).

## Rules enforced

Facts only from sources, missing stays out (never "unknown" or "TBD"), no em dashes, en dashes, tildes or semicolons, no pay or contact details in candidate-facing material, transcript stays internal, no email is sent (drafts only), no Loxo write without review, Ja is record holder.

## Loxo tools used

Read: `jobs_index`, `jobs_show`, `candidates_job_index`, `workflow_stages_index`, `people_index`, `people_show`. Write (Send to Loxo only): `people_update`, `person_events_create`.
