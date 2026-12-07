---
name: bildy-video
description: Turn one short idea into a finished multi-shot video on Bildy - a plan with a price, a character sheet, start frames, clips and a final cut - with the person's approval before each paid step. Use when someone wants a video longer than one clip, a short film, an ad, a reel with several cuts, or a recurring character across shots, made with Bildy.
---

# A multi-shot video from one idea, made on Bildy

The person gives you an idea: a sentence, maybe a line of dialogue, maybe a picture for the look. You write every prompt. You stop after each step, show what you made and what it cost, and wait for an OK before the next paid step. If the person says to run it all without stopping, do that, but still stop before the spend goes more than 10% over the price they agreed to.

Follow the `bildy` skill for models, prices, jobs, links and limits.

## Step 1: the plan and the price (free)

Write a short plan and show it in the chat:

```
Title:
Idea: {the person's words, unchanged}
Format: {total seconds}, {ratio, 16:9 unless asked}, {resolution}
Look: {one line on era, camera, lens, light, colour and grain, repeated unchanged in every prompt}
Cast: {per recurring person: age, face, eyes, skin, hair, clothes with colours, jewellery with its side of the body}
Place: {where, time of day, light, props that recur}
Shots: {per shot: seconds, what happens, camera, dialogue in quotes}
Sound: {ambience, music style and tempo, or "no music"}
```

Call `credits_balance`, `images_list_models` and `videos_list_models`. Pick an image model for the sheet and frames and a video model for the clips. If the plan has dialogue, pick a video model whose description says it makes speech with lip-sync. If none does, say so and offer silent clips.

Estimate the cost as: sheets x 2 variations, start frames x 2 (one redo each), clips x 1.25. Show the estimate in credits next to the balance and wait for an OK.

## Step 2: character sheets

Make one sheet per recurring person, so the person looks the same in every shot. Use `images_generate` for a person described in text, and `images_edit` when the person gave a photo. Ask for `variations: 2` at 16:9. Only use a photo of a real person when it shows the person you are talking to, or someone they say agreed to it. Never use public figures.

Prompt for a sheet: one wide sheet on a plain off-white background with thin panel borders and small labels. Row 1 is a turnaround (front, three-quarter left, left profile, back, right profile, three-quarter right) in even daylight. Row 2 is head-and-shoulders close-ups with a neutral face and three or four named expressions, plus a detail panel for eyes, jewellery and clothing print. Spell out every feature that tends to drift: face shape, eye colour, freckles, hair length and parting, each piece of jewellery and its side, each clothing item with colours. End with real skin texture, five fingers on each hand, no text beyond the labels, no logos, no extra people.

Show both variations and say which one you would keep.

## Step 3: start frames

Make one start frame for each shot that opens a clip. Use `images_edit` with the chosen sheet in `imageUrls`, the video's ratio and a prompt that places the character in the shot, with the look line from the plan. Check each frame against the sheet before you show it: same face, same clothes, jewellery on the same side, the same ratio as the video.

## Step 4: clips

Make one test clip first. Call `videos_generate` with the start frame as the first frame, the sheet as a reference picture when the model takes both, the shot's seconds and ratio. In the prompt, refer to the pictures in the order you send them ("image 1", "image 2").

Write each clip prompt with:

- who holds the camera, where they stand and what they film on, and the small shake and focus changes that come with it
- the look line from the plan, unchanged
- the shot split into timed beats (0.0-2.0s, 2.0-5.0s): the action, the expression by its name on the sheet, any dialogue word for word
- the sound: ambience, or music style and tempo, or "no music"
- a closing list of what must not happen: no cuts inside a locked shot, no change of face, hands or clothes, no text, captions, logos or watermarks, no extra people

Before each paid call, compare the prompt with the sheet and with earlier prompts: car colour, which door is open, which wrist the bracelet is on, the clothing print, the ratio. Fix any difference first.

Show the test clip. If the face drifts, the camera moves in a shot that should be still, or hands go wrong, change the part of the prompt tied to that fault and make it again. After two redos of one shot, stop and ask the person. Once the test clip is approved, make the other clips.

## Step 5: the final cut

For one clip, deliver it. For several, call `videos_render_timeline` with one cut per clip in the plan's order, naming each clip by its `videoJobId`, or call `videos_join` for clips that already have their own sound. Use `videos_add_audio` to put a song or a music bed under a cut that has none. Poll with `videos_get_edit` and give the person the download link, what it shows, and the total credits spent. Remind them that Bildy deletes the files after about a day.
