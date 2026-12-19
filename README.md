# VIDEOPLAYER

Video player for Windows and Android. Real-time motion interpolation (MEMC, RIFE), GPU decoding, subtitles, music visualiser. Offline, no account, no telemetry. Proprietary.

Version 1.28.0 (Windows) · 1.26.0 (Android) · Windows 10/11, Android 10+ · Proprietary · active

## Download

[Latest release](https://github.com/eVersor-HN/VIDEOPLAYER/releases/latest)

1. Windows: download `VIDEOPLAYER-Setup.exe` and run it. It installs per user to `%LOCALAPPDATA%\Programs\VIDEOPLAYER-Player`, without administrator rights, with Start menu and desktop shortcuts and an uninstall entry.
2. Android: download `VIDEOPLAYER.apk` and install it. Installation from this source must be allowed once. The app is not in any app store.
3. Updating on Windows: Settings → APP → Updates downloads the new setup, checks its SHA-256 and replaces the installed version. Settings are kept. Running a new setup over the old installation has the same result.

Author and copyright holder: © 2026 Marco Aurelio Fattizzo (eVersor-HN).

Official builds exist only on the Releases page of github.com/eVersor-HN/VIDEOPLAYER. Builds from other sources are not covered by the checksums below.

## Verify

```
c8d8a38391e30fcfe3bb25cb8c634e5782925e4010efe4efaa52b2ef113e4de0  VIDEOPLAYER-Setup.exe
20c8a1c45457436c320440586ddb751722dc7b629c307695d4ee9d2e8639cbc1  VIDEOPLAYER.apk
```

```
Windows: Get-FileHash .\VIDEOPLAYER-Setup.exe -Algorithm SHA256
Linux:   sha256sum VIDEOPLAYER.apk
macOS:   shasum -a 256 VIDEOPLAYER.apk
```

The hash must match. Reference: release notes and SHA256SUMS.txt. The repository address is also shown in the app under Settings → APP → About.

## Features

### Motion
- Two interpolation engines, switchable during playback (E): MEMC for any Direct3D 11 GPU, RIFE (neural) for higher quality on complex motion.
- RIFE model built in; RIFE is selected automatically on dedicated GPUs, MEMC on integrated graphics. A manual choice is remembered.
- Additional interpolation models can be added (Interpolation → Open models folder).
- A/B compare (V): draggable split between original and processed picture.
- Shutter angle: motion blur along the measured motion, 180° as film standard.
- Black frame insertion for motion clarity on screens with 100 Hz or more.
- Match Hz: switches the display to a multiple of the video frame rate; the original rate is restored on exit.
- Deinterlacing for TV and DVD material.

### Picture
- HDR10 and HLG tone mapping to SDR; HDR passthrough and dynamic tone mapping selectable.
- Upscaling (L) with sharpening; optional 4K render target (K).
- Automatic aspect ratio for anamorphic video; fit, crop to fill or stretch. Rotation metadata of portrait videos is applied.
- Smart picture: sharpness and colour adjusted from the content.
- Colour controls (C): brightness, contrast, saturation, sharpness, colour temperature, hue, black point, presets.
- Screen looks with adjustable strength, including CRT, aperture grille, LCD/TFT, NTSC, 35 mm film, VHS, black and white TV, plasma, projector, halftone, thermal, night vision, antenna reception. Off by default.
- Curved tube in three variants with tube fill and raster controls. Retro looks also change the sound character.
- Ambient light: the colours of the picture extend into the black area around the video; reach, softness, brightness, saturation, sides and border adjustable.

### Sound
- Track selection, A/V offset, 5.1 and 7.1 speaker mapping, preferred language.
- Loudness levelling, headphone surround, balance, tempo with preserved pitch, amplifier.
- 10-band equalizer (Q) with presets.
- Output device selectable; exclusive mode. Switches to a new default device without restart.
- AC3, E-AC3, DTS and TrueHD (including Atmos) passed through unchanged to an AV receiver.

### Subtitles and accessibility
- External `.srt`, `.ass`, `.ssa`, `.vtt` with full ASS styling, and embedded tracks. Subtitles are drawn on a separate layer and are not interpolated.
- Two subtitle tracks at once. Timing (Ctrl+, / Ctrl+.) and position adjustable during playback.
- Colour vision modes, dialogue boost, mono downmix, flash guard, reduced motion interface, automatic slow playback while subtitles are shown.

### Formats and streaming
- Common codecs (H.264, HEVC, VP8/VP9, AV1, MPEG, VC-1, WMV, ProRes, DNxHD) and containers (MP4, MKV, WebM, AVI, MOV, TS, FLV). GPU decoding with automatic software fallback.
- Audio files (MP3, FLAC, Opus, M4A, WAV, OGG) open in music mode: full-screen visualiser reacting to the track, with shuffle.
- Images: PNG, JPG, WebP, BMP, TIFF.
- Web video URLs: playback while downloading, seeking to any position, reconnect after dropouts, no ads. Recent URLs (H).
- SponsorBlock: skips community-marked sponsor segments in supported streams.
- Stream login: uses the login of a selected browser for members-only videos.

### Operation
- Honeycomb menu (right click or Esc), fully operable by keyboard. Hover help on every tile.
- Quick settings (Tab): interpolation, engine, audio track, subtitles, upscaling, speed, repeat.
- 12 languages: English, German, French, Spanish, Italian, Portuguese, Dutch, Polish, Russian, Turkish, Japanese, Chinese.
- All keyboard shortcuts can be reassigned or disabled. Media keys, Bluetooth remotes and headset buttons supported.
- Interface size follows the Windows display scaling per monitor; manual 100–200 %.
- Picture-in-picture (P), chapters with list and hotkeys, repeat and shuffle (R), history with resume, sleep timer, profiles.
- "Are you still watching?": pauses after a set idle time; can then stay paused, quit, sleep or shut down the PC.
- Export (X): renders the processed picture to a file, single or batch, with subtitles as track or burned in.
- Screenshot (F9) as PNG without interface elements. Stats view (F twice).
- Room lighting follows the picture: WLED, OpenRGB, sACN, Razer Chroma, Philips Hue, Home Assistant (MQTT). Each output and device can be placed around the screen.
- Phone remote via built-in web page in the local network.
- Backup and restore of settings and models as one `.zip`.

### Android

Development of the Android version is paused. Version 1.26.0 is the current Android build; no new Android builds are planned at the moment.

- Motion interpolation, Anime4K upscaling and screen looks on the phone, for local files.
- Fullscreen, gestures, picture-in-picture, background audio with notification controls.
- History with thumbnails and resume, folder queues, export, external subtitle files.
- 12 languages, same as Windows.

## Requirements

- Windows 10 or 11, 64-bit. Direct3D 11 GPU. RIFE: Vulkan-capable GPU and driver.
- Optional, not bundled: `ffmpeg.exe` for export, `yt-dlp` for web video URLs.
- Android 10 or newer, 64-bit ARM (`arm64-v8a`). Vulkan for the processed picture path; without it the app falls back to plain playback.

## Privacy

- Network (Windows): connections on user action: opening a stream URL, fetching its subtitles, Check for updates. If a standalone `yt-dlp` is installed, the player runs its self-update (`yt-dlp -U`, GitHub) at most once per 24 h; `VIDEOPLAYER_NO_YTDLP_UPDATE=1` disables it. Lighting outputs and Home Assistant ask for permission on first network use. A status dot in the menu shows active network use.
- Network (Android): the app does not request `android.permission.INTERNET` and cannot open connections. `ACCESS_NETWORK_STATE` is requested by the playback library and only reports whether a connection exists.
- Storage (Windows): settings, history and crash dumps in `%LOCALAPPDATA%\VIDEOPLAYER`. Opening a stream stores a session cookie in `%LOCALAPPDATA%\VIDEOPLAYER\cookies.txt`; delete the file or set `VIDEOPLAYER_YTDLP_BROWSER=0` to disable it.
- No account, no telemetry, no licence check, no online activation. All functions work offline.

## Limitations

- Windows: 64-bit only. No macOS or Linux build. The setup is not code-signed.
- Android: experimental. Functions are missing, some differ from Windows, and a build can improve one area while regressing another.
- Android: no streaming, no embedded subtitle tracks, no audio track selection.
- Android: 64-bit ARM only, no 32-bit or x86 build.
- RIFE runs in real time only on dedicated GPUs.
- Black frame insertion halves brightness and needs 100 Hz or more.

## Models

- The recommended RIFE model is included. Additional models go into the models folder (Interpolation → Open models folder) and are detected automatically.
- Models carry their own licences, see THIRD_PARTY_NOTICES.md. Use of added models is the user's responsibility, see DISCLAIMER.md.

## License

Proprietary, closed source. Free to use under the terms in LICENSE. Source code is not published.
Third-party components: THIRD_PARTY_NOTICES.md.

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
