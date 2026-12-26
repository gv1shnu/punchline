# Punchline Memes

Punchline adds timed reaction stickers to videos in your browser. It analyzes frames locally and lets you preview or export the result.

![Punchline upload screen](docs/home.png)

**Try it:** [vishnugandarapu.in/punchline](https://www.vishnugandarapu.in/punchline/)

## Run locally

Install Node.js 20+ and pnpm, then run

```bash
pnpm install --frozen-lockfile
cp .env.example .env
pnpm dev
```

Open the URL printed by Vite. Set `GIPHY_API_KEY` in `.env` to use GIPHY stickers. Without a key, the app uses emoji. Run `pnpm test` for tests and `pnpm build` for the production build.

## How it works

MediaPipe detects poses, faces and objects in sampled frames. The app combines these signals with camera movement and audio levels to time reactions. A server endpoint proxies allowed GIPHY searches. The video stays on the device.

## Known limits

Videos are limited to three minutes and 500 MB. Export runs in real time and the available format depends on browser support. Model files are downloaded from Google. GIPHY content requires compliance with its terms and attribution. Production deployments need an appropriate GIPHY key.

## Licence

Original project code is MIT licensed. See [LICENSE](LICENSE). Dependencies retain their own licences. MediaPipe is Apache 2.0. The remotely hosted models and GIPHY stickers remain subject to their respective terms and are outside the project licence. See [GIPHY developer terms](https://developers.giphy.com/terms/).
