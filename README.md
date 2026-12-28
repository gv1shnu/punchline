# Punchline Memes

![TypeScript](https://img.shields.io/badge/typescript-7-3178C6)
![React](https://img.shields.io/badge/react-19-61DAFB)
![Vite](https://img.shields.io/badge/vite-8-646CFF)
![Vision](https://img.shields.io/badge/vision-MediaPipe-0097A7)
![Stickers](https://img.shields.io/badge/stickers-GIPHY-8A2BE2)
![Node.js](https://img.shields.io/badge/node.js-20%2B-5FA04E)

Punchline adds timed reaction stickers to videos in your browser. It analyzes frames locally and lets you preview or export the result.

![A llama runs into an electric fence while Punchline adds BOING, LOUD and bruh stickers in time](docs/demo.gif)

*The demo uses the built-in emoji stickers. With a GIPHY key, as on the live site, you get animated GIPHY stickers instead.*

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

The demo GIF (`docs/demo.gif`) is a shortened, resized excerpt of [Caminandes: Gran Dillama](https://studio.blender.org/films/caminandes-2/) with stickers added. The film is (CC) caminandes.com, Blender Foundation, and the GIF is shared under the same licence, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
