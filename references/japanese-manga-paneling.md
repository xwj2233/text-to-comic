# Japanese Manga Paneling Reference

Use these rules when planning or generating manga pages.

## Page Rhythm

- Start a scene with an establishing panel unless the scene intentionally begins in confusion.
- Alternate wide shots, medium shots, close-ups, reaction shots, and detail inserts.
- Use large panels for emotional turns, reveals, physical impact, or quiet pauses.
- Use small narrow panels for quick reactions, eye movements, hand details, and comedic beats.
- Preserve a clear reading path. For Japanese manga style, default to right-to-left unless the user asks otherwise.
- End each page with a hook: a choice, interruption, reveal, expression change, or physical movement into the next scene.

## Common Koma-Wari Patterns

- 4-panel quiet page: establishing panel, interaction panel, close-up, final emotional beat.
- 5-panel dialogue page: wide setup, speaker close-up, listener reaction, two-shot, page-end hook.
- 6-panel comedy page: setup, expectation, close-up pause, reveal, exaggerated reaction, reset/hook.
- Action page: diagonal panel, speed-line impact panel, reaction cut, detail insert, large result panel.
- Emotional page: fewer panels, more white space, close-ups on eyes/hands, one large silent or near-silent panel.

## Dialogue And Balloon Placement

- Put dialogue inside speech balloons, thought balloons, caption boxes, or sound-effect lettering. Do not leave dialogue as detached prose outside the comic page.
- Before image generation, choose which exact source-derived text enters each panel as a balloon, caption, thought/inner-monologue box, or SFX.
- Keep each balloon short. Split long lines across panels or balloons.
- Place the first balloon near the top-right for right-to-left reading, then guide the eye through the page.
- Keep balloon tails pointing to the speaker. Avoid covering faces, hands, weapons, important props, or key motion.
- Use caption boxes for narration and internal explanation. Use thought balloons sparingly for private thoughts.
- Use inner-monologue boxes when the source has reflective first-person narration that should feel more controlled than a thought bubble.
- Use sound effects for impact, footsteps, sudden silence, wind, heartbeat, magic, and comedic surprise.
- If the image model may garble text, ask for clean blank balloons in the artwork and provide a separate lettering script with exact text.

## Pre-Generation Storyboard Thinking

Before writing an image prompt or generating a page, decide:

- What source beat this page covers, and what must be understood without reading the original article.
- Which panel opens the page, which panel delivers the emotional or comic turn, and which panel creates the page-end hook.
- Where speech balloons, caption boxes, thought/inner-monologue boxes, and SFX sit in the reading path.
- Which source lines are quoted, which are compressed, and which are omitted for pacing.
- Whether text should be rendered directly in the image or left as clean blank lettering areas for later compositing.
- Whether any chapter/EPUB illustration should be colorized and used as a splash panel, insert panel, memory panel, chapter opener, or visual reference.
- Which project character references from `roleMessage/images` and `roleMessage/characters` are needed to keep the page consistent.

## Camera And Acting

- Show character intent through posture, eye direction, hand position, distance, and silhouette.
- Use reaction shots after surprising lines; do not show only the speaker.
- Use inserts for story clues: emblem, wound, stolen object, sunlight, dust, animal paw, clock, map, or door.
- For comedy, use contrast: serious face against absurd reveal, tiny chibi reaction panel, exaggerated sweat drop, or abrupt close-up.
- For tension, tighten the camera, reduce background detail, increase black fills, and use narrow gutters.

## Quality Gate

- The reader can follow the page without reading the source article.
- Each panel advances action, emotion, clue, or rhythm.
- Dialogue order matches reading direction.
- The page has a visual hook and not just exposition.
- Character identity anchors remain visible on the panels where the character appears.
- Any colorized novel illustration uses the established character palette and does not contradict the chapter scene.
