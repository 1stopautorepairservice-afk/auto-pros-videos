# Auto Pros promo: intro and ending variants

Written: December 6, 2026 (America/New_York).
For the nightly trending-product promo build (autopros1-20). Read this alongside `TEMPLATE-dec4.md` / `TEMPLATE-promo.md`. This file adds interchangeable first-3-second intros and last-3-second endings. It does not replace the script spine, the link bar, the end card, the character-rotation rules, or the affiliate tag.

**Tag and routing are frozen:** always `autopros1-20`. Never change the tag, the burned-in bar format (`amazon.com/dp/<ASIN>?tag=autopros1-20`), the end-card URL, or channel `ascsubtag` values (`fb` / `tt`).

**How the build should use this file.** Pick one INTRO and one ENDING per video. Do not reuse the same INTRO or the same ENDING on two consecutive videos in posting order. Prefer not to repeat an INTRO+ENDING pair within the last 8 videos. Log the chosen variant names (`intro`, `ending`) next to `character` and `setting` in `/workspace/promo-weekly/manifest.json`. Fill every `[BRACKET]` from the live Amazon listing and the visible scene only. If a listing does not support a claim, do not use that line — pick another variant.

---

## Evidence caveat (read this first)

Public conversion rates for Amazon affiliate or Amazon Influencer creators are generally not published. Nothing below is a conversion ranking. Creators and ads were ranked by **visible signals only**: follower counts, view counts and views-to-followers multiples on short-form posts, engagement mentions, Amazon "Top Creator" storefront badges, and **ad longevity** in Meta Ad Library aggregators (how many days a paid ad kept running). Longevity is a proxy, not proof of sales.

This research used public web write-ups and ad-library aggregators. It did **not** include a signed-in session on TikTok, Instagram, Facebook, TikTok Creative Center, or Meta Ad Library, so individual live posts were not watched frame-by-frame in-app. TikTok Creative Center Top Ads can be sorted by 2-second view rate for automotive creatives, but the dashboard is JavaScript-heavy and was not scraped here. Numbers are quoted only when a cited source published them. No numbers were invented.

---

## What was reviewed

**Amazon Influencer / Associates storefronts (auto and car care), as listed November–December 2026:**

- Cars With Keav — Amazon Top Creator storefront, car-wash and drying-tool tests, measured comparisons (force, time, noise). Instagram ~29.1K–34.2K. [Feedspot list, Nov 23, 2026](https://influencers.feedspot.com/amazon_car_instagram_influencers/); [Amazon shop](https://us.amazon.com/shop/carswithkeav); [Spreesy category note, Nov 11, 2026](https://spreesy.com/amazon-influencers); [about page](https://www.carswithkeav.com/about/).
- The Car Care Nut (AMD) — Amazon Top Creator storefront for repair tools, scan tools, jump packs, dash cams. Instagram 24.1K, +28% / 3 mo on the same Feedspot snapshot. [Amazon shop](https://www.amazon.com/shop/thecarcarenut).
- Modern Vehicle Care — Instagram 36.1K on that Feedspot snapshot; bio claims "1B+ views" and headlight-restoration how-tos. That view total is a self-claim, not independently verified here. Third-party TikTok counters exist but were not treated as official.
- Other Amazon-linked auto creators on the same list, used as reach context only: Alex the Car Doctor (216.9K IG), Humble Mechanic (167.2K IG), GarageGear JB (25K IG). Most of these accounts are YouTube-native mechanics with storefronts, not short-form-only affiliate specialists.

**Short-form pattern studies and ad libraries:**

- [Aubrium, Oct 31, 2026](https://aubrium.com/blog/how-to-go-viral-in-car-detailing) — 800+ viral Instagram car-detailing Reels, 600+ creators. Transformations travelled furthest (middle reel 82× followers); talking heads only 9×. 69% never show a face (54× vs 20× with a face). 44% have no on-screen text and that group went furthest (58×). 64% use their own sound. Among hooks, POV travelled furthest (59×); transformation teases 43×; questions 36×. The middle hook was 9 words. These are stats on reels that already went viral, not odds for a new post.
- [Viryze, May 27, 2026](https://viryze.com/blog/tiktok-for-automotive-creators) — "First-Frame Flex": put the most striking visual (result, before/after, or problem) in frame one. Hook templates: before-and-after first, verdict-first, problem-you-already-have. DIY repair and detailing are named as high-intent lanes.
- [FrameNotion, Oct 27, 2026](https://framenotion.com/blog/tiktok-ad-ideas-for-car-detailing-businesses) and [Nov 13, 2026](https://framenotion.com/blog/tiktok-ad-ideas-for-car-accessory-brands) — first 2–3 seconds should be visual (gross-out close-up, annoyance in a real car, or the reveal), not a logo or "hey guys." Reusable 30s skeleton: hook 0–3, problem, demo, proof, close.
- Meta Ad Library via aggregators (longevity as a signal): [Turtle Wax Hybrid Solutions Pure Bead](https://adswipefile.com/ads/40f68c92-ba30-4e48-a97f-d979c86ee342) ran **142 days** (brand median 9 days over 38 tracked ads); opens on water beading with "You shouldn't need fine print… You should see it," ends on the bottle. [Chemical Guys Express Wash kit](https://adswipefile.com/ads/991a8d03-9f87-40cf-b41d-079bbb5da00f) ran **152 days**; opens "Why does my car still look dirty after automatic car wash?" and closes on a before/after plus "I'll drop a link down below" (their closer also used "before it sells out," which we will not copy). [WeatherTech FloorLiner](https://adswipefile.com/ads/dd42a409-04cb-42e9-99f0-f5a9504e6897) ran **666 days**; almost no talk, dirty mat out, new liner in. [Sprites automotive Facebook ads, updated Dec 4, 2026](https://www.sprites.ai/automotive-facebook-ads) — 2,371 ads, median 34 days live; advice: show the product in use in the first three seconds. Sprites' set is mostly automakers and parts retailers, not Amazon affiliates.
- Amazon-affiliate short-form guides: [Postbase, problem/solution + verbal CTA](https://www.trypostbase.com/resources/how-to-promote-amazon-products-on-tiktok); [Affpilot, Oct 4, 2026](https://affpilot.com/amazon-affiliate-video/) — problem or surprise in the first two seconds, no spoken prices, disclosure near the start, one clear path to the link; [Sepia, Nov 6, 2026](https://sepia-lab.com/en/blog/car-accessory-ugc-script-examples) — hook 0–3 on friction, close 23–30 on CTA plus a held product/result.

---

## Hard rules (these win over any pattern)

These are standing Auto Pros rules. If a popular hook or ending conflicts with one, drop that hook or ending.

1. **Characters and settings rotate.** Every video uses a different fictional AI mechanic, in a different realistic setting, showing how to use the product. No two consecutive videos share a character or a setting. No real people, no celebrities, no lookalikes, no readable car-brand logos. No cyberpunk, neon, or sci-fi.
2. **Real-shop-footage feel. American male voiceover** (lip-synced presenter speech, not a second TTS bed).
3. **Script spine, in this order:** hook; **"This is the [product]. This is an ad."** inside the first ~5 seconds; what it is, in listing wording; specs **only** from the live listing ("rates" / "listed"); three how-to steps; payoff; **"Click the link below to purchase."**
4. **FB/TT cut:** white link bar `amazon.com/dp/<ASIN>?tag=autopros1-20` stays burned in on every frame before the end card. The ending must land on the existing end card: "Click the link below", orange down arrow, full link, `#ad`. The end card is silent.
5. **No burned-in captions or subtitles** on any cut, except that existing link bar and end card. Popular "text hook" patterns must be converted into a **spoken line** or a **visual** (the problem, the result, or the product in use). Do not add hook text, countdown timers, "link in bio" stickers, or subtitle cards.
6. **No fake urgency, fake scarcity, or false claims.** No "before it sells out," no countdowns, no invented test results, no prices. No "As an Amazon Associate" line. No personal name or location.
7. **Instagram cut is clean:** no bar, no end card, no `#ad`, no spoken "This is an ad", no spoken "Click the link below…". Each ENDING below has an IG-safe close.
8. **Music, if used, is royalty-free or library cues only,** described by style below. No trending commercial tracks, no licensed songs, no lyrics under the voice. Shop and tool sounds stay in the clear. Music is optional; a dry shop bed with no score is still valid.

---

## Five repeatable patterns

Converted for Auto Pros: spoken or visual only, disclosure in the first ~5 seconds, honest listing language, and a single CTA that matches the existing end card.

### 1. Payoff first (First-Frame Flex)

Open on the finished result, then earn it. Viryze calls this putting the most striking moment in frame one so the viewer stays to see how it happened. Aubrium's transformation and before/after Reels travelled furthest in that library. Turtle Wax's long-running ad opens on visible water beading, not a logo. WeatherTech's long-running ad is almost pure before-to-after action.

**Adapt:** first frame is the payoff (beading, a set PSI, a live jump, a clean reading). The mechanic can enter a beat later. Do not open on a talking head with nothing in the hands or on the car — Aubrium's talking-head group travelled least.

### 2. Problem close-up (annoyance replay)

Open tight on a problem the viewer already has: a soft tire, a filthy headlight, a stained mat, a cupholder full of crumbs, cables that will not clamp. FrameNotion and Sepia both lead car-accessory and detailing ads this way. Postbase and Affpilot treat problem-then-solution as the default Amazon-affiliate format. Chemical Guys' 152-day ad starts from a leftover-dirt problem after a normal wash.

**Adapt:** 1–2 seconds of a tight, honest problem shot (face optional / often out), then the mechanic and the product. Keep the consequence factual. No scare tactics.

### 3. Myth flip / verdict first

A short, specific correction: "Everyone thinks X, but actually Y." Aubrium quotes a real hook that travelled: "Y'all's headlights ain't burned out, they're just dirty." Viryze's verdict-first template is the same shape. Modern Vehicle Care's public brand is built on headlight how-tos in this lane. The Dec 5 Auto Pros trend brief already flagged this pattern; it was not in the posted L7 v3 cut.

**Adapt:** one spoken sentence, then "This is the [product]. This is an ad." Y must be supportable from the live listing or from a basic, uncontroversial use rule (check tires cold, set PSI from the door sticker). No dunking on named competing brands.

### 4. Mid-action raw-sound open

One second of real tool or product sound — compressor hiss, clamp click, sprayer, vacuum — on a mid-action close-up, then the hook line. Aubrium found 64% of viral detailing Reels used their own sound; FrameNotion advises a visual-first 2–3 seconds because many people scroll muted, and a moving tool still reads with the sound off. The existing template already noted this "1 s raw-sound mid-action open" as not yet applied.

**Adapt:** speech starts at about 1.0 s, not 0.0 s. The hook sentence must be short enough that **"This is the [product]. This is an ad." still lands by ~5 s.**

### 5. Proof, then one clear ask (endings)

Affiliate and brand closers that keep running do the same three things in the last seconds: hold the result or the product in frame, say one specific next step, and show where to tap. Turtle Wax ends on the bottle. Chemical Guys ends on a before/after and "drop a link down below." Postbase, Affpilot, and Sepia all warn against a soft "check it out." Auto Pros already has the next step and the visual: the spoken line is **"Click the link below to purchase,"** then the silent end card with the orange arrow, the link, and `#ad`.

**Adapt:** do not add a second CTA ("link in bio," "shop my storefront," "as an Amazon Associate"). Do not add fake scarcity. On Instagram, stop before the ask and hold the result.

---

## INTRO variants (first 3 seconds)

Fill-in templates for rotating mechanic-character videos. After the first 3 seconds, continue the spine: product name, "This is an ad," listing specs, three steps, payoff, CTA.

Speech starts at 0.0 s unless the variant says otherwise. Keep the first spoken line to about one sentence (roughly 8–14 words, in line with Aubrium's middle hook length of 9 words).

### INTRO-01 — Payoff First

- **Shot (0–3 s):** Open already on the finished result, filling the frame. Examples: water sheeting off a hood, a digital gauge holding the set PSI, jumper clamps on and the engine running, a clear headlight, a clean cupholder. Handheld, eye-level or slightly above, overcast or natural shop daylight. The rotating mechanic can be in the edge of frame or step in at ~2 s. Do not start on a logo, a walk-up, or a talking head.
- **First spoken line:** `That's what [RESULT] looks like when you [CORRECT USE, from the listing or a basic use rule].`
  - Example shape (tire inflator): "That's what a set tire looks like when you stop guessing at the pump."
- **Motion / pacing:** Hold the result for ~1.0–1.2 s with a very slow push-in (about 1.00 to 1.04). Hard cut or 4-frame dissolve to the mechanic with the product at ~1.5–2.0 s. No whip pans.
- **Music cue (library):** Optional soft whoosh or reverse-cymbal into a low, dry kick; then a muted documentary bed under the voice. Leave the first 0.4 s almost dry so the result reads. No neon synth.
- **Bridge (by ~5 s):** Mechanic lifts or nods to the product: `This is the [PRODUCT]. This is an ad.`

### INTRO-02 — Problem Close-Up

- **Shot (0–3 s):** Macro or tight medium on the problem only, 1–2 s, face out. Soft tire sidewall, cloudy headlight, stained floor mat, corroded battery posts, crumbs in a seat track — whatever is honest for this product. Then cut to the mechanic in this video's setting, already beside the car or the part, product in or near the hands.
- **First spoken line:** `If your [PART] looks like this, don't [COMMON BAD HABIT].`
  - Example shape (inflator): "If your tire looks like this, don't guess the pressure at a dirty pump."
  - Example shape (battery jump starter): "If a dead battery leaves you stuck, don't wait on a stranger with cables."
- **Motion / pacing:** Almost still on the problem (tiny handheld drift only). Cut on action to the mechanic. Keep energy serious, not "gross-out" comedy. No jump cuts in the first second.
- **Music cue (library):** Room tone and a very low, clean tension drone, or no score at all. No horror stings, no risers that invent urgency.
- **Bridge (by ~5 s):** `This is the [PRODUCT]. This is an ad.`

### INTRO-03 — Myth Flip

- **Shot (0–3 s):** Medium shot of the mechanic at the relevant part (wheel, battery, windshield, dash), product visible but not doing a sales present. He talks to camera. Alternative: start on the part for 0.6 s, then tilt or cut to his face.
- **First spoken line:** `Everyone thinks [COMMON BELIEF], but [CORRECT FACT you can stand behind].`
  - Example shape: "Everyone thinks a low tire just needs a splash at the pump, but you get a truer reading when the tire is cold."
  - Example shape: "A lot of people think cloudy headlights are burned out, but often the lens is just oxidized." (Use only when the featured product is actually a restoration or cleaning product for that job.)
- **Motion / pacing:** Locked or gently handheld. No punch-in on the word "but." Let the line play, then glance or gesture to the product.
- **Music cue (library):** Dry shop ambience only through the flip line. A light acoustic-guitar or soft piano interval may enter after "but," under — not over — the voice.
- **Bridge (by ~5 s):** `This is the [PRODUCT]. This is an ad.` Keep the myth sentence short enough to leave room.

### INTRO-04 — Raw Sound Open

- **Shot (0–3 s):** Mid-action close-up at 0.0 s: chuck on the valve, clamp seating, spray hitting glass, vacuum on a seat, gauge lighting up. The mechanic's hands and the product do the work; face can wait until ~1.5–2.0 s.
- **First spoken line:** Speech **starts at ~1.0 s**, after a full second of the real product/tool sound (compressor hiss, clamp click, spray, vacuum). Then a short hook: `Don't [BAD HABIT] when [BETTER MOVE].`
  - Example shape: "Don't guess your tire pressure at a dirty gas-station pump."
- **Motion / pacing:** Continuous action, no freeze frame. At 1.0 s the camera can ease back to a medium shot as he starts talking. Average shot length in these 3 s can be one continuous take.
- **Music cue (library):** **No music for the first 1.0 s** — tool sound only. From ~1.0–1.3 s, a muted shaker or soft kick may enter under the voice at low level. Never bury the hiss, click, or spray.
- **Bridge (by ~5 s):** Immediate: `This is the [PRODUCT]. This is an ad.` Because speech is delayed 1 s, the hook must stay to one short sentence.

### INTRO-05 — Question Callout

- **Shot (0–3 s):** Mechanic in this video's setting, looking at camera, or a two-beat cut: problem close-up (0.0–0.8 s) then his face. Product can be in hand or on the bumper, already in frame.
- **First spoken line:** `Why is your [PART] still [UNWANTED STATE] after [THE USUAL FIX]?`
  - Example shape: "Why is your paint still dull after a regular wash?"
  - Example shape: "Why are you still guessing tire pressure after every fill-up?"
- **Motion / pacing:** Small push-in (1.00 to 1.05) through the question. Cut to the product or the problem on the last word if you opened on his face. Do not add on-screen question text.
- **Music cue (library):** A brief two-note guitar or piano "question" interval in the first 0.5 s, then a low documentary bed. Keep it dry and American-shop, not quirky sitcom.
- **Bridge (by ~5 s):** `This is the [PRODUCT]. This is an ad.` Optionally one connecting clause first, only if time remains: "Here's a better way to check." Then the product line.

### INTRO-06 — In-Hand Start

- **Shot (0–3 s):** Product already in use in frame one, in a real driveway, bay, shoulder, or garage — not on a table, not on a seamless backdrop. Mechanic's hands operate it; a medium shot can include his face. This follows the Sprites guidance to show the product in use in the first three seconds, and Cars With Keav / Car Care Nut's demo habit: the tool is working, not posed.
- **First spoken line:** `Watch what this does when you [ONE LISTING-SAFE ACTION].`
  - Example shape: "Watch what this does when you set the PSI and let it run."
  - Example shape: "Watch what this does when the clamps have a solid connection."
- **Motion / pacing:** Continuous demo, slight handheld, one take if possible. No slow hero orbit around the box. If a listing photo cutaway is used, it starts after the 5-second disclosure, not during the hook.
- **Music cue (library):** Light industrial documentary bed — muted shaker, soft kick, no melody fighting the VO. Match cuts to the product's own rhythm (pulse of a compressor, wipe of a cloth) without sounding like a commercial jingle.
- **Bridge (by ~5 s):** `This is the [PRODUCT]. This is an ad.` Then the "what it is" line from the listing.

---

## ENDING variants (last 3 seconds of speech, then the card)

On the **FB/TT cut**, the last spoken line is always exactly:

`Click the link below to purchase.`

Then a short hold and the existing **4.5 s silent end card** (product photo, "Click the link below", orange arrow, full `https://www.amazon.com/dp/<ASIN>?tag=autopros1-20` link, `#ad`). Do not rewrite the card. Do not add a second ask. Do not say "link in bio," "shop my storefront," "as an Amazon Associate," or any scarcity line.

On the **IG cut**, use the IG-safe close for the same variant: no CTA, no link, no `#ad`, no spoken "This is an ad," no bar, no end card. Hold the visual and fade out (~0.2 s), matching the current clean-cut method.

### END-01 — Payoff Hold

- **Last 3 s (FB/TT):** Return to the same class of result that opened the video (or the step-three payoff): the set PSI, the clean surface, the running engine, the clear reading. Mechanic is in frame or just off, looking at the result, then a brief glance to camera as he says `Click the link below to purchase.` Hold 0.4–0.6 s on the result, then fade (0.3 s) into the end card.
- **IG-safe close:** Hold the result for the last 3 s. No spoken CTA. A small satisfied nod is enough. Fade to black or to the held frame. The clean car (or the finished task) is the ending.
- **Music cue (library):** Duck the bed under the CTA; a single resolve chord or the bed simply stopping on the payoff hold. End card is silent. IG: fade the bed with the picture, leave shop room tone if it is already there.
- **Use when:** The product has a visible finished state. Pairs naturally with INTRO-01 or INTRO-02.

### END-02 — Product To Camera

- **Last 3 s (FB/TT):** Mechanic holds the product toward the lens, chest-to-head framing, label readable if the listing photo would be, background still the real setting. He says `Click the link below to purchase.` Cut or fade to the end card, which already features the product photo — this is the live-action lead-in to that card, in the same spirit as Turtle Wax landing on the bottle.
- **IG-safe close:** Same hold of the product toward camera, or a rest of the tool on the bumper / tailgate / mat after the job. No spoken CTA, no point at a link, no `#ad` mouthing. Fade out on the product in the setting.
- **Music cue (library):** Bed eases out over 1 s into near silence before the CTA, so the line is dry. No "ta-da" brass. End card silent.
- **Use when:** The product is a handheld tool or a bottle that reads clearly on camera. Avoid if the unit is a messy underside or an unreadable black brick at 9:16.

### END-03 — Before/After Punch

- **Last 3 s (FB/TT):** A two-beat visual only: ~0.8–1.0 s on the opening problem (or a matching leftover shot), hard cut to the finished state for ~1.0–1.2 s, mechanic in or out of frame. Over the "after," he says `Click the link below to purchase.` Then the end card. Do not add BEFORE/AFTER text. Do not invent a transformation the demo did not show.
- **IG-safe close:** Same problem-to-result punch, slightly longer on the "after," no spoken CTA. End on the after and fade. This is the closer closest to WeatherTech's long-running silent swap and to Aubrium's before/after Reels.
- **Music cue (library):** A very short low tom or kick on the cut to "after," then silence or a held soft pad into the CTA. Nothing that feels like a game-show ding.
- **Use when:** The video actually showed a honest before and after (cleaner, inflated, lit, connected). Do not fake a split of listing photos the mechanic never used.

### END-04 — Last-Step Click

- **Last 3 s (FB/TT):** Stay on the third how-to step as it finishes: auto-shutoff click, beads rolling, a charged pack lighting a ready lamp, a reading that settles. Keep that action in frame while he says `Click the link below to purchase.` The proof and the ask occupy the same seconds, which is what the affiliate guides mean by "hold the working result, then tell them where to go." Fade to the end card.
- **IG-safe close:** Let the last step finish and hold 2–3 s on the working result. No CTA. Natural shop sound can continue. Fade out.
- **Music cue (library):** Score already out; tool sound and VO only. If a bed was running, drop it at the start of step three so the click, hiss, or beep is the punctuation.
- **Use when:** The product has a clear completion cue. Pairs with INTRO-04 and INTRO-06.

### END-05 — Point Below

- **Last 3 s (FB/TT):** Medium shot, mechanic looks at camera and **points downward** — toward the burned-in link bar at the bottom of the frame, which is also where the end-card arrow will point. He says `Click the link below to purchase.` Hold a beat, fade to the end card (orange arrow continues the same gesture). This replaces the on-screen "Link in bio" text that affiliate guides recommend and that we cannot burn in.
- **IG-safe close:** **Do not point down.** There is no bar and no link on this cut. Instead, a short rest: mechanic looks back at the finished work or sets the tool down, no gesture at the bottom of the frame, no spoken CTA, fade out. If INTRO-05 (question) opened the video, this rest is the unspoken answer.
- **Music cue (library):** Dry VO, no sting on the point. End card silent.
- **Use when:** FB/TT only needs extra help finding the bar. Never pair the downward point with the IG cut.

---

## Pairing, disclosure timing, and music

- A simple rotation for eight videos: INTRO-01+END-01, INTRO-02+END-03, INTRO-03+END-02, INTRO-04+END-04, INTRO-05+END-05, INTRO-06+END-01, then INTRO-01+END-04, INTRO-02+END-02. Shift if a product has no honest before/after (skip END-03) or is hard to read in-hand (skip END-02).
- **Disclosure timing:** whatever the intro, the lines `This is the [PRODUCT]. This is an ad.` still land inside the first ~5 s on the FB/TT cut. The IG cut removes "This is an ad" and the CTA the same way the current clean cut does.
- **Captions stay off the picture.** Hook meaning lives in the first frame and the first spoken sentence. The only burned-in type on FB/TT remains the link bar and the end card.
- **Music summary:** royalty-free / production-library only; short whooshes, dry kicks, muted shakers, low documentary beds, light acoustic or piano intervals; tool sounds in the clear; end card silent; no lyrics, no trending songs, no cyberpunk or neon palettes. Scoring is optional.

---

## Sources

- https://viryze.com/blog/tiktok-for-automotive-creators
- https://aubrium.com/blog/how-to-go-viral-in-car-detailing
- https://framenotion.com/blog/tiktok-ad-ideas-for-car-detailing-businesses
- https://framenotion.com/blog/tiktok-ad-ideas-for-car-accessory-brands
- https://adswipefile.com/ads/40f68c92-ba30-4e48-a97f-d979c86ee342 (Turtle Wax, Meta id 1362970142436688)
- https://adswipefile.com/ads/991a8d03-9f87-40cf-b41d-079bbb5da00f (Chemical Guys, Meta id 1485772026133402)
- https://adswipefile.com/ads/dd42a409-04cb-42e9-99f0-f5a9504e6897 (WeatherTech, Meta id 603923832580693)
- https://www.sprites.ai/automotive-facebook-ads
- https://www.trypostbase.com/resources/how-to-promote-amazon-products-on-tiktok
- https://affpilot.com/amazon-affiliate-video/
- https://sepia-lab.com/en/blog/car-accessory-ugc-script-examples
- https://influencers.feedspot.com/amazon_car_instagram_influencers/
- https://spreesy.com/amazon-influencers
- https://us.amazon.com/shop/carswithkeav
- https://www.amazon.com/shop/thecarcarenut
- https://www.carswithkeav.com/about/
- https://moda.app/blog/tiktok-creative-center (how Top Ads 2s-view sorting works; dashboard not queried live)
