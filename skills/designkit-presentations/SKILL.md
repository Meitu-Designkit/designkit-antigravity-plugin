---
name: designkit-presentations
description: Create slide presentations with Designkit and export completed slides as presentation or editable PPTX files. Use for new decks and PowerPoint export; use design-revision to change an existing deck.
---

# Designkit presentations

Read [the connected task workflow](../get-started/references/task-workflow.md)
for authentication, attachments, submission, questions and result delivery.

Build the brief from the audience, purpose, page count, output language,
supplied facts and preferred style. Reuse an explicit outline. Clarify only
missing information that materially affects the deck; do not invent product
claims or numerical evidence.

Show the brief, settings, files, upload destination, URLs and potential
credit use. Wait for one explicit approval covering uploads and creation.
Then use `designkit_create_task` with a new `idempotency_key`. Follow the returned
room with `designkit_get_artifacts`, present actual style/content questions
and answer only with the user's choice. Save each final slide image in page
order. A submitted task is not a completed deck.

Show the actual pages and room link. Explain the two PowerPoint choices:

- Presentation PPTX preserves each slide as an image; individual text and
  layout elements are not editable.
- Editable PPTX attempts editable text and layout, takes longer, and can
  contain layout warnings or image fallback pages.

Confirm the final pages, mode and potential credit use before export.
If unspecified, combine mode choice and explicit approval in one question.
Read [the export procedure](../get-started/references/pptx.md)
before exporting. Compare the actual exported page count with the intended
ordered page set before reporting success.
