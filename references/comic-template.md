# Comic Planning Template

## Project Inputs / 项目输入

```yaml
project_inputs:
  project_root: ""
  character_image_dir: "roleMessage/images"
  character_setting_dir: "roleMessage/characters"
  style_profile: "styleProfile.md"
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

## Style Profile / 风格配置

```yaml
style_profile:
  source_path: "styleProfile.md"
  rendering: "color manga/anime illustration unless monochrome is explicitly requested"
  palette: ""
  linework: "smooth flowing linework, clean silhouettes"
  lettering_policy: "render exact text | blank balloons plus external lettering script"
  page_size: "2480x3508 px or higher"
  reading_direction: "right-to-left"
  forbidden_artifacts:
    - "visible page numbers inside artwork"
    - "bottom-left number boxes"
    - "corner numeric labels"
    - "watermarks"
    - "signatures"
    - "UI badges"
```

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
    coverage_status: required | optional | omitted_by_user_request | deferred
    coverage_note: "For full chapters, required beats must be assigned to pages instead of simplified away."
```

## Scene Blocking Map / 场景空间锚点

Use this before generating any scene that spans more than one panel or page.

```yaml
scene_blocking:
  scene_id: SCENE_001
  location: "Roswaal mansion guest bedroom"
  fixed_landmarks:
    bed_head: "left wall under window"
    bed_foot: "right side of room"
    window: "behind the bed, morning light source"
    door: "back-right wall"
    furniture: ["dresser near window", "chair near bed foot"]
  camera_axis:
    default_side: "viewer stays on Subaru's left side facing the twins"
    180_degree_rule: "do not cross the bed-to-twins axis unless the storyboard says camera crosses"
  character_positions:
    - character: CHAR_A
      position: "in bed, upper body against pillows, bed head side"
      facing: "toward Rem and Ram at bedside"
      movement_allowed: "may sit up, turn head, raise hand; does not leave bed"
    - character: CHAR_B
      position: "beside the bed near Subaru's right side, not at bed foot"
      facing: "toward Subaru"
      movement_allowed: "may lean forward or step half pace only if shown"
  continuity_locks:
    - "bed orientation stays fixed across pages"
    - "characters standing at bedside must not drift to bed foot without visible movement"
    - "window/door positions stay consistent"
```

## Chapter Character Appearance Table / 本章角色出场表

```yaml
character_appearances:
  - character: CHAR_A
    first_appearance: "page 1, panel 2"
    appears_in_pages: [1, 2, 3]
    appearance_type: direct_scene | dialogue_only | memory | illustration_only
    costume_state: ""
    emotional_state_start: ""
    emotional_state_end: ""
    carried_objects: []
    injuries_or_damage: ""
    relationship_or_knowledge_change: ""
    continuity_note_for_next_chapter: ""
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
  chapter_coverage_note: "full_chapter_required | sample_excerpt | preview_quality_check"
  scene_blocking_id: SCENE_001
  spatial_continuity_from_previous: "inherit room layout and character positions unless panel shows movement"
  page_reading_direction: right-to-left
  panel_layout:
    base_grid: "regular grid | large anchor panel + support panels | vertical stack | diagonal action | white-space emotional layout"
    focus_panel: "panel number and reason"
    panel_size_rhythm: "large -> small -> close-up -> large hook"
    gutter_strategy: "standard gutters | wide pause gutters | narrow rapid-action gutters"
    border_strategy: "standard borders | borderless memory | bleed impact | overlap inserts"
    reading_path: "right-to-left, top-to-bottom, balloon path guides the eye"
    transition_plan:
      - from_panel: 1
        to_panel: 2
        type: "moment-to-moment | action-to-action | subject-to-subject | scene-to-scene | aspect-to-aspect | non-sequitur"
        purpose: ""
  page_rhythm: "wide setup -> close-up -> reaction -> reveal/hook"
  text_density: "light | medium | heavy"
  lettering_policy: "render exact text | blank balloons plus external lettering script"
  references_used:
    character_images: []
    character_settings: []
    chapter_illustrations: []
    style_profile: ""
  panels:
    - panel: 1
      role: "establishing / action / reaction / detail / emotional turn / hook"
      camera: "wide / medium / close-up / detail"
      panel_shape: "standard rectangle / tall vertical / wide horizontal / inset / diagonal action panel / full-bleed splash"
      visual_content: ""
      spatial_position: "who is where relative to bed/window/door/other characters"
      camera_axis_note: "same side as previous panel | intentional axis change explained"
      illustration_use:
        illustration_id: ""
        mode: "none | colorize_preserve_line_art | redraw_as_panel | use_as_reference"
      required_lettering:
        - type: speech | thought | inner_monologue | caption | sfx
          speaker: CHAR_A
          text: ""
          placement: "top-right / upper-left / near speaker / caption box at top / large background SFX"
          must_not_cover: "faces, hands, key prop, impact point"
      forbidden_canvas_marks:
        - "no visible page number"
        - "no bottom-left number marker"
        - "no corner numeric label"
        - "no watermark or signature"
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
    source_beats_covered: []
    plot_completeness_note: "Do not remove required beats for clarity; split dense beats into more pages."
    setting: ""
    time_weather: ""
    active_characters: ["CHAR_A"]
    continuity_from_previous: ""
    scene_blocking_id: SCENE_001
    spatial_continuity_from_previous: ""
    panel_layout:
      base_grid: ""
      focus_panel: ""
      panel_size_rhythm: ""
      gutter_strategy: ""
      border_or_bleed_strategy: ""
      reading_path: ""
      layout_reason: "How layout supports pacing, emotion, reveal, action, or clarity."
    panels:
      - panel: 1
        shot: "wide / medium / close-up / detail"
        panel_shape: "standard rectangle / tall vertical / wide horizontal / inset / diagonal action panel / full-bleed splash"
        action: ""
        spatial_blocking: "character and object positions relative to scene landmarks"
        camera_side: "same axis as previous panel unless intentionally changed"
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
- Style profile: {styleProfile.md summary if available}

Character anchors:
- CHAR_A: {stable identity summary copied from character bible}
- CHAR_B: {stable identity summary copied from character bible}

Continuity:
{state carried from earlier pages}

Spatial continuity:
{scene blocking map summary: fixed landmarks, bed/table/door/window orientation, character positions, facing directions, camera side, and what must not change from the previous page}

Panel layout:
{reading direction, base grid, focus panel, panel hierarchy, panel-size rhythm, gutter/white-space strategy, border/bleed/overlap choices, transition types, and balloon path}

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
Color Japanese manga page unless monochrome is explicitly requested, varied koma-wari panel layout, smooth flowing linework, clean silhouettes, clear color hierarchy, controlled screentone/speed lines when useful, readable speech balloons, captions, sound effects, clear balloon tails, no loose standalone prose outside panels.

Plot completeness:
For full-chapter generation, preserve the required event chain, cause and effect, important dialogue, clues, emotional turns, reveals, and scene transitions. If clarity requires fewer panels per page, add pages or split the scene instead of deleting story beats. If this prompt is only for a sample, preview, excerpt, or quality check, label it as such in the plan and manifest.

Canvas artifact rule:
Do not render visible page numbers, panel numbers, chapter numbers, bottom-left number boxes, corner numeric labels, watermarks, signatures, QR codes, UI badges, or file/order identifiers inside the comic artwork. Page order exists only in filenames and manifest metadata.

Delivery copy:
After all requested images are generated and accepted, create `comicPage/` under the same chapter folder and copy every final PNG from `pages/` into it in story order. Preserve filenames such as `1.png`, `2.png`, `3.png`; do not move the source files and do not render these numbers on the canvas.

Negative prompt:
wrong character identity, changed hairstyle, changed outfit silhouette, inconsistent accessories, missing signature prop, pure black-and-white/grayscale output when not requested, stiff composition, broken or messy linework, extra fingers, extra limbs, unreadable text, misplaced balloons, balloons covering faces, visible page numbers, bottom-left number marker, corner labels, watermarks, signatures, UI badges, random new characters, inconsistent panel borders, cropped faces
```

## Manifest / 生成清单

```json
{
  "chapter": "",
  "page_count": 0,
  "pages": [
    {
      "page": 1,
      "output_file": "pages/1.png",
      "delivery_copy_file": "comicPage/1.png",
      "source_range": "",
      "story_beats": [],
      "characters": [],
      "character_images": [],
      "character_settings": [],
      "epub_illustrations": [],
      "style_profile": "styleProfile.md",
      "prompt_file": "page_prompts.md#page-1",
      "lettering_script": [],
      "forbidden_canvas_marks_checked": true
    }
  ]
}
```

## Chapter Continuity Archive / 章节连续性档案

```yaml
continuity:
  chapter_end_location: ""
  chapter_end_time: ""
  character_states:
    - character: CHAR_A
      location: ""
      costume_state: ""
      injuries: ""
      held_objects: []
      emotional_state: ""
      relationship_changes: ""
      known_information: []
  unresolved_hooks: []
  next_chapter_carry_over: []
```

## Quality Report / 质量评分

Use scores from 1-5. Treat `3.5/5` as a good usable baseline: the page is generally successful, readable, and worth keeping, but may have minor fixable issues. Rewrite the prompt before final delivery if the overall score is below `3.5`, or if there are critical failures in character identity, plot fidelity, lettering readability, or forbidden canvas markers. If a page is otherwise good but includes a small page-number artifact, keep the visual-quality score around `3.5` and mark `fix_required` for cleanup/removal.

```yaml
quality_report:
  - page: 1
    overall_score: 3.5
    rating_band: "good usable baseline"
    character_consistency: 5
    plot_fidelity: 5
    plot_completeness_chapter_coverage: 5
    panel_layout_intent: 5
    spatial_continuity: 5
    panel_flow: 5
    lettering_readability: 5
    style_adherence: 5
    image_cleanliness: 5
    no_canvas_number_marker: 5
    illustration_colorization_consistency: null
    issues: []
    fix_required: []
    revision_needed: false
```
