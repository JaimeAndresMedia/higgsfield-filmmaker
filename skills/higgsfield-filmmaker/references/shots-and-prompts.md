# Shots, storyboards and prompts

## Scene plan

- **Beat:** what changes for the character or viewer, in one or two sentences.
- **Place and light:** location, time, exact light sources, anchor object.
- **Floor plan:** where the anchor, people and camera are.
- **Shot table,** below.
- **Assets needed,** including real files the user must supply.

## Shot table

| # | Sec | Size and angle | Camera move | Action | Line | Sound |
|---|---|---|---|---|---|---|
| 1 | 0-3 | Close-up, low | Fast push-in | Hand slams the breaker, sparks kick | none | Clunk, hum dies |

- Vary the four sizes: extreme wide, wide, medium, close-up.
- Pick the angle for a reason: low, high, three-quarter, long lens.
- One main action and one camera move per shot.
- "She looks inspired" is not an action. "She stops mid-step and looks up" is.

## Quote

| Item | Model and setting | Qty | Credits |
|---|---|---|---|
| Stills | | | |
| Test clip | | | |
| Clip 1 takes | | | |
| **Total / balance** | | | |

## Video prompt

```
SCENE: [length], [number] shots, [hard cuts / one continuous shot], [aspect ratio].
REFERENCES: [ref 1] (character). [ref 2] (location). [ref 3] (camera path only).
CONTEXT: [what just happened to the character, what they want].
LOOK: [lens feel], [light source and direction], [contrast, palette, texture].
SHOTS:
0-3s: [size, angle, move]. [Subject] [verb], then [verb].
3-7s: ...
SOUND: [effects in order, room tone]. [Music or none]. [Name] says: "exact words"
RULES: [wardrobe and prop locks]. [Who is on which side of frame]. No on-screen text.
```

**Length depends on the model.** The workshop used 6,000 to 10,000 character prompts, written by an LLM from a plain request. For Muse Video, go much shorter (see `models.md`).

**Acting:** give the situation, not the muscles. "He has just lost his job and hasn't told her" works better on recent models than a list of facial movements. Add a visible action to carry it.

**Look line for realism:** natural available light, low contrast, muted neutral greys, true skin tones with visible texture, ordinary imperfections. Neon and cyberpunk palettes read as AI.

**Storyboard drawings** help the assistant write the prompt. Don't feed them to the video model.

**Start frames:** the workshop considers them outdated for scenes and prefers assets as references. Use one only when the shot must open or land on an exact picture, such as a logo.

### Example

```
SCENE: 10 seconds, 3 shots, hard cuts, 16:9.
REFERENCES: first image (baker's face and apron). Second image (bakery kitchen).
CONTEXT: 4 a.m., opening day, and the first batch has to work.
LOOK: 35mm feel, one warm practical over the bench, low contrast, true skin with visible texture.
SHOTS:
0-3s: Extreme close-up, low angle, push-in. Dough hits the bench and flour jumps.
3-7s: Medium, three-quarter, handheld. She folds the dough, stops, listens to the oven.
7-10s: Wide, slow pull back. She opens the oven door and steam rolls past her.
SOUND: slap of dough, oven hum, door creak, steam. No music. No speech.
RULES: same apron in every shot. The oven stays frame right. No on-screen text.
```

## Gray-box previs

1. Build the move in Blender, three.js or another 3D tool with plain grey shapes at real scale.
2. Direct the previs first. Fix speed, distance and direction here, where it is free.
3. **Remove anything you don't want copied.** Guides, labels and stray marks end up in the shot. Leave out what the model should invent.
4. Render at the final aspect ratio, long enough for the model's minimum reference length.
5. Attach it with its job stated: "camera path and timing only, not appearance". Add the character and location references.

A previs controls movement, not realism. If the result looks like CG, improve the photographic references and light.
