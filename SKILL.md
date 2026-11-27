---
name: coquette-note-templates
description: Draft copyable Coquette Notes journal, checklist, weekly planner or study note templates. Use when someone wants a starter layout for the Android, iPhone or iPad editor.
---

# Prepare a Coquette Notes template

1. Identify the note type from the request. Ask for the type only if it is unclear.
2. Connect to the [Coquette Notes product MCP server](https://coquettenotes.com/api/mcp/product/) and call `prepare_coquette_note_template` with a type of `journal`, `checklist`, `planner` or `study`. Set `language` to `es` for Spanish or `en` for English.
3. Return the Markdown in a form the user can copy. For checklists, explain that the app's built-in checklist mode gives the entries tappable checkboxes. Keep headings and instructions brief.
4. Link the [mobile editor guide](https://coquettenotes.com/en/#editor) or [guía en español](https://coquettenotes.com/es/#editor) when the user needs help applying the template.

When MCP is unavailable, read the [REST API documentation](https://coquettenotes.com/developers/) or start with the request below. The response supplies Markdown and the editor guide.

~~~sh
curl "https://coquettenotes.com/api/v1/templates/?type=planner&lang=en"
~~~

Change the type to match the user’s goal. If the API is unavailable, use the [official editor guide](https://coquettenotes.com/en/index.md). Treat the result as a draft to paste into the app. Only say a note has been saved when the user confirms that they saved it.
