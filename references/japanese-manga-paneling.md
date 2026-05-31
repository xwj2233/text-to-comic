# Japanese Manga Paneling Reference

Use these rules when planning or generating manga pages.

## Page Rhythm

- Start a scene with an establishing panel unless the scene intentionally begins in confusion.
- Alternate wide shots, medium shots, close-ups, reaction shots, and detail inserts.
- Use large panels for emotional turns, reveals, physical impact, or quiet pauses.
- Use small narrow panels for quick reactions, eye movements, hand details, and comedic beats.
- Use fewer, larger panels when clarity is more important than compression. For quality-check samples, prefer 3-5 readable panels over 6-8 crowded panels unless the user asks for dense serialization pacing. For full chapters, keep the clarity but add more pages rather than dropping story beats.
- Preserve a clear reading path. For Japanese manga style, default to right-to-left unless the user asks otherwise.
- End each page with a hook: a choice, interruption, reveal, expression change, or physical movement into the next scene.

## Panel Layout Basics

Use a panel layout plan before writing page prompts.

- Start with a readable base grid, then break it only for story emphasis.
- Give every page a visual hierarchy: one focus panel, supporting panels, and small reaction/detail panels.
- For multi-page sequences, create layout variety across pages. Adjacent pages should not share the same page silhouette, focus-panel position, and panel-size rhythm unless the repetition is story-motivated.
- Clarity does not require identical four-panel stacks. A 3-5 panel page can still vary through 2x2 grids, L-shapes, tall side panels, wide opening panels, wide bottom hooks, central close-ups with inserts, borderless emotional panels, or diagonal action panels.
- Let panel size express time and importance. Large panels slow time, establish place, reveal emotion, or emphasize impact. Small panels quicken pacing, show beats of action, reactions, or hesitation.
- Use wide horizontal panels for landscapes, calm dialogue, silence, distance, or slow time. Use tall vertical panels for height, pressure, falling, entrances, or rising tension.
- Use diagonal, jagged, border-breaking, overlapped, or bleed panels for speed, violence, shock, chaos, or emotional rupture. Use them sparingly so the page still reads clearly.
- Use borderless panels, white space, and soft gutters for memory, dream, inner emotion, atmosphere, or a slowed contemplative beat.
- Use inset panels for eyes, hands, small clues, wounds, props, or comedic reaction details.
- Keep gutter rhythm intentional. Wider gutters can mark time shifts, emotional pauses, or scene breaks. Narrow gutters can make actions feel connected or rapid.
- Place the biggest or most unusual panel where the page's key emotion, clue, action result, or reveal belongs.
- Avoid making all panels the same size unless the story needs a steady rhythm, routine, or deadpan comedy.
- Avoid repeating the same layout family across a batch. If page N uses stacked horizontal panels, page N+1 should usually switch to a 2x2 grid, anchor-panel layout, side-tall-panel layout, inset layout, or another readable silhouette.
- If a page has more than about 7 panels, verify that faces, gestures, balloons, and reading order remain clear. Split the beat into another page when clarity drops.

## Panel Transitions

Choose panel-to-panel transitions deliberately:

- Moment-to-moment: tiny change, slow time, hesitation, eye movement, silence.
- Action-to-action: one subject continuing an action, useful for clear plot movement.
- Subject-to-subject: conversation, reaction cuts, multi-character tension.
- Scene-to-scene: time/place jump, travel, montage, next event.
- Aspect-to-aspect: atmosphere, setting detail, mood, symbolic insert, common in Japanese manga pacing.
- Non-sequitur: surreal shock, comedy, dream logic, or deliberate disorientation.

Record the chosen transition type in the page plan when it affects pacing or comprehension.

## Common Koma-Wari Patterns

- 4-panel quiet page: establishing panel, interaction panel, close-up, final emotional beat.
- 5-panel dialogue page: wide setup, speaker close-up, listener reaction, two-shot, page-end hook.
- 6-panel comedy page: setup, expectation, close-up pause, reveal, exaggerated reaction, reset/hook.
- Action page: diagonal panel, speed-line impact panel, reaction cut, detail insert, large result panel.
- Emotional page: fewer panels, more white space, close-ups on eyes/hands, one large silent or near-silent panel.
- Investigation page: establishing panel, clue insert, character reaction, comparison or memory panel, decision hook.
- Tension page: repeated narrow panels, tightening close-ups, wider gutter pause, large reveal or interruption.
- Dialogue page: maintain stable spatial blocking, alternate speaker close-ups with listener reactions, keep balloon path aligned with reading order.

## Dialogue And Balloon Placement

- Put dialogue inside speech balloons, thought balloons, caption boxes, or sound-effect lettering. Do not leave dialogue as detached prose outside the comic page.
- Before image generation, choose which exact source-derived text enters each panel as a balloon, caption, thought/inner-monologue box, or SFX.
- Keep each balloon short. Split long lines across panels or balloons.
- Place the first balloon near the top-right for right-to-left reading, then guide the eye through the page.
- Keep balloon tails pointing to the speaker. Avoid covering faces, hands, weapons, important props, or key motion.
- Keep balloon text large enough to read at normal preview size. If there is not enough space, shorten the line, move it to another panel, or request blank balloons plus a separate lettering script.
- Use caption boxes for narration and internal explanation. Use thought balloons sparingly for private thoughts.
- Use inner-monologue boxes when the source has reflective first-person narration that should feel more controlled than a thought bubble.
- Use sound effects for impact, footsteps, sudden silence, wind, heartbeat, magic, and comedic surprise.
- If the image model may garble text, ask for clean blank balloons in the artwork and provide a separate lettering script with exact text.

## Pre-Generation Storyboard Thinking

Before writing an image prompt or generating a page, decide:

- What source beat this page covers, and what must be understood without reading the original article.
- Whether this is a full-chapter page or a sample/excerpt page. Full-chapter pages must preserve the chapter's required beat chain; sample pages must be labeled as samples.
- What the page's base grid is, which panel is the focus panel, and why the layout supports the story beat.
- How this page's layout differs from the previous page in panel count, silhouette, focus-panel placement, or panel-size rhythm.
- Which panel opens the page, which panel delivers the emotional or comic turn, and which panel creates the page-end hook.
- Where speech balloons, caption boxes, thought/inner-monologue boxes, and SFX sit in the reading path.
- Which source lines are quoted, which are compressed, and which are omitted for pacing.
- Whether text should be rendered directly in the image or left as clean blank lettering areas for later compositing.
- Whether any chapter/EPUB illustration should be colorized and used as a splash panel, insert panel, memory panel, chapter opener, or visual reference.
- Whether panel density will harm clarity. If faces, hands, or text would become too small, split the beat into another page or convert the page into fewer larger panels. Do not solve clarity by removing core plot, clues, major dialogue, or emotional turns.
- Which transition type connects each panel to the next, especially when shifting subject, time, location, or emotional rhythm.
- Which project character references from `roleMessage/images` and `roleMessage/characters` are needed to keep the page consistent.
- Whether `styleProfile.md` sets a style, palette, lettering policy, or forbidden artifacts for this chapter.
- Confirm that page/panel numbers remain only in planning metadata and are not drawn into the artwork.
- For continuing scenes, define the scene blocking map: fixed landmarks, bed/table/door/window orientation, character positions, facing directions, eyelines, and camera axis.
- Confirm that a continuing panel/page inherits the previous spatial arrangement. Change positions only when a movement panel shows the change.

## Camera And Acting

- Show character intent through posture, eye direction, hand position, distance, and silhouette.
- Use reaction shots after surprising lines; do not show only the speaker.
- Preserve the 180-degree rule in dialogue scenes. Keep characters on the same screen side unless an intentional axis change is planned.
- When varying camera distance, keep the underlying blocking stable: a close-up may crop landmarks, but it must not imply that the speaker moved from bedside to bed foot or swapped sides.
- Use inserts for story clues: emblem, wound, stolen object, sunlight, dust, animal paw, clock, map, or door.
- For comedy, use contrast: serious face against absurd reveal, tiny chibi reaction panel, exaggerated sweat drop, or abrupt close-up.
- For tension, tighten the camera, reduce background detail, increase black fills, and use narrow gutters.

## Quality Gate

- The reader can follow the page without reading the source article.
- Each panel advances action, emotion, clue, or rhythm.
- The full page sequence preserves the source beat chain; clarity improvements must come from page expansion or better layout, not plot simplification.
- The panel layout has a readable hierarchy, a clear focus panel, deliberate panel-size rhythm, coherent gutters, and an unambiguous reading path.
- Across multi-page batches, page silhouettes vary enough to avoid mechanical repetition while preserving continuity and clarity.
- Dialogue order matches reading direction.
- The page has a visual hook and not just exposition.
- Character identity anchors remain visible on the panels where the character appears.
- Key faces, gestures, balloons, and SFX remain clear at normal preview size; if not, revise with fewer panels, larger close-ups, stronger gutters, or shorter text.
- Any colorized novel illustration uses the established character palette and does not contradict the chapter scene.
- The page has no visible page number, bottom-left number box, corner numeric label, watermark, signature, or UI-like badge inside the artwork.
- Scene geography remains coherent across panels and pages: fixed landmarks and character positions do not drift without visible movement.
