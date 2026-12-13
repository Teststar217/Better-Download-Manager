# BDM — Better Download Manager

A Windows 11 download manager built with React, Vite, Express, and Electron.

## What it does

- **Segmented parallel downloads**: Splits resumable HTTP/HTTPS files across multiple byte-range lanes (up to 16 in browser, 32 on desktop) with a per-lane progress bar and speed graph.
- **Video quality picker**: Paste a YouTube, Vimeo, TikTok, Twitch, Dailymotion, or other supported link to inspect details and choose a quality (`2160p`, `1440p`, `1080p`, `720p`, `480p`, `360p`, video-only, or MP3/M4A/Opus audio), plus optional subtitles and cover art.
- **Multi-part batching**: Paste all `.part1.rar`, `.part2.rar`, `.001`, `.002` links together in one box. BDM extracts each link, probes sizes, groups parts into a collapsible bundle, and downloads sequentially or in parallel.
- **Scheduler and limits**: Global speed cap, concurrency controls, and quiet-hours scheduling.
- **Light and dark themes**: Follows Windows 11 light/dark styling with tabular numerals and optional SHA-256 verification.
- Its safe, optimized and fast do you can check it on VirusTotal for yourself.
