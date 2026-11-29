# TikTok · Tune My Feed (demo prototype)

A clickable TikTok-style app (plain HTML/CSS/JS, no build step) that adds one new feature: **Tune My Feed**. Long-press any video, tap *Tune My Feed*, set how much of each topic you want, and the upcoming For You videos are re-ranked right away.

This is a concept prototype for a demo. It is not affiliated with TikTok. 

## Why this exists

**The problem.** I interviewed 7 college students about how they use TikTok. The top frustration: when the For You feed goes off (one friend-sent video can skew it), there's no fast way to fix it, so people switch to Instagram Reels. TikTok does have topic settings, but they're buried in Settings.

**The idea.** Put feed control where users already are. Long-press a video, right where "Not interested" lives, and turn each topic up, down or off. The next videos change immediately instead of after days of retraining.

**What to try.** Open the live demo, long-press any video, tap *Tune My Feed*, drag Food to "More" and save. Upcoming videos re-rank on the spot. In a demo run, that took Food from about 1 in 10 upcoming videos to 5 in 10.

**What happened.** In a usability test, 3 of 3 NYU students understood the sliders with no explanation, and 2 of 3 picked them as their favorite feature. I pitched the MVP to 7 product managers at the NYU Product Management Club.

**How it was built.** Plain HTML, CSS and JavaScript, built with Claude Code. Each slider sets a topic's weight, and the queue re-ranks 131 videos across 6 topics.

Full case study: https://www.kasonlin.com/tiktok.html

## Try it live

**👉 https://tiktok-tune-my-feed.vercel.app**

Works on any phone or laptop, no setup needed. On a laptop it shows inside an iPhone frame.

**On an iPhone:** open the link in Safari, tap Share → **Add to Home Screen**, then open it from the home screen. It runs full-screen with no Safari bars, like a real app.

## Updating the live site

The site is hosted on Vercel and connected to this GitHub repo. Every push to `main` redeploys it automatically in about 30 seconds:

```bash
git add .
git commit -m "What I changed"
git push
```

## Run it locally (optional)

For offline work or testing changes before pushing, run this from this folder:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

Then open http://localhost:8000. To try it on a phone on the same Wi-Fi, find your laptop's IP with `ipconfig getifaddr en0` and open `http://<that-ip>:8000`. If macOS asks whether Python can accept incoming connections, click **Allow**.

## Files

| File | What it is |
|---|---|
| `index.html` | App shell (feed, top bar, bottom nav, phone frame) |
| `styles.css` | All visuals |
| `app.js` | Feed, gestures, sheets, screens, ranking engine, demo panel |
| `icons.js` | Inline SVG icons |
| `data/videos.json` | The 131 videos (topic, creator, caption, sound, counts) |
| `data/videos.js` | Copy of the JSON, used only if you open `index.html` directly without the server |
| `videos/` | 720×1280 H.264 clips with music (≈3 MB each) plus a `.jpg` poster for each |
| `img/avatars/` | Creator avatars (cropped from the clips) |
| `DEMO.md` | 60-second walkthrough script |

**To swap in your own clips:** drop a vertical `.mp4` and a `.jpg` poster into `videos/`, then add or edit an entry in `data/videos.json`. `topic` must be one of `food, travel, music, fitness, pets, comedy`. If you edit the JSON, regenerate the fallback with:

```bash
python3 -c "import json;d=json.load(open('data/videos.json'));open('data/videos.js','w').write('window.VIDEOS_FALLBACK = '+json.dumps(d,ensure_ascii=False)+';\n')"
```

## Demo controls
- **Demo panel:** press `D` (laptop), tap the video with two fingers (phone), or triple-tap the status bar. It shows the topic mix of the next 10 videos before and after your last save, and has a **Reset demo** button.
- **Laptop keys:** ↑/↓ or the scroll wheel = swipe, Space = pause, L = like, M = mute, H = long-press menu, Esc = back.

## Credits
Most video clips and all music are from [Mixkit](https://mixkit.co) under the free Mixkit license. Track names are shown as each video's sound. Font: TikTok Sans (Google Fonts).

The sunflower clips are from Wikimedia Commons:

- travel-19: [2022-08-02 LJUBLJANA Krajinski park Tivoli Magnoliopsida Helianthus SONČNICA.webm](https://commons.wikimedia.org/wiki/File%3A2022-08-02_LJUBLJANA_Krajinski_park_Tivoli_Magnoliopsida_Helianthus_SON%C4%8CNICA.webm) by NaIzletuSi ™, CC BY 3.0 (cropped to vertical, music and text added)
- travel-22: [Field of Spring Okanagan Sunflowers (Balsamorhiza sagittata) in East Knox Mountain Park.webm](https://commons.wikimedia.org/wiki/File%3AField_of_Spring_Okanagan_Sunflowers_%28Balsamorhiza_sagittata%29_in_East_Knox_Mountain_Park.webm) by Extemporalist, CC0 (cropped to vertical, music and text added)
- travel-20, travel-21: [Helianthus annuus fc04.ogg](https://commons.wikimedia.org/wiki/File%3AHelianthus_annuus_fc04.ogg) by Fczarnowski, CC BY-SA 4.0 (cropped to vertical, music added)
- travel-23, travel-24: [Heliotropism in Helianthus annuus.webm](https://commons.wikimedia.org/wiki/File%3AHeliotropism_in_Helianthus_annuus.webm) by Australian Academy of Science, CC BY 3.0 (cropped to vertical, music and text added)
- pets-19: [Male bullfinch (Pyrrhula pyrrhula) feeding on sunflower seed.webm](https://commons.wikimedia.org/wiki/File%3AMale_bullfinch_%28Pyrrhula_pyrrhula%29_feeding_on_sunflower_seed.webm) by Tony Whitehead, CC BY 3.0 (cropped to vertical, music and text added)
- travel-27: [Male leafcutting bees.webm](https://commons.wikimedia.org/wiki/File%3AMale_leafcutting_bees.webm) by Dennis.insect.filmer, CC BY-SA 4.0 (cropped to vertical, music added)
- travel-28: [Megachile mating attempt.webm](https://commons.wikimedia.org/wiki/File%3AMegachile_mating_attempt.webm) by Dennis.insect.filmer, CC BY-SA 4.0 (cropped to vertical, music added)
- travel-25: [Polinización de un girasol.webm](https://commons.wikimedia.org/wiki/File%3APolinizaci%C3%B3n_de_un_girasol.webm) by Oscar Gil Fernández, CC BY 2.0 (cropped to vertical, music and text added)
- travel-26: [Sunflower - Arroyo Seco- New Mexico- United States.webm](https://commons.wikimedia.org/wiki/File%3ASunflower_-_Arroyo_Seco-_New_Mexico-_United_States.webm) by YoTuT, CC BY 2.0 (cropped to vertical, music added)
