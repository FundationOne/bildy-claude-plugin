---
name: bildy
description: Make or edit AI images and short videos on the person's Bildy account, and trim, join or add sound to clips. Use whenever someone asks for a picture, photo, illustration, product shot, image edit, short clip or animation made with Bildy, asks which Bildy models there are or what they cost, or asks for their Bildy credit balance.
---

# Making images and videos on Bildy

The Bildy tools make pictures and clips on the person's own Bildy account, and every generation spends that person's credits. Follow these steps every time.

## Before anything that costs credits

1. Call `images_list_models` or `videos_list_models` to read the current models and prices. Prices and models change, so never quote them from memory.
2. Call `credits_balance`. Budget against `total`, never against one bucket underneath it.
3. Pick a model that fits the ask and say in one line which model you picked, what the job costs and what the balance is. Then wait for the person's OK. Skip the wait only when the person already said to go ahead, or gave a budget the job fits in.

Listing models, checking a job, checking the balance and `files_upload` are free. Calls to `images_generate`, `images_edit`, `videos_make_storyboards`, `videos_generate` and the editing tools cost credits.

## Choosing a model

- Read each model's description in the list. Use the model the person names. Otherwise pick the default the list marks, or one whose description fits the job (text in the picture, photo realism, edits of a supplied photo).
- For video, read the lengths each model allows, whether it needs a first frame (`needsImage`), how many reference pictures it takes (`maxReferenceImages`) and whether it takes a first frame and references together (`framesOrReferences`). Send only what the model takes.
- Pass `ratio` from the ask: 1:1 for a square, 16:9 for landscape, 9:16 for a phone story or reel.

## Writing the prompt

Write the prompt yourself from what the person asked for. Name the subject, the setting, the light, the camera and the style. For a clip, also say what moves, what the camera does and how long each part takes. Keep the person's own words for anything they were specific about. Do not add real people, brand logos or text the person did not ask for.

## Jobs run in the background

1. A generation tool answers with a job id. Store the id.
2. Call `images_get_job` (images and storyboards) or `videos_get_job` (clips) until the status is `completed` or `failed`. An image takes seconds to a minute. A clip takes several minutes, so tell the person it is running and check again after a while.
3. Editing tools (`videos_trim`, `videos_compose`, `videos_add_audio`, `videos_extract_frame`, `videos_render_timeline`, `videos_join`) are jobs too: poll them with `videos_get_edit`.
4. Show only what the finished job returned. `images_get_job` attaches the finished pictures to the chat. For a clip, give the download link. If a job fails, say so and say why if Bildy gave a reason. Never describe or link a result you did not get back from a tool.

## Links, files and limits

- Download links last one hour. Keep job ids, and call the job tool again for a fresh link when an hour has passed.
- Bildy deletes results and uploads after about a day. Tell the person to download what they want to keep.
- A request can be up to 6 MB, so send pictures as links (`imageUrls`, `imageUrl`). For a file on the person's machine, call `files_upload`, upload the file to the `uploadUrl` it returns, and pass its `url` on.
- Send an `idempotencyKey` with every paid call. If an answer gets lost, send the same call with the same key: Bildy returns the same job and charges once. A 409 `request_in_flight` means the first call is still running, so wait and send it again.
- A 402 means the balance ran out. Stop and tell the person. They can buy credits at https://bildy.ai/credits. You cannot buy credits for them.
- Bildy refunds the credits of a failed job.
- Images are limited to 20 a minute and videos to 30 an hour.

## Things these tools can't do

The tools can't open pictures from the person's history in the Bildy browser editor, can't buy credits and can't send emails or post anywhere. Say so plainly when someone asks.

For a video with several shots, a recurring character or a story, use the `bildy-video` skill.
