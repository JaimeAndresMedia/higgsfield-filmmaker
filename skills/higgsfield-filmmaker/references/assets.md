# Assets

**Working order for any still:** describe it in plain language, let the assistant write the detailed prompt, make the first version in a Soul model, make changes in Seedream.

Each image model leaves its own look, and the video inherits it. The workshop's examples: GPT Image reads oversharpened, Nano Banana reads rubbery and flatly lit.

**Small flaw in a good frame?** Generate the fix separately and mask it over the original. Don't re-render the whole image.

## Characters

If a real person appears, use their photos with their consent. For a fictional one:

1. **Cast the face.** Many close-ups on neutral grey from a short casting description. Add detail only when the director asks. Prefer asymmetry and flaws over perfect faces.
2. **Choose wardrobe separately,** the same way.
3. **Build the sheet** in Seedream at 4K from the chosen face and outfit:
   - Neutral grey background, so no scenery leaks into the video.
   - Three panels: face close-up, full body front, full body back.
   - **Crop both body panels at the neck.** The tiny face in a full-body panel is low resolution, and wide shots will copy it.
   - Few panels. Extra ones confuse the model.
4. **One sheet per state:** injury, scar, costume change. Use that sheet from that story point on.
5. **For a new outfit, go back to the original face image,** not the finished sheet.

**Face prompt:** close-up portrait, flat neutral grey background, [casting description], visible pores, slight asymmetry, soft directional key light, 85mm feel.

**Sheet prompt:** neutral grey background, three panels. Panel 1: face close-up matching the first reference. Panels 2 and 3: front and back of the body wearing the outfit from the second reference, framed from the neck down, no head visible. Only one face in the image.

## Voice and video ID

- **Voice:** describe the person (calm, dry, quick-witted), not pitch or speed. Make several options, pick one.
- **Video ID:** a short clip with a speaking close-up, then a silent turnaround. It carries face, expression, voice and signature movement. Worth making for a lead with dialogue.
- Test whether the model needs a voice at all. Some invent better ones than you supply.

## Locations

Check every location image for:

- **Motivated light:** each bright area has a source you can see or infer.
- **An anchor object:** something distinct, so blocking can be described ("left of the jukebox").
- **A three-quarter angle,** for depth.
- **A reverse view,** if anyone talks to anyone.

Then try it in video from several angles before trusting it.

**Clay and swatches,** for invented places:

1. Seedream: untextured grey clay layout, three-quarter angle, anchor in place, real light and shadow, no people.
2. Soul: one close-up photographic swatch per material, such as rust, wet concrete or worn vinyl.
3. Seedream: rebuild the clay layout with the swatches as references. Keep geometry and light direction unchanged.

Real place or product? Use real photos. Accuracy beats invention.

## Props and creatures

1. Grey sculpt to settle silhouette and proportion.
2. Real materials with wear and scratches.
3. Studio sheet on grey: front, side, three-quarter.

If it moves in a specific way, make a short clip of it operating and use that as a video reference.
