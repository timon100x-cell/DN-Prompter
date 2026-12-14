# Grok Imagine image rules

Last checked against xAI's documentation: 13 November 2026 (Imagine Image 2.0; xAI pages last updated 8 October 2026).

If this date is more than about two months old, tell Tim and offer to re-check the xAI image prompting guide before writing prompts.

Sources: xAI Image Prompting Guide, Image Generation and Multi-Image Editing pages (docs.x.ai), plus practice guides from Morphic, fal.ai, DIY AI and tetsuo. Tim's own test results in "Lessons" at the bottom outrank all of them.

## Settings (chosen in the Grok composer, never written in the prompt)

- Aspect ratio 16:9 for every image of a video, including references. One ratio per video keeps the series matched.
- Character sheets are the one exception to think about: 16:9 is fine, the sheet just needs margin around each view.
- Resolution 2K for references and approved shots.
- Never write flags such as `--ar`, `--stylize`, `--v`. They are Midjourney syntax and mean nothing to Grok.
- **A new Grok chat for every new image or step.** In an existing chat Grok builds on its own last result instead of the attached images (King of Nothing, 16 Nov 2026). Only an edit of the image just made stays in the same chat. Say "New chat" in the settings line of every prompt that needs one.

## Sentence order for a new image

Four to six plain sentences, always in this order. With references attached, the role lines come first and do not count.

1. **Subject.** Who or what, pose or state, what supports them, the setting.
2. **Details.** Wardrobe, materials, counts, the focal point.
3. **Art direction.** Two or three named props and surfaces.
4. **Light.** Source, direction, hard or soft, and the subject clearly readable.
5. **Color.** Subject colors named against background colors.
6. **Composition.** Shot size, camera height, what the frame cuts off, what is sharp. Then the look line.

## Writing rules

- Open with the subject. A prompt that opens on mood or film stock returns a styled scene with a stand-in subject.
- Physical words, not quality words. "Heavy wool coat with a wide collar" works. "Epic, hyper-detailed, cinematic, masterpiece" does nothing useful, so leave such words out.
- Name each element and its count. "Three empty bottles", not "some bottles".
- State each texture once. Repeated texture words get painted onto the wrong surfaces.
- Say what should be in the picture. Long avoid-lists are ignored and the things they name tend to appear. Keep "no" for counts and one or two specific objects.
- Light that reads. Name the source and direction and ask for a readable subject. Words like "underexposed", "dark moody", "crushed shadows" pull the whole frame dark.
- No requested defects. Dust, scratches, lens fringing and light leaks are drawn as literal damage. Fine grain belongs in the look line only.
- One photograph, one frozen moment. No sequences, no before-and-after, no instructions to the model about what it "should" do.
- Emotion as something visible: "jaw tight, eyes narrowed", not "angry".
- Words that must appear in the image go in quotes with their position.
- Photoreal always. Tim's videos are photoreal film stills, so never drift into illustration words.
- **Never describe a skull's surface.** Don't write "smooth", "intact", "clean", "cracked", "fissures" or anything similar for any skull, the cowboy's or the band's. Cracks in the result are fine; Tim just doesn't want the prompt to put focus on the skull, because that gets too much (Tim, 2 Dec 2026; replaces the 13 Nov "smooth, intact skull" rule). Don't put skull cracks on a check list either.
- **No guns or weapons, ever.** No revolver, gun belt, rifle or knife on any character, in any video. They aren't needed for the videos and could trigger Grok's content policy (Tim, 2 Dec 2026). Write a plain "leather belt" instead of a gun belt. An empty holster is allowed only when Tim picks one for an outfit (I'm an Earthquake, 14 Dec 2026).
- **Never mention the cowboy's height or size.** No "tall", no "normal height"; just "a skeleton cowboy" (Tim, 10 Dec 2026).

## Reference images

- Up to five images per edit. Use two or three; more than four dilutes each one.
- Give every reference a job in the first sentences: "Image 1 is the location: keep its layout, signs and lighting. Image 2 is the character sheet: use it for his skull, hat and clothing only." References without a job blend together.
- Attach the 16:9 location image first. The result takes the shape of the first image unless 16:9 is set by hand.
- Attach only what is in the shot. An attached reference tends to appear in the picture.
- When a character sheet is attached, write "one figure in one scene" in the composition sentence so Grok does not copy the sheet's panel layout.
- With a sheet attached, do not paste the full character block. Use the character's short anchor from the bible (garment, its color, one or two marks). A full description competes with the image and the two get averaged. Without a sheet attached, paste the full block.
- Always branch from the approved master reference. Never use a previous shot as the reference for the next one, because its small errors get passed on.
- If close-ups drift while wide shots hold, also attach the face close-up cropped from the sheet. For shots from behind, the sheet's back view does the work.

## Editing instead of regenerating

- Generate when there is no picture yet or the subject itself is wrong.
- Edit when subject and layout are right and one to three details need to change.
- Shape of an edit prompt: the changes first, then one sentence that keeps the rest.
  `Turn her collar up and remove the second paper cup. Keep her face, pose, the stall, the lighting and the framing exactly as they are.`
- Never open an edit with "keep everything". It barely changes the image.
- Never paste a full new prompt as an edit. It restages the scene.
- One to three changes per edit. More gives partial results; split them into two edits.
- If a fix fails, point at the exact part ("the left glove", "the sign above the door"). Repeating "more realistic" does nothing.
- A different time of day or weather for a location is an edit of the location master, not a new generation.

## Putting a character in a location

Tested 16 Nov 2026 (King of Nothing shot 5). Writing one prompt that sets a new camera angle, places a character and lights him at the same time fails: Grok rebuilds the building, keeps the sheet's studio light and makes the person too big. Split the work:

1. **Empty plate first.** Make the location from the exact camera position of the shot, with nobody in it (an edit of the master that moves the camera, see `locations.md`). Approve it on its own. One plate can serve several shots.
2. **Add the character as an edit of the plate.** Attach the plate first, the sheet second. Open with "Add [anchor] from Image 2 to Image 1", say where he stands and what he does, and end with "Keep [the landmarks], the camera position and the framing of Image 1 exactly as they are."
3. **Size against something in the plate:** "He is half as tall as the gate doors, and his hat reaches the lower edge of the hatch."
4. **Light from the plate, not the sheet:** "Use Image 2 only for his face, hat and clothing, not its light or pose. Light him with the [light] already in Image 1, with a soft shadow on the ground under his feet."
5. **If he still looks pasted on:** one edit that relights only him ("Match the light on the merchant to the grey daylight on the wall, and add a soft contact shadow under his shoes. Keep everything else exactly as it is.").
6. **Openings keep their size only if you say so.** In shot 7 a small hatch "slid open" grew into a big window. Write "the hatch opens, the same size as in Image 1".
7. **Closer shots** of the same moment are short focus edits of the approved wider shot, as with the band.

Tim works in a fresh Grok chat for each step, so Grok starts from the attached images and not from its own last result.

## Start frames for video

Tim's stills become the first frame of a Grok video clip, so every shot prompt describes a start frame:

- Choose the moment just before the action, not the middle of it. "Hand resting on the door handle", not "opening the door".
- Leave empty space where the movement will go.
- Keep the pose stable and physically plausible, with hands and feet visible when they will move.
- Avoid motion blur and frozen mid-air objects. The video model adds the motion.

## Video prompts

Tim animates every approved start frame in Grok video and wants a short video prompt with each shot (decided 19 Nov 2026). Hand it over below the image prompt, in its own code block, labelled "Video:".

Video rules last checked: 14 December 2026, against xAI's video docs (Video 1.5; docs.grok.com, updated 9 Dec 2026) and creator tests (Kuro, BDevs, Quasa) and guides (Replicate, fal.ai, Elser, Ashford, JXP, Scenario, Morphic). xAI publishes no video prompting guide. Full research with sources: "Grok Imagine video prompting: what works" (https://claude.ai/artifact/3QLN2CmmscqkkDR3UB8MXL). If this date is more than about two months old, or clips suddenly behave differently (a new video model was reported rolling out in December 2026), tell Tim and offer to re-check.

### Writing a video prompt

- **Only what changes.** The start frame already sets the place, people, light and look. Do not describe them again: it steals weight from the motion and can restage the scene.
- **Two to four short sentences, in this order:**
  1. The main action and where it ends: who moves, how hard, which way, and where it stops ("The horse walks steadily toward the camera and stops two steps from the lens").
  2. The camera: one named move, or a locked camera (see "Camera words").
  3. What reacts: dust, fog, smoke, flames, candles, coat, the horse's tail.

  Text placed early tends to happen early, and the first 20 to 30 words weigh most. A camera instruction at the very end tends to be ignored.
- **Strength words set the energy:** "slams", "races", "barely sways". Without them Grok picks a middle speed and the motion looks flat. "Then" makes a second beat.
- **End states, not amounts.** "Pushes in until his hat fills the frame", not "pushes in slightly". Amounts drift: a push-in asked to stay under 3 percent came out at about 20 percent. In a video prompt, never write "slightly", "subtle" or percentages.
- **Say it positively.** "The camera stays locked", not "no zoom". Negations are often ignored and can plant the very thing.
- **Big, readable actions.** Big, familiar gestures happen even unasked; small, unusual ones (a glance, a quarter turn) are skipped or overdone. Make the key action of a shot big enough to read.
- **Name what keeps its shape** when it matters: "his hat, bandana and duster stay exactly as in the first frame."
- **Hands:** start before the hand touches something and end after it lets go. Fiddly handling in one clip fails.
- **Skeletons move little.** A skull that moves a lot drifts away from the sheet and grows extra details, so the king stays still or makes one slow movement; his menace comes from stillness. Band players can play with energy, since their skulls are often small in frame, soft or masked. Lock the camera on skull and face close-ups.
- **Band rhythm:** describe the feel of the playing in words ("slow heavy strokes", "fast pounding rhythm"). Tim picks the take whose strokes sit best on the beat.
- **Lighting changes are allowed** when the start frame prepares them (a faint glow that grows as torches come closer).
- **No new subjects appearing out of nothing.** If something must appear (a skull in a hatch), it should already be in the start frame, or Grok invents it and it will not match the sheet. Whatever a camera move reveals is invented too.
- **One shot per clip.** Grok cannot be told to cut: "hard cut" lines turn into cross-fades or merged shots. Cuts happen in the edit.
- **No lettering that appears or changes** during a clip; letters drift. Text is added in the edit.

### Camera words

One named move per clip, in the first or second sentence. Without an instruction Grok usually keeps the camera still, but a slow zoom can creep in, so lock it on purpose.

| Want | Write |
| --- | --- |
| Locked | "Locked camera, fixed framing." This replaces our older "the camera holds still". "Stable camera" and "steady shot" reportedly do not lock it. |
| In | "Slow push-in toward [subject]". Goes further than asked, so leave room at the frame edges. |
| Out | "Slow pull-back, revealing [what]". |
| Sideways | "The camera drifts slowly to the left". |
| Follow | "Tracking shot alongside [subject]", "handheld tracking shot following [subject]". |
| Around | "Slow orbit around [subject]". The hidden side is invented. |
| Up | "Crane up", "tilt up to [subject]". |
| From the air | "Aerial push-in toward [subject]". |
| Energy | "Handheld camera", "fast tracking shot, strong motion blur". A locked camera on a fast rider reads slower. |
| Slow motion | Open the prompt with "Slow-motion shot," (best for dust, ash, sparks and water). |

Keep the shot size within a clip: a jump in distance can turn into a cut or a cross-fade.

### Timing and clip length

Grok reads time stamps ("0-3s: ...") and keeps the beats in order, but not the exact times. In tests, simple changes landed within about a second, body movements up to 2.5 seconds late, and every later beat was pushed back. Time stamps set the order, not the second.

- **4 to 6 seconds** (most shots): one action, at most a second beat joined with "then", and a hold. No time stamps.
- **8 to 15 seconds:** two or three time-stamped beats of at least 2 seconds each, camera first: "Locked camera, fixed framing. 0-3s: ... 3-7s: ... 7-10s: ...". A turn or a few steps takes about 2 seconds.
- **End on one thing.** With two actions in the last beat, Grok performs the first and settles.
- **Grok fits the action to the clip length.** Suggest the length the action needs plus about a second, so the edit can trim the slow start or the settle.
- **A single hit needs no time stamp.** Tim slides the clip onto the beat in the edit.

### Pinned frames for exact moments

When a moment must land exactly (two events on two different beats, a tower falling on the drop), pin pictures instead of writing times:

1. Make the extra picture as an edit of the approved start still, so only what should change differs (xAI's own advice).
2. In Video mode, Tim attaches the start still as First frame and the new picture as Last frame, or pins it as a keyframe at the second it must happen (paid plans; up to four keyframes, on a one-third-second grid).
3. The video prompt then describes only the motion between the pictures and the camera.

Clips with a pinned last frame or keyframes come out at 720p at most; the app can upscale them to 1080p. Say which shots use this method and give the edit prompt for each extra picture.

### Lip-sync

For a singing shot, keep Grok's audio on, because the lip-sync comes from the speech Grok generates with the picture.

- One short line per clip, the exact words in quotes, with a time mark for its start: "At 1s he sings into the microphone: '...'". Split a long line over two clips instead of one long clip.
- The singer faces a locked camera with the mouth clearly in frame. Then say how the jaw moves on the long vowels, the delivery (theatrical, dramatic, with bravura), and what the band and room do around him.
- Tell Tim to set the clip length to match the line. Grok cannot hear the song and offers only preset voices, so the mouth only roughly follows the words; long open vowels make it easier to line up in the edit. Lip-sync from a start frame is weaker than from text alone, so plan extra tries.
- For another tool (for example Suno video), ask whether it has a separate lyrics field and keep the words there if it does.

Other shots need no sound line, since Tim's song replaces Grok's audio. If a jaw moves when it should not, say silence twice: in the action ("he stays silent, jaw still") and as sound ("Sound: wind only, no speech").

## Instruments and hands

- Write every instrument with its counts: "a six-string electric guitar", "a four-string bass guitar", the drum kit piece by piece on its reference image.
- Hands on strings, sticks and microphones fail most often. Describe where each hand is, and check hands first in the result.
- State handedness in every guitar and bass shot, because Grok mirrors players.
- The full rules for band frames are in `band.md`.

## Open questions to settle in the first test session

Record the answer in "Lessons" and update the rule above.

1. Settled (King of Nothing, Nov 2026): "Image 1", "Image 2" wording in the order of attachment works.
2. Short anchor or full character block when a sheet is attached? Test the same shot both ways once and keep the winner.
3. Whole sheet as one reference, or a cropped single view? Start with the whole sheet.
4. Time stamps versus pinned frames on our own clips: run the test kit in the video research doc (plain 6 s, timed 8 s, and timed with a pinned last frame, on one approved still) and record how far each beat landed from its mark.

## Lessons

Dated notes from Tim's real results. Newest first.

- 4 Dec 2026 (Hide, screen close-up): asking for a close-up of a cinema screen "in a carved, gilded frame" made Grok draw a gold picture frame tight around the film, so it read as a painting or mirror. A cinema screen is a flat matte cloth with a plain black border, set back behind the gilded proscenium arch and curtains. For close-ups of an approved wide shot, attach that wide shot as Image 1 and ask Grok to show it from closer, keeping the screen and film unchanged.
- 2 Dec 2026 (Hide, gaming hall): a huge interior with a long list of decay words (rotting, torn, peeling, water-stained, broken, cobwebs) plus a 16mm lens from high up and "no people, everything sharp" came out looking like a video game render: every surface covered in the same grime and detail, nothing allowed to be plain or dark. Fix: one or two decay details only, leave big areas plain and in shadow, let the fog soften the distance, use 24-35mm at eye level with the far end softly out of focus.

- 1 Dec 2026 (Hide): Tim switched to text-only locations (no location images attached) and attaches only the band line-up for band images. When working this way, write one fixed location sentence per place and paste it word for word in every prompt, and bind band roles to positions in the line-up ("the first figure from the left in Image 1 ... is the singer").

- 1 Dec 2026 (Hide D1): with no sheet attached and only the text description, the cowboy again came out too big (hat above the door frame) and with two revolvers instead of one. "About as tall as the doors" is too loose: pin size to a landmark edge ("the top of his hat a hand's width below the top of the door frame") and check the revolver count.

- 1 Dec 2026 (Hide): Tim wants shots "super realistic and cinematic". Since quality words do nothing, answer it with camera language in the composition sentence: lens focal length (24mm, 35mm, 50mm, 85mm, macro), depth of field (shallow with the background softly out of focus for close-ups), camera height, and real light sources with their direction. A light beam works best seen up close at its source (a projector lens, a lamp), not across a whole room.

- 1 Dec 2026 (Hide, cinema): Grok cannot draw a projector beam correctly. Asked for a beam from behind the camera, it twice drew a narrow shaft coming in from one side instead of a cone that widens to fill the screen, and in the first try it put the booth window above the screen (the booth is always opposite the screen). Tim dropped the beam: show the screen glowing and leave the beam out, or keep it to a faint haze of light in front of the screen.

- 27 Nov 2026 (Hide): Tim chose to describe the cowboy fully in text in every prompt and not attach his sheet, so the character takes the scene's light instead of the sheet's studio light. When Tim asks for this, write a detailed description from the approved sheet (every garment, its shape, color and details, hands, skull) into the bible and paste it word for word; the sheet stays as the check reference. Watch whether details drift between shots and record the result here.

- 17 Nov 2026 (burned castle): the ruin built detail-first drifted. The throne grew as tall as the towers, too much of the building stayed standing, and burned spikes filled the horizon like a burned forest. Tim asked for "a total view of the castle burned down" first. Rule: make the overview of each story state first and build every detail shot of that state from it (see `locations.md`). Name the background that must stay ("the open meadow beyond, unburnt") and give big props a size against the building.
- 16 Nov 2026 (intro I1): a landmark left out of the prompt is left out of the image. The bridge vanished because the prompt did not name it. Every prompt of a location names its "must stay" landmarks from the bible, even when the location image is attached.
- 16 Nov 2026 (crown close-up): a close-up of the king's skull came back with hairline cracks and a seam that no prompt asked for, and it was lit like a studio while the wide shot was candlelit. A focus edit of a lit scene needs the light named again ("lit only by the candles, as in Image 2") and "smooth, intact skull". (Skull wording replaced on 2 Dec 2026: never describe the skull's surface.)

- 13 Nov 2026 (Tim's taste): in shots that feature one person, he likes the background softly out of focus with the scene still populated, rather than everything sharp or an empty room. Add "the background softly out of focus" to the composition sentence; the look line stays as it is.
- 13 Nov 2026 (band master): a line-up reference passes on its arrangement and flat studio light. Say it is for clothing only, "not their poses or arrangement", stagger the figures in depth, and ask for light falloff and floor shadows. Fixed the "looks fake" result on the next try; band.md's template now does this.
- 13 Nov 2026 (band, King of Nothing): editing one member out of a five-person line-up into a sheet works without cropping; all five came back as single-member sheets. Watch for bleed between neighbours: the guitarist's profile view wore the banjo player's jacket. A bare skull tends to get seam lines and spots; say "smooth, clean skull" again in the sheet prompt. (Skull wording replaced on 2 Dec 2026: never describe the skull's surface.)
- 13 Nov 2026: an object with a strong usual material keeps it. "Carved wooden crown with flaking gold paint" came out as a metal crown twice. Lead with the unusual material and say how much of it shows ("bare grey wood across most of it, only patches of gold paint"), and fix with an edit that names the object. Update same day: the edit and a separate crown prompt also came out metal (silver, with added skulls). Describing how it was made (rough pine boards, iron nails, saw marks, end grain, brushed gold house paint) worked first time. Rule: for an object in an unusual material, describe how it was built, then keep it as a prop reference.
- Closer views of a location (16 Nov 2026, King of Nothing): "show a closer view of the gate" made Grok invent a new building (square towers, giant gate, moat against the wall). Write it as the camera moving forward to a named spot, and list the features of the master that must stay (tower shape, roofs, window count, how big the door is next to a person).
- Sheets carry studio light and scale into shots (16 Nov 2026, King of Nothing shot 5): the merchant came out too big for the gate, bright and evenly lit, pasted on. In every shot with a sheet attached, give a scale anchor against the location ("the gate is about twice his height") and a light-match sentence: "He is lit by the same [light] as the [location], with no studio light, his colors slightly muted by the [weather], and a soft shadow on the ground at his feet."
