<div align="center">
  <img src="https://raw.githubusercontent.com/YoMitsuApp/.github/main/assets/yomitsu_logo.png" width="96" height="96" alt="YoMiTsu Logo" />
  <h1>yomitsu-originals</h1>
  <p>Cloud catalog repository backing <b>YoMiTsu One Novel</b> and creator works.</p>
  <p>
    <a href="https://oneshadowak.github.io"><img src="https://img.shields.io/badge/WEBSITE-oneshadowak.github.io-6D28D9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
    <a href="https://github.com/sponsors/OneShadowAK"><img src="https://img.shields.io/badge/SPONSOR-OneShadowAK-EC4899?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu"><img src="https://img.shields.io/badge/APP_REPO-YoMiTsu-7C3AED?style=for-the-badge&logo=kotlin&logoColor=white" alt="YoMiTsu Repo" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YoMitsuApp/.github/main/stats/live-installs.json&style=for-the-badge" alt="Live Device Installs" /></a>
    <a href="https://t.me/+QL-ESawMITQ0M2I1"><img src="https://img.shields.io/badge/TELEGRAM-COMMUNITY-2AABEE?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  </p>
</div>

---

## About

Stores structured JSON series metadata, chapter bodies, covers, comic pages, and subtitle tracks consumed directly by **YoMiTsu One Novel**.

<p>
  <a href="https://github.com/topics/novel-reader"><img src="https://img.shields.io/badge/novel--reader-2563EB?style=for-the-badge" alt="novel-reader" /></a>
  <a href="https://github.com/topics/yomitsu"><img src="https://img.shields.io/badge/yomitsu-2563EB?style=for-the-badge" alt="yomitsu" /></a>
  <a href="https://github.com/topics/android"><img src="https://img.shields.io/badge/android-2563EB?style=for-the-badge" alt="android" /></a>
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
