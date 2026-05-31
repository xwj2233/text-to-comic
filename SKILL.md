---
name: text-to-comic-pages
description: Convert articles, chapter files, EPUB/TXT/WebP inputs, plots, scripts, outlines, reference images, roleMessage character folders, and embedded novel illustrations into consistent Japanese manga or comic page plans, dialogue scripts, panel layouts, pre-generation storyboard reasoning, lettering plans, image-generation prompts, and generated pages. Use when the user asks for 文生漫画, 漫画分页, 根据小说章节/epub/txt/webp生成漫画, 从参考图提取角色信息, roleMessage/images, roleMessage/characters, 给小说插画上色并加入漫画, 保持角色一致性, 日漫分镜, 对话气泡, 旁白框, 内心框, 拟声词, 分镜脚本, page-by-page comic prompts, or multi-page story comics based on existing characters.
---

# Text To Comic Pages / 文生漫画分页

## Overview

中文：把小说章节、文章、剧本、参考图、角色设定和章节内插画转成“可连续生成”的漫画分页。必须先理解剧情、整理角色、规划分镜和入画文字，再生成图片。

English: Convert chapters, prose, scripts, reference images, character sheets, and embedded novel illustrations into continuity-safe comic pages. Always understand the story, build character references, plan panels and lettering, then generate images.

Create a continuity-first manga workflow from text and reference images. Always separate stable character identity from per-scene expression, costume damage, pose, lighting, camera changes, and lettering.

Spatial continuity rule: for every scene that spans multiple panels or pages, create a scene blocking map before image generation. Lock fixed landmarks, character positions, facing directions, camera axis, and bed/table/door/window orientation. Do not let characters drift from bedside to bed foot, left side to right side, or near/far positions unless the storyboard explicitly includes movement.

Default to Japanese manga page grammar: varied panel sizes, readable page flow, establishing shots, close-ups, reaction cuts, silent pauses, sound effects, and page-turn hooks. Do not create silent image-only pages when the source text contains dialogue unless the user explicitly requests no text.

Panel layout rule: every storyboard must include a page-level panel layout plan before image generation. Decide the reading path, base grid, focus panel, panel weight, gutter rhythm, border style, transition type between panels, balloon path, and whether the page uses standard rectangles, stretched panels, inset panels, overlap, bleed, borderless panels, or deliberate white space. Layout choices must serve story importance, pacing, emotion, and clarity, not decoration.

Layout variation rule: clarity must not collapse every page into the same safe grid. For multi-page generation, create a layout variation matrix before prompts. Adjacent pages should use visibly different page silhouettes, focus-panel positions, panel counts, or panel-size rhythms unless the story intentionally needs a repeated rhythm. Do not repeat the same four-horizontal-panel stack across a batch as a default.

默认视觉风格：除非用户明确要求黑白、灰阶、复古网点或印刷漫画风，否则生成图片不能是单纯黑白/灰阶。应使用基于角色设定和参考图的彩色漫画/动画插画风，或至少使用明确的色彩层次、环境光和角色固有色。构图应稳定、镜头关系清楚，人物轮廓和动作线条要流畅，避免僵硬姿势、断裂线稿、脏乱涂抹和过度粗糙的速写感。

Default visual style: unless the user explicitly asks for monochrome, grayscale, vintage screentone, or print-manga styling, generated images must not be purely black-and-white or grayscale. Use color manga/anime illustration rendering based on character references, or at minimum clear color hierarchy, environmental lighting, and character-local colors. Composition must be stable with clear camera relationships, smooth character silhouettes, and flowing action/linework; avoid stiff posing, broken line art, muddy smears, or overly rough sketch texture.

Clarity rule: treat unclear output as a fixable quality failure even when the plot and composition are acceptable. If a page would score around `3-3.5/5` but feels blurry, crowded, or hard to read, run a clarity pass: reduce panel/text density, enlarge key panels and faces, strengthen gutters and balloon spacing, request sharp clean linework, and specify high-resolution high-clarity PNG output.

Plot completeness rule: do not make the comic clearer by simplifying away the story. For a full chapter, preserve the chapter's required event chain, cause and effect, major dialogue exchanges, emotional turns, clues, reveals, and scene transitions. If the page becomes crowded, split the beat into more pages or panels across pages instead of deleting or flattening plot content. Only label an output as a sample, preview, excerpt, or quality check when it intentionally covers less than the full chapter.

Canvas rule: do not render page numbers, panel numbers, chapter numbers, black number boxes, corner labels, watermarks, QR codes, signatures, UI badges, or any numeric identification marks inside the comic artwork. Page order belongs only in filenames, `manifest.json`, and planning documents unless the user explicitly asks for visible page numbers.

Before generating any image, think through and write the page's storyboard structure: source beat, panel purpose, camera rhythm, reading order, balloon/caption/thought/SFX placement, and the exact text to include. Do not call an image generator until this pre-generation plan exists for the page being generated.

## Workflow

1. Collect inputs:
   - Article, chapter, outline, scene text, pasted prose, or uploaded chapter file.
   - Supported chapter/source inputs: `.txt`, `.md`, `.epub`, `.webp`/`.wepb` image references, extracted images, and user-pasted text. If a file type cannot be parsed with available tools, explain the blocker and ask for a converted `.txt` or extracted images.
   - Reference images for existing characters, costumes, locations, props, or mood.
   - Project character image folder: default to `roleMessage/images` relative to the project root when present.
   - Project character setting folder: default to `roleMessage/characters` relative to the project root when present.
   - Optional style profile: read `styleProfile.md` from the project root or chapter folder when present. Use it for rendering style, palette, linework, lettering strategy, aspect ratio, and forbidden visual artifacts.
   - Existing scene continuity files when present, especially `scene_blocking.md`, `storyboard.md`, `manifest.json`, and `continuity.md`.
   - Target style, page count, panel count, aspect ratio, on-page text language, reading direction, and whether the output should be a storyboard, prompts, or generated images.

2. Resolve project character materials / 读取项目角色资料:
   - 中文：生成图片前，优先读取项目中的 `roleMessage/images` 和 `roleMessage/characters`。把角色图作为外观锚点，把角色设定作为身份、性格、关系和禁改项来源。
   - English: Before image generation, prefer project-local `roleMessage/images` and `roleMessage/characters`. Treat character images as visual anchors and character sheets as sources for identity, personality, relationships, and forbidden changes.
   - Match character image files to character setting files by filename, visible name, alias, or user-provided mapping.
   - If multiple images exist for one character, classify them as main reference, costume variant, expression reference, or chapter-specific illustration.
   - Do not replace stable character anchors with a single chapter illustration unless the user says the illustration is the new canon design.

3. Extract EPUB/chapter assets / 解析章节文件:
   - For `.epub`, extract chapter text in reading order and collect embedded illustrations before page planning.
   - Preserve the chapter title, section order, image order, captions/alt text if available, and nearby text around each embedded illustration.
   - Treat uncolored novel illustrations as source references to be colorized and adapted into manga pages, not as final page art by default.
   - When incorporating an embedded illustration, decide whether it becomes a splash panel, insert panel, memory panel, cover-like chapter opener, or a reference for a normal comic panel.
   - Colorize embedded illustrations consistently with the character bible: hair, eyes, outfit palette, skin tone, props, mood lighting, and scene time. Preserve line-art composition unless adaptation is needed for panel flow.

4. Extract a character bible before planning pages:
   - Inspect each reference image first when available.
   - Record only visible or user-provided facts: body type, face shape, hair, eyes, costume, palette, accessories, signature props, age impression, personality cues, and forbidden changes.
   - If identity, name, backstory, or relationship is not provided, label it as unknown instead of inventing it.
   - Assign a stable short ID to each recurring character, such as `CHAR_A`, `CHAR_B`, and keep that ID in every page prompt.
   - Create a chapter character appearance table: character ID, first page/panel, costume state, emotional state, carried objects, injuries, relationship changes, and whether a character appears only in dialogue, memory, or illustration.

5. Convert the article into story beats and source text candidates:
   - Preserve the article's core plot order, cause and effect, emotional turning points, and named events.
   - For full-chapter generation, preserve all required story beats. Do not collapse the chapter into only a few representative scenes unless the user explicitly asks for a sample, trailer, digest, or quality-check excerpt.
   - Remove narration that cannot be shown visually unless it can be converted into action, expression, environment, prop, or readable dialogue.
   - Extract quoted dialogue, speaker intent, interruptions, reactions, and internal monologue.
   - Extract candidate text from the source into four buckets:
     - **Speech balloons**: spoken lines, arguments, questions, jokes, warnings, and interruptions.
     - **Caption boxes**: compressed narration, time/place shifts, exposition needed for readability, and source prose that cannot be spoken naturally.
     - **Thought balloons or inner-monologue boxes**: private thoughts, realizations, hesitation, embarrassment, fear, or comic self-commentary.
     - **Sound effects**: impacts, movement, silence, heartbeat, magic, footsteps, fabric, wind, comedic shock, and sudden turns.
   - Summarize long source prose into short comic-readable text. Preserve the original meaning and emotional tone, but avoid copying large paragraphs into panels.
   - Compress long prose into short balloon-sized lines. Keep each balloon concise, usually one sentence or one emotional phrase.
   - Split beats into pages by scene change, emotional peak, reveal, action climax, or transition.
   - When shortening text, compress wording only, not plot logic. Keep the information needed to understand why the next scene happens.

6. Build the pre-generation storyboard plan:
   - For each page, define page purpose, setting, active characters, continuity notes, panel list, key dialogue or captions, and ending hook.
   - For each page, define a panel layout plan before panel content: reading direction, base grid, main focus panel, secondary panels, panel-size rhythm, gutter/white-space strategy, border style, overlap/bleed usage, balloon path, and page-end hook.
   - For multi-page batches, create a layout variation matrix before writing individual prompts. Record each page's panel count, page silhouette, focus-panel location, layout family, and why it differs from adjacent pages.
   - Avoid repetitive page silhouettes. Do not use the same stacked horizontal layout, identical 4-panel grid, identical focus-panel placement, or identical panel-size rhythm for more than two consecutive pages unless the repeated structure is an intentional mood, routine, countdown, or deadpan-comedy effect.
   - Choose layout patterns intentionally:
     - Use regular grids for calm dialogue, exposition, steady investigation, and easy readability.
     - Use one large anchor panel plus smaller setup/reaction panels for reveals, emotional turns, scene openings, or action payoff.
     - Use small repeated panels for quick actions, fast exchanges, countdown tension, or controlled pauses.
     - Use wide horizontal panels for calm, distance, landscape, silence, and spacious emotion.
     - Use tall vertical panels for height, falling, pressure, sudden appearance, or rising tension.
     - Use diagonal, jagged, border-breaking, overlap, or bleed panels only when the story calls for speed, chaos, shock, simultaneity, or emotional rupture.
     - Use borderless panels and larger white space for dreams, memories, expanded emotion, time passing, or a slowed contemplative beat.
   - Assign panel transitions deliberately: moment-to-moment, action-to-action, subject-to-subject, scene-to-scene, aspect-to-aspect, or non-sequitur. Prefer action-to-action for plot movement, subject-to-subject for dialogue/reactions, scene-to-scene for time/place jumps, and aspect-to-aspect for Japanese manga atmosphere or emotional stillness.
   - Before planning pages for a scene, create or update a scene blocking map:
     - Fixed room landmarks: bed head, bed foot, window, door, dresser, desk, walls, light source, floor direction.
     - Character positions: who is in bed, who stands beside the bed, who is at the bed foot, who is near the door/window, who is foreground/background.
     - Facing directions and eyelines: who faces whom, who looks toward camera, and where the speaker's body is oriented.
     - Camera axis and 180-degree rule: keep the viewer on a consistent side of the action unless an intentional axis change is described.
     - Allowed movement: only change positions when a panel explicitly shows the character walking, turning, sitting, standing, or moving around the object.
   - Use Japanese manga paneling patterns from `references/japanese-manga-paneling.md`: panel rhythm, close-up/reaction alternation, gutters, speech balloon placement, and page-turn reveals.
   - For each panel, explicitly decide: panel shape, camera distance, action, expression, visual clue, reading order, and lettering slots.
   - Keep the reading flow unambiguous. For Japanese manga, default to right-to-left and top-to-bottom; arrange panel blocks, character eyelines, motion direction, and balloon order so readers never need to guess the next panel.
   - Ensure every page or facing-page pair has at least one focus panel. If all panels feel equal, enlarge or stretch the story's most important beat. If a page exceeds about 7 panels, check whether readability suffers and split the content unless the dense rhythm is intentional.
   - When clarity requires 3-5 panels, still vary the page silhouette: for example, use a wide top anchor plus two lower panels, a tall side panel plus stacked reactions, a large bottom hook, a 2x2 grid, a central close-up with side inserts, or a borderless emotional panel.
   - Assign every selected source-derived line to a concrete panel and lettering type: speech balloon, caption box, thought balloon, inner-monologue box, or SFX. Do not leave required text outside the panel plan.
   - Balance text density: prefer 0-2 balloons per normal panel, 1 short caption or thought box per quiet panel, and 1-3 large SFX marks only where they support action or comedy.
   - Plan for visual clarity before image generation. If a page contains many characters, many balloons, or subtle expressions, prefer fewer larger panels over dense compression. For quality-check samples, default to 3-5 panels per page unless the user asks for a packed page. Reserve enough space for faces, hands, key props, balloons, and gutters.
   - Preserve plot completeness while improving clarity. If fewer larger panels cannot cover the beat, add pages, split the beat, or continue the scene on the next page; do not remove core events, major dialogue, clues, or emotional turns just to keep the page count small.
   - Keep recurring visual anchors: hairstyle, costume shapes, colors, props, scars, jewelry, and silhouette.
   - Track continuity changes explicitly: wounds, wet clothes, missing props, time of day, weather, emotional state, location, room orientation, object positions, character positions, and camera side.
   - Do not reserve any visible canvas area for page numbers or page-identification marks. If panel labels are needed for planning, keep them in the plan only, not in the artwork.

7. Run the pre-generation gate:
   - Confirm the page has a clear source beat, panel sequence, visual rhythm, and lettering map before image generation.
   - Confirm the page inherits the previous page or previous panel's scene blocking map. If a character changes position, confirm that a visible movement panel explains the change.
   - Confirm speech, captions, thoughts, and SFX are extracted from or faithfully summarized from the source text.
   - Confirm every major spoken exchange in the source appears as dialogue balloons unless intentionally compressed into a caption or omitted for pacing.
   - Confirm chapter coverage: every required source beat is assigned to a page, intentionally omitted as non-essential, or explicitly deferred. For full-chapter tasks, do not proceed to generation if the plan only covers a sample while the user asked for the chapter.
   - Confirm clarity readiness: key faces are large enough, text boxes have enough empty space, panel count is not too dense for the target image size, gutters are clear, and the prompt asks for sharp high-resolution output.
   - If the image model cannot render reliable text, still plan the exact text, request clean blank balloons/caption boxes/SFX spaces in the artwork, and keep the lettering script ready for compositing.

8. Write image-generation prompts:
   - Start each page prompt with the same character bible anchors.
   - Add only scene-specific changes after stable anchors.
   - Include referenced local materials when available: character image paths from `roleMessage/images`, character setting paths from `roleMessage/characters`, and any extracted EPUB illustration paths used by the page.
   - Include a concise spatial continuity block in every page prompt: room layout, bed/table/door/window orientation, character positions, facing directions, camera side, and what must remain unchanged from the previous page.
   - Include a concise panel layout block in every page prompt: base grid, panel count, focus panel, panel-size rhythm, gutter/white-space strategy, reading path, transition types, balloon path, and any intentional bleed/overlap/borderless/diagonal panels.
   - Include an anti-repetition line for batches: state how this page's layout differs from the previous page and forbid the image model from using the same stacked horizontal grid unless intentionally requested.
   - Specify comic page layout, panel count, reading direction, camera angles, color/rendering style, smooth linework quality, tone, speech balloons, thought balloons, captions, and sound effects. State that the page should not be purely black-and-white/grayscale unless the user explicitly requested that style.
   - Add clarity instructions to every final image prompt: high-resolution high-clarity PNG, sharp foreground characters, clean anti-aliased linework, crisp panel borders, readable balloon text, large enough faces and hands, generous gutters, uncluttered backgrounds behind text, and no low-resolution blur or over-compressed tiny panels.
   - Include exact short on-page dialogue/caption/thought/SFX text in the prompt for each panel when generating images. If the image model cannot render text reliably, request clean blank balloons inside the art and provide a separate lettering script mapped to panel numbers.
   - If using an embedded uncolored illustration, state whether to preserve it as line art and colorize it, redraw it as a manga panel, or use it as a visual reference for a new panel.
   - Explicitly state: no visible page numbers, no bottom-left number boxes, no corner numeric labels, no watermarks, no signatures, and no UI-like badges inside the comic canvas.
   - Include a negative prompt for character drift, wrong hair, wrong costume, extra limbs, unreadable text, misplaced balloons, inconsistent props, identity changes, pure black-and-white/grayscale output when not requested, stiff composition, broken linework, rough messy sketch artifacts, low-resolution blur, fuzzy faces, cramped tiny panels, visible page numbers, bottom-left number markers, corner labels, watermarks, and signatures.

9. Verify consistency:
   - Compare every page prompt against the character bible and previous page continuity.
   - Flag missing references, contradictions, unsupported additions, missing dialogue, missing story beats, over-simplified plot, unreadable balloon risk, pure black-and-white/grayscale drift when color was expected, spatial blocking drift, room layout changes, unexplained character position changes, broken 180-degree axis, stiff or broken linework, visible page-number artifacts, bottom-left number boxes, watermarks, signatures, or page-flow problems before generating final prompts or images.
   - If actual images are generated, inspect outputs and revise prompts where character identity, costume, or key plot beats drift.
   - Score each generated or planned page from 1-5 for character consistency, plot fidelity, plot completeness/chapter coverage, panel layout intent, layout variation across adjacent pages, spatial continuity, panel flow, lettering readability, image clarity, style adherence, image cleanliness, no canvas number marker, and illustration colorization consistency when relevant. Treat `3.5/5` as the baseline for a good and usable page with minor fixable issues. Rewrite the prompt before final delivery when the overall score is below `3.5`, or when there are critical identity, plot, missing-beat, unreadable-lettering, spatial-continuity, incoherent/repetitive panel layout, forbidden canvas-marker, or severe clarity failures. A page can be visually good at `3.5` while still needing a clarity pass, such as enlarging panels, splitting dense beats into more pages, varying page silhouettes, reducing text density, or removing an accidental page number.
   - At chapter end, write or update a continuity archive for the next chapter: final location, time, character states, costume/injury state, held objects, relationships, known information, unresolved plot hooks, and the next chapter's required carry-over.

10. Finalize generated page files:
   - After all images for the requested chapter, batch, or quality-check excerpt are generated and accepted, create `comicPage/` directly under the same chapter folder, for example `comic/<work_or_volume>/<chapter_folder>/comicPage/`.
   - Copy every final manga page from `pages/` into `comicPage/` in story order. Preserve global sequential filenames such as `1.png`, `2.png`, `3.png`, and so on; do not draw these numbers into the artwork.
   - Treat `pages/` as the working/final output source and `comicPage/` as the ordered delivery mirror. Copy files; do not move them.
   - If `comicPage/` already exists, overwrite only the current generated page filenames. Do not delete unrelated or extra files unless the user explicitly asks for a clean mirror.
   - Record the `comicPage/` copy path in `manifest.json` or `quality_report.md` when images are generated.

## Project Output Convention

When creating comic adaptation files for a local project, default to this structure unless the user specifies another one:

- Put all chapter files and generated files under `comic/<work_or_volume>/<chapter_folder>/` in the current project.
- Each chapter folder should contain `README.md`, `plot.md`, `storyboard.md`, `page_prompts.md`, and a `pages/` directory for final image outputs.
- Each chapter folder should also contain `character_appearances.md`, `scene_blocking.md`, `continuity.md`, `manifest.json`, and `quality_report.md` when generating or planning a full chapter.
- After image generation finishes, each chapter folder should contain `comicPage/`, an ordered copy of all generated manga page PNGs for easy review or export.
- A project or chapter may contain `styleProfile.md`; use it to control color style, linework, target resolution, lettering policy, panel border style, and forbidden artifacts.
- Final manga page images must follow the story order and use global sequential PNG filenames: `1.png`, `2.png`, `3.png`, and so on. Do not reset numbering inside each chapter unless the user explicitly asks.
- Place each generated page image in the corresponding chapter's `pages/` directory, for example `comic/volume02/03_chapter_title/pages/12.png`.
- After all pages are generated, copy the accepted final images to the corresponding chapter's `comicPage/` directory in the same order, for example `comic/volume02/03_chapter_title/comicPage/12.png`.
- Never draw the page number from the filename into the artwork. Filenames and `manifest.json` identify page order; the comic canvas itself must stay free of numeric page markers.
- Require high-resolution, high-clarity PNG output. Include a target such as `2480x3508 px or higher` in page prompts, manifests, and generation specs unless a different size is requested. If the available image generator does not expose an exact size parameter, still put the target resolution and clarity requirements into the prompt, then save the best output as PNG.
- Keep stable character identity in the character bible; write only scene-specific expression, injury, pose, lighting, and continuity changes in chapter/page files.
- When a project has `roleMessage/images` and `roleMessage/characters`, do not duplicate those source references into the chapter folder unless needed for a portable package. Reference them by path in plans and prompts.
- For EPUB chapters, store extracted chapter text and embedded illustrations under the chapter folder, for example `source_text.md` and `epub_images/`, unless the user asks to keep everything in memory only.

## Copyable User Prompt / 可复制用户提示词

When the user asks how to prompt another AI, provide or adapt the bilingual template in `references/user-prompt-template.md`.

Use this template as a behavioral contract when processing new chapters:

- 中文：我会上传或粘贴一章小说，你必须先读取 `roleMessage/images` 和 `roleMessage/characters` 的角色图与设定，再解析章节文本和章节插画，先输出剧情拆分、分镜结构和入画文字计划，然后逐页生成漫画提示词或图片。
- English: I will upload or paste one novel chapter. First load character images and character sheets from `roleMessage/images` and `roleMessage/characters`, then parse chapter text and embedded illustrations, output story beats, panel plans, and lettering plans, then generate page prompts or images page by page.

## Output Shape
For planning-only tasks, provide:

```markdown
## Character Bible
...

## Story Beat Split
...

## Text Extraction And Lettering Decisions
...

## Page Plan
...

## Chapter Character Appearance Table
...

## Dialogue And Lettering Script
...

## Page Prompts
...

## Illustration Colorization Plan
...

## Manifest
...

## Chapter Continuity Archive
...

## Quality Report
...

## Consistency Check
...
```

For image-generation tasks, first provide or internally prepare the page's pre-generation storyboard and lettering plan, then generate one page at a time unless the user explicitly asks for a contact sheet or all pages in one image. Keep the prompt for each page self-contained and include the page's dialogue balloons, caption boxes, thought boxes, SFX, character-reference paths, character-setting paths, style profile summary, and any EPUB illustration reference paths or colorization instructions used by that page. Prompts must explicitly forbid visible page numbers, bottom-left number boxes, corner labels, watermarks, and signatures inside the artwork.

## References

- Use `references/comic-template.md` when a structured character bible, page plan, or prompt format is useful.
- Use `references/consistency-rules.md` when handling many pages, many characters, or strict reference-image consistency.
- Use `references/japanese-manga-paneling.md` whenever the user asks for manga, 日漫, 分镜, 对话气泡, or generated page images.
- Use `references/user-prompt-template.md` when the user wants a reusable prompt/template for other chapters, pasted text, or uploaded `.txt`/`.epub`/`.webp` source files.

