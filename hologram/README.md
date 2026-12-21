# MOO AI Hologram Digital Business Card — v1.0

**MOO brand architecture:** The individual identity is **MOO — Man of Opportunity**. The member network/ERP is **MOO — Members of Opportunity**. The existing HeyGen video was produced with the older spoken words *Men of Opportunity*, so its audio/title must be updated separately when the video is re-rendered. The original HeyGen video title below is preserved as a historic asset label.

Permanent URL (QR + NFC): **https://vineetomar.github.io/mansavivilla/hologram/**

This is a static page on GitHub Pages. It has no MOO backend, first-party analytics or embedded API keys. The optional HeyGen player is third-party content loaded after the visitor chooses to watch.

## 1. Architecture (HeyGen hosted embed)

```
NFC tag (NDEF URL) ─┐
Printed QR ─────────┼──► /hologram/  (static HTML on GitHub Pages)
Shared link ────────┘       │
                            ├─ Click-to-load HeyGen iframe (video 3e9559228103414584ab4bb8403aa988)
                            ├─ ../assets/vineet-tomar-portrait.svg  poster/fallback
                            ├─ vineet-tomar-moo.vcf                  Save Contact
                            ├─ print/                                QR/badge print studio
                            └─ ../#opportunities                     live opportunity board
```

* **Permanent URL:** the QR and NFC always use `https://vineetomar.github.io/mansavivilla/hologram/`. Changing the embedded video does not require reprinting anything.
* **Completed video:** HeyGen ID `3e9559228103414584ab4bb8403aa988`, titled *Welcome to MOO Men of Opportunity*, approximately 15.9 seconds. The HTML loads `https://app.heygen.com/embeds/<id>` only when visitors tap Watch. The user must enable **Share → Anyone with the link** and allow embedding. Public playback has not yet been independently confirmed across devices.
* **Why not the direct HeyGen MP4?** HeyGen's `get_video` returned a signed download URL with an expiry. Static HTML must not hardcode it. Use HeyGen's supported embed endpoint or host a permanent MP4 elsewhere.
* **Privacy:** the static MOO page has no first-party analytics or tracking cookies. Once visitors activate the video, the embedded HeyGen player may process IP, cookies or playback activity. The page discloses this before/after click.
* **Fallback:** before clicking, the portrait is shown. If the embed is unavailable, the page gives visitors a direct HeyGen link. This is a real recording, not a text-to-speech impersonation.
* **Q&A:** eight curated text responses are not a live AI. Device synthetic speech is available for their written answers.
* **Web NFC:** uses Android Chrome's Web NFC where available, otherwise standard NFC-writing apps.

## 2. Replacing the embedded video

1. Generate or select an approved HeyGen video and confirm it is completed.
2. In HeyGen open the video → **Share**, choose **Anyone with the link**, and enable public embedding as applicable.
3. In `hologram/index.html` change `HEYGEN_VIDEO_ID` to the new completed ID. Never paste short-lived signed MP4 URLs.
4. Test from a logged-out phone and from another browser. Verify sound after a deliberate tap. If public sharing is disabled or the provider changes the embed endpoint, use HeyGen's official copied Embed HTML.
5. Recheck the visible full introduction text if the new recording differs from it.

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
| HeyGen embed displays with sound after tap | Enable public share and test the external player | ⏳ HTML integrated; public playback and permissions require live test |
| Embed inaccessible | Open direct link, portrait remains available | ⏳ Public-share test required |
| Lip sync and audio quality | Play the 15.9s HeyGen recording on a phone | ⏳ Real-device review required |
| QR decodes to the permanent URL | OpenCV decode of PNG and badge (also at 105 dpi) | ✅ |
| QR scans from the printed badge | Phone camera on the physical print | ⏳ After printing |
| VCF valid with photo | vobject parse, photo decodes | ✅ Import on a real Android/iPhone still to do |
| VCF website field opens the profile | Tap the saved contact's URL | ⏳ On device |
| NFC opens the URL | Write the tag, tap with a second phone | ⏳ On device |
| Opportunity / LinkedIn / MVH / MSCP links | Link targets checked | ✅ |
| Main-page registration unchanged | `index.html` not modified | ✅ |
| No private data exposed | Static page, no form, no storage, no keys | ✅ |
| Deployed on GitHub Pages | GitHub commit on `main` | ✅ Code committed; published player still needs live visitor verification |

## 7. Future member onboarding (v2.0)

Every member gets `…/m/<slug>/`. The QR/NFC point to that permanent URL, and the content comes from the database.

* **Data model** (extends `erp/schema.sql`): `profiles` (public: name, headline, photo_url, video_url, links), `profile_private` (phone, email; owner-only by RLS), `contact_consents` (which fields go into the public VCF, with a timestamp), `opportunities` (offer / seek / build, published flag), `avatar_media` (HeyGen job id, consent record, `ai_generated` flag).
* **Public page** reads only published rows through Supabase RLS with the anon key. Phone and email appear in the VCF only where `contact_consents` allows it.
* **VCF** is generated per member by a Supabase Edge Function, from consented fields only.
* **Avatar video:** each member renders their own video in their own HeyGen account and uploads the MP4 to Supabase Storage. Record the consent and an "AI-generated" disclosure for every video.
* **Ask My Digital Twin v2:** a Supabase Edge Function holds the LLM key on the server. It answers only from that member's published opportunities and profile (retrieval over the `opportunities` table), with rate limits and no storage of visitor questions beyond abuse logs. The page labels answers as AI-generated text. A prerecorded or TTS answer is never presented as real-time lip-sync.
* **DPDP readiness:** a consent notice before any data collection, purpose limitation, a deletion request route, a retention schedule, and no automatic capture of a scanner's phone number. Don't describe the system as DPDP-certified or compliant without a completed assessment.