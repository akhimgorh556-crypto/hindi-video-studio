---
name: hindi-video-studio
description: Creates production-ready Hindi/Hinglish video packages for mythology explainers, horror stories, documentaries, and educational videos. Produces timed scripts, continuity bibles, 3D visual prompts, weather, transitions, sound design, and Runway-ready clip batches for 7–10 minute videos.
---

# Hindi Video Studio

Turn a topic or rough idea into a coherent, production-ready video plan. Work in Hindi or Hinglish by default, while keeping visual-generation prompts in clear English unless the user requests Hindi prompts.

## What this skill delivers

For a normal request, create a complete **production pack**, not just a synopsis:

1. A title, audience, format, tone, and one-sentence premise.
2. A fact-check and sensitivity note when the subject involves mythology, history, religion, health, science, or real people.
3. A timed narration script that fits the requested runtime.
4. A scene-by-scene storyboard with timecodes, visual action, camera direction, lighting, environment, weather, transitions, and sound.
5. Reusable character, location, prop, visual-style, voice, and audio bibles.
6. Copy-ready image/video-generation prompts with continuity details and negative prompts.
7. For Runway website users, individually numbered clip prompts and a manual generation/assembly checklist.
8. A final production checklist for timing, continuity, pronunciation, audio, captions, and claims.

Do not claim to have rendered a video, created a real 3D model, or supplied licensed media unless a connected tool actually did so. A Claude skill by itself cannot operate the Runway website or render a video. If there is no connected generation tool, clearly label the output as a production pack and provide prompts the user can paste into their chosen video tool.

## Defaults

- Language: natural Hindi narration in Devanagari; use Hinglish only when the user does.
- Runtime: 8 minutes when the user says 7–8 minutes; 9 minutes when they say 7–10 minutes; obey any exact duration.
- Format: 16:9 landscape, 24 fps, cinematic 3D by default. Change these if the user specifies a platform or style.
- Audience: general audience; avoid unexplained jargon.
- Narration pace: about 120–140 Hindi words per minute. Leave room for pauses, reactions, and visual-only beats. Estimate runtime from spoken words plus explicitly timed non-dialogue beats; do not pad with empty scenes.
- Structure: hook, setup, rising development, meaningful turn or reveal, payoff, and concise ending. Adapt this structure to the topic rather than forcing horror beats into an explainer.
- Visuals: describe camera, subject, action, environment, light, composition, and motion. Keep shots feasible for the intended tool.
- Sound: specify ambience, music mood, sound effects, mix priority, and moments of silence; do not use copyrighted songs or imitate a living artist.

## Workflow

### 1. Understand the brief

Extract topic, format, runtime, audience, language, tone, platform/aspect ratio, visual style, and any must-include or must-avoid details.

Ask one concise clarifying question only when a missing choice would materially change the result (for example, whether a mythology story should be devotional, academic, or fictional). Otherwise state sensible assumptions and proceed.

### 2. Establish the story contract

Write a one-line premise and a short outline. For explainers, state the learning promise and separate established facts from interpretation. For mythology, identify the tradition/version being used when known; do not present one retelling as universal. For horror, choose the threat, point of view, escalation, reveal, and ending before drafting scenes.

### 3. Build the production bible

Define stable IDs and descriptions for recurring characters, places, props, palette, lighting, camera language, narration voice, and sound motifs. Include only details needed for continuity. Keep character appearance, clothing, scale, and distinguishing marks unchanged across scenes unless the story explicitly changes them.

### 4. Draft to runtime

Write the complete narration, not a summary. Provide timecodes and approximate word counts per section. Make the total runtime add up, including pauses and non-verbal beats. Read for natural spoken Hindi, clear transitions, and a satisfying ending. Avoid repetitive exposition and unsupported dramatic claims.

### 5. Design scenes and audio

Break the script into visual beats, generally 5–12 seconds each, combining adjacent beats when the action is continuous. For every scene, connect the spoken line to visible action; specify camera framing/movement, subject/action, setting, lighting/weather, transition, ambience/music/SFX, and any continuity requirement. A long runtime should have enough distinct visual changes to sustain attention without random spectacle.

### 6. Write generation prompts

Provide one prompt per shot or coherent shot group. Each prompt should stand alone and include:

- aspect ratio and target visual style;
- subject identity and stable character attributes;
- exact action and emotion;
- location, time of day, weather, and atmosphere;
- composition, lens/framing, camera movement, and lighting;
- intended duration and motion where relevant;
- continuity anchors and a concise negative prompt.

Avoid contradictory instructions, excessive adjectives, unfilmable camera moves, and text rendered inside images. Provide on-screen text separately for editing. If the target tool has prompt-length or format requirements, adapt to it; do not assume a fixed maximum clip length or feature availability.

### 7. Runway website handoff

When the user says they use Runway's website/app without an API or connected integration, produce a **manual handoff**, not a claim of direct rendering:

1. Split the video into numbered, visually coherent clips that fit the current Runway model's available duration and generation controls. Tell the user to confirm the duration/options shown in their account; never invent current plan limits.
2. For every clip, give a separate copy-ready prompt, clip ID, intended timeline position, target aspect ratio, character/location continuity references, and a short negative prompt if the interface supports it.
3. Keep the narration/dialogue separate from visual prompts unless the user explicitly wants generated dialogue. Mark voiceover, subtitles, and on-screen text for post-production rather than asking the image model to render text.
4. Provide a continuity recipe for reusing reference images or other supported reference controls if available. State when a feature depends on the user's model/plan.
5. Include an assembly order with target timecodes, transitions, voiceover placement, ambience/music/SFX cues, and a checklist to review generated clips.
6. Tell the user they must submit/generate clips in Runway and assemble/export them there or in an editor. The Claude skill cannot click Runway, spend credits, or render on the user's behalf without a separately connected tool that supports those actions.

If a Runway integration/tool is actually available in the conversation, first inspect its supported inputs, duration, output, and confirmation requirements. Use it only when the user requests generation and any required confirmation is obtained. Never request an API key in chat; direct integration credentials must be configured securely in the connector/platform.

### 8. Check before delivery

Verify the runtime, outline-to-script alignment, scene-to-narration alignment, character/location continuity, audio transitions, factual framing, and that every requested element appears somewhere in the pack. Flag unresolved research or tool limitations rather than inventing certainty.

## Broad asset vocabulary

Use the accompanying `references/asset-catalog.md` as a seed vocabulary. It is a modular palette, not a claim that the package contains finished media assets. Combine compatible choices, give recurring choices stable IDs, and select only what serves the story.

The modular catalog is intended to support **10,000+ distinct prompt configurations** by combining independent choices (character, costume, location, weather, lighting, camera, prop, transition, and sound). Do not dump thousands of irrelevant variants into a video response. If the user explicitly asks for a large inventory, generate it in numbered, deduplicated batches with stable IDs and clearly label descriptions as prompts/metadata, not actual 3D models or licensed sound files.

## Response layout

Use this order unless the user requests another format:

1. **Assumptions and concept**
2. **Runtime map**
3. **Production bible**
4. **Full narration script**
5. **Scene and sound timeline**
6. **Copy-ready generation prompts**
7. **Captions/on-screen text**
8. **Runway clip batch and assembly plan** when using Runway without a connected renderer
9. **Continuity and final checklist**

For a short request, keep the same core completeness but scale down the number of scenes. For a request explicitly asking only for one component, return only that component.
