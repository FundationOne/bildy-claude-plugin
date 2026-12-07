![Bildy](assets/bildy_logo.png)

# Bildy for Claude

Bildy at [bildy.ai](https://bildy.ai) is a production tool for online shops and marketing teams. With this plugin you ask Claude for product photos and short video ads, and Claude makes them on your Bildy account. From one packshot Claude can make product shots on a white background and lifestyle scenes in any aspect ratio. For ads, Claude animates a product photo into a clip for TikTok, Reels or Shorts and cuts several clips into one ad with music. Claude shows you the models and what each job costs in credits before it spends anything.

You need a Bildy account. A new account gets 90 free credits a day for its first 3 days, and you can buy more on the [credits page](https://bildy.ai/credits).

## What you can ask Claude to make with Bildy

- "Make a square product photo of a blue ceramic mug on a warm studio background for my shop."
- "Here's my packshot. Put the bottle on a marble bathroom shelf in morning light, 4:5 for Instagram."
- "Which video models can make a five-second vertical ad, and what does each cost?"
- "Animate this product photo into a 5-second 9:16 clip with a slow push-in for a Reels ad."
- "Make a 15-second ad for this sneaker with three cuts and put this track under it."
- "Trim this clip to the first 4 seconds."
- "How many Bildy credits do I have left?"

## How to install the plugin

On claude.ai and in Cowork, open the plugin directory, search for Bildy and add it. In Claude Code, run this command:

```
/plugin install bildy --marketplace FundationOne/bildy-claude-plugin
```

## What the plugin adds to Claude

The plugin connects Claude to the Bildy MCP server at `https://bildy.ai/mcp` and adds two skills.

With the `bildy` skill, Claude checks the model list and your balance first, asks you before a paid job, follows each job until it finishes and shows you only what Bildy sent back.

With the `bildy-video` skill, Claude makes ads and videos with more than one shot. Claude writes a short plan with a price, then makes a character sheet, start frames and clips, and joins them into one video. Claude stops after each step so you can look at what it made before it spends more credits.

## How you sign in to Bildy from Claude

The first time Claude calls a Bildy tool, Claude asks you to sign in. You sign in on bildy.ai with your Bildy account (OAuth), and Claude gets a token for that account only. Claude never sees your password. Apps that ask for a key take a Bildy API key instead, which you can make on the [API docs page](https://bildy.ai/api-docs). To disconnect, remove the Bildy connector in Claude's settings.

## What each job costs in Bildy credits

Making or editing an image or a video costs Bildy credits. Listing models, checking a job, checking your balance and uploading a file are free. Claude reads the current price of each model from Bildy before it starts. Claude says what a job will cost and waits for your OK before it spends credits, unless you told it to go ahead. We refund the credits of a job that fails.

## Which data Claude sends to Bildy

Nothing from this plugin runs on your computer. The only server Claude talks to through this plugin is bildy.ai. Claude sends Bildy your prompts and any pictures, clips, songs or links you give it for a job. We send them on to the company that runs the model you picked (Google, Replicate or OpenRouter) to make the image or video. We keep results and uploads for about a day, so download anything you want to keep. Download links last one hour, and Claude can ask Bildy for a new one. The [privacy policy](https://bildy.ai/privacy-policy) has the details, and the [terms](https://bildy.ai/terms) apply to everything you make.

## How much you can make per minute and per hour

You can make up to 20 images a minute and 30 videos an hour. A single request can be up to 6 MB, so Claude sends larger pictures as links. Through this plugin, Claude can't open images you made earlier in the Bildy browser editor, can't buy credits and can't send emails.

## Who makes Bildy and how to reach us

Bildy is made by Fundation GmbH. You can find our contact details on the [Impressum page](https://bildy.ai/impressum).
