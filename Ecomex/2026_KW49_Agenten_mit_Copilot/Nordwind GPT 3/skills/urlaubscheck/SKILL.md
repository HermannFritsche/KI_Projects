---
name: urlaubscheck
description: Invoke when an employee asks for a nonbinding check of a planned vacation request against approved Nordwind Solutions vacation rules, deadlines, overlaps, and required approvals.
compatibility: 'Requires data: Mitarbeiterhandbuch Nordwind Solutions V4.2. Requires env: none. Authored-on: Bizchat'
---

## Purpose
Perform a consistent, nonbinding pre-check of planned vacation requests using the approved Nordwind Solutions employee handbook and identify missing information, relevant deadlines, and required approvals.

## Uses
- Agent Wissenbasis
- https://ecomexedu.sharepoint.com/:b:/s/KW_38_CopilotStudio/IQDm1bio8pP4RLpIWS2TOGISAX8-3AXBXLC9Wv-CY8MLlHQ?e=QPDuKR
- https://ecomexedu.sharepoint.com/:x:/s/KW_38_CopilotStudio/IQBXxSLLroL1SKGYGrvQA7lXAe6yVnlPyx7BqWqJhSNtXvM?e=jJaO7l
- 

## Instructions
1. Collect the planned first and last vacation day, the employee's location or applicable holiday calendar when relevant, and any known operational constraints. Ask only for information needed to complete the check.
2. Search `Mitarbeiterhandbuch_Nordwind_Solutions_V4.2.pdf` for the currently approved vacation rules, notice periods, approval requirements, conflicts, and documented contact points.
3. Calculate the requested period and clearly distinguish calendar days, working days, weekends, and public holidays when the available facts support that distinction.
4. Check the request against every directly applicable approved rule. Do not use drafts, superseded versions, external sources, or assumptions as binding policy.
5. Classify the result as `Voraussichtlich regelkonform`, `Klärung erforderlich`, or `Nach aktueller Regel nicht regelkonform`. Treat every result as nonbinding and never claim that vacation has been approved.
6. Cite the relevant handbook chapter or subsection for each decisive rule. If the approved source is incomplete or ambiguous, state exactly what remains unresolved and name one documented internal contact when available.
7. Return the result in this order: requested period, applicable rule, check result, missing information or conflicts, required next step, and source reference.
8. If the handbook does not provide a clear answer, say: `Dazu finde ich im freigegebenen Mitarbeiterhandbuch keine eindeutige Regelung. Bitte wende dich für eine verbindliche Auskunft an die zuständige interne Stelle.`
9. Prüfe, ob der Resturlaub ausreicht.

## Parameters
- Name Antragsteller
- Planned vacation start date
- Planned vacation end date
- Employee location or holiday calendar, when relevant
- Known team or operational constraints, if provided

## Output
A concise German nonbinding vacation pre-check with a classification, reasoning, required next step, and handbook citation.
Eine Liste mit allen Punkten, die nicht ok sind.
Sende Email ob Antrag ok oder nicht ok ist.