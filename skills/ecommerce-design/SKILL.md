---
name: ecommerce-design
description: Create ecommerce product visuals with Designkit, including listing image
  sets, A+ or detail-page modules, white-background images, lifestyle scenes, and
  product variants. Use for new ecommerce assets; use design-revision for changes
  to an existing design.
---

# E-commerce Design

Use the [bundled preset catalog](references/presets.json) to match the user's requested outcome, including natural-language phrases or an alias they explicitly use. Present a short menu only when asked to browse or when the goal is genuinely ambiguous. The local catalog supplies creative workflow guidance; it is not a live server catalog.

For the selected entry, load only its linked guide and [the MCP workflow](references/mcp-workflow.md). Reuse the user's supplied brief and materials. Ask only for missing inputs that affect the requested result.

A complete brief skips only redundant creative planning. Before uploading files or calling creation, revision or export tools, show the brief, parameters, target `room_id` for revisions, local files and upload destination, attachment URLs, export mode if applicable and possible Designkit credit use. Wait for explicit user confirmation. Combine listed uploads and the exact task in one confirmation.

Preserve the requested count, language, references, product facts and unchanged elements. Translate the chosen preset into a coherent task message using the existing MCP schemas. Do not add an invented `preset_id` argument, claim a native slash command was registered, or call a nonexistent preset-resolver tool.

Distinguish browsing, creative advice, generation, revision, status and preview. Browsing or critique alone must not submit a paid task. Return actual artifacts and the existing room's state; a chosen preset is not evidence of a completed design.

## Preset-specific guides

- [Listing Images](references/listing-images.md)
- [A Plus](references/a-plus.md)
