---
name: avatar-explainer-video
description: Use when the user wants to turn a document, PDF, article, notes, or topic into a presenter-led AI explainer video using the Higgsfield MCP — especially avatar/talking-head explainers with Arabic or other narration, where the user may appear as the on-camera host.
---

# Avatar Explainer Video (Higgsfield MCP)

## Overview

Turn source content (PDF, doc, article, topic) into a short cinematic explainer video: a realistic AI presenter — optionally the user themselves — explains the content on camera, with cutaway scenes visualizing the key ideas. Everything runs through the **Higgsfield MCP** (no CLI, no local ffmpeg needed).

**Core principle: spend words before credits.** Read, script, and plan for free; generate once, well; ask the user for approval only *after* a scene is generated — never before.

**Requirements:** Higgsfield MCP connected, a paid Higgsfield plan with credits. Check credits early with `balance` / `show_plans_and_credits`.

## The Flow

```
1. Read source → extract 3–6 key points → draft script
2. ONE interview round (questions below)
3. Identity setup (photo → Element)          [free-ish]
4. Anchor still → show it → user approves    [~1 credit]
5. Scene videos, one at a time → show each → user approves  [~30 cr/scene]
6. Assemble with explainer_video             [free]
7. Deliver + optional upscale
```

## Step 1 — Read the source

Read the PDF/document the user provides. Extract:
- The 3–6 ideas that matter (an explainer is not a summary — pick what a viewer must understand)
- A natural narrative arc: hook → mechanism/how-it-works → payoff/so-what

Draft the script now (see Script rules) so the interview can show a concrete plan.

## Step 2 — The interview (ONE round of questions, then stop asking)

Ask all of these in a single message, with sensible defaults marked. Do not drip-feed questions, and do not ask for approval of prompts or plans afterwards — the next time the user hears from you, a generated image or scene is attached.

1. **On camera?** "Do you want to appear as the presenter? If yes, send one clear photo of yourself (front-facing, good light)." — If no: offer a generated presenter or faceless b-roll style.
2. **Language/dialect** — default **Egyptian Arabic**: it is the dialect AI voices hold most reliably. (See Dialect rules for others.)
3. **Format** — 16:9 landscape (default, cinematic) or 9:16 vertical (Reels/Shorts).
4. **Length** — default ~30s = 3 scenes × 10s. Each extra scene ≈ +10s.
5. Show the draft scene plan (one line per scene) as part of this same message — it makes the questions concrete and is the user's chance to redirect content cheaply.

## Step 3 — Identity setup (only if user is on camera)

One photo → **reference Element** (instant, works with Seedance/Kling/Nano Banana):

1. Get the photo in: `media_upload_widget` in Apps-UI clients (never ask for chat attachments there); in Claude Code, `media_upload` → PUT the bytes → `media_confirm`.
2. `show_reference_elements` `action=create` with the media — returns an `element_id`.
3. Use it in any prompt as `<<<element_id>>>` — the backend injects the face.

Only offer **Soul training** (`show_characters action=train`, 5–20 photos, ~10 min wait) if the user volunteers many photos or asks for a reusable "digital twin". For a one-off video, the Element path is faster and good.

## Step 4 — Anchor still (the identity lock)

Generate ONE hero still of the presenter in the video's setting before any video. It locks likeness, wardrobe, lighting, and palette for every scene, and it costs ~1 credit instead of 30 to discover the look is wrong.

- `generate_image`, model `nano_banana_pro` (or `soul_2` + `soul_id` if a Soul exists), `aspect_ratio` per format.
- Prompt = documentary-realism scene description + `<<<element_id>>>` for the presenter (see [references/prompt-templates.md](references/prompt-templates.md)).
- Show the result (`job_display`) and ask: *approve or regenerate?* This is the first approval gate.

## Step 5 — Scenes (generate → show → approve, one at a time)

For each scene, with `generate_video`:

- **Model**: `seedance_2_0` (default — best identity + native speech). `kling3_0` is the fallback for heavy multi-shot/motion needs.
- **Params**: `duration: 10`, `aspect_ratio` per format, resolution as high as the model allows, audio on (pass `generate_audio` only if the model declares it — check `models_explore action=get`).
- **Identity**: scene 1 of the presenter uses the anchor still as `start_image` (pass the image job_id in `medias`); later presenter scenes use `<<<element_id>>>` in the prompt.
- **Voice consistency**: after scene 1 exists, pass its job_id as an audio reference (`medias` role `audio`) in later scenes so the narrator stays the same voice.
- **Prompt**: multi-shot structure with the dialect dialogue embedded verbatim — templates and quality rules in [references/prompt-templates.md](references/prompt-templates.md).
- **Cost**: before the first scene, run the same call with `get_cost: true` and tell the user the total for all scenes in one line. Then generate.
- After each scene completes: `job_display` + one question — *approve, or regenerate (costs ~N credits)?* Nothing else.

**On errors/timeouts:** a failed-looking call may still have completed and billed server-side. Check `show_generations` for a completed job **before** re-submitting. If the response includes a `recovery_tool`, call it immediately.

## Step 6 — Assemble

`explainer_video` stitches the approved scenes in order — **free**, exact durations, server-side:

```
params: {
  items: [ {video: scene1_job_id}, {video: scene2_job_id}, ... ],
  width: <source width>, height: <source height>
}
```

- Keep each clip's own audio (omit `audio` per item) when scenes were generated with speech.
- Offer burned-in captions only if the user asked for them: `subtitles: {font: "patrick"}` (0.05 cr per voiced block).
- Optionally offer `upscale_video` on the final cut for delivery on large screens.

Show the final video and deliver the file/URL.

## Script & dialect rules

- ~2 short sentences per 10s scene (≈ 8–9s of speech — leave air).
- Write dialogue in the actual dialect, not MSA: Egyptian «شايفين المراوح دي ورايا؟ دي بتحوّل الهوا لكهربا.» — not «هل ترون هذه المراوح؟».
- Scene 1 hooks (a question or a surprising claim), middle scenes explain one mechanism each, last scene lands the payoff and closes warmly.
- **Egyptian Arabic**: reliable — generate speech directly. **Other Arabic dialects (Jordanian, Gulf, …)**: AI voices drift toward Egyptian/Maghrebi/generic — warn the user, and offer the fix: user records the narration on their phone, you upload it and pass it as the audio reference (`medias` role `audio`) so scenes lip-sync to genuine dialect. Same offer applies to any language the user cares about sounding native.
- English/major languages: generate directly, no caveats.

## Quality bar (what makes it look premium, not AI)

1. **One palette, stated in every prompt** — e.g. "golden hour, warm amber sky, deep blue shadows". The anchor still defines it; repeat it verbatim in every scene prompt.
2. **Multi-shot inside each scene** — 2–3 camera setups per 10s clip reads as "multi-camera production": drone wide → medium to-camera → detail push-in.
3. **Grounded realism language** — "handheld documentary, natural lighting imperfections, real skin texture"; for technical cutaways: "grounded engineering realism, not sci-fi".
4. **Ban text in generations** — end every prompt: "no text, no captions, no labels, no graphics, no music". Burned captions, if wanted, come from `explainer_video` subtitles.
5. **Never regenerate blindly** — a flaw that comes from a model limitation (dialect drift, 720p cap) will not be fixed by a re-roll. Change the approach, not the seed.

## Common mistakes

| Mistake | Fix |
|---|---|
| Asking approval for prompts/scripts before generating | Interview once, then generate. Approval gates come *after* each generated asset. |
| Training a Soul for a one-off video | One photo → Element. Soul only on explicit ask or 5+ photos. |
| Retrying a timed-out generation immediately | Check `show_generations` first — it may have completed and billed. |
| Different narrator voice per scene | Pass scene 1's job_id as `medias` role `audio` in later scenes. |
| MSA script for a dialect request | Write the dialect itself; MSA reads as stiff news-anchor Arabic. |
| Promising Jordanian/Gulf dialect from AI voice | Warn about drift; offer user-recorded VO as the audio reference. |
| Stitching locally with ffmpeg | `explainer_video` does it free and server-side. |
| Skipping the anchor still | 1 credit to lock the look vs 30 to discover it's wrong. |
