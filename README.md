# Auto Video Transformer

Complete Android Studio project: zoom cycling, speed control, and voice-pitch
cycling on a user-picked video, processed locally with FFmpeg.

## ⚠️ One important change from your original spec

You asked for `com.arthenica:mobile-ffmpeg-full:4.4`. That library has been
unmaintained since 2021, and its official successor (`ffmpeg-kit`) was
**retired in April 2025** — Anthropic's binaries were pulled from Maven
Central, so neither will resolve in a fresh Gradle build today.

This project instead uses a community-maintained fork that's still published
to Maven Central and keeps the exact same `com.arthenica.ffmpegkit` API:

```gradle
implementation 'com.moizhassan.ffmpeg:ffmpeg-kit-16kb:6.1.1'
```

Everything else — your zoom/pitch filter strings, the full ffmpeg command,
UI, and flow — is exactly as you specified. If this fork ever goes stale
too, swap the dependency line for whatever `arthenica/ffmpeg-kit` fork is
current; the Java code (`FFmpegKit.executeAsync(...)`) won't need to change
since the package name is identical.

One other correction: the spec listed `INTERNET` permission for a
"first-time FFmpeg download." That's not how these libraries work — the
native FFmpeg binaries are bundled inside the AAR at build time, so the app
never downloads anything and never needs `INTERNET`. I removed that
permission — one less thing for Play Store review to ask about.

## Setup

1. Open Android Studio → **Open** → select the `AutoVideoTransformer` folder.
2. Let Gradle sync. Android Studio will auto-generate the Gradle wrapper
   (`gradlew`, `gradle-wrapper.jar/properties`) on first sync — that's
   normal, no action needed.
3. If sync complains about the Android Gradle Plugin version, click
   **"Upgrade"** when prompted, or install AGP 8.2.2 via
   **Tools → SDK Manager → SDK Tools**.
4. Build → Run on a device/emulator running Android 8.0 (API 26) or higher.

## What's included

- `MainActivity.java` — video picker, permission handling (scoped storage
  aware, API 26 through 34+), local file copy, dynamic FFmpeg command
  construction from your UI controls, async execution with progress
  callback, and save-to-Downloads (MediaStore on Android 10+, legacy path
  below that).
- `activity_main.xml` — the 9-section layout from your spec: header, upload
  box, preview, info box, 4 control groups, process button, progress,
  download section, disclaimer.
- Dark purple gradient theme, `#ffd200` gold accent, 24dp rounded corners
  throughout, translucent "glass" panel backgrounds.
- All your exact zoom/pitch/speed FFmpeg filter strings, wired to the
  sliders and dropdowns.

## Known limitations to be aware of

- **Progress bar is an estimate.** FFmpegKit's `StatisticsCallback` reports
  elapsed encode time, not total video duration, so true 0–100% progress
  needs an `ffprobe` duration lookup first if you want it exact. Current
  code approximates and snaps to 100% on completion — good enough for a
  spinner-style indicator, not frame-accurate.
- **Large files (300MB, long runtime):** `zoompan` is CPU-heavy per frame;
  a 300MB source can take well past the 2–5 min estimate on lower-end
  devices. Consider showing a "this may take longer on older phones"
  hint if you see complaints.
- **Voice pitch fluctuation filter** (`asetrate` inside an `if()` expression)
  works in desktop FFmpeg but some Android FFmpeg builds handle the audio
  `if()`/`mod()` expression graph less reliably than the video zoompan
  equivalent. Test on-device with a real video before shipping — if audio
  pitch-cycling glitches, the fallback is to pre-segment the audio into
  fixed-length chunks and alternate `asetrate` per segment instead of one
  continuous expression.

## Testing checklist

- [ ] Pick MP4, MOV, MKV, WEBM, AVI — confirm all 5 formats load
- [ ] Try a >300MB file — confirm rejection message
- [ ] Auto zoom, Zoom In only, Zoom Out only — visually confirm each
- [ ] Auto pitch vs Fixed pitch (slider appears/disappears correctly)
- [ ] Cycle time 1s vs 10s — confirm effect timing changes
- [ ] Rotate device mid-process — confirm no crash (state isn't currently
      preserved across rotation; add `onSaveInstanceState` if you need that)
- [ ] Deny storage permission — confirm graceful message, no crash
- [ ] Download → check file lands in Downloads with `transformed_YYYYMMDD_HHmmss.mp4` naming
