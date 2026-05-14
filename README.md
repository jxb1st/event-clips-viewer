# Event Clips Viewer

Browser for **event-level video segmentation** across two video-understanding
datasets: candidate clips from EgoSchema and Action100M are run through
**Gemini 2.5 Flash** to detect coherent sub-events (e.g. *wash → chop → fry*),
and this viewer lets you inspect the result clip-by-clip.

Live at **https://jxb1st.github.io/event-clips-viewer/** &nbsp;·&nbsp; Index at [/datasets](https://jxb1st.github.io/datasets/)

## What you see

- **Left** — 175 source videos, with dataset chips (ES / A1) and the count of
  sub-events Gemini found. Sorted by dataset, then by event count descending.
- **Right** —
  - the **source video player** at top
  - a **clickable event timeline** — each row shows `[start–end] action — description`
    and seeks the source video on click; the row currently playing in the source
    video is highlighted
  - a **grid of event mini-clips** — one ffmpeg-cut mp4 per event, so you can
    play any sub-event in isolation
- **Keyboard** — `J` / `K` to step through videos, `Space` to play/pause the source
  video.

## Datasets covered

| Dataset | Source | In viewer | Event count |
|---|---|---|---|
| **EgoSchema** | 3-min first-person clips from Ego4D, LLM-filtered for kitchen / manipulation / navigation + multi-event content | 76 | varies (1–12) |
| **Action100M** | YouTube tutorials, LLM-filtered against an Action100M-preview parquet of hierarchical captions | 99 | varies (4–18) |

(`80 + 103 = 183` candidates went into Gemini; 8 failed even with retry + relaxed
safety. Survivors: 175 = 95.6%.)

## How the events were produced

For each candidate video:

1. **Upload** the video to Gemini Files API.
2. **Prompt** Gemini 2.5 Flash to split the clip into 3–10 distinct events,
   each ≥5 seconds, with a short action label and one-sentence description,
   in strict JSON. (Prompt is in `segment_video.py` of the source pipeline.)
3. **Parse + validate** — clamp timestamps to the video duration, merge tiny
   overlaps, sort by start.
4. **ffmpeg `-c copy`** to slice each event into its own mp4 (keyframe-aligned,
   may be off by up to 2s on the leading edge).

If the model returned empty / malformed JSON, retry with temperature 0.5 → 0.9
before giving up.

## What's in this repo

```
event-clips-viewer/
├── index.html                          # single-page viewer (no build step)
├── data.json                           # 175 videos × N events, with embedded
│                                       # source_video URL + per-clip URL
├── README.md
├── .gitignore
└── event_clips/
    ├── egoschema/<q_uid>/clip_NN_*.mp4
    └── action100m/<video_id>/clip_NN_*.mp4
```

**Source videos are NOT shipped in this repo** — they live in the sibling
[`egoschema-viewer`](https://jxb1st.github.io/egoschema-viewer/) and
[`action100m-viewer`](https://jxb1st.github.io/action100m-viewer/) deployments,
and `data.json` points at them by absolute URL. This keeps the repo to event
clips only (~700 MB instead of ~2 GB duplicated) and means every source video
update over there auto-flows in here.

Each event clip is **re-encoded at CRF 30** (libx264, faststart, 48 kbps AAC)
so the viewer streams quickly on Pages. Originals live in `EgoSchema/event_clips/`
and `Action100M/event_clips/` of the upstream pipeline repo (not published).

## Caveats

- **Gemini coarsens granularity** vs. the LLM filter that picked these as
  "multi-event candidates". The filter counted distinct narration phrases; Gemini
  watches pixels and merges adjacent same-activity moments per its prompt.
  Result: 16 of 76 EgoSchema videos got ≤3 events from Gemini, especially
  long-form *painting / drawing / scrolling* type clips. They're left in for
  comparison — sort descending and the genuinely-segmented ones surface first.
- **Clip cuts are keyframe-aligned** (`-c copy`), so the visible start of a
  sub-clip may lag the timestamp in the timeline by 1–2 seconds. Re-encode
  if you need frame-accurate boundaries.
- **8 candidates were dropped** because Gemini consistently returned empty
  responses (likely safety-filter false positives) even after retrying with
  permissive safety settings + bumped temperature.

## Related viewers

- [EgoSchema candidates](https://jxb1st.github.io/egoschema-viewer/) — source clips + LLM filter judgement + Ego4D narrations
- [Action100M candidates](https://jxb1st.github.io/action100m-viewer/) — source clips + Action100M hierarchical captions
- [Dataset panel](https://jxb1st.github.io/datasets/) — all viewers in one place
