# MonPhy videos

Video files for the MonPhy app: 165 vertical MP4s (9:16), H.264 + AAC. Most are 720×1280 at 60 fps; career videos 16–45 are 360×640 at 30 fps (check `width`/`height` in `manifest.json`).

- `physics/chapter-N/<lesson>/` — **Амьдрал дахь физик (Physics in Our Life)**, grade 6: 120 Shorts (Ch.1 Energy 45, Ch.2 Forces 45, Ch.3 Light 30).
- `careers/` — **Ирээдүйн инженер (Future Engineer)**: 45 career videos, ~62–66 s each.
- `manifest.json` — every video with id, Mongolian and English title, Mongolian narration (`transcript_mn`), length, size, `video_path` (relative to this repo) and `video_url` (raw.githubusercontent.com link).

Posters (`.jpg`) and Mongolian captions (`.mn.vtt`, `.mn.srt`) are **not** in this repo. They live in the main app repo,
`monphy`, under `frontend/public/videos/` (same folder layout), and the `poster` / `captions_*` fields in `manifest.json` are relative to that folder.

## Using them in the app

- Local development: clone this repo next to `monphy`, and play files by `video_path`.
- Online: `video_url` works in a `<video>` tag, but raw.githubusercontent.com is not a real video CDN
  (no range-request guarantees, rate limits). For production, copy the files to a storage/CDN host
  (for example Cloudflare R2, which MonPhy already deploys to) and swap the base URL.
