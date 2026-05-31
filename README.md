# text-to-comic

Codex skill for turning novel chapters, articles, scripts, character references, and EPUB illustrations into continuity-safe Japanese manga page plans, lettering scripts, page prompts, and optional generated page workflows.

## What This Skill Does

- Reads project character references from `roleMessage/images`.
- Reads character settings from `roleMessage/characters`.
- Parses pasted prose, `.txt`, `.md`, `.epub`, `.webp` / `.wepb` references, and extracted chapter assets when available.
- Builds a character bible before planning pages.
- Splits source text into story beats and comic pages.
- Plans panel layout, camera rhythm, page flow, dialogue balloons, captions, thoughts, and SFX before image generation.
- Produces page-by-page image prompts with consistency checks.
- Handles embedded EPUB illustrations by matching them to nearby story beats and planning colorization or panel adaptation.

## Repository Layout

```text
.
|-- SKILL.md
|-- README.md
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- comic-template.md
    |-- consistency-rules.md
    |-- japanese-manga-paneling.md
    `-- user-prompt-template.md
```

`SKILL.md` is the skill entrypoint. The files under `references/` provide reusable templates and stricter rules for page planning, character consistency, manga paneling, and user prompts.

## Installation

Copy or clone this repository into your Codex skills directory as `text-to-comic-pages`.

Windows example:

```powershell
git clone https://github.com/xwj2233/text-to-comic.git C:\Users\<YOUR_USER>\.codex\skills\text-to-comic-pages
```

If you clone it elsewhere, make sure the final skill folder contains `SKILL.md` at the folder root:

```text
C:\Users\<YOUR_USER>\.codex\skills\text-to-comic-pages\SKILL.md
```

Restart or refresh Codex after installation so the skill can be discovered.

## When To Use

Use this skill when you want to:

- Convert a novel chapter into manga pages.
- Generate manga storyboards from `.txt`, `.md`, `.epub`, pasted text, or image references.
- Keep characters consistent across many pages.
- Use `roleMessage/images` and `roleMessage/characters` as project character anchors.
- Turn novel illustrations into colored manga panels or references.
- Produce page-by-page prompts for image generation.
- Create dialogue balloons, caption boxes, thought boxes, inner monologue boxes, and SFX plans.

Typical invocation:

```text
Use $text-to-comic-pages to turn this chapter into manga page prompts.
```

Chinese example:

```text
使用 text-to-comic-pages，把这一章小说按日漫分镜拆成漫画分页，先读取 roleMessage/images 和 roleMessage/characters，再输出角色设定、剧情拆分、分镜、入画文字和逐页图片提示词。
```

## Expected Project Inputs

Place project-level character materials here when available:

```text
roleMessage/
|-- images/
|   `-- character reference images
`-- characters/
    `-- character setting files
```

Supported chapter inputs include:

- pasted prose
- `.txt`
- `.md`
- `.epub`
- `.webp` / `.wepb` image references
- extracted chapter images

If an EPUB includes embedded illustrations, the skill should extract or list them, match each image to nearby source text, and decide whether it becomes a splash panel, insert panel, memory panel, chapter opener, normal panel reference, or omitted asset.

## Standard Workflow

1. Load `roleMessage/images` and `roleMessage/characters`.
2. Build a character bible with stable IDs such as `CHAR_A` and `CHAR_B`.
3. Parse the chapter text in source order.
4. Extract dialogue, captions, thoughts, inner monologue, and SFX candidates.
5. Split the story into beats and pages.
6. Plan each page before image generation:
   - page purpose
   - panel count
   - reading direction
   - camera distance
   - character action and expression
   - balloon/caption/SFX placement
   - page-end hook
7. Write self-contained page prompts.
8. Run a consistency check for character identity, costume, props, continuity, text coverage, and page flow.

## Default Output Convention

For local comic projects, the skill defaults to:

```text
comic/<work_or_volume>/<chapter_folder>/
|-- README.md
|-- plot.md
|-- storyboard.md
|-- page_prompts.md
|-- source_text.md
|-- epub_images/
`-- pages/
    |-- 1.png
    |-- 2.png
    `-- ...
```

Generated page images should use global sequential PNG filenames such as `1.png`, `2.png`, `3.png`. Do not reset numbering inside each chapter unless requested.

Recommended page target:

```text
2480x3508 px or higher
```

## Output Shape

For planning-only tasks, return:

```markdown
## Character Bible

## Story Beat Split

## Text Extraction And Lettering Decisions

## Page Plan

## Dialogue And Lettering Script

## Page Prompts

## Illustration Colorization Plan

## Consistency Check
```

For image-generation tasks, prepare the storyboard and lettering plan first, then generate or prompt one page at a time unless the user explicitly requests a contact sheet or batch output.

## Important Rules

- Do not generate image prompts before the page storyboard and lettering plan exist.
- Do not invent unknown identity, backstory, or relationships. Mark them as unknown.
- Do not replace stable character anchors with a single chapter illustration unless the user says that illustration is the new canon design.
- Keep each recurring character's core appearance, costume, palette, accessories, silhouette, and signature props stable.
- Keep dialogue in the manga when source text contains dialogue. Do not create silent image-only pages unless explicitly requested.
- Generate short readable simplified Chinese, Japanese, or requested-language text directly inside balloons and caption boxes when the user asks for generated comic pages with text.
- Do not leave empty balloons or rely on post-lettering unless the user explicitly asks for a separate lettering pass.
- Keep on-page text short, usually one compact sentence or phrase per balloon/caption.

## Reference Files

- `references/comic-template.md`: structured character bible, page plan, and prompt templates.
- `references/consistency-rules.md`: stricter long-form consistency rules.
- `references/japanese-manga-paneling.md`: Japanese manga page grammar and panel rhythm.
- `references/user-prompt-template.md`: reusable bilingual prompt template for other chapters or other AI tools.
