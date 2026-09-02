# StoryWeaver: Story Prompts Guide

This guide explains how to customize StoryWeaver's AI-generated stories by editing prompts, adding intermediate goals and story arcs, emulating specific author styles, and configuring better AI models.

All prompt-related settings live in **`config.json`** and can be edited online via **Menu → Edit Config Online** or by hand on the device.

---

## Table of Contents

- [1. Editing Prompts](#1-editing-prompts)
- [2. Adding Intermediate Goals & Story Arcs](#2-adding-intermediate-goals--story-arcs)
- [3. Writing Style — Emulate a Specific Author](#3-writing-style--emulate-a-specific-author)
- [4. Configuring Better AI Models](#4-configuring-better-ai-models)
- [5. Prompt Examples](#5-prompt-examples)
- [6. Theme Generation Prompts](#6-theme-generation-prompts)

---

## 1. Editing Prompts

StoryWeaver uses three key prompt fields in `config.json`:

| Field | Location | Purpose |
|-------|----------|---------|
| `story.system_prompt` | `config.json → story` | The core instructions for story generation (tells the AI how to behave) |
| `story.prompt` | `config.json → story` | The per-request prompt that includes story style, image style, language, and your custom addition |
| `promptCustomStoryAddition` | `config.json` (top level) | **Your free-text additions** — this is where you inject tone, restrictions, depth, pacing, and any other instructions |

The flow is: **system_prompt** (foundation) → **prompt** (per-request template) → **promptCustomStoryAddition** (your custom instructions appended last).

### Where to Edit

- **Recommended:** Use **Edit Config Online** from the in-app menu. All fields are editable in a web interface, no file access needed.
- **By hand:** Edit `config.json` directly on the device or via SFTP.

### Example — Adding Depth and Restriction

In `promptCustomStoryAddition`, add:

```
Write with literary depth. Use vivid sensory details — smells, textures, sounds — not just visuals. Avoid clichés like "heart pounding" or "world turned upside down." Each paragraph should advance the plot or reveal character, never filler.
```

---

## 2. Adding Intermediate Goals & Story Arcs

By default, StoryWeaver generates open-ended branching stories. You can shape the narrative into a structured arc by instructing the AI to introduce **intermediate goals** (German: *Zwischenziele*) — smaller objectives the protagonist pursues between major plot beats.

### How It Works

Add instructions to `promptCustomStoryAddition` that tell the AI to give the protagonist staged objectives:

### Example — Structured Arc with Intermediate Goals

```
Structure the story with clear intermediate goals. After each major scene, introduce a short-term objective the protagonist must pursue before reaching the next milestone. Examples:
- "Find a working radio in the ruins to call for help"
- "Convince the reluctant guild master to share the ancient map"
- "Survive three nights in the enchanted forest before the portal reopens"

Each goal should be achievable in 2-3 story segments. The story should have at least 3 intermediate goals building toward a final climax. Escalate tension with each goal — make each one harder, more personal, or more morally complex than the last.
```

### Example — Episodic Quest Structure

```
Each story segment is one episode of a larger quest. End every segment on a mini-cliffhanger or a moment of revelation. The protagonist should always have a clear active goal driving them forward — never let the story drift without direction. Rotate between action, exploration, and dialogue scenes to maintain pacing variety.
```

### Example — Multi-Act Structure

```
Follow a three-act structure across the entire playthrough:
Act I (segments 1-3): Establish the world, introduce the protagonist's flaw, and present the inciting incident.
Act II (segments 4-8): Rising complications, introduce an ally and an antagonist, force a difficult choice that changes the protagonist.
Act III (segments 9-12): Climax and resolution. The protagonist must confront their flaw to succeed.
```

---

## 3. Writing Style — Emulate a Specific Author

You can steer the AI toward the prose style of a specific author by referencing them in `promptCustomStoryAddition`. The AI will adopt their rhythm, vocabulary, sentence structure, and narrative voice.

### Example — Tolkien-esque High Fantasy

```
Write in the style of J.R.R. Tolkien: use elevated, formal prose with archaic flavor. Describe landscapes with sweeping grandeur. Include songs or fragments of verse when characters encounter ancient ruins. Name places and people with linguistic consistency — draw from Old English and Norse-sounding roots.
```

### Example — Hemingway Minimalism

```
Write in the style of Ernest Hemingway: short, declarative sentences. Sparse dialogue that carries subtext. Focus on concrete physical details — what characters see, touch, and do — not what they think or feel. Let the reader infer emotion from action. Avoid adverbs and adjectives unless absolutely necessary.
```

### Example — Pratchett-esque Satirical Fantasy

```
Write in the style of Terry Pratchett: witty, satirical narration that is simultaneously funny and deeply human. Use footnotes if they serve the humor. Include absurdist observations about everyday life projected onto a fantasy world. The tone should be warm and clever, never mean-spirited. Characters should be underestimated by the world and rise to the occasion.
```

### Example — Lovecraftian Horror

```
Write in the style of H.P. Lovecraft: dense, archaic sentences building dread through what is described as "indescribable." Use first-person unreliable narration. Describe architecture and geometry in unsettling detail. The protagonist should slowly realize the enormity of what they are facing. Avoid jump scares — build a creeping, existential unease.
```

### Example — Modern Thriller (Gillian Flynn)

```
Write in the style of Gillian Flynn: sharp, acerbic prose with a morally grey protagonist. Internal monologue is cynical and self-aware. Dialogue is clipped and loaded with double meanings. Reveal character through contradiction — what people say versus what they do. Maintain an atmosphere of quiet menace even in mundane scenes.
```

---

## 4. Configuring Better AI Models

The quality of generated stories depends heavily on the underlying AI model. StoryWeaver supports any **OpenAI-compatible** API endpoint.

### Where to Configure

Edit `config.ai.json` (or via **Edit Config Online → AI Settings**):

| Field | Purpose |
|-------|---------|
| `base_url` | API endpoint (default: Pollinations AI) |
| `api_key` | Your API key |
| `model_story` | Model used for story text generation |
| `model_image` | Model used for scene images |
| `model_speech` | Model used for text-to-speech |

### Recommended Models for Story Generation

Higher-quality models produce more coherent characters, better pacing, richer prose, and fewer logical errors:

| Model | Notes |
|-------|-------|
| `openai/gpt-5.4` | Excellent narrative coherence, strong at maintaining character voice across long stories |
| `anthropic/claude-opus-4` | Superb literary quality, nuanced character development, handles complex branching well |
| `anthropic/claude-sonnet-4` | Good balance of quality and speed for interactive stories |
| `google/gemini-2.5-pro` | Strong world-building, good at following detailed prompt instructions |
| `deepseek/deepseek-r1` | Strong reasoning, good at plot consistency |
| Free tier models | Usually functional but probably lower quality — fine for casual play, may produce repetitive prose |

### Token Limits

If your stories feel cut short or decisions feel shallow, increase the token limit for the story model. Higher token limits allow the AI to develop scenes more fully before generating choices.

### Tip: Test with Different Models

Create **multiple profiles** (via Edit Config Online → Profiles), each with a different model. Switch between them to compare output quality for your preferred story genres.

---

## 5. Prompt Examples

Below are ready-to-use examples for `promptCustomStoryAddition`. Copy them into the field and adjust to taste.

### General Quality Boost

```
Write with literary quality. Every paragraph should serve a purpose — advance the plot, develop a character, or build the world. Never pad with filler descriptions. Use varied sentence lengths. Show, don't tell. Avoid repeated words within the same paragraph.
```

### Dark Fantasy Adventure

```
Tone: dark but hopeful. The world is harsh and ancient, full of decayed magic and forgotten empires, but the protagonist carries a spark of defiance. Use sensory language — the smell of ash, the weight of old stone, the sound of wind through hollow trees. Combat should feel dangerous, not triumphant. Every victory should cost something.
```

### Cozy Mystery

```
Write a cozy mystery: warm, gentle tone with an undercurrent of suspense. The protagonist is an amateur detective — curious, kind, and slightly clumsy. Include charming details about food, small-town life, and quirky neighbors. Keep violence entirely off-screen. The mystery should be solvable by the reader but still surprising.
```

### Sci-Fi Exploration

```
Tone: awe mixed with unease. Describe alien environments with scientific precision and poetic wonder — bioluminescent flora, impossible geometries, atmospheres that taste metallic. The protagonist is an explorer-scientist who approaches danger with curiosity before fear. Include technical details that feel plausible. Decisions should weigh discovery against survival.
```

### Humor & Comedy

```
The tone should be genuinely funny — witty dialogue, absurd situations, and a protagonist who reacts to impossible events with dry sarcasm. Avoid slapstick; favor wordplay and ironic observations. Include comedic side characters who steal every scene they appear in. Even serious moments should have a thread of humor running through them.
```

### Hardcore Rules (No Exceptions)

```
ABSOLUTE RULES — the AI MUST follow these without exception:
1. Never use the word "suddenly" or "gently"
2. Never begin a paragraph with the protagonist's name
3. Every paragraph must contain at least one concrete sensory detail
4. Never summarize — always dramatize events in real-time
5. Decisions must offer at least one morally ambiguous option
6. Never use exclamation marks in narrative prose (only in dialogue)
```

### Children's Story (Ages 8-12)

```
Write for children aged 8-12: simple but not dumbed-down vocabulary. The protagonist is brave, curious, and makes mistakes that teach them something. Themes of friendship, courage, and wonder. Keep descriptions vivid but not overwhelming. Each decision should feel meaningful — never make the child feel powerless. Include a pet or animal companion that tags along.
```

---

## 6. Theme Generation Prompts

Themes are the story starters you pick from at the beginning of a session. They are generated by the `themes.system_prompt` and `themes.prompt` fields in `config.json`.

### Default Theme Prompt

The default prompt generates 6 diverse themes across genres (fantasy, sci-fi, mystery, steampunk, cyberpunk, etc.). You can restrict or steer theme generation with `promptCustomThemeAddition`.

### Default Addition

```
Restrictions for story themes: No Horror, No desperate situations, not creepy or bloody, no excessive violence.
```

### Custom Theme Additions

**Only fantasy themes:**
```
Generate only high-fantasy and dark-fantasy themes. No sci-fi, no modern settings. Include dragons, ancient magic, cursed kingdoms, and morally grey wizards.
```

**Historical fiction only:**
```
All themes must be set in real historical periods — no fantasy or sci-fi. Include settings from ancient Rome, medieval Japan, Victorian London, or 1920s Prohibition America. Research accuracy matters.
```

**Maximum variety:**
```
Every theme must be a completely different genre. No two themes may share the same time period, tone, or setting type. Include: a romance, a horror-adjacent thriller (no gore), a space opera, a pastoral nature story, a cyberpunk detective noir, and a mythological retelling.
```

---

## Quick Reference

| What you want | Where to edit | Example |
|---------------|---------------|---------|
| Change story tone | `promptCustomStoryAddition` | "Write in a dark, brooding tone with moments of warmth" |
| Add story structure | `promptCustomStoryAddition` | "Follow a three-act structure with 3 intermediate goals" |
| Emulate an author | `promptCustomStoryAddition` | "Write in the style of Terry Pratchett" |
| Better quality | `config.ai.json → model_story` | Switch to `anthropic/claude-opus-4` |
| More tokens per scene | `config.ai.json → token_story` | Increase to 2000+ |
| Restrict themes | `promptCustomThemeAddition` | "No horror, no violence, no modern settings" |
| Change image style | `image.prompt_style` | "Watercolor illustration, soft pastel palette, storybook aesthetic" |
