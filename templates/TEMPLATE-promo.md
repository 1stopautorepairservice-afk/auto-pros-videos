# Auto Pros affiliate video template: Dec 4, 2026 "AI presenter" (approved, posted FB + TikTok)

Source of truth: /workspace/affiliate-videos/ai-presenter-samples/ (l7-/gb40-ai-presenter-sample.mp4, 1080x1920).
Posted files = these full-size files (FB used the GitHub raw URL ai-presenter-samples/l7-ai-presenter-sample.mp4; TikTok got a Buffer-hosted copy,
36.3 s). The small/ -x and -8mb files are re-encodes for size only. Build scripts: .../ai-presenter-samples/work/{mkstills,mkend,assemble}.py.
Derived v3 build (adds bar + new end card + IG cut): /workspace/promo-sample-1205/v3/ (mk_bar_endcard.py, see commands below).

## Format
- 9:16. Master 1080x1920 h264 yuv420p, 30 fps, AAC 48 kHz, loudnorm -14 LUFS, +faststart. Deliver 720x1280 for Buffer.
- Length 36-38 s: 4 presenter clips (about 6.5-10 s each) + 4.5 s end card. About 10 visual transitions, average shot about 3.6 s.
- No music, no burned-in captions, no logo, no name or location. Speech is the model-generated presenter voice (lip-synced American male), NOT TTS.

## Presenter and shots
- One AI man, 30s, short brown hair, friendly, navy polo (no logos), kneeling/crouching beside the front wheel of a dark-grey SUV (no badges)
  in front of an open garage bay with a tool chest visible. Overcast daylight, handheld, medium shot (about mid-thigh up), eye level, he talks to camera.
- Four presenter clips, generated one after another so the last frame of one is the start frame of the next (frames/last_<p>.png), same person and spot.
  Beats: P1 hook + product intro (6.7 s) -> P2 specs (9.7 s) -> P3 steps 1-2 with finger counts (7.8 s) -> P4 step 3 + auto shut-off + CTA (7.6 s).
- Product cutaways = real listing images in a rounded card over a blurred darkened copy, 1.00->1.06 slow zoom, 0.2 s fades, laid over the presenter
  (his audio keeps running). L7 timing: white product shot 3.2-6.7 s, listing blue "sensor screen" 7.0-11.7, listing "AI chip" glow 11.7-16.4,
  display macro 26.8-29.6. (Those two blue listing images are neon-looking; swap for clean listing photos if Antonio objects.)
- Finger counts "one / two / three" mark the steps.

## Voiceover structure (about 30 s of speech, no lead-in; speech from 0.0 s)
1. Hook (problem, 1 sentence): "Don't guess your tire pressure at a dirty gas-station pump."
2. Product + disclosure: "This is the AstroAI L7." / "This is an ad."
3. What it is (listing wording): "It's a cordless, portable tire inflator."
4. Specs, only from the listing: "AstroAI rates it up to 150 PSI with a digital display, preset modes, and an LED light."
5. Steps with finger counts: "Step one, check your tires cold for a truer reading. Step two, set the PSI from your door sticker, not from memory. Step three, let it run."
6. Payoff: "Auto shut-off stops it when it hits the pressure you set."
7. CTA: "Click the link below to purchase."   (end card is silent)
Rules: factual, "rates"/"listed" wording for manufacturer claims, a safety/limits line, never prices or countdowns.

## On-screen elements
- Yesterday (posted): NOTHING burned in during the presenter/cutaway part. Only the end card carries the link.
- v3 addition (Dec 5): slim LINK BAR on every frame before the end card: white (245) rounded panel, radius 12, Inter SemiBold 23 px, text near-black (20),
  "amazon.com/dp/<ASIN>?tag=autopros1-20", panel 588x42 at x=66,y=1204 on 720x1280 (soft shadow). Script: v3/mk_bar_endcard.py.
- END CARD (last 4.5 s, 0.3 s fade-in, silent): blurred last frame darkened to 35%; product photo in rounded card (radius 28, ~70% width, top y=330 @1080);
  product name Inter Bold 64 white; white rounded panel with the full link on 2 lines (Inter SemiBold 44, near-black):
  "https://www.amazon.com/dp/<ASIN>" / "?tag=autopros1-20"; small white "#ad" chip under the panel's right edge.
  v3 addition: "Click the link below" (Inter ExtraBold 78 white, centered, y=1585 @1080) plus an orange (255,122,0) down arrow under it.
- Grade: neutral-to-slightly-cool, overcast daylight, moderate saturation (HSV about 0.29), deep blacks and bright whites (luma p5 about 0.05, p95 about 0.75), YAVG about 76.

## Caption format (exact, as posted Dec 4)
Single paragraph: `#ad ` + hook sentence + one sentence naming the product and what it is + 'rates it' specs from the listing + one safety/usage line + `Click the link below to purchase.`
blank line, then the link with the channel tag. NO hashtags other than the leading #ad (the older "repeats" posts added `#autorepair #carcare`).
- FB:     https://www.amazon.com/dp/<ASIN>?tag=autopros1-20&ascsubtag=fb
- TikTok: https://www.amazon.com/dp/<ASIN>?tag=autopros1-20&ascsubtag=tt
L7 example: "#ad Don't guess your tire pressure at a dirty gas-station pump. The AstroAI L7 is a cordless portable tire inflator. AstroAI rates it up to 150 PSI, with a digital
display, preset modes, auto shutoff when it hits the pressure you set, and an LED light. Check tires cold and set the PSI from your door sticker, not from memory. Click the link below to purchase."
Buffer: FB reel + TikTok same time (Dec 4: GB40 2:55 PM ET, L7 4:55 PM ET). Instagram gets the clean cut and a caption with no link and no #ad line.

## Instagram cut
Same cut, no bar, no end card, no #ad, no spoken "This is an ad", ends before the "Click the link below" line (L7: removes 5.5-6.6 s, ends at 29.3 s, 28.2 s total).

## Rebuild commands (L7 v3)
- bar + end card art: python3 v3/mk_bar_endcard.py (writes bar.png, end_v3.png)
- FB/TT: yesterday's 0-31.8 s scaled to 720x1280 + overlay bar.png, then 4.5 s end_v3.png (fade 0.3), original audio padded to 36.3 s.
- IG: yesterday's file scaled to 720x1280, trim 0-5.5 + 6.6-29.3 (audio crossfaded 0.08 s), fade out 0.2 s.

## Not applied (needs regenerating the presenter speech) - Dec 5 trend-brief formats
Myth-flip first line ("Everyone thinks X, but actually Y, and here's the proof") and the 1 s raw-sound mid-action open are NOT in the v3 L7 (yesterday's script kept).
To add them for new products: write P1 as the myth-flip, open P1 on a mid-action shot (silent presenter, compressor/hiss/clamp SFX for 1 s) then speech.

## Character and setting rotation (Antonio, Dec 6 2026 call — supersedes "same presenter")
- Every new promo video uses a DIFFERENT AI-generated character who clearly looks like a working mechanic (work shirt or coveralls, shop hands), in a DIFFERENT scenario/setting, showing and explaining how to use the featured product.
- No two consecutive videos (in posting order) may reuse the same character or the same setting. Prefer not to reuse any character/setting within the last 14 videos.
- Settings rotate across realistic automotive scenes, e.g.: shop service bay, driveway at dawn, roadside shoulder with hazards on, parking garage, gas station pump island, rainy parking lot, tire shop rack, home garage workbench, truck bed tailgate, auto-parts store lot. Never cyberpunk, neon or sci-fi.
- Characters vary in age, build, hair, facial hair, and wardrobe colour; all fictional AI people — no real people, no celebrities, no lookalikes, no readable car-brand logos.
- Log every video's character description and setting in /workspace/promo-weekly/manifest.json (fields "character", "setting") and check the log before generating the next one.

## Unchanged style rules (GB40/L7)
- Real-shop-footage feel; American male voiceover.
- Script: hook, "This is the [product]. This is an ad.", specs from the live listing, three how-to-use steps, payoff, "Click the link below to purchase".
- FB/TT cut: white Amazon affiliate link bar "amazon.com/dp/<ASIN>?tag=autopros1-20" burned in at the bottom of every frame, plus end card "Click the link below" (orange arrow, link, #ad).
- Clean IG cut: no bar, no end card, no #ad, no spoken ad/click lines.
- No burned-in captions or subtitles on any cut.
