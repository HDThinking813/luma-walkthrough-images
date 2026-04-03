# Luma Labs Real Estate Video Production Standard V2
**Created:** 2026-04-01 | **Updated:** 2026-04-02
**Purpose:** Repeatable framework for producing AI walkthrough videos via Luma Dream Machine for real estate lead generation. Target: 15-20 videos/month.

> **Key update V2:** Model confirmed as **Ray 3.14** — the ONLY model that supports both start AND end keyframes (frame interpolation). Always generate at **1080p** for listing-quality output. API automation pipeline documented.

---

## 1. Luma Labs Plan & Budget

| Plan | Monthly | Credits | Best For |
|------|---------|---------|----------|
| **Plus** | $30/mo | Base credits | Testing, <5 videos |
| **Pro** | $90/mo | 4x Plus | **15-20 videos/month** (recommended) |
| **Ultra** | $300/mo | 15x Plus | 50+ videos, agency scale |

### Credit Math for 15-20 Videos/Month

Each property video = ~8-12 clips stitched via Extend:

| Operation | Credits per clip | Clips per video | Total per video |
|-----------|-----------------|-----------------|-----------------|
| Ray3.14 1080p SDR 5s | 330 | 10 | 3,300 |
| Keyframe (start+end) | +50 per | 10 | 500 |
| 4K Upscale (final) | 20 | 1 | 20 |
| Rejects/retakes (~30%) | — | — | ~1,000 |
| **Total per video** | | | **~4,800 credits** |
| **20 videos/month** | | | **~96,000 credits** |

**Recommendation:** Start with **Pro ($90/mo)**. If you burn through credits, buy top-ups (they last 12 months). Move to Ultra if doing 30+/month.

---

## 2. Image Collection Standard

### Resolution Requirements

| Priority | Minimum | Ideal | Format |
|----------|---------|-------|--------|
| **Must have** | 1080px wide | 1920px+ wide | JPG, PNG |
| **Acceptable** | 720px wide | — | WebP (convert to JPG) |
| **Reject** | <720px | — | — |

- **Aspect ratio:** 16:9 (landscape) — matches Luma's output format
- **No watermarks** — MLS watermarks (SWFLAMLS, etc.) will appear in the video
- **Even lighting** — avoid harsh shadows, blown-out windows
- **Sharp focus** — blurry source = muddy output

### Where to Source Images

| Source | Quality | Watermark? | Scraping Difficulty |
|--------|---------|------------|---------------------|
| **Redfin** | 1086x724 | No | Medium (Playwright needed) |
| **Estately** | 636x424 (thumbnail) | No | Easy (server-rendered) |
| **Zillow** | High | Sometimes | Hard (JS-heavy, bot detection) |
| **Coldwell Banker** | 1024x682 | No | Easy (CDN pattern) |
| **MLS direct** | Highest available | Yes (SWFLAMLS) | Requires agent access |
| **Photographer originals** | 4000px+ | No | Best option if available |

**Best strategy:** Always ask the listing agent for original photographer files first. Fall back to Playwright scraping of Redfin for the highest publicly available resolution.

---

## 3. The 24-Shot Walkthrough Sequence

This is the standard shot list for a single-family home. Every property video follows this flow. Not every home will have all zones — skip what doesn't apply, but never change the ORDER.

### Phase 1: ARRIVAL (3-4 shots)
*Camera style: Aerial drone → descending approach*

| Shot # | Description | Luma Camera Motion | Prompt Keywords |
|--------|-------------|-------------------|-----------------|
| 1 | **Aerial/street view** | `aerial drone` + `tilt down` | "Cinematic aerial drone shot slowly descending toward modern home" |
| 2 | **Front exterior wide** | `push in` + `crane down` | "Smooth drone descent approaching front of home, paver driveway visible" |
| 3 | **Front exterior close** | `push in` | "Camera glides toward front entry, modern architecture, landscaping" |
| 4 | **Entry/front door** | `push in` + `tilt up` | "Camera approaches front door, reveals entry foyer" |

### Phase 2: MAIN LIVING (4-5 shots)
*Camera style: Steady dolly, eye level*

| Shot # | Description | Luma Camera Motion | Prompt Keywords |
|--------|-------------|-------------------|-----------------|
| 5 | **Foyer/entry looking in** | `push in` | "Camera enters foyer, open floor plan revealed ahead" |
| 6 | **Great room wide** | `truck right` or `orbit left` | "Sweeping view of open great room, high ceilings, natural light" |
| 7 | **Great room → kitchen** | `truck left` + `pan right` | "Camera pans from living area toward gourmet kitchen island" |
| 8 | **Kitchen wide** | `orbit right` | "Orbiting shot of modern kitchen, quartz countertops, stainless appliances" |
| 9 | **Kitchen detail** | `push in` | "Close approach to kitchen island, waterfall edge countertop" |

### Phase 3: PRIVATE QUARTERS (6-7 shots)
*Camera style: Gentle push-in, doorway reveals*

| Shot # | Description | Luma Camera Motion | Prompt Keywords |
|--------|-------------|-------------------|-----------------|
| 10 | **Hallway to bedrooms** | `push in` | "Camera glides down hallway toward bedrooms" |
| 11 | **Master bedroom** | `push in` + `pan right` | "Entering spacious master suite, ceiling fan, sliding glass door to lanai" |
| 12 | **Master closet** | `push in` | "Walk-in closet with custom shelving and organizers" |
| 13 | **Master bathroom** | `push in` + `orbit left` | "Spa-like master bath, dual vanity, rainfall shower, natural light" |
| 14 | **Bedroom 2** | `push in` | "Bright secondary bedroom with large windows" |
| 15 | **Bathroom 2** | `push in` | "Modern guest bathroom, designer tile, glass shower" |
| 16 | **Bedroom 3/4** | `push in` | "Additional bedroom with ceiling fan and closet" |

### Phase 4: OUTDOOR LIVING (4-5 shots)
*Camera style: Push through glass doors, then aerial pullback*

| Shot # | Description | Luma Camera Motion | Prompt Keywords |
|--------|-------------|-------------------|-----------------|
| 17 | **Transition to lanai** | `push in` | "Camera pushes through sliding glass doors to covered lanai" |
| 18 | **Lanai/outdoor kitchen** | `orbit right` | "Covered lanai with built-in grill, outdoor kitchen, tropical yard" |
| 19 | **Backyard wide** | `pull out` + `crane up` | "Camera rises to reveal fenced backyard, palm trees, green lawn" |
| 20 | **Pool area** (if applicable) | `aerial drone` + `orbit left` | "Aerial orbit of pool and patio area" |

### Phase 5: CLOSING (2-3 shots)
*Camera style: Ascending drone, cinematic exit*

| Shot # | Description | Luma Camera Motion | Prompt Keywords |
|--------|-------------|-------------------|-----------------|
| 21 | **Garage** (optional) | `push in` | "Spacious 3-car garage with epoxy floors" |
| 22 | **Exterior pullback** | `pull out` + `crane up` | "Camera pulls back from home, full property comes into view" |
| 23 | **Aerial final** | `aerial drone` + `crane up` | "Drone rises above property, neighborhood and sky visible, cinematic closing shot" |
| 24 | **Title card hold** | `static` | "Beautiful modern home exterior at golden hour, still shot" |

---

## 4. Luma Production Workflow

### Step 1: Prepare Image Pairs (Keyframes)

Luma's **Ray3 keyframe feature** is the key to smooth walkthroughs. For each clip:
- **Start frame** = last frame context of previous clip
- **End frame** = the next room/angle

This creates spatial continuity between clips.

| Clip | Start Frame (Image) | End Frame (Image) | Motion |
|------|---------------------|-------------------|--------|
| Clip 1 | Shot 1 (aerial) | Shot 2 (front wide) | aerial drone + tilt down |
| Clip 2 | Shot 2 (front wide) | Shot 3 (front close) | push in |
| Clip 3 | Shot 3 (front close) | Shot 4 (entry) | push in |
| ... | ... | ... | ... |

### Step 2: Generate Each Clip

Settings per clip:
- **Model:** Ray3.14 (latest, fastest, cheapest)
- **Resolution:** 1080p SDR (upgrade to HDR for hero properties)
- **Duration:** 5 seconds per clip (10s for dramatic reveals)
- **Aspect ratio:** 16:9
- **Camera motion:** From the shot list above

### Step 3: Review & Regenerate

- Watch each clip for: hallucinated objects, warping, flickering, unnatural motion
- Regenerate any clip that has artifacts (budget 30% retakes)
- Use **Modify** to fix minor issues without full regeneration

### Step 4: Stitch & Post-Production

- Use **Extend** in Luma to chain clips OR export and stitch in:
  - **CapCut** (free, fast, good for social)
  - **DaVinci Resolve** (free, professional grade)
  - **Descript** (if adding voiceover)
- Add: music track, text overlays (address, price, bed/bath), agent branding, CTA
- Export: 1080p for socials, 4K for website/YouTube

---

## 5. Prompt Engineering Templates

### Drone Approach (Opening)
```
Cinematic aerial drone shot slowly descending toward a sleek modern single-story home
with flat roof and contemporary architecture. Lush green lawn, paver driveway, palm trees,
blue sky with white clouds. Southwest Florida neighborhood. Camera smoothly descends and
pushes forward. Golden hour lighting. Professional real estate video.
```

### Interior Walkthrough (Room to Room)
```
Smooth cinematic camera glides through [ROOM], [DESCRIPTION]. Clean modern finishes,
natural light streaming through impact windows. Camera moves steadily forward at eye level,
revealing the space. Professional real estate walkthrough. No people.
```

### Kitchen Showcase
```
Orbiting cinematic shot of modern gourmet kitchen. Quartz waterfall island, wood-grain
cabinetry, stainless steel appliances, recessed lighting. Camera slowly orbits the island
revealing the full kitchen. Bright, airy, natural light. Professional real estate video.
```

### Lanai/Outdoor Transition
```
Camera pushes through open sliding glass doors from interior to covered lanai. Built-in
outdoor kitchen with grill becomes visible. Lush tropical backyard with palm trees and
fenced yard beyond. Smooth continuous motion. Cinematic real estate video.
```

### Closing Aerial Pullback
```
Camera rises from ground level in front of modern home, ascending to aerial drone view.
Full property comes into view — house, yard, driveway, neighborhood. Blue sky, golden
light. Cinematic closing shot. Professional real estate marketing video.
```

---

## 6. Image Collection Automation

### Playwright Scraper (Reusable)

The fleet has a working Playwright scraper at `/tmp/scrape_property.js` (Mac Studio). For each new property:

1. Update the Redfin/Estately URLs with the new address
2. Run on any fleet machine with Node.js + Playwright
3. Images auto-download to `~/Desktop/{ADDRESS}/`
4. Run dedup script to keep only highest resolution
5. Manually reorder into the 24-shot sequence

### Ideal Future State

- Photographer delivers originals (4000px+) directly
- Skip scraping entirely
- Higher resolution = better Luma output = better lead gen videos

---

## 7. Output Specifications

### Social Media Cuts

| Platform | Aspect | Duration | Format |
|----------|--------|----------|--------|
| Instagram Reels | 9:16 | 30-60s | MP4 H.264 |
| TikTok | 9:16 | 15-60s | MP4 H.264 |
| YouTube | 16:9 | 60-120s | MP4 H.264, 4K |
| Facebook | 16:9 or 1:1 | 30-60s | MP4 H.264 |
| Website/MLS | 16:9 | 60-90s | MP4 H.264, 1080p+ |

### Branding Elements (add in post)

- Agent logo (top-right corner, semi-transparent)
- Address + price overlay (first 3 seconds)
- Bed/bath/sqft bar (bottom third)
- CTA: "Schedule a Tour" or "DM for Details" (last 5 seconds)
- Agent contact info (last frame)
- Music: royalty-free cinematic/ambient (CapCut library or Epidemic Sound)

---

## 8. Quality Checklist

Before publishing any video:

- [ ] No MLS watermarks visible in any frame
- [ ] No AI hallucinations (extra doors, warped furniture, phantom people)
- [ ] Smooth transitions between all clips (no jarring jumps)
- [ ] Consistent lighting across clips (no sudden bright/dark shifts)
- [ ] Correct property address and price displayed
- [ ] Agent branding present
- [ ] Music doesn't overpower, fades properly
- [ ] Video loops well for social autoplay
- [ ] 1080p minimum resolution throughout
- [ ] CTA visible in final frames
- [ ] Exported in correct aspect ratios for target platforms

---

## 9. Monthly Production Schedule (15-20 Videos)

| Week | Videos | Activity |
|------|--------|----------|
| Week 1 | 5 | Source images for 5 properties, generate clips |
| Week 2 | 5 | Stitch + post-produce Week 1, source Week 2 images |
| Week 3 | 5 | Stitch + post-produce Week 2, source Week 3 images |
| Week 4 | 5 | Stitch + post-produce Week 3, final QA + publish |

**Time per video:** ~45-90 min (image sourcing: 15min, Luma generation: 15min, post-production: 30-60min)

---

## 10. Cost Summary

| Item | Monthly Cost |
|------|-------------|
| Luma Pro plan | $90 |
| Top-up credits (if needed) | ~$50-100 |
| Music licensing (Epidemic Sound) | $15 |
| CapCut Pro (optional) | $8 |
| **Total** | **~$115-215/mo** |

For 15-20 videos/month, that's **$6-14 per video** — significantly cheaper than hiring a videographer ($200-500/video) or drone operator ($150-300/session).

---

## Appendix: Camera Motion Quick Reference

| Motion | Effect | Best For |
|--------|--------|----------|
| `aerial drone` | High overhead moving shot | Opening/closing, establishing |
| `push in` | Camera moves toward subject | Entering rooms, approaching home |
| `pull out` | Camera moves away | Reveals, closing shots |
| `orbit left/right` | Camera circles subject | Kitchens, pools, featured spaces |
| `crane up/down` | Vertical rise/descent | Drone arrival, ceiling reveals |
| `truck left/right` | Lateral slide | Panning across rooms |
| `pan left/right` | Camera rotates horizontally | Sweeping room views |
| `tilt up/down` | Camera rotates vertically | Looking up at ceilings, down at floors |
| `static` | No movement | Title cards, detail holds |
| `zoom in/out` | Focal length change | Emphasis, dramatic effect |

**Combine motions** for cinematic effect: `aerial drone` + `tilt down` = descending drone approach.

---

## Appendix B: Model Comparison for Real Estate Walkthroughs

| Model | Keyframe Support | Best For | Notes |
|-------|-----------------|----------|-------|
| **Ray 3.14** | Start + End frame | **Walkthrough transitions, cinematic quality** | ONLY model with frame interpolation. USE THIS. |
| Ray 3.14 @ 1080p | Same | **Premium listing videos** | Slower render, but sharper. Always use for final. |
| Ray 3 | Start + End frame | Same as 3.14, slightly older | 3.14 is cheaper and faster |
| Kling 3.0 | Start frame only | Single-shot videos, native audio | No end-frame = no walkthrough |
| Veo 3 | None | Text-to-video with audio | Can't use property photos |
| Veo 3.1 | Start + End frame | Alternative to Ray 3.14 | Newer, worth testing |

**Rule:** Always use **Ray 3.14 at 1080p, 16:9** for walkthrough videos. It's the only model that smoothly interpolates between two property photos.

---

## Appendix C: API Automation Pipeline

### Overview

The entire walkthrough video generation process can be automated via the Luma Dream Machine API, eliminating the need for the web UI. This enables batch production of 15-20 videos/month from a single Python script.

### Setup

```bash
pip install lumaai requests
export LUMAAI_API_KEY="your-key-from-lumalabs.ai/dream-machine/api/keys"
```

### API Details

- **Endpoint:** `POST https://api.lumalabs.ai/dream-machine/v1/generations`
- **Auth:** Bearer token (`LUMAAI_API_KEY`)
- **Python SDK:** `from lumaai import LumaAI`
- **Model strings:** `ray-2` confirmed in SDK; Ray 3.14 string TBD (check `client.generations.list()` or Luma docs for latest model IDs)
- **Camera motions:** `GET /v1/generations/camera_motion/list`

### How It Works for Walkthroughs

Each walkthrough video = chain of 5-second clips where:
- **Clip N** uses `frame0` = image N (start) and `frame1` = image N+1 (end)
- Luma interpolates the motion between the two property photos
- Each clip is extended from the previous via the `generation ID`

```python
from lumaai import LumaAI
import requests, time, os

client = LumaAI(auth_token=os.environ["LUMAAI_API_KEY"])

# Step 1: Generate clip from image pair (start + end keyframe)
clip = client.generations.create(
    prompt="Cinematic real estate walkthrough, smooth camera push in, professional video",
    model="ray-2",  # or ray-3.14 model string when available
    resolution="1080p",
    aspect_ratio="16:9",
    keyframes={
        "frame0": {"type": "image", "url": "https://your-cdn.com/01_aerial.jpg"},
        "frame1": {"type": "image", "url": "https://your-cdn.com/02_exterior.jpg"},
    }
)

# Step 2: Poll until complete
while True:
    clip = client.generations.get(id=clip.id)
    if clip.state == "completed":
        break
    elif clip.state == "failed":
        raise RuntimeError(f"Failed: {clip.failure_reason}")
    time.sleep(5)

# Step 3: Download the clip
video_url = clip.assets.video
response = requests.get(video_url, stream=True)
with open("clip_01.mp4", "wb") as f:
    f.write(response.content)

# Step 4: Extend with next clip (chain from previous generation)
next_clip = client.generations.create(
    prompt="Camera continues through front door into open living area",
    model="ray-2",
    keyframes={
        "frame0": {"type": "generation", "id": clip.id},  # chain from previous
        "frame1": {"type": "image", "url": "https://your-cdn.com/03_living.jpg"},
    }
)
```

### Full Automation Flow

```
For each property:
  1. Read walkthrough/ folder (sequenced images)
  2. Upload images to CDN (S3, R2, or serve from NAS)
  3. For each consecutive image pair:
     a. Create generation with frame0 + frame1
     b. Include camera motion in prompt per shot type
     c. Poll until complete
     d. Chain next clip from previous generation ID
  4. Download all clips
  5. Stitch with ffmpeg: ffmpeg -f concat -i clips.txt -c copy walkthrough.mp4
  6. Add branding/music in post (CapCut or DaVinci Resolve)
```

### Image Hosting for API

Images must be publicly accessible URLs. Options:
- **Cloudflare R2** (free egress, cheap storage) — recommended
- **AWS S3** with public bucket or presigned URLs
- **Serve from NAS** via n8n webhook (already running on m4a at 192.168.4.55:5678)
- **GitHub raw URLs** for testing (free, public)

### Cost Estimate via API

API pricing uses the same credit system as the web UI:
- Ray 3.14 1080p 5s = ~330 credits per clip
- ~10 clips per walkthrough = ~3,300 credits + retakes
- 20 walkthroughs/month = ~80,000-100,000 credits
- Pro plan ($90/mo) + top-ups as needed
