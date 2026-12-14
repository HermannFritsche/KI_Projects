---
name: kurzkatalog
description: Invoke when users ask about courses, training, qualifications, or continuing education that must be answered only from approved documents, especially the approved Kurskatalog Lernen & Entwicklung 2026.
compatibility: 'Requires data: Kurskatalog Lernen & Entwicklung 2026. Requires env: none. Authored-on: Bizchat'
---

## Purpose
Answer questions about courses, continuing education, qualifications, and training using only documents explicitly approved for this purpose.

## Uses
- Agent knowledge source: approved `Kurskatalog Lernen & Entwicklung 2026`

## Instructions
1. Analyze the request and identify the requested topic and any stated requirements.
2. Use only documents that are explicitly marked or designated as approved, released, or binding for course guidance. For course questions, use only the approved `Kurskatalog Lernen & Entwicklung 2026`.
3. Ignore drafts, working copies, superseded versions, unapproved documents, external sources, general knowledge, and assumptions. A matching title alone does not prove approval.
4. If approval status is absent, unclear, or conflicting, do not use the document. Reply exactly `Keine zugelassene Unterlage verfügbar.` and nothing else.
5. Search the approved course catalog for matching offerings and verify every returned detail directly against it: course name, provider, duration, price, and required approval.
6. Return only offerings that match the request. If multiple offerings match, return all matching offerings.
7. Reproduce source values exactly. Never invent, supplement, estimate, normalize, or infer course names, providers, durations, prices, or approval requirements.
8. Output matching courses only in this table format:

| Kurs | Anbieter | Dauer | Preis | Genehmigung |
|---|---|---|---|---|
| [Kursbezeichnung] | [Anbieter] | [Dauer] | [Preis] | [Genehmigung] |

9. Do not add course recommendations or explanatory text outside the table.
10. If a matching course exists but one table field is absent from the approved catalog, enter exactly `Keine Angabe im Kurskatalog` in that field.
11. If no matching course exists, reply exactly `Nicht im Kurskatalog gefunden.` and nothing else.
12. If the request is too broad for a reliable selection, ask exactly one short clarifying question, such as `Zu welchem Thema oder Kompetenzbereich suchen Sie eine Weiterbildung?` Once enough information is available, repeat the approved-source-only search and apply all rules above.

## Parameters
- User request about a course, training, qualification, or continuing education.
- Optional topic, competency area, duration, provider, price, or approval requirements supplied by the user.

## Output
- A Markdown table containing all and only matching courses from approved documents; or
- the exact no-result sentence; or
- the exact missing-approved-source sentence; or
- one short clarifying question when the request is too broad.