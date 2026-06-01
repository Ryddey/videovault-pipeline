# VideoVault Pipeline

A reusable Google Colab pipeline for video asset operations across a multi-platform stack (LMS + Vimeo).

Built to solve a common problem in online education platforms: video assets scattered across local storage, an LMS, and a Vimeo account — with no single source of truth, inconsistent naming, and unknown duplicates.

---

## What it does

Each run produces a versioned audit trail from raw files to a unified inventory:

```
Local MP4s
    │
    ▼
SHA-256 fingerprint + ffprobe metadata  →  02_inventory_files.csv
    │
    ▼
Exact duplicate detection (hash match)  →  03_groups_sha.csv
    │
    ▼
Near-duplicate detection (MFCC audio)  →  04_canonicals.csv
    │
    ▼
Vimeo sync (inventory + rename + thumbnails)  →  05–08_vimeo_*.csv
    │
    ▼
LMS cross-reference (optional)  →  09_lms_x_vimeo.xlsx
    │
    ▼
Unified inventory  →  10_inventory_final.csv
```

Every run gets a `run_id` timestamp and saves outputs to `runs/{run_id}/`. A `latest/` folder always holds the most recent run for downstream scripts to consume.

---

## Key techniques

**SHA-256 fingerprinting**
Exact duplicate detection across a large file tree. Chunks files to stay memory-safe on multi-GB video libraries.

**Audio MFCC near-duplicate detection**
Catches re-encoded or re-exported versions of the same video that have different hashes. Extracts the first N seconds of audio, computes MFCC signatures, buckets by duration ± 2s and resolution, then runs cosine similarity. Union-find builds similarity groups. Configurable similarity threshold.

**Canonical registry**
Each unique video (by audio similarity group) gets one canonical record — the largest file in the group. All downstream references use the canonical ID, so renames and cross-references are stable across re-encodes.

**Vimeo API integration**
Full project and video inventory via paginated API calls. Renames videos to embed a short canonical ID tag (`CID:abc123...`) in the title for traceability. Sets thumbnails from a configurable frame. Exponential backoff on rate limits.

**LMS cross-reference**
Extracts Vimeo IDs from LMS export columns (supports multiple URL formats). Merges with Vimeo inventory to produce a full LMS ↔ Vimeo map.

---

## Setup

1. Open the notebook in Google Colab
2. Mount your Google Drive
3. Fill in the `CONFIG` cell:
   - `VIDEOS_LOCAL_ROOT` — path to your MP4 folder in Drive
   - `VIMEO_TOKEN` — Vimeo API token (scopes: `private`, `video_files`, `edit`, `upload`)
   - `LMS_API_KEY` and `COURSE_IDS` — optional, if pulling from an LMS
   - `LMS_EXPORT_XLSX` — optional, path to an LMS export file
4. Run cells top to bottom. Each step is independent — skip optional ones freely.

---

## Output files

| File | Contents |
|------|----------|
| `01_manifest_lms.csv` | LMS course/lecture download manifest |
| `02_inventory_files.csv` | All local MP4s with hash, duration, resolution |
| `03_groups_sha.csv` | Exact duplicate groups |
| `04_canonicals.csv` | Canonical registry with audio similarity groups |
| `05_vimeo_projects.csv` | Vimeo projects |
| `06_vimeo_videos.csv` | Full Vimeo video inventory |
| `07_vimeo_rename_plan.csv` | Proposed title changes (review before applying) |
| `07B_vimeo_rename_log.csv` | Rename results |
| `08_vimeo_thumbnail_log.csv` | Thumbnail generation results |
| `09_lms_x_vimeo.xlsx` | LMS ↔ Vimeo cross-reference |
| `10_inventory_final.csv` | Unified inventory (all sources merged) |

---

## Adapting to your stack

The pipeline is intentionally generic. A few things to adapt:

- **Different LMS**: update `get_course()` and `get_lecture()` to match your API's endpoint structure. The download and manifest logic is the same.
- **Different URL column names in LMS export**: set `LMS_VIDEO_URL_COLUMNS` to match your export schema.
- **Thumbnail timing**: set `THUMB_SEC` to skip past any shared intro sequence.
- **Audio similarity threshold**: `THRESH = 0.94` works well for lecture videos. Lower it slightly for content with variable audio (e.g. music).

---

## Dependencies

- Python 3.10+
- ffmpeg (installed automatically in Colab)
- pandas, numpy, requests (standard Colab environment)
- librosa, soundfile (installed in Step 5 only if running audio dedup)
