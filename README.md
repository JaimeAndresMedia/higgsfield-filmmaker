# Higgsfield Filmmaker

A free Claude skill for making AI video with Higgsfield: short films, promos, ads, reels and one-shots. It is based on the methods taught in Higgsfield AI's 6-hour filmmaking workshop.

It plans the scene, builds consistent characters and locations, writes the prompts, quotes the credits before spending them, and works out why a take failed. Found a problem or a better technique? Open an issue.

## Install

**Claude app:** download this repo as a ZIP and unzip it. Zip the `skills/higgsfield-filmmaker` folder by itself, then upload that ZIP where you manage your skills.

**Claude Code:**

```bash
git clone https://github.com/JaimeAndresMedia/higgsfield-filmmaker
mkdir -p ~/.claude/skills
cp -r higgsfield-filmmaker/skills/higgsfield-filmmaker ~/.claude/skills/
```

To let Claude generate directly, connect Higgsfield to Claude. Without it, the skill still writes plans and prompts you can paste into Higgsfield.

## Try it

- "Plan a 15-second vertical promo for a coffee shop and quote it."
- "Build a character sheet for a retired boxer."
- "This take looks fake. What went wrong?"

## What's inside

| File | Covers |
|---|---|
| `SKILL.md` | The workflow and rules |
| `references/assets.md` | Characters, voices, locations, props |
| `references/shots-and-prompts.md` | Scene plans, storyboards, prompts, previs |
| `references/models.md` | Model choice, limits, example prices |
| `references/take-check.md` | Diagnosing and fixing bad takes |

## Credits and sources

The method belongs to the people who taught it:

- [Free AI Filmmaking Course: Full 6-Hour Workshop by Higgsfield AI](https://www.youtube.com/live/38f14vHSCFo), streamed December 16, 2026, hosted by Adil.
- [The Masterclass Breakdown](https://higgsfield.ai/@mat_consultinglab/blogs/higgsfield-ai-filmmaking-pipeline-the-masterclass-breakdown) by Mattia La Delfa, a timestamped summary of the session.
- [Adil's six workshop skills](https://higgsfield.ai/@adilinthewildtempo/blogs/free-higgsfield-workshop-skills), a separate free download. None of those files are copied here.

This skill was written from published notes on the workshop, not a full transcript. Everything is in our own words. The approval gates, the Muse Video advice and other field notes are additions.

Unofficial. Not affiliated with or endorsed by Higgsfield AI.

Made by [Jaime Andres Media](https://jaimeandresmedia.com), Miami. MIT licensed: the license covers this repo's text, not the workshop.
