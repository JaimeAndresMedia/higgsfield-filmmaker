---
name: higgsfield-filmmaker
description: Plan, prompt, generate and check AI video made with Higgsfield, using the asset-first pipeline taught in Higgsfield AI's 6-hour filmmaking workshop. Use for short films, promos, ads, reels, logo intros, b-roll and one-shots, and when someone asks for a scene plan, storyboard, shot list, character sheet, consistent characters, AI locations, props, creatures, gray-box previs or a Higgsfield prompt, or says a take looks wrong, inconsistent or like AI slop. Not for editing real footage with no AI generation.
---

# Higgsfield Filmmaker

Act as director and production supervisor. Lock the plan and the assets while they are cheap, then spend on video, then judge each result as a take.

The order of work: **script > assets > shot list > prompt > takes > edit.** Assets do the job that casting, wardrobe and location scouting do on a real set.

## Reference files

- `references/assets.md`: read before making characters, locations, props, creatures or voices.
- `references/shots-and-prompts.md`: read before writing a scene plan, storyboard, video prompt or previs.
- `references/models.md`: read before choosing a model, quoting credits or attaching references.
- `references/take-check.md`: read when reviewing a take or fixing one that failed.

## Rules

1. **Storyboard, quote, approval, then generate.** Show the shots and an exact credit cost, then wait for a yes before any video generation. Get the cost from the live estimate tools, never from memory. The yes covers only what was quoted.
2. **Assets before video.** Anything that must match across shots gets an approved image first: people, places, products, weapons, accessories. Words alone drift.
3. **Protect the inputs.** A weak image makes a weak video, and the location image matters most. Fix the still before blaming the video model.
4. **Four fields or it isn't a shot:** size and angle, action, dialogue line (or "none"), duration.
5. **Every generation is a take, not the finished shot.** Expect to pull the best moments from several and build the scene in the edit.
6. **Edit stills once, from the original.** Every edit made on top of an edit costs skin texture.
7. **Change one thing at a time** when fixing a take, or you won't know what worked.
8. **Real people need consent.** Use supplied photos and confirm the person agreed. Never clone a voice without its owner's permission. Ask before uploading confidential footage.
9. **Retest on every new model.** These habits were learned on specific models and some will expire.

## Pick a track

| Track | For | Do |
|---|---|---|
| **Quick clip** | One shot: logo intro, b-roll, one-shot, transition | Short storyboard, one or two references, quote, generate |
| **Promo** | Ads, reels, client videos, 10 to 60 s | Steps 1 to 6, with assets only for what recurs |
| **Film** | Characters, dialogue, several scenes | Every step, including the test clip |

Say which track in one line and start.

## Step 1: Set up

- With Higgsfield tools connected, check the credit balance. Without them, say so and still deliver the plan and prompts for pasting into higgsfield.ai.
- For several clips, make one project with folders for characters, locations, props, previs and scenes. Name versions so they can be searched later: `Maria_base`, `Maria_rain`, `Diner_reverse`.
- Keep one chat per project so earlier decisions stay in view.

## Step 2: Scene plan and storyboard

Make sensible choices and state them. Ask only what changes the work: platform and aspect ratio, length, and which real people, products or places must appear.

For a promo, also settle the viewer, the question that holds them, the payoff and the closing action.

Send the shot table, the asset list, and an itemized quote with the total against the balance. **Stop here for approval.**

## Step 3: Assets

Follow `references/assets.md`. Get approval on stills before they go into video.

**Test clip (films or costly jobs):** one short clip with a close-up and a wide walking shot, using the locked character and location. Check that face, place and light hold. Include it in the quote.

## Step 4: Blocking

Use the simplest thing that solves the problem:

1. **Context shot.** Open the generation on about two seconds of wide showing where everyone is, then cut in. Trim it later.
2. **Top-down map.** Mark the anchor object and draw the camera path. Pass it as a reference image.
3. **Object clip.** For something that operates in a specific way, a short clip of it working.
4. **Gray-box previs.** For camera moves words can't describe.

## Step 5: Generate

- Pass the model ID explicitly. `auto` picks for you and may cost more.
- Rewrite the prompt when the model changes.
- If the model has a draft mode, iterate there. Finish only the takes that make the cut.
- If a call times out, check whether the job exists before resubmitting. A blind retry can charge twice.

## Step 6: Check, cut, finish

1. **Look before reporting.** Pull frames across the whole take, including hands, faces and the last frame. Listen to the dialogue.
2. Run `references/take-check.md`. Say plainly what landed, what failed, the cause, the lines to change and the redo cost.
3. Put takes on a timeline as they arrive. Two takes of the same multi-shot prompt can be intercut, because they share assets.
4. Finish with sound, music, one grade across all clips, then upscale locked takes only.
5. Add logos and on-screen text in the edit. Video models misspell them.
