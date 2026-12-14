# Stage 4B: The band (optional)

Goal: approved references for the band and its stage, and an approved still for every band shot.

Most of Tim's videos cut between the story and frames of a heavy metal band playing, preferably in one of the story's own locations. The band frames must look like they were shot in the same world on the same day as the story frames: same look line, same location references, same light.

Fixed facts (Tim, 13 November 2026):

- Every band member is a skeleton.
- The band dresses to fit the video's world.
- The skeleton cowboy is not in the band. Never put him in a band frame unless Tim asks.
- The line-up is different in every video. Nothing about the band is saved between videos, so ask the band questions fresh every time. If Tim says "same band as <earlier video>", copy that video's band section and sheets and only ask what changes.

Run this stage after the locations are approved, because the band plays in one of them. Skip it when Tim says the video has no band.

## Band questions

One round. Mark one suggested answer per question as "(a, recommended)" so a plain "yes" is clear. Suggest answers that fit this video's world.

1. **Line-up.** How many members, and who plays what? (For example: singer, two guitarists, bassist, drummer.)
2. **Wardrobe.** What does the band wear in this world? Offer two or three directions drawn from the world and the story characters' wardrobe.
3. **Instruments.** Modern metal instruments as they are, or built to fit the world (for example weathered wood and iron)? Any signature shapes or colors?
4. **Gear on stage.** Amps, cables and microphone stands visible, or instruments and drum kit only?
5. **Stage.** Which approved location do they play in, and in which light variant?
6. **Anything else in frame.** An audience, fire, story characters? Default: the band alone.

Guitarists and bassist are right-handed unless Tim says otherwise.

## Telling skeletons apart

Skeletons have no faces, so members are told apart only by what is on and around the bones. Give each member one strong difference in each of these, and never reuse one between members:

- headwear or hair (a hood, a helmet, long grey hair, a bare skull)
- the silhouette of the main garment (long coat, bare ribs with a vest, cloak, armor)
- one color accent from the video's palette
- build (tall and narrow, broad, short)

Their instrument does the rest.

Faces do not have to show (Tim, 14 Dec 2026). Members may hide their skulls completely behind masks, helmets or wraps; bone hands are enough to show they are skeletons. Do not assume every skull must be visible, and ask Tim which members, if any, show their face. Don't show bare ribcages by default either: in I'm an Earthquake only the singer shows his ribs. Propose these differences yourself in the summary after the questions and let Tim adjust.

## What goes into the bible

- **Band identity line**, shared by every member, word for word: `a skeleton with a smooth, intact, weathered bone-white skull and empty dark eye sockets`. No cracks, fissures or markings on any skull unless Tim asks.
- Per member: a **member block** (build, headwear, garments with material and color), the **instrument**, **handedness**, **stage position** (left, center, right, back) and a **short anchor** of about ten words.
- Per instrument: an **instrument block** with counts. Use these numbers unless Tim's instrument differs:
  - Electric guitar: six strings, six tuning pegs, one neck.
  - Bass guitar: four strings, four tuning pegs, a longer neck.
  - Drum kit: one bass drum, one snare drum, two rack toms, one floor tom, one hi-hat, two crash cymbals, one ride cymbal, one stool.
- **Stage:** the location, the light variant, and where the gear stands.

## References, in this order

Every reference prompt follows `grok-rules.md` and ends with the video's look line.

### 1. Line-up

One new image of the whole band standing side by side on the plain light grey background, even light, no instruments, full body, same scale. This is approved first because it shows whether the members are different enough from each other, and it lets the whole band count as one reference later.

```
[Number] skeletons stand side by side facing the camera in neutral poses, arms relaxed at their sides, each visible from skull to boots. Each has a smooth, intact, weathered bone-white skull and empty dark eye sockets. From left to right: [member 1 block]; [member 2 block]; [member 3 block]; ... Soft, even studio light from the front with no hard shadows. Plain light grey background. Wide full-body shot at eye level, all [number] figures at the same scale with clear gaps between them, everything sharp. [Look line]
```

List the members left to right in their stage order, drummer last. More than five members: make two line-ups.

### 2. Member sheets

One sheet per member who gets shots of their own, made as an edit of the approved line-up:

```
Create a character sheet of only the [second] figure from the left, alone, on the same plain light grey background. Show three full-body views side by side at the same scale: front, left profile and back. Add one head-and-shoulders portrait facing the camera on the right. Keep the skull, [headwear], [main garments] identical in every view. Even studio light, thin gaps between views, no text or labels.
```

If Grok cannot isolate one figure, ask Tim to crop that member out of the line-up and use the crop as the source for the sheet. Check each sheet with the checklist in `characters.md`.

### 3. Instruments

Optional. Tim (14 Dec 2026): no need to generate the instruments separately; small differences between shots are fine. Skip this step unless he asks or an instrument keeps coming out wrong. Write the instruments with their counts in the band master prompt instead.


One clean image per different instrument, alone on the plain light grey background, whole instrument in frame, counts stated. The drum kit is one image. For instruments built in an unusual material, describe how they were built (see Lessons in `grok-rules.md`).

### 4. Stage plate

An edit of the chosen location reference: the same place with the gear set up and no people. It fixes where everything stands for every band frame.

```
Add a band's gear to this place, with no people: [the drum kit centered at the back on the floor], [one amplifier at the left and one at the right], [one microphone stand at the front center]. Keep the layout, landmarks, surfaces, lighting and framing exactly as they are.
```

Attach the drum kit image as Image 2 when the kit matters, with the job line "Image 2 is the drum kit: keep its drums and cymbals".

### 5. Band master wide

The full band in position. This is the hardest image of the video, so it is made and approved once, and other full-band angles are edits of it.

Never ask for the members to stand "in position" facing the camera: with the line-up attached, Grok copies its straight row and flat light and the band looks pasted in (King of Nothing, 13 November 2026). Stagger the depths, turn members toward each other, and ask for light falloff and floor shadows.

```
Settings: 16:9, 2K. Attach in this order: 1 stage plate, 2 line-up

Image 1 is the stage: keep its room, gear positions and lighting. Image 2 is the band line-up: use it for each member's skull, headwear and clothing only, not their poses or arrangement. [Number] skeleton musicians are spread across the stage at different depths in the quiet second before the first note: [singer anchor] at the microphone stand in the foreground center, gripping it with one hand; [guitarist anchor] further back at the left with his weight on one leg, [guitar block] low on its strap; [bassist anchor] at the right, half turned toward the drummer, holding [bass block]; and [drummer anchor] seated on the stool behind the drum kit at the back with both sticks raised. [Handedness sentence.] [Light from the location's approved variant, falling off toward the walls, each figure casting a soft shadow on the floor, every member still readable.] [Colors.] Wide shot from slightly off center at chest height, the singer large in the foreground and the band receding behind him, [number] figures in one scene. [Look line]
```

Save as `refs/band-lineup`, `refs/band-<member>-sheet`, `refs/prop-<instrument>`, `refs/stage-plate`, `refs/band-master`.

## Band shots

The band master and the first band images are numbered B1, B2 and so on. Once the song map exists (`song-map.md`), band clips are planned inside each section like any other shot, so the band sits where the music needs it (solos, breakdowns, big chorus hits). Tim can write his own band shots or pick from this kit. Offer the kit once, as a list he can answer with numbers.

| Kit shot | Attach | Note |
| --- | --- | --- |
| Full band, wide | stage plate, line-up | This is the band master |
| Full band, low angle or from the side | band master | An edit: "Lower the camera to knee height ..." |
| Singer, medium or close-up | band master | Short focus edit |
| Guitarist, medium | band master (+ guitar if it comes out wrong) | Short focus edit |
| Fretting or picking hand, extreme close-up | band master (+ instrument) | Short focus edit |
| Bassist, medium | band master (+ bass) | Short focus edit |
| Banjo or other player, medium | band master (+ instrument) | Short focus edit |
| Drummer from the front | band master | Only the drummer and the back of the room |
| Sticks and cymbal, extreme close-up | band master | Short focus edit |
| Over a shoulder into the room | band master | Shows the place from the stage |

**Default for every single-member shot: a short focus edit of the band master.** Tim's discovery (King of Nothing, 13 November 2026): a plain edit of the approved band master ("focus on the head of the lead singer") came out better than a new image built from sheet and stage plate, with natural background blur and the band still there. Tim wants these prompts short: one or two sentences, no role lines. For players he wants passion (leaning into the solo, head thrown back), frozen sharp with no motion blur. Add the member's instrument image as Image 2 only when the instrument comes out wrong.

Focus edit template:

```
Focus on the [member] playing [his instrument with its count, e.g. the five-string banjo] with passion, [one pose detail], sharp and frozen with no motion blur. [Who else is visible from this angle, softly out of focus, or "Only the [member] is in the frame".] Keep his skull smooth and clean, and keep his clothes, the instrument, the room and the light as they are.
```

**A new story state means a new band master.** When the story changes the stage (the ballroom burns, the morning after), make the empty stage in that state first, then edit the band master into it ("the band burned and covered in ash"). Every band shot in that part of the song is then a focus edit of that new master.

Single-member shots are the reliable ones. Keep full-band shots to a few.

Build each band shot as in `shots.md`, with these additions. The longer single-member template below is the fallback for when a focus edit fails twice:

- **Passion, frozen.** Players are shown mid-performance with energy (leaning in, head back, sticks high) but sharp, with no motion blur and nothing flying mid-air. The video model adds the motion.
- **Counts in the prompt.** Write the instrument with its numbers every time: "a six-string electric guitar", "a four-string bass guitar".
- **Handedness.** Right-handed means the right hand is at the strings near the body and the left hand is on the neck. Say it in the prompt for every guitar and bass shot.
- **The drummer sits.** "Seated on the stool behind the drum kit". A standing drummer is a failure.
- **Straps and cables once.** One guitar strap over the shoulder. Name a cable only if the stage plate shows amplifiers.
- **Same light as the story.** Use the light of the approved location variant, word for word from the bible.
- **A solo shot shows only that player.** (Tim, 13 November 2026.) The camera focuses on that one member; the singer is not added to every shot. Other members appear only where they really stand behind or beside the player in the band master, and then softly out of focus. Seen from the front, the drummer sits at the back, so his shots show only him and the back wall of the room, no other members. Write "Only the [member] is in the frame" when nobody stands behind him, or "the [members] behind him softly out of focus" when they do. Attach the band master as Image 1.

Single-member template:

```
Image 1 is the stage: keep its layout, gear positions and lighting. Image 2 is the character sheet: use it for the skull, [headwear] and clothing only. Image 3 is the guitar: keep its shape, color and six strings. One skeleton guitarist, [short anchor], stands at the left of the stage with the six-string electric guitar on a strap, right hand holding a pick resting on the strings and left hand on the neck, the moment before he strikes. [One or two stage details in view.] [Light, member clearly readable.] [Colors.] Medium shot at eye level, framed from the knees up with open space on the right, one figure in one scene. [Look line]
```

## Checking a band result

Use the checklist in `shots.md`, and check these first, because they fail most:

- Hands: five bone fingers each, in a position that could play the instrument.
- String and tuning peg counts. One neck per guitar.
- Drum kit pieces match the instrument block, and the drummer is seated.
- Handedness matches the bible in every guitar and bass shot.
- The right number of members, each matching the line-up: headwear, garment, color accent.
- Smooth, intact skulls.
- Gear stands where the stage plate puts it.
- The skeleton cowboy is not in the frame.
- Only members who would really be in view from this camera, the others softly out of focus. Nobody added who stands outside the view (the singer does not belong in a drummer shot from the front).

## Settled in King of Nothing (Nov 2026)

1. Editing one member out of the line-up into a sheet works without cropping. Watch for clothing bleeding between neighbours.
2. The line-up holds all five members in the band master, as long as the prompt says it is for clothing only and staggers them in depth.
3. Instrument counts fail most on the banjo and the drum kit. Attach the instrument image as a second image when a focus edit gets one wrong.
