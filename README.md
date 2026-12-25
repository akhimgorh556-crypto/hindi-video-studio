# Hindi Video Studio skill

An upload-ready Claude skill for planning Hindi/Hinglish videos, including 7–10 minute explainers, mythology stories, and horror fiction. It now formats prompts and clip batches for manual generation in Runway.

## Install

Download the repository as a ZIP using GitHub's **Code → Download ZIP** menu, then upload it as a custom skill in Claude.ai. The archive contains the `hindi-video-studio/` folder with `SKILL.md` and supporting references.

## Runway workflow

This skill does not connect to or control the Runway website. It prepares individual Runway-ready clip prompts, continuity guidance, and an edit/assembly plan. Paste each prompt into Runway, generate the clips using the controls available in your account, then assemble them in your editor. Direct rendering from Claude requires a separate supported Runway integration; do not share API keys in chat.

## Scope

The skill creates scripts, storyboards, visual-generation prompts, character/environment continuity bibles, and audio plans. It does not itself render video, provide finished 3D models, or include licensed media. Its 10,000+ figure refers to possible combinations of modular prompt choices, not 10,000 prebuilt assets.
