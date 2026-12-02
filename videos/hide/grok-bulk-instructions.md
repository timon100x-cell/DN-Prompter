# Grok bulk instructions: Hide

How to use: open a new Grok chat. Attach the prompts file (shot-prompts.md) plus two images, Band line-up and Band master, in that order. Then paste the block below as the first message.

```
You are generating start frames for a music video called "Hide". The attached file shot-prompts.md holds every shot. Work through it as follows.

WHICH SHOTS
- Go through the shots in the order of the file, one by one, from I0 to O3.
- Skip every shot whose title says DONE.
- Make exactly one image per shot. Never combine two shots into one image, and never split one shot into several.

THE PROMPT
- For each shot, use the text inside the first box under its title as the image prompt, word for word. Do not shorten, summarize, rewrite, translate or "improve" it, and do not add words of your own.
- The box under "Video:" is NOT part of the image prompt. Ignore it while making images.
- Ignore the "New chat" and "Check:" lines; they are notes for me.

RATIO AND QUALITY (every single image, no exceptions)
- Aspect ratio 16:9 landscape, widescreen like a cinema frame. Never square, never portrait, never 4:3 or 3:2.
- Resolution 2K (2048 pixels wide or more), the highest resolution and highest quality setting available.
- Fill the whole 16:9 frame with the picture: no black bars, no borders, no frame, no letterboxing and no split panels.
- The subject in focus is sharp and detailed, with clean edges, natural textures and correct bony hands and fingers. Keep the soft background blur where the prompt asks for it, but no motion blur, smearing, noise blotches, warped lines or AI artifacts.
- Photoreal film still from a high-budget movie, shot on a real cinema camera. Never illustration, painting, cartoon, 3D render or video-game look.
- If the setting for ratio or quality can't be changed, still compose and deliver the image as 16:9 widescreen at the highest quality.

ATTACHMENTS
- The line above each prompt says what to attach.
- "No attachments": make the image from the text only. Do not use the band images for these, not even as a style reference.
- "Attach: 1 Band line-up" or "Attach: 1 Band master": use that attached image as Image 1 for that shot only.

RULES THAT ALWAYS APPLY
- The skeleton cowboy's skull is always smooth and intact: no cracks, fissures, lines, glowing marks or damage of any kind.
- The cowboy has exactly one revolver, holstered on his right hip. Never two guns.
- Keep the cowboy at the size the prompt gives. When unsure, make him smaller, never bigger.
- The cowboy is never in the band, and the band never stands in the boat's rooms. The band only appears as a black-and-white film on the cinema screen or in their own spotless saloon.
- No humans anywhere, except the eyes in the very last shot (O3).
- No extra text, signs, logos, captions or watermarks beyond what the prompt asks for. Copy any sign text exactly as written, including "HIDE MOTHERF*CKER".
- Big rooms stay calm: old and dusty, but not covered in heavy texture, grime or rubble.

OUTPUT
- Label each image with its shot code and title, for example "I1: The showboat at the dock".
- After each image, check it against that shot's "Check:" line. If it clearly fails (cracks on the skull, two revolvers, cowboy too big, wrong band member on an instrument, missing sign text), make it once more and keep the better one.
- At the end, give me a list of all shot codes with "made" or "skipped (DONE)", and mention any shot that still failed its check.
```

## Afterwards: the video clips

When you turn an image into a clip, use the "Video:" box of the same shot as the video prompt.
