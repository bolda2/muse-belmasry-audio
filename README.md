# muse-belmasry-audio

Voice-over clips generated with Bel Masry (male Egyptian-Arabic voice) for the Muse agent's videos.

- `audio/audio N.wav` - one clip per sentence, numbered in the order they were generated (WAV, mono, 22 kHz, original quality).
- `audio/index.json` - which sentence is in which file (`n`, `file`, `seconds`, `text`). Use it to match clips to scenes.

## Download a clip
Raw URL pattern (spaces in names must be written as `%20`):

    https://raw.githubusercontent.com/bolda2/muse-belmasry-audio/main/audio/audio%201.wav

Fetch `audio/index.json` first, then download the clips you need.

## Workflow
1. Muse writes the sentences (one per line, max 400 characters each) and gives them to the user.
2. The user's assistant generates them with `belmasry.js say` and publishes the clips here (`audio/` + `index.json`).
3. Muse downloads the clips from the raw URLs and places each one in its scene.
4. When the audio is safely inside the video, the clips can be deleted from this repo and from the local `audio for muse` folder.
