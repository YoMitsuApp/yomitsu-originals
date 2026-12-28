<div align="center">
  <img src="https://raw.githubusercontent.com/YoMitsuApp/.github/main/assets/yomitsu-app-logo.png" width="96" height="96" alt="YoMiTsu Digital Neko App Logo" />
  <h1>yomitsu-originals</h1>
  <p>Cloud catalog repository backing <b>YoMiTsu One Novel</b> and creator works.</p>
  <p>
    <a href="https://oneshadowak.github.io"><img src="https://img.shields.io/badge/website-oneshadowak.github.io-6e56cf?style=flat&logo=googlechrome&logoColor=white&labelColor=555555" alt="Website" /></a>
    <a href="https://github.com/sponsors/OneShadowAK"><img src="https://img.shields.io/badge/sponsor-OneShadowAK-b85d8e?style=flat&logo=githubsponsors&logoColor=white&labelColor=555555" alt="Sponsor" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu"><img src="https://img.shields.io/badge/app repo-YoMiTsu-6e56cf?style=flat&logo=kotlin&logoColor=white&labelColor=555555" alt="YoMiTsu Repo" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YoMitsuApp/.github/main/stats/live-installs.json&style=flat" alt="Live Device Installs" /></a>
    <a href="https://t.me/+ZmskPRQo9RFmMTI1"><img src="https://img.shields.io/badge/telegram-community-3b82b6?style=flat&logo=telegram&logoColor=white&labelColor=555555" alt="Telegram" /></a>
  </p>
</div>

---

## About

Stores structured JSON series metadata, chapter bodies, covers, comic pages, and subtitle tracks consumed directly by **YoMiTsu One Novel**.

<p>
  <a href="https://github.com/topics/novel-reader"><img src="https://img.shields.io/badge/novel--reader-3b6ea5?style=flat&labelColor=555555" alt="novel-reader" /></a>
  <a href="https://github.com/topics/yomitsu"><img src="https://img.shields.io/badge/yomitsu-3b6ea5?style=flat" alt="yomitsu" /></a>
  <a href="https://github.com/topics/android"><img src="https://img.shields.io/badge/android-3b6ea5?style=flat" alt="android" /></a>
</p>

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
