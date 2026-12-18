# Pixel Knife - Interactive TikTok Live Game

> A knife cuts your viewers' profile pictures out of plain blocks of color, live.

![Pixel Knife](thumbnail.webp)

A knife cuts your viewers' profile pictures out of one block of color: in half, in half again, until the face is there. Every gift cuts the photo of who sent it, and bigger gifts cut finer.

**[Play Pixel Knife on Livecade](https://livecade.io/games/pixel-knife/?utm_source=github&utm_medium=readme&utm_campaign=pixel-knife)** - runs as a single browser source in OBS, Streamlabs, or TikTok LIVE Studio. Nothing for viewers to install.

## How viewers play

Viewers take part with the actions TikTok already gives them: **gifts**, **follows**, **comments**. Every action below is rebindable, so you decide which interaction drives which effect.

| Action | What it does |
| --- | --- |
| **Quick Chop** | The viewer's photo in 16 by 16. A follow by default |
| **Chop** | The photo in 32 by 32. A Rose by default |
| **Fine Chop** | The photo in 64 by 64. A Finger Heart by default |
| **Super Fine** | The photo in 128 by 128. A Doughnut by default |
| **Golden Portrait** | A golden knife, 128 by 128, and a gold frame on the shelf. A Hand Heart by default |
| **Masterpiece** | The photo in 256 by 256 across the whole board. A Money Gun by default |
| **Mosaic** | The sender's face built from 1,024 small photo tiles. A Galaxy by default |

## How it works

### Halved until it is a face

One color becomes two, then four, then thousands. Each piece shows the average color of its part of the photo, so the face appears by itself.

### Bigger gifts cut finer

From 32 by 32 for one coin up to 256 by 256. The stream shows the cuts and the pixels as they climb.

### Finer in place

A second gift from the same viewer carries on with the photo on the board instead of starting a new one.

### A line and a shelf

The next faces wait in a line viewers can see, and finished portraits stand on a shelf behind the board with their names.

## About the game

A soft block of one plain color drops on the board. The knife halves it, the halves slide apart and each takes its own shade. Then the knife turns and goes through again, and again, faster every time. At eight by eight it is still a puzzle, at sixteen somebody in chat recognizes it, and at sixty-four by sixty-four your viewer is looking back from 4,096 little cubes. It takes about four seconds. Then the portrait goes up on the shelf with their name and the next block falls.

### Every gift cuts a photo

More coins cut finer. Out of the box a Rose cuts the sender's photo into 32 by 32, a Finger Heart into 64 by 64 and a Doughnut into 128 by 128. Gifts without a trigger of their own do the same by their coins, and every gift goes ahead of the free photos. If somebody sends again while their photo is on the board, it is not started over: the knife keeps going and the face gets finer in place.

### Three big shows

A Hand Heart is cut with a golden knife, and the portrait goes up on the shelf in a gold frame. A Money Gun gets the Masterpiece: 256 by 256, which is 65,536 pixels of one face across the whole board. A Galaxy builds a Mosaic, where the sender's face is put together from 1,024 small tiles, made of the photos cut on your live.

### Never an empty board

Nobody has to play it. With no gifts in line the knife cuts photos of people who are in your chat, or a few warm-up pictures such as a strawberry or a hot air balloon. A gift always goes first, and the knife picks up speed by itself when the line gets long.

## What it looks like on stream

<img src="stream.webp" alt="Pixel Knife running on a TikTok Live" width="320">

[Watch Pixel Knife gameplay](https://cdn.livecade.io/games/pixel-knife.mp4)

## What you can configure

- **Language** - Thirteen languages for everything on screen
- **Reveal speed** - Calm, normal or fast. The knife also speeds up by itself when many viewers are waiting
- **When nobody is in line** - Photos of your viewers, warm-up pictures, or a knife that rests
- **Other gifts cut too** - A gift with no trigger of its own still cuts the sender's photo, finer for more coins. On by default
- **Scene** - A soap studio, a sushi counter, or your own color, a transparent background or your own image
- **Colors** - The text and the accent color
- **Stream layout** - The game alone, or lower on the screen with room for your camera on top

## Languages

English, Spanish, Portuguese, French, German, Italian, Indonesian, Arabic, Turkish, Russian, Hindi, Romanian, Filipino

## FAQ

<details>
<summary><strong>Do I have to play Pixel Knife?</strong></summary>

No. It runs by itself the whole time, so you can talk to your viewers while the knife works.

</details>

<details>
<summary><strong>How do viewers get their photo cut?</strong></summary>

Any gift cuts the photo of who sent it, and a follow cuts a quick one. When nobody is waiting, people who write in chat get their turn too. You can change every trigger.

</details>

<details>
<summary><strong>What happens when many gifts come at once?</strong></summary>

Every sender gets their own turn and the knife speeds up while the line is long. Gifts from a viewer who is already waiting are added to the same photo and make it finer.

</details>

<details>
<summary><strong>What if a viewer has no profile picture?</strong></summary>

Their initials are cut out of color instead, so their gift is still on screen with their name.

</details>

<details>
<summary><strong>Will Pixel Knife run on my PC?</strong></summary>

It renders in 3D on the computer running your stream. Try it in the dashboard preview before you go live.

</details>

<details>
<summary><strong>How do I add Pixel Knife to my TikTok Live?</strong></summary>

Add one browser source URL to OBS or TikTok LIVE Studio and go live. The game is a 9:16 vertical overlay, and there is no plugin or app to install.

</details>

## Setup

1. [Create a Livecade account](https://app.livecade.io/register?utm_source=github&utm_medium=cta&utm_campaign=pixel-knife)
2. Copy your overlay browser source URL
3. Paste it into OBS, Streamlabs, or TikTok LIVE Studio
4. Pick Pixel Knife, set your triggers, and go live

Runs in the browser, so it works on Windows and macOS with nothing to download. [See all TikTok Live games](https://livecade.io/tiktok-live-games/?utm_source=github&utm_medium=readme&utm_campaign=pixel-knife).

---

_This repository documents Pixel Knife, a hosted interactive game by [Livecade](https://livecade.io/?utm_source=github&utm_medium=footer&utm_campaign=pixel-knife). The game runs on Livecade's platform, so there is no source to install here._
