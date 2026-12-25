# YoMiTsu Originals (`yomitsu-originals`)

Cloud catalog repository backing **YoMiTsu One Novel** and the hidden **7-Tap Creator CMS** inside **YoMiTsu / KoMitsu v3.0**.

## Layout

```text
catalog.json                  # Master index consumed by YoMiTsu One Novel & media worlds
series/
  <series_id>/
    metadata.json             # Cover, primary/alt titles, synopsis, status, genres, attribution
    chapters/
      <chapter_num>.json      # Novel text/markdown (or comic page list / video mirrors & subs)
assets/
  covers/                     # Uploaded cover art
  comics/                     # Uploaded comic pages / .cbz refs
  subtitles/                  # .srt / .ass subtitle tracks
```

All publishes from the in-app **Creator CMS Dashboard** commit structured JSON and assets directly via the GitHub Contents API using the creator's encrypted Personal Access Token (`flutter_secure_storage`).
