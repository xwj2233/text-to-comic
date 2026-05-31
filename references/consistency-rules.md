# Consistency Rules

## Character Identity

- Keep a separate stable identity record for every recurring character.
- Create a chapter character appearance table for full chapters: first appearance, pages/panels, costume state, emotional state, carried objects, injuries, relationship changes, and whether the character appears directly, in memory, by dialogue only, or only in an illustration.
- Treat hair shape, hair color, eye shape, costume silhouette, palette, and signature props as identity anchors.
- Unless the user explicitly asks for black-and-white/grayscale, do not prompt for or accept purely monochrome output. Preserve character-local colors, environment lighting, and clear color hierarchy.
- Require smooth composition and flowing linework: clear silhouettes, readable action lines, stable camera relationships, and no broken, muddy, or excessively rough sketch marks.
- Require page-level clarity: large enough faces and hands, sharp character foregrounds, crisp panel borders, readable balloons, clean gutters, and backgrounds that do not compete with lettering.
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
- Preserve plot completeness for full-chapter work. Do not simplify the chapter into only representative scenes unless the user explicitly asks for a sample, digest, trailer, or quality-check excerpt.
- When clarity requires fewer panels per page, increase page count or split the scene across pages instead of dropping major events, cause-and-effect links, clues, important dialogue, or emotional turns.
- Preserve layout continuity as part of story continuity. The page layout should guide the reader through the intended order, emphasis, pace, and emotional rhythm; do not let experimental panel shapes make the story order ambiguous.
- Preserve layout variation as part of page flow. Repeated layout should be intentional, not the default result of clarity rules. Adjacent generated pages should not all use the same stacked horizontal grid or identical focus-panel position.
- For full-chapter work, maintain `continuity.md` at chapter end with final location/time, character states, costume/injury state, held objects, relationship changes, known information, unresolved hooks, and next-chapter carry-over.
- For every scene that spans multiple panels or pages, maintain a scene blocking map in `scene_blocking.md`: fixed landmarks, object orientation, character positions, facing directions, eyelines, camera axis, and allowed movement.
- Do not let characters or objects drift across pages. A character standing at the bedside must not appear at the bed foot, opposite side, or a different distance unless a panel visibly shows the movement.
- Preserve the 180-degree rule for dialogue scenes. Keep the camera on the same side of the action axis unless an intentional axis change is explicitly planned and visually motivated.
- Convert internal thoughts into visual signs: expression, gesture, setting detail, object focus, symbolic panel, caption, or dialogue.
- Before generating images, write or internally prepare a pre-generation storyboard that maps each source beat to panels, camera choices, reading order, and lettering.
- Extract source text into speech balloons, caption boxes, thought or inner-monologue boxes, and sound effects before prompt writing.
- Summarize source prose into panel-readable text when direct quotation is too long. Keep the meaning and emotional tone intact.
- Compress wording, not story logic. If a conversation is too long for one page, divide it across pages instead of replacing it with a vague summary.
- End pages on a decision, reveal, threat, emotional beat, or scene transition.
- Track continuity state after every page: location, time, weather, injuries, costume condition, carried objects, relationship tension, knowledge revealed, fixed landmarks, character positions, and camera side.

## Prompt Consistency

- Repeat stable anchors exactly enough to survive page-to-page generation.
- Add scene-specific changes after stable anchors.
- Apply `styleProfile.md` when present; it may define rendering style, palette, linework, lettering policy, page size, reading direction, and forbidden artifacts.
- Include the relevant `roleMessage/images` and `roleMessage/characters` paths or summaries in page prompts when available.
- Include page-specific EPUB illustration IDs/paths and colorization instructions when an illustration is adapted into a panel.
- Include a spatial continuity block in page prompts for continuing scenes: fixed landmarks, character positions, facing directions, camera side, and forbidden spatial drift.
- Include a panel layout block in page prompts: reading direction, base grid, focus panel, panel-size rhythm, gutter/white-space strategy, border/bleed/overlap choices, transition types, and balloon path.
- Include a layout variation note in page prompts for batches: how the current page differs from the previous page and what layout shape the model should avoid repeating.
- Do not ask the image model to render page numbers, panel numbers, chapter numbers, corner labels, bottom-left number boxes, watermarks, signatures, QR codes, UI badges, or file/order identifiers inside the comic canvas.
- Avoid vague labels such as "same character" without concrete visual details.
- Include negative prompts for the most likely drift points.
- Include negative prompts for visible page numbers, bottom-left number markers, corner numeric labels, watermarks, signatures, and UI-like badges.
- Include clarity prompts for high-resolution PNG output, sharp anti-aliased linework, clear facial expressions, readable text, generous balloon spacing, and uncluttered text backgrounds.
- Include negative prompts for low-resolution blur, fuzzy faces, cramped tiny panels, over-dense page layouts, muddy rendering, and text that is too small to read.
- Keep dialogue short enough for speech balloons.
- Do not produce silent pages when the source contains dialogue unless the user explicitly requests no text.
- Do not call an image generator for a page until the page has panel-by-panel lettering decisions for speech, captions, thoughts, inner monologue, and SFX.
- If text rendering is unreliable, place blank speech balloons, caption boxes, thought boxes, and SFX spaces in the art, then provide a panel-numbered lettering script in the final output.
- Keep speaker identity, balloon tail direction, and balloon placement consistent with the panel composition.

## Quality Gate

Before final delivery, check:

- Every recurring character has a stable ID.
- Full-chapter work has a character appearance table.
- Project character references from `roleMessage/images` and `roleMessage/characters` were considered when present.
- `styleProfile.md` was applied when present.
- Uploaded chapter files were parsed in order, or parsing limitations were clearly stated.
- Embedded EPUB illustrations were inventoried, linked to nearby text, and either used, colorized, adapted, or intentionally omitted.
- `manifest.json` records each page's output file, source range, story beats, characters, references, EPUB illustrations, prompt/lettering links, and no-canvas-number-marker check.
- After generated images are accepted, `comicPage/` exists under the chapter folder and contains an ordered copy of every final PNG from `pages/`, preserving sequential filenames.
- `scene_blocking.md` records fixed landmarks, object orientation, character positions, facing directions, camera axis, and allowed movement for each multi-page scene.
- `continuity.md` records the chapter-end state for the next chapter.
- Every page references the correct character IDs.
- Each page has a clear source beat from the article.
- Full-chapter plans cover every required source beat, or explicitly mark a beat as non-essential, deferred, or omitted by user request.
- Every page has a panel layout plan that identifies the focus panel, panel hierarchy, reading path, transition logic, and how layout supports pacing or emotion.
- Multi-page batches include a layout variation matrix, and adjacent pages avoid mechanical repetition unless the repeated design has a stated story purpose.
- No page introduces unsupported plot facts.
- Continuity changes are carried forward.
- Spatial blocking is carried forward: beds, doors, windows, furniture, character positions, eyelines, and camera side remain consistent unless visible movement explains the change.
- Prompt text distinguishes stable identity from temporary scene state.
- Every dialogue-heavy source beat has at least one speech balloon, thought balloon, caption, or sound effect in the page plan.
- Every generated page has a pre-generation storyboard and text extraction map, even if that plan is summarized briefly.
- Caption boxes, thought boxes, and SFX are derived from source text or faithful source summaries, not random filler.
- Balloons do not cover faces, key props, or action beats.
- Panel shapes, gutters, overlaps, bleeds, and borderless areas are readable and story-motivated, not random decoration.
- The page remains clear at normal viewing size: key expressions are readable, linework is not fuzzy, panels are not overcrowded, and important text is large enough to read.
- The artwork has no visible page number, bottom-left number box, corner numeric label, watermark, signature, UI badge, or file/order identifier unless the user explicitly requested visible numbering.
- Each page has a 1-5 quality score for character consistency, plot fidelity, plot completeness/chapter coverage, panel layout intent, layout variation across adjacent pages, spatial continuity, panel flow, lettering readability, image clarity, style adherence, image cleanliness, no canvas number marker, and illustration colorization consistency when relevant. Treat `3.5/5` as a good usable baseline with minor fixable issues. Any overall score below `3.5` requires prompt revision before final delivery unless the user asks to keep it. Critical failures in character identity, plot fidelity, missing beats, incoherent or mechanically repeated layout, spatial continuity, unreadable lettering, severe clarity, or forbidden canvas markers require revision or cleanup even if the overall visual score is around `3.5`. If the user says the image is acceptable but not clear enough, keep the story and blocking, then run a clarity pass by adding pages or enlarging panels instead of simplifying the plot.
