---
name: text-to-comic-pages
description: Convert articles, chapter files, EPUB/TXT/WebP inputs, plots, scripts, outlines, reference images, roleMessage character folders, and embedded novel illustrations into consistent Japanese manga or comic page plans, dialogue scripts, panel layouts, pre-generation storyboard reasoning, lettering plans, image-generation prompts, and generated pages. Use when the user asks for 文生漫画, 漫画分页, 根据小说章节/epub/txt/webp生成漫画, 从参考图提取角色信息, roleMessage/images, roleMessage/characters, 给小说插画上色并加入漫画, 保持角色一致性, 日漫分镜, 对话气泡, 旁白框, 内心框, 拟声词, 分镜脚本, page-by-page comic prompts, or multi-page story comics based on existing characters.
---

# Text To Comic Pages / 文生漫画分页

## Overview

中文：把小说章节、文章、剧本、参考图、角色设定和章节内插画转成“可连续生成”的漫画分页。必须先理解剧情、整理角色、规划分镜和入画文字，再生成图片。

English: Convert chapters, prose, scripts, reference images, character sheets, and embedded novel illustrations into continuity-safe comic pages. Always understand the story, build character references, plan panels and lettering, then generate images.

Create a continuity-first manga workflow from text and reference images. Always separate stable character identity from per-scene expression, costume damage, pose, lighting, camera changes, and lettering.

Default to Japanese manga page grammar: varied panel sizes, readable page flow, establishing shots, close-ups, reaction cuts, silent pauses, sound effects, and page-turn hooks. Do not create silent image-only pages when the source text contains dialogue unless the user explicitly requests no text.

Before generating any image, think through and write the page's storyboard structure: source beat, panel purpose, camera rhythm, reading order, balloon/caption/thought/SFX placement, and the exact text to include. Do not call an image generator until this pre-generation plan exists for the page being generated.

## Workflow

1. Collect inputs:
   - Article, chapter, outline, scene text, pasted prose, or uploaded chapter file.
   - Supported chapter/source inputs: `.txt`, `.md`, `.epub`, `.webp`/`.wepb` image references, extracted images, and user-pasted text. If a file type cannot be parsed with available tools, explain the blocker and ask for a converted `.txt` or extracted images.
   - Reference images for existing characters, costumes, locations, props, or mood.
   - Project character image folder: default to `roleMessage/images` relative to the project root when present.
   - Project character setting folder: default to `roleMessage/characters` relative to the project root when present.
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

5. Convert the article into story beats and source text candidates:
   - Preserve the article's core plot order, cause and effect, emotional turning points, and named events.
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

6. Build the pre-generation storyboard plan:
   - For each page, define page purpose, setting, active characters, continuity notes, panel list, key dialogue or captions, and ending hook.
   - Use Japanese manga paneling patterns from `references/japanese-manga-paneling.md`: panel rhythm, close-up/reaction alternation, gutters, speech balloon placement, and page-turn reveals.
   - For each panel, explicitly decide: panel shape, camera distance, action, expression, visual clue, reading order, and lettering slots.
   - Assign every selected source-derived line to a concrete panel and lettering type: speech balloon, caption box, thought balloon, inner-monologue box, or SFX. Do not leave required text outside the panel plan.
   - Balance text density: prefer 0-2 balloons per normal panel, 1 short caption or thought box per quiet panel, and 1-3 large SFX marks only where they support action or comedy.
   - Keep recurring visual anchors: hairstyle, costume shapes, colors, props, scars, jewelry, and silhouette.
   - Track continuity changes explicitly: wounds, wet clothes, missing props, time of day, weather, emotional state, and location.

7. Run the pre-generation gate:
   - Confirm the page has a clear source beat, panel sequence, visual rhythm, and lettering map before image generation.
   - Confirm speech, captions, thoughts, and SFX are extracted from or faithfully summarized from the source text.
   - Confirm every major spoken exchange in the source appears as dialogue balloons unless intentionally compressed into a caption or omitted for pacing.
   - If the image model cannot render reliable text, still plan the exact text, request clean blank balloons/caption boxes/SFX spaces in the artwork, and keep the lettering script ready for compositing.

8. Write image-generation prompts:
   - Start each page prompt with the same character bible anchors.
   - Add only scene-specific changes after stable anchors.
   - Include referenced local materials when available: character image paths from `roleMessage/images`, character setting paths from `roleMessage/characters`, and any extracted EPUB illustration paths used by the page.
   - Specify comic page layout, panel count, reading direction, camera angles, line art/rendering style, tone, speech balloons, thought balloons, captions, and sound effects.
   - Include exact short on-page dialogue/caption/thought/SFX text in the prompt for each panel when generating images. If the image model cannot render text reliably, request clean blank balloons inside the art and provide a separate lettering script mapped to panel numbers.
   - If using an embedded uncolored illustration, state whether to preserve it as line art and colorize it, redraw it as a manga panel, or use it as a visual reference for a new panel.
   - Include a negative prompt for character drift, wrong hair, wrong costume, extra limbs, unreadable text, misplaced balloons, inconsistent props, and identity changes.

9. Verify consistency:
   - Compare every page prompt against the character bible and previous page continuity.
   - Flag missing references, contradictions, unsupported additions, missing dialogue, unreadable balloon risk, or page-flow problems before generating final prompts or images.
   - If actual images are generated, inspect outputs and revise prompts where character identity, costume, or key plot beats drift.

## Project Output Convention

When creating comic adaptation files for a local project, default to this structure unless the user specifies another one:

- Put all chapter files and generated files under `comic/<work_or_volume>/<chapter_folder>/` in the current project.
- Each chapter folder should contain `README.md`, `plot.md`, `storyboard.md`, `page_prompts.md`, and a `pages/` directory for final image outputs.
- Final manga page images must follow the story order and use global sequential PNG filenames: `1.png`, `2.png`, `3.png`, and so on. Do not reset numbering inside each chapter unless the user explicitly asks.
- Place each generated page image in the corresponding chapter's `pages/` directory, for example `comic/volume02/03_chapter_title/pages/12.png`.
- Require high-resolution, high-clarity PNG output. Include a target such as `2480x3508 px or higher` in page prompts, manifests, and generation specs unless a different size is requested.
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

## Dialogue And Lettering Script
...

## Page Prompts
...

## Illustration Colorization Plan
...

## Consistency Check
...
```

For image-generation tasks, first provide or internally prepare the page's pre-generation storyboard and lettering plan, then generate one page at a time unless the user explicitly asks for a contact sheet or all pages in one image. Keep the prompt for each page self-contained and include the page's dialogue balloons, caption boxes, thought boxes, SFX, character-reference paths, character-setting paths, and any EPUB illustration reference paths or colorization instructions used by that page.

## References

- Use `references/comic-template.md` when a structured character bible, page plan, or prompt format is useful.
- Use `references/consistency-rules.md` when handling many pages, many characters, or strict reference-image consistency.
- Use `references/japanese-manga-paneling.md` whenever the user asks for manga, 日漫, 分镜, 对话气泡, or generated page images.
- Use `references/user-prompt-template.md` when the user wants a reusable prompt/template for other chapters, pasted text, or uploaded `.txt`/`.epub`/`.webp` source files.

