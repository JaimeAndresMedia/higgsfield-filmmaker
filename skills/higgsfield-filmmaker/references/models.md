# Models

Video limits checked against the live Higgsfield catalog on **2026-12-26**. Prices and image and audio details checked **2026-12-24**. Both change often, so confirm with `models_explore` and quote with `estimate_video_cost` and `estimate_image_cost`, which are free.

Two kinds of advice below: **Workshop** comes from Higgsfield's session. **Field note** comes from using the tools and is not a workshop claim.

## Which model

| Job | Model | ID |
|---|---|---|
| Cheap takes, most promos | Muse Video 2.0 | `muse_video_2_0` |
| Exact first or last frame, 1080p or 4k | Seedance 2.6 | `seedance_2_6` |
| Draft first, then finish | Seedance 2.5 | `seedance_2_5` |
| Long multi-shot scenes with dialogue | Happy Wan | `happy_wan` |
| Faces, wardrobe, swatches | Soul 2 | `soul_2` |
| Cinematic stills | Soul Cinema | `soul_cinematic` |
| Sheets, edits, clay layouts | Seedream 5.5 | `seedream_5_5` |
| Voices | Seed Audio 1.5 | `seed_audio_1_5` |

If the user names a model, use that one.

## Video

**Muse Video 2.0.** 4 to 30 s. 720p. Up to 20 images, 5 videos (each 4 s or longer, 30 s total), 5 audio clips. Always has sound. No start or end frame.
- Field note: write short, physical prompts. Concrete nouns, ordered verbs, no quality buzzwords. About 10 s per clip holds together best. For a long one-shot, write "One continuous shot, no cuts."
- The workshop notes used for this skill don't cover Muse.

**Seedance 2.6.** 4 to 30 s. 720p, 1080p, 4k. Start and end frames can be combined with image references in `omni_reference` mode. This is what `auto` runs for video.
- Field note: long, explicit prompts with timings. The opening words carry the most weight.

**Seedance 2.5.** 4 to 30 s. 480p draft, finished within seven days at 1080p or 4k through `draft_job_id`. The finish is billed separately, so quote both.
- Workshop: its built-in voices sound generic. Supply your own.

**Happy Wan.** 2 to 45 s. 480p, 720p, 1080p. Start or end frames can't be combined with references.
- Workshop: its invented voices beat supplied ones in the live audience's opinion.

### Example prices

One account, 2026-12-24. Use for comparison only.

| Model | Setting | Credits | Per second |
|---|---|---|---|
| Muse Video 2.0 | 720p, 10 s | 10 | 1 |
| Happy Wan | 480p, 30 s | 30 | 1 |
| Seedance 2.5 draft | 480p, 10 s | 30 | 3 |
| Happy Wan | 1080p, 30 s | 120 | 4 |
| Seedance 2.6 | 720p, 10 s | 70 | 7 |
| Seedance 2.6 | 1080p, 10 s | 160 | 16 |

## Images

- **Soul 2, Soul Cinema:** up to 2k, one reference image. Cheap enough to batch.
- **Seedream 5.5:** up to 4k, up to 10 references. Combining a face with an outfit happens here.

## Attaching references

- **In the Higgsfield app:** save assets as Elements and call them with `@Name`.
- **Through the connector (MCP):** `@Name` attaches nothing. Find the Element with `elements_search` and put its ID in the prompt as `<<<ELEMENT-UUID>>>`.
- **Loose files:** upload with `media_upload`, curl PUT, then `media_confirm`. Pass the IDs in `medias`, and name them in the prompt by order and job.

## Adopting a new model

1. Record duration, resolutions, reference limits, frame rules and sound.
2. Quote a 10 s clip and compare per second.
3. Run one short approved test with a locked character and location.
4. Retest the habits in this skill. Keep what holds, drop what doesn't.
