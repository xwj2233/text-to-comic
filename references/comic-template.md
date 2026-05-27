# Comic Planning Template

## Project Inputs / 项目输入

```yaml
project_inputs:
  project_root: ""
  character_image_dir: "roleMessage/images"
  character_setting_dir: "roleMessage/characters"
  chapter_source:
    type: pasted_text | txt | md | epub | webp | extracted_images
    path: ""
    chapter_title: ""
  extracted_epub_assets:
    text_output: "comic/<work>/<chapter>/source_text.md"
    image_dir: "comic/<work>/<chapter>/epub_images"
    image_count: 0
```

中文：优先使用项目内 `roleMessage/images` 的角色图和 `roleMessage/characters` 的角色设定。
English: Prefer project-local `roleMessage/images` for character images and `roleMessage/characters` for character sheets.

## Character Bible

```yaml
characters:
  - id: CHAR_A
    name: unknown
    source_reference:
      character_images:
        - "roleMessage/images/<file>"
      character_settings:
        - "roleMessage/characters/<file>"
      chapter_illustrations:
        - "comic/<work>/<chapter>/epub_images/<file>"
    stable_identity:
      age_impression: ""
      body_type: ""
      face: ""
      hair: ""
      eyes: ""
      skin_tone: ""
      costume: ""
      palette: ""
      accessories: ""
      signature_props: ""
      silhouette: ""
    personality_cues: ""
    relationships: ""
    canon_palette:
      hair: ""
      eyes: ""
      skin: ""
      outfit: ""
      props: ""
    forbidden_changes:
      - "Do not change hairstyle, core costume silhouette, signature prop, or palette unless the story explicitly requires it."
    scene_variable:
      expression: ""
      pose: ""
      damage_or_weathering: ""
      lighting: ""
```

## Story Beat Split

```yaml
story_beats:
  - beat: 1
    source_excerpt: ""
    visual_action: ""
    emotional_turn: ""
    required_characters: []
    continuity_change: ""
```

## EPUB Illustration Inventory / EPUB 插画清单

Use this when the chapter file contains embedded black-and-white or uncolored illustrations.

```yaml
chapter_illustrations:
  - id: ILLUS_001
    source_path: "comic/<work>/<chapter>/epub_images/<file>"
    nearby_text_excerpt: ""
    likely_scene_beat: ""
    visible_characters: ["CHAR_A"]
    composition_summary: ""
    use_in_comic: splash_panel | insert_panel | memory_panel | chapter_opener | visual_reference | omit
    colorization_plan:
      preserve_line_art: true
      palette_source: "character bible"
      lighting: ""
      changes_allowed: "crop/reframe only as needed for panel flow"
```

## Text Extraction And Lettering Decisions

Use this before any image generation call.

```yaml
source_text_map:
  - source_order: 1
    source_excerpt: ""
    meaning_summary: ""
    selected_for_page: true
    lettering_type: speech | thought | inner_monologue | caption | sfx | omitted
    speaker: CHAR_A | narrator | environment
    final_panel_text: "Short text to place in the comic."
    reason: "Why this text is needed for plot, emotion, rhythm, or clarity."
    compression_note: "How the original line was shortened or adapted."
```

```yaml
pre_generation_storyboard:
  page: 1
  source_beat: ""
  page_reading_direction: right-to-left
  page_rhythm: "wide setup -> close-up -> reaction -> reveal/hook"
  text_density: "light | medium | heavy"
  lettering_policy: "render exact text | blank balloons plus external lettering script"
  references_used:
    character_images: []
    character_settings: []
    chapter_illustrations: []
  panels:
    - panel: 1
      role: "establishing / action / reaction / detail / emotional turn / hook"
      camera: "wide / medium / close-up / detail"
      panel_shape: "standard rectangle / tall vertical / wide horizontal / inset / diagonal action panel / full-bleed splash"
      visual_content: ""
      illustration_use:
        illustration_id: ""
        mode: "none | colorize_preserve_line_art | redraw_as_panel | use_as_reference"
      required_lettering:
        - type: speech | thought | inner_monologue | caption | sfx
          speaker: CHAR_A
          text: ""
          placement: "top-right / upper-left / near speaker / caption box at top / large background SFX"
          must_not_cover: "faces, hands, key prop, impact point"
```

## Dialogue And Lettering Script

```yaml
dialogue_script:
  - page: 1
    panel: 1
    type: speech | thought | inner_monologue | caption | sfx
    speaker: CHAR_A
    text: "Short line suitable for one balloon."
    balloon_shape: normal | whisper | shout | thought | inner_box | caption_box | jagged_sfx
    placement: "top-right / upper-left / near speaker / across gutter"
    note: "Keep balloons clear of faces and key action."
```

## Page Plan

```yaml
pages:
  - page: 1
    purpose: ""
    setting: ""
    time_weather: ""
    active_characters: ["CHAR_A"]
    continuity_from_previous: ""
    panels:
      - panel: 1
        shot: "wide / medium / close-up / detail"
        panel_shape: "standard rectangle / tall vertical / wide horizontal / inset / diagonal action panel / full-bleed splash"
        action: ""
        expression: ""
        dialogue_or_caption:
          - speaker: CHAR_A
            type: speech
            text: ""
            placement: ""
        sfx: ""
    page_end_hook: ""
```

## Page Prompt

```text
Comic page {page_number}, {page_size_or_aspect_ratio}, {reading_direction}, {panel_count} panels.

Project references:
- Character image directory: roleMessage/images
- Character setting directory: roleMessage/characters
- Page-specific EPUB illustrations: {ILLUS ids and paths, if any}

Character anchors:
- CHAR_A: {stable identity summary copied from character bible}
- CHAR_B: {stable identity summary copied from character bible}

Continuity:
{state carried from earlier pages}

Scene:
{setting, mood, actions, camera rhythm, panel-by-panel composition}

Illustration colorization:
{If using an embedded uncolored illustration, specify preserve line art / colorize / redraw / crop. Include palette, lighting, and what must not change.}

Lettering:
- Panel 1: {speaker}: "{short speech}", {balloon type}, {placement}
- Panel 2: Caption box: "{compressed narration}", {placement}
- Panel 3: Thought/inner-monologue box: "{private thought}", {placement}
- Panel 4: SFX: "{sound effect}", {size/shape/placement}

Style:
Japanese manga page, varied koma-wari panel layout, linework, screentone, speed lines, readable speech balloons, captions, sound effects, clear balloon tails, no loose standalone prose outside panels.

Negative prompt:
wrong character identity, changed hairstyle, changed outfit silhouette, inconsistent accessories, missing signature prop, extra fingers, extra limbs, unreadable text, misplaced balloons, balloons covering faces, random new characters, inconsistent panel borders, cropped faces
```
