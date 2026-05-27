# Consistency Rules

## Character Identity

- Keep a separate stable identity record for every recurring character.
- Treat hair shape, hair color, eye shape, costume silhouette, palette, and signature props as identity anchors.
- Put identity anchors near the beginning of every page prompt.
- Use the same character ID in all plans and prompts.
- Do not infer copyrighted or real-world identity from reference images unless the user provides the name and rights/context.

## Reference Image Extraction

- Extract observable visual traits, not hidden biography.
- Distinguish "visible in reference" from "user-provided" and "unknown".
- When a project contains `roleMessage/images`, inspect those images as the default character visual references.
- When a project contains `roleMessage/characters`, read those files as the default character setting references.
- Match images and character sheets by filename, alias, visible name, or user-provided mapping, and record uncertainty if matching is ambiguous.
- When several reference images conflict, ask for priority or choose the clearest/latest reference and mark the assumption.
- If a reference image shows a pose, do not freeze the character into that pose for every page; keep only stable identity details.

## EPUB And Chapter File Handling

- For `.epub` chapters, extract text in reading order and collect embedded illustrations before storyboard planning.
- Link each embedded illustration to nearby chapter text where possible.
- Treat uncolored novel illustrations as references for colorization and panel adaptation. Preserve the original line-art design unless page flow requires crop, reframing, or redrawing.
- Do not let one embedded illustration override the character bible unless the user says it is the latest canon design.
- If a chapter is supplied as `.txt`, `.md`, pasted text, or extracted images, apply the same beat split, lettering extraction, and page planning workflow.
- If a `.webp`/`.wepb` file is supplied, classify it as a character reference, scene illustration, page draft, or embedded illustration before using it.

## Article-To-Page Continuity

- Preserve the original order of events unless the user asks for adaptation.
- Convert internal thoughts into visual signs: expression, gesture, setting detail, object focus, symbolic panel, caption, or dialogue.
- Before generating images, write or internally prepare a pre-generation storyboard that maps each source beat to panels, camera choices, reading order, and lettering.
- Extract source text into speech balloons, caption boxes, thought or inner-monologue boxes, and sound effects before prompt writing.
- Summarize source prose into panel-readable text when direct quotation is too long. Keep the meaning and emotional tone intact.
- End pages on a decision, reveal, threat, emotional beat, or scene transition.
- Track continuity state after every page: location, time, weather, injuries, costume condition, carried objects, relationship tension, and knowledge revealed.

## Prompt Consistency

- Repeat stable anchors exactly enough to survive page-to-page generation.
- Add scene-specific changes after stable anchors.
- Include the relevant `roleMessage/images` and `roleMessage/characters` paths or summaries in page prompts when available.
- Include page-specific EPUB illustration IDs/paths and colorization instructions when an illustration is adapted into a panel.
- Avoid vague labels such as "same character" without concrete visual details.
- Include negative prompts for the most likely drift points.
- Keep dialogue short enough for speech balloons.
- Do not produce silent pages when the source contains dialogue unless the user explicitly requests no text.
- Do not call an image generator for a page until the page has panel-by-panel lettering decisions for speech, captions, thoughts, inner monologue, and SFX.
- If text rendering is unreliable, place blank speech balloons, caption boxes, thought boxes, and SFX spaces in the art, then provide a panel-numbered lettering script in the final output.
- Keep speaker identity, balloon tail direction, and balloon placement consistent with the panel composition.

## Quality Gate

Before final delivery, check:

- Every recurring character has a stable ID.
- Project character references from `roleMessage/images` and `roleMessage/characters` were considered when present.
- Uploaded chapter files were parsed in order, or parsing limitations were clearly stated.
- Embedded EPUB illustrations were inventoried, linked to nearby text, and either used, colorized, adapted, or intentionally omitted.
- Every page references the correct character IDs.
- Each page has a clear source beat from the article.
- No page introduces unsupported plot facts.
- Continuity changes are carried forward.
- Prompt text distinguishes stable identity from temporary scene state.
- Every dialogue-heavy source beat has at least one speech balloon, thought balloon, caption, or sound effect in the page plan.
- Every generated page has a pre-generation storyboard and text extraction map, even if that plan is summarized briefly.
- Caption boxes, thought boxes, and SFX are derived from source text or faithful source summaries, not random filler.
- Balloons do not cover faces, key props, or action beats.
