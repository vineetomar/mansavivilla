# MOO AI Hologram Digital Business Card — v1.0

Permanent URL (QR + NFC): **https://vineetomar.github.io/mansavivilla/hologram/**

This is a static page on GitHub Pages. It has no backend, cookies, analytics or API keys.

## 1. Architecture

```
NFC tag (NDEF URL) ─┐
Printed QR ─────────┼──► /hologram/  (static HTML on GitHub Pages)
Shared link ────────┘        │
                             ├─ ../assets/moo-hologram-intro.mp4   AI avatar video (HeyGen render, optional captions via HyperFrames)
                             ├─ ../assets/moo-hologram-intro.en.vtt  optional captions (auto-loaded if present)
                             ├─ ../assets/vineet-tomar-portrait.jpg  poster and fallback
                             ├─ vineet-tomar-moo.vcf                  Save Contact (vCard 3.0 + photo)
                             ├─ print/                                Browser QR/badge generator with print-to-PDF
                             └─ ../#opportunities                     live Offer / Seek / Build board (main page)
```

* **The QR/NFC never change.** They only hold the page URL. The video and opportunities can be replaced at any time.
* **Video detection:** the page sends a `HEAD` request for the MP4. If it's present, the stage shows a labelled AI avatar with a tap-to-play button. Sound starts only after the visitor taps; nothing autoplays. If the MP4 is missing or fails to load, the page shows the portrait. "Hear my introduction" then reads the approved script in the device's own text-to-speech voice, clearly labelled as synthetic.
* **Ask My Digital Twin:** the eight answers are written in advance, in `QA` inside `index.html`. It is not a live AI and says so.
* **Web NFC:** writes an NDEF URL record from Chrome on an NFC-enabled Android phone. On other devices, use the NFC Tools steps.

## 2. Updating the video (no reprint needed)

1. Render in HeyGen Studio: 9:16, 1080p, the "Thoughtful leader in office setting" look, the approved script, an Indian-English voice and no music.
2. Optional: in HyperFrames, add a captions effect to the MP4.
3. Web-optimise the file. Target under 15 MB, with the `moov` atom at the start:
   `ffmpeg -i in.mp4 -c:v libx264 -preset veryfast -crf 23 -vf scale=1080:-2 -c:a aac -b:a 128k -movflags +faststart moo-hologram-intro.mp4`
4. Commit it as `assets/moo-hologram-intro.mp4`. Then increase `VIDEO_VER` in `hologram/index.html` so phones fetch the new file instead of a cached copy.

## 3. NFC setup

* Tags: NTAG213 (144 bytes), NTAG215 (504) or NTAG216 (888). The URL record is about 50 bytes, so all three work. **On a magnetic or metal badge, use an on-metal (anti-metal) tag.** A plain tag often fails over metal.
* Android: install **NFC Tools** (wakdev). Go to Write → Add a record → URL/URI, paste the permanent URL, tap Write and hold the tag. Or use the "Write to NFC tag" button on the page in Chrome.
* iPhone (XS or newer) **reads** URL tags without an app. To **write** a tag, use NFC Tools for iOS.
* Test with a second, unlocked phone. Lock the tag only after testing, because locking can't be undone.

## 4. Print

* **Designer-supplied ZIP (separate from GitHub):** `print/moo-badge-85x110-vineet-tomar.pdf`: 85 × 110 mm trim with 3 mm bleed (91 × 116 mm page) and crop marks. The QR is vector and 39 mm wide. Colours are RGB; ask the printer to convert them to CMYK and send a proof.
* **Designer-supplied ZIP:** `print/moo-badge-85x110-vineet-tomar-300dpi.png`: raster preview at 300 dpi.
* **Designer-supplied ZIP:** `print/moo-hologram-qr.png`: 2385 px, ECC level Q, with a 4-module quiet zone. Print it at least 20 mm wide.
* The portrait source is only 176 × 206 px. For sharper print, replace `assets/vineet-tomar-portrait.jpg` with a photo of at least 600 × 600 px and rerun the badge build.

**Public GitHub site:** `/hologram/print/moo-hologram-qr.svg` provides a permanent vector QR independent of third-party libraries. `/hologram/print/` generates a scannable QR and 300 dpi print artwork in-browser; use its print command to Save as PDF. The binary PDF/PNG originals remain in the supplied ZIP and are not hosted in the public repository. The published portrait uses the repaired SVG wrapper to avoid the legacy JPEG rendering problem.

## 5. Costs (December 2026, approximate)

| Item | Cost |
|---|---|
| GitHub Pages hosting | Free |
| HeyGen avatar render, ~45 s | Studio plan: ~12 credits (Avatar IV) to ~36 credits (Avatar V). Creator plan includes 600 credits/month. HeyGen shows the exact figure before Generate. |
| HyperFrames captions | Per the HyperFrames plan. Captions need no person cut-out. |
| NTAG213/215 sticker or card | Small per-tag cost. On-metal tags cost more. |
| Re-render after a script change | Same as the first render. The QR and NFC stay the same. |

## 6. Testing and deployment checklist

| Check | How | v1.0 status |
|---|---|---|
| Page loads, no JS errors | Headless Chrome, 390 px and 1366 px | ✅ Tested locally |
| Video plays with sound after tap | Temporary test MP4 at the real path | ✅ Tested locally. Repeat with the real HeyGen MP4 |
| Fallback when video missing | No MP4 present | ✅ Portrait + device-voice label |
| Lip sync and audio quality | Watch the real render on a phone | ⏳ Needs the HeyGen MP4 |
| QR decodes to the permanent URL | OpenCV decode of PNG and badge (also at 105 dpi) | ✅ |
| QR scans from the printed badge | Phone camera on the physical print | ⏳ After printing |
| VCF valid with photo | vobject parse, photo decodes | ✅ Import on a real Android/iPhone still to do |
| VCF website field opens the profile | Tap the saved contact's URL | ⏳ On device |
| NFC opens the URL | Write the tag, tap with a second phone | ⏳ On device |
| Opportunity / LinkedIn / MVH / MSCP links | Link targets checked | ✅ |
| Main-page registration unchanged | `index.html` not modified | ✅ |
| No private data exposed | Static page, no form, no storage, no keys | ✅ |
| Deployed on GitHub Pages | Push to `main` and check the live URL | ⏳ |

## 7. Future member onboarding (v2.0)

Every member gets `…/m/<slug>/`. The QR/NFC point to that permanent URL, and the content comes from the database.

* **Data model** (extends `erp/schema.sql`): `profiles` (public: name, headline, photo_url, video_url, links), `profile_private` (phone, email; owner-only by RLS), `contact_consents` (which fields go into the public VCF, with a timestamp), `opportunities` (offer / seek / build, published flag), `avatar_media` (HeyGen job id, consent record, `ai_generated` flag).
* **Public page** reads only published rows through Supabase RLS with the anon key. Phone and email appear in the VCF only where `contact_consents` allows it.
* **VCF** is generated per member by a Supabase Edge Function, from consented fields only.
* **Avatar video:** each member renders their own video in their own HeyGen account and uploads the MP4 to Supabase Storage. Record the consent and an "AI-generated" disclosure for every video.
* **Ask My Digital Twin v2:** a Supabase Edge Function holds the LLM key on the server. It answers only from that member's published opportunities and profile (retrieval over the `opportunities` table), with rate limits and no storage of visitor questions beyond abuse logs. The page labels answers as AI-generated text. A prerecorded or TTS answer is never presented as real-time lip-sync.
* **DPDP readiness:** a consent notice before any data collection, purpose limitation, a deletion request route, a retention schedule, and no automatic capture of a scanner's phone number. Don't describe the system as DPDP-certified or compliant without a completed assessment.