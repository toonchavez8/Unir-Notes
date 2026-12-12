# Obsidian Note Guidelines

Use these guidelines when turning the user's transcripts, code, or rough notes into notes in this course folder.

## Decide where the content goes

- If the user names a note, update that note and keep its existing material unless they ask for a rewrite.
- If the user says to continue the previous note, continue the most recently relevant note in this course sequence.
- If the material is a distinct lesson or topic, create a new note in this folder. Follow the existing numbered filename pattern (`012-Topic-name.md`) when continuing the numbered course sequence; use a descriptive name if the user specifies one.
- When the destination is genuinely unclear, preserve the material in a new draft note with a clear filename and ask which existing note it belongs with.
- Do not replace or delete source notes. The existing `011-Knowledge-check.md` is empty; only use it if the user asks for that note or the supplied material clearly belongs there.

## Format the note

- Write in clear, concise English, matching the course notes. Keep the user's meaning, examples, and important details; remove repetition and transcript filler.
- Use one `#` title, then descriptive `##` sections and `###` subsections. Keep sections in a learning-friendly order: context, concepts, examples or steps, then takeaways.
- Use bullets for lists, numbered steps for procedures, tables for compact comparisons, and callouts only when they add useful emphasis.
- Put inline code in single backticks. Use fenced code blocks with the correct language tag (`java`, `text`, `bash`, etc.). Preserve supplied code accurately; explain or repair it only when requested or when a clear typo prevents understanding, and flag any correction.
- Use Mermaid diagrams only when they make relationships or a process clearer. Do not add diagrams just to decorate a note.
- Add a short `## Summary` when the note is substantial. Add a concise glossary only when the source introduces several important terms.
- Use Obsidian `[[wikilinks]]` only for notes that exist in the vault or whose intended destination is clear. Do not invent links, tags, or YAML frontmatter; existing course notes generally use plain Markdown without them.
- Avoid empty headings, duplicated explanations, and unsupported facts. If a transcript is unclear or incomplete, keep uncertainty visible instead of guessing.

## Continue or create

- For an update, place new material under the relevant existing heading, preserving the note's flow and avoiding duplicate content. Add a heading if needed.
- For a new note, use the next available course number and a short, readable, hyphenated filename. Keep the title consistent with the lesson topic.
- After editing, tell the user which note was created or updated and give its vault-relative path. Mention any unresolved ambiguity briefly.
