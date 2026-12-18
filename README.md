# Meta Muse Video 2 Prompts, Capability Audit & Honest Benchmark (`N = 339` Verified Cases · `$0.037/s`)

[![Live Prompt Gallery](https://img.shields.io/badge/Live%20Gallery-339%20Muse%20Video%20Cases-blue)](https://apimodels.app/muse-video-prompts)
[![Full Review & Whitepaper](https://img.shields.io/badge/95--Point%20Review-Muse%20Video%202%20vs%20Kling%204.5-green)](https://apimodels.app/blog/muse-video-2-review-339-prompts-capabilities-0-037-api-guide)
[![API Pricing](https://img.shields.io/badge/APIMODELS%20API-%240.037%2Fs%20(53.8%25%20below%20%240.08%2Fs)-orange)](https://apimodels.app/models/muse-video)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](./LICENSE)

> **Empirical Verdict (Checked 2026-12-18):** Meta's **Muse Video 2 (Muse 2.0)** launched Dec 17, 2026 and immediately took **#1 across 5 of 6 Artificial Analysis video leaderboards** (+51 Elo in Text-to-Video with audio). Auditing **339 verified Muse Video / Muse Video 2 creator cases** (`134` brand-new Muse 2.0 X launches + `205` curated reference-sheet/UGC clips, included in `prompts.jsonl`) reveals a sharp capability split: **Muse Video 2 is the undisputed king of hyper-realistic English UGC, webcam/talk-show acting, self-directed multi-cut pacing, and surgical video object editing — at `$0.037/s` on APIMODELS (53.8% below the `$0.08/s` external API list rate)**. Meanwhile, **720p resolution ceiling, mid-hi audio hiss on pro stems, Chinese voice stiffness, and 2D anime combat speed** remain real boundaries where **Kling 4.5** (`45s` + `1080p`) and **HappyWan** (`3–50` refs) win.

---

## 1. What Muse Video 2 Actually Excels At (vs. Honest Boundaries)

| Capability Dimension | Verdict | Empirical Evidence from Our 339-Case Corpus |
| :--- | :---: | :--- |
| **Hyper-Realistic UGC, Selfie-Cam & Human Acting** | **S-Tier (#1)** | Lifelike eye contact, micro-expressions, awkward pauses, and natural English accents (skincare UGC, parked-car continuous 15s argument, street interviews, mock-BTS documentaries). |
| **Self-Directed Multi-Cut Rhythm (1-Line Prompt)** | **S-Tier** | Automatically alternates close-ups, overhead shots, and slow-motion holds from a single sentence without a manual shot list. |
| **Surgical Video Editing & Subject Removal** | **S-Tier (#1 Arena)** | Cleanly removes and re-introduces subjects across frames where Kling 4 and HappyWan fail or erase the subject permanently. |
| **Multi-Reference Face & Landmark Lock** | **A-Tier** | Locks real-world faces and city landmarks (e.g., 9-shot city tourism promos, historical 1906 recreations) cleanly across multi-cut sequences. |
| **Resolution Ceiling** | **Limit (`720p`)** | Native **720p @ 24fps only** (no native 1080p/4K). Pair with `FlashVSR 4K` if delivering 4K commercial masters. |
| **Audio Fidelity & Non-English Voices** | **Mixed** | English dialogue & ambient SFX are remarkably natural, but pro audio engineers note mid-hi frequency hiss/cutoff and Chinese (`ZH`) speech still sounds slightly synthetic. |
| **High-Speed 2D Anime / Sakuga / Ink-Wash** | **Route to Kling 4.5** | Great for calm slice-of-life & cartoon comedy, but high-velocity sword fights, 45s takes, and Eastern ink-wash (`水墨`) belong to **Kling 4.5** (`1080p`). |

---

## 2. The 4-Lock Prompt Formula for Muse Video 2

Top creators avoid face drift and prompt disobedience by enforcing **Four Verbatim Locks** on every prompt:
1. **Scene Anchor**: Exact location, time of day, weather, and physical action.
2. **Real Light Source & Palette**: Name physical lights (`cold fluorescent convenience-store tubes`, `warm window sunset bounce`, `hard stadium floodlights`) — never generic `"cinematic lighting"`.
3. **Camera & Pacing Mode**: Explicitly choose ONE mode (`raw iPhone 9:16 handheld selfie`, `single 15s continuous locked-off take with zero cuts`, or `fast-cut commercial montage ending on a 3s quiet hold`).
4. **Verbatim Character Lock**: Copy-paste the exact same character description word-for-word in every beat; changing even one adjective causes face/wardrobe drift.

### Copy-Paste Recipe 1 · Hyper-Realistic English UGC / Skincare Ad (9:16)
```text
Vertical 9:16 candid iPhone front-camera selfie video in a bright natural-light bathroom mirror, soft morning window light from the left, zero studio polish. A 24-year-old woman with shoulder-length chestnut hair in a loose claw clip and minimal makeup holds a frosted glass serum bottle near her cheek, speaking directly to the lens in natural conversational English with authentic breathing pauses: "Okay, I was genuinely skeptical about this serum for two weeks, but look at my skin texture right here in raw daylight—zero filter." Subtle handheld micro-shake, realistic room acoustics, natural blinking and eye contact, 24fps.
```

### Copy-Paste Recipe 2 · Continuous-Take Human Acting / Drama (16:9)
```text
Single 15-second continuous handheld take inside a parked sedan at dusk during light rain, zero cuts, 35mm documentary realism, dim dashboard amber glow against cool blue rain-streaked windshield. Two actors in their late 20s sit in the front seats: she starts laughing nervously while holding an opened envelope, his expression tightens into quiet disbelief, a 2-second awkward silence hangs with only rain tapping the roof, then he exhales and reaches across the console. Focus on micro-expressions, eye contact, and naturalistic overlapping dialogue.
```

---

## 3. Verified Unit-Economics Audit (`$0.037/s` vs. `$0.08/s` Market API, Checked 2026-12-18)

On APIMODELS (`POST https://api.apimodels.app/v1/video/generations`, model ID `muse-video`), Muse Video runs at **`$0.037/s`** (`$10` non-expiring balance, `$0.20` free signup credit, **`$0.00` on failed tasks**) — **53.8% lower than the `$0.08/s` external API list price**:

| Clip Length | APIMODELS (`$0.037/s`) | External `$0.08/s` API | Savings per 100 UGC Clips |
| :--- | :---: | :---: | :---: |
| **5s Hook** | **`$0.185`** | `$0.40` | **`$21.50` saved (-53.8%)** |
| **10s TikTok UGC** | **`$0.370`** | `$0.80` | **`$43.00` saved (-53.8%)** |
| **20s Full Story** | **`$0.740`** | `$1.60` | **`$86.00` saved (-53.8%)** |

### Quick cURL Call (`$0.037/s`, `4–20s`, `720p`, `16:9` or `9:16`)
```bash
curl -X POST https://api.apimodels.app/v1/video/generations \
  -H "Authorization: Bearer $APIMODELS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "muse-video",
    "prompt": "Vertical 9:16 candid iPhone selfie in morning window light...",
    "duration": 10,
    "aspect_ratio": "9:16"
  }'
```

---

## 4. Honest Multi-Model Routing Matrix (`2026-12-18`)

| Production Job | Best Model | Why |
| :--- | :--- | :--- |
| **English UGC, Selfie Ads, Acting & Dialogue** | **[Muse Video (`muse-video`)](https://apimodels.app/models/muse-video)** (`$0.037/s`) | #1 Artificial Analysis T2V realism & natural acting at 53.8% below `$0.08/s` list rate. |
| **30–45s 2D Anime, Sakuga & Manga-to-Anime** | **[Kling 4.5 (`kling-4.5`)](https://apimodels.app/models/kling-4.5)** (`$0.04165/s` 480p · `$0.16745/s` 1080p promo) | Unmatched 45s action choreography, 1080p clarity & 14-day `draft_task_id` promotion. |
| **3–50 Multi-Character Reference Ensemble** | **[HappyWan (`happywan`)](https://apimodels.app/models/happywan)** | Purpose-built for locking 3–50 character sheets in a single scene. |
| **4K Commercial Upscaling of 720p Muse Masters** | **[FlashVSR 4K (`flashvsr`)](https://apimodels.app/models/flashvsr)** | Lifts Muse Video's 720p output cleanly to crisp 4K delivery. |

### Open Resources
- **Full Bilingual Review & Prompt Whitepaper:** https://apimodels.app/blog/muse-video-2-review-339-prompts-capabilities-0-037-api-guide
- **Live 339-Case Muse Video Prompt Gallery:** https://apimodels.app/muse-video-prompts
- **Muse Video API Docs & Limits:** https://apimodels.app/docs/muse-video
- **Included Dataset:** [`prompts.jsonl`](./prompts.jsonl) (`339` verified Muse Video / Muse Video 2 cases across 13 categories).
