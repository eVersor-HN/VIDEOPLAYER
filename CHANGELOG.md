# Changelog

## 1.28.0 — 2026-12-12

### Windows

#### Added
- Quick settings panel in the video bar, also on Tab, for interpolation, engine, audio track, subtitles, upscaling, speed and repeat.
- Tooltips on video bar and title bar buttons with function and assigned key, including custom keys.
- Welcome card on first start and once after the update, listing Tab, Esc, F1 and mouse wheel controls.
- F1 opens the help.
- UI size setting under Settings, APP, 100–200 %.

#### Changed
- Bar, menus and dialogs follow the Windows display scaling of the current monitor, also after moving the window to another monitor.
- On-screen messages, shortcut list and new menu tiles are translated into all 12 languages.
- Quit, About, History, Export, equalizer and read-outs use one box style.

#### Fixed
- Time display no longer shows a position past the duration after a video ends.
- RIFE no longer writes an error to the log at every start.
- Text progress bars show block characters instead of garbled symbols.

## 1.27.0 — 2026-12-12

### Windows

#### Added
- Buttons in the bottom bar for play/pause, sound, time, interpolation indicator, settings and fullscreen.
- Short on-screen confirmation for I, E, L, K, B, S, V, G, frame steps and screenshots.
- Hue control in the colour tuner.
- Setting for arrow-key jump size, 5–30 s, and PageUp/PageDown jump size, 30 s – 5 min.
- Rebinding or disabling of every keyboard shortcut in Help or Settings, APP, Shortcuts; Backspace removes, Del restores the default.
- Quick exit setting that closes without confirmation and animation; Ctrl + Q always quits instantly.
- Screenshot folder setting under Settings, APP, Screenshots, default Pictures folder.
- Menu tiles for the colour tuner and the equalizer.

#### Changed
- Setup installs its own Visual C++ runtime instead of using the system copy.
- RIFE is selected automatically only on dedicated graphics cards.
- RIFE costs no frame rate while interpolation is off.
- Playback switches to software decoding with a notice when hardware decoding keeps failing, for example with some HEVC files.
- After a RIFE crash the next start uses MEMC, shows a notice and allows a retry with E.
- Enter toggles fullscreen, like F11.
- Controls stay visible for 2 s.
- A click between two menu tiles no longer closes the menu.

#### Fixed
- Crash at start with an outdated system Visual C++ runtime.
- Crash when switching to RIFE on RTX and Radeon cards, on RTX also at every start.
- Playback no longer stops silently as if the video had ended when hardware decoding fails.
- Single-frame steps with Shift + ←/→, Shift + , / . and the `< >` key hit exactly the next frame instead of repeating or skipping one.
- Shift + , / . no longer shifts the audio delay.
- Screenshots (F9) have correct colours, also with HDR output.
- Garbled “−0.1 s” label in the subtitle timing options.
- Two error messages referred to menu locations that no longer exist.

## 1.26.0 — 2026-08-26

### Windows

#### Changed
- Product name VIDEOPLAYER; settings, resume points and session are migrated on first start.

### Android

#### Changed
- Product name VIDEOPLAYER; the app installs as an update and keeps library, recents and settings.

## 1.25.1 — 2026-08-25

### Windows

#### Changed
- Installer uses the neutral monochrome palette of the app.

## 1.25.0 — 2026-08-25

### Windows

#### Added
- Monochrome theme, white and cool grey.

#### Changed
- Filter panel, dialogs, sliders, exit screen and history list use one angular style; accent colour is selectable.
- Sliders without current effect are dimmed and stay adjustable: Strength with filter off, Raster outside curved tube looks, Tube fill without curvature.
- Label “Audio trk” reads “Audio track”; on/off switches are translated consistently.
- App icon redrawn in the neutral look.
- Long history titles end in “…” instead of being cut mid-word.

#### Fixed
- Mixed-up translation entries in several languages.
- Amplifier tile shows its strength again.
- Filters panel keeps labels on one line and no longer clips at small window sizes.
- About box shows the running version.

## 1.24.5 — 2026-08-20

### Windows

#### Changed
- Amplifier raises loudness across the whole range without distortion up to the maximum.
- Control renamed to Amplifier; slider position shows the strength instead of a “300 %” input gain value.

### Android

#### Added
- Audio entry in the pop-up menu for files with several audio tracks, including switching between stereo and 5.1.
- Default audio and subtitle language in Settings, matched regardless of the language code in the file.

#### Changed
- Amplifier raises loudness across the whole range without distortion up to the maximum.
- Control renamed to Amplifier; the “300 %” value is removed.

## 1.24.4 — 2026-08-20

### Windows

#### Changed
- Equaliser and Dialogue Boost reduce the level to prevent clipping.
- HDR highlights hold brightness more consistently.
- Audio processing load drops during silent passages.

### Android

#### Changed
- Files without hardware decoding support play through the standard engine instead of failing.
- Playback returns to full quality on its own after a brief slowdown.
- Repeated source frames cost less processing.

## 1.24.3 — 2026-08-19

### Windows

#### Changed
- Raster slider on Curved CRT and Curved Aperture fades stripes, dots and scanlines together from off to full, curvature unchanged.
- Help texts scroll as a ticker; the help window stays compact.
- Test card fills the whole window while nothing plays.

## 1.24.2 — 2026-08-19

### Windows

#### Changed
- Scanlines slider renamed to Raster; it moves Curved CRT and Curved Aperture from phosphor stripes only to full grid with scanlines.

## 1.24.1 — 2026-08-19

### Windows

#### Fixed
- Curved CRT shows the shadow-mask dot pattern and Curved Aperture vertical stripes again.
- Scanlines slider changes both curved looks again.

### Android

#### Changed
- Smaller download size.

## 1.24.0 — 2026-08-19

### Windows

#### Added
- Audio character for old-television, tape, handheld and projector looks: muffled, thinner, mono, fading during storms; modern looks leave sound unchanged.
- Colour-bar test card while no video is open.

#### Changed
- Interpolation produces less colour fringing and smear at edges of moving objects.
- CRT and aperture-grille looks, flat and curved, show phosphor stripes and a soft scan beam; the wire-mesh look is removed.
- Screen curvature is a separate switch and no longer changes with filter strength.

### Android

#### Changed
- Interpolation produces fewer colour artefacts and less smear around moving objects.

## 1.23.0 — 2026-08-15

### Android

#### Added
- Subtitle button in the bar for switching tracks or turning subtitles off.
- Explanation for every setting: full name, effect and recommendation for phones, in 12 languages.

#### Fixed
- Embedded subtitles and subtitle files next to the video appear with VIDEOPLAYER processing on; tracks are listed with their language.
- Extra-volume slider takes effect during playback, not only at start.

## 1.22.0 — 2026-08-15

### Windows

#### Added
- Explanation card for every setting tile: full name, effect and recommendation, in 12 languages.

#### Changed
- Streams start sooner and bridge short network interruptions.
- Menus, subtitles and overlays need less rendering load.
- Frame-generation modes skip work that does not reach the screen.
- BFI needs less graphics load at the same motion clarity.
- Exclusive mode plays to the last sample and releases the audio device immediately after playback.
- Automatic picture tuning reacts at the same pace on every display.

#### Fixed
- Short network dropouts no longer mute a stream permanently.
- Turning exclusive mode off and on again works as expected.
- Screenshots during BFI capture the picture instead of the black frame.
- Help pages stay inside their card.

## 1.21.0 — 2026-08-13

### Windows

#### Added
- Auto tile for the frame-rate limit, following the display refresh rate.
- Bitstream passthrough for AC3, E-AC3, DTS and TrueHD including Atmos to the receiver.
- Audio output device selection and an exclusive mode without the Windows mixer and resampling.
- Deinterlacer that processes only moving areas and runs before frame generation.
- Windows media overlay integration with title, position, play state and play/pause/next from other apps, headsets and Bluetooth remotes.
- Two simultaneous subtitle tracks.
- Hover explanations for 35 more tiles, including Shutter, BFI, HDR out, export and subtitle controls.

#### Changed
- Frame-rate limit reaches 60.0 and 120.0 fps instead of 58 and 113.
- Amplify is also on the Sound page next to Volume.
- “Resumed at” message stays visible and restarts the video when clicked.

#### Fixed
- Frame-rate limit no longer loses the automatic setting after the first close.
- Amplify, Balance and Volume sliders no longer jump to maximum and can be dragged back.

## 1.20.0 — 2026-08-11

### Windows

#### Added
- Version, product and author in the file properties of the player executable.

#### Changed
- Antenna look: noise grain forms horizontal streaks of about 7 × 2 px instead of dots.
- Antenna look: snow is a dense drifting veil that lifts the blacks instead of scattered white dots.
- Antenna look: ghosts appear as decaying trails at edges with fixed delay and varying strength.
- Antenna look: reception varies, clean about 40 % of the time, with rare breakdowns and occasional thunderstorms with impulse noise.
- Antenna look: colour smears 4 times wider than brightness, hard edges ring, the hum bar bends the picture, lightning overloads the picture.
- Failed user actions show a short notice at the top, for example refused links, unreadable subtitle files, missing profiles, failed backups or updates.
- Chapter list scrolls with the current chapter.
- Window stays sharp on a second screen with different scaling.

#### Fixed
- Plasma look no longer dims the whole picture by a third when something bright passes the centre.
- Shutter angle works with RIFE.
- Chapters after the twelfth are reachable and the current-chapter mark is correct.
- Sleep timer, profiles, phone remote and login-cookie setting respond while a video loads.

## 1.19.0 — 2026-08-10

### Windows

#### Added
- Projector look with gate weave, 48 Hz shutter flicker, dark dust, bright emulsion damage, hair in the gate and centre-sharp lens.
- Plasma look with sub-field dither in shadows, brightness limiter for large white areas and cell ribs.
- Halftone look with four screens at 15°, 75°, 0° and 45° printed subtractively.
- Thermal look with soft optics, gain stretch, edge halo and fixed column pattern under noise.
- Night vision look with photon sparkle strongest in dark areas, tube bloom and round eyepiece field.
- Shutter slider in PICTURE that adds motion blur along measured motion, 180° as cinema standard, for playback and export.
- Black frame insertion for 100 Hz displays and faster, at half brightness.

#### Changed
- All menu pages use the same tile size; pages with more than 18 tiles extend sideways.
- Long names end in “…” at the measured tile width; small text on several pages is larger.
- Filter strength starts at 100 % for each newly selected look.
- Curvature switches follow the filter strength slider.

## 1.18.0 — 2026-08-09

### Windows

#### Added
- Export page in the menu for frame rate, 4K, neural upscaler, H.264 or HEVC, 8 or 10 bit and subtitle handling, saved across restarts.

#### Changed
- 10-bit export selects HEVC automatically.
- Menu labels are drawn at the largest size at which all labels of a page fit, in all 12 languages.
- Values are no longer cut after 15 characters.

#### Fixed
- Chapter jump, sleep timer, profiles, the “are you still watching?” prompt and the phone remote work again from the menu.

## 1.17.0 — 2026-08-08

### Android

#### Added
- Video export with interpolated frames, picture correction and upscaling, audio copied unchanged, progress in a notification, under Settings, Export video.
- Subtitle files .srt, .vtt and .ass next to the video, after granting Settings, Share folder.

#### Changed
- 4K and 2.5K at 60 fps play at a steady 60.00 of 60.00 fps; processing runs at screen resolution instead of file resolution.
- Output rate limit below the source frame rate drops frames to save power, without slowing playback.
- Peak output on the test phone rises from 88 to 120 fps.
- No intermediate frames when the requested rate equals the source rate; no upscaling when the source exceeds screen resolution.
- A single long gap in a stream no longer lowers the detected frame rate.

#### Fixed
- Playback through a folder works after granting folder access.

## 1.16.0 — 2026-08-05

### Windows

#### Added
- Black & White TV look with broadcast-weighted brightness, horizontal detail loss, no shadow mask and blooming blue-white phosphor.
- Option AMBIENT, Even reach for the previous glow behaviour.

#### Changed
- Amplify up to 300 % uses a look-ahead limiter: 0.000 % distortion instead of 11.8 % at −6 dBFS and 25.7 % at full scale.
- Amplify passes signals below its threshold unchanged, and a single peak no longer ducks the following passage.
- Ambient glow reaches all edges at the same time, independent of window and video aspect ratio.
- Illegal Stuff easter egg animates at 60 fps independent of the video frame-rate cap.

### Android

#### Added
- Settings button on the start screen.
- Extra volume up to 300 % with a look-ahead limiter, under Settings, Extra volume.
- Playback speed 0.5× to 2× with preserved pitch.
- Frame-rate readout of output against source rate, off by default.
- Black & White TV look.
- Access to the strength, scanlines and tube fill sliders.

#### Changed
- Colour scheme, typeface and 16 accent colours of the desktop player, under Settings, Colour.
- Settings with more than two values open a list; two-value switches toggle with one tap.
- Play/pause button 72 dp wide, neighbouring buttons 56 dp.

#### Fixed
- Video no longer appears squeezed into a band at the top of the screen with VIDEOPLAYER processing on.

#### Removed
- Developer entry points in the release build.

## 1.15.0 — 2026-08-05

### Windows

#### Added
- Aperture Pure look with vertical red, green and blue stripes only.
- Curved Aperture curvature with stripe mask and no horizontal lines, combinable with any look.

#### Fixed
- Phosphor mask structure visible in CRT, Curved CRT, Aperture Grille, LCD/TFT, the console dither, NTSC and Film 35mm.

### Android

#### Added
- First Android release.
- Two playback engines: the system engine and the VIDEOPLAYER engine for interpolation, upscaling and looks, off by default, with automatic fallback per file.
- Motion interpolation up to the display refresh rate.
- Anime4K upscaling, active only when the picture is enlarged.
- 16 screen looks, combinable with flat or curved tube and scanlines.
- Fullscreen to the screen edges and under the notch; controls hide after 3 s and stay while paused.
- Gestures for brightness, volume, scrubbing and 10 s double-tap jumps, switchable off as a group.
- Picture-in-picture.
- Background audio with notification, lock-screen and headset controls; pause when headphones are unplugged.
- History start screen with thumbnail and resume position; moved or deleted files are greyed out.
- Folder queue with repeat off, one or all, shuffle, and skipping of broken files with a stop after 3 failures in a row.
- Sleep timer from 15 to 90 min or end of title.
- Rotation modes: follow phone, follow video, portrait, landscape.
- 15 accent colours and list pickers for settings with more than two values.
- 12 languages, defaulting to the system language.
- No internet permission, no account, no telemetry.

## 1.14.0 — 2026-08-02

### Windows

#### Added
- Tube fill slider in LOOKS: 50 % fills top and bottom without cropping, 100 % fills the corners.
- Antenna look with varying reception, colour loss, ghosting, snow, line tearing, rolling bar, aircraft flutter, interference dashes and lightning.
- Antenna + VHS look with reception damage recorded onto tape.
- “Are you still watching?” prompt after 30–120 min without input, then pause, quit, sleep or shutdown after 5 min, off by default.

#### Changed
- Menus animate at 60 fps regardless of the video frame-rate cap.
- Frame cap page uses full-size tiles.

#### Fixed
- Opening a slider tile no longer changes its value.

#### Removed
- Frame cap options 200 and 280.

## 1.13.2 — 2026-07-28

### Windows

#### Changed
- Surround widens treble and narrows bass; centred sound passes unchanged.
- Loudness affects only peaks above the ceiling, with 16 times less distortion on typical music.
- Automatic level changes smoothly and behaves the same on every sound card.

#### Fixed
- Surround no longer adds an echo of the opposite channel.
- Automatic level no longer adds crackle.

## 1.13.1 — 2026-07-26

### Windows

#### Changed
- Curved tube outline is a smooth, feathered line.
- Scanlines slider dims only the horizontal lines and keeps the colour mask.
- Network indicator sits below the title bar and turns green during network streams.

#### Fixed
- Network indicator no longer covers the close button.

## 1.13.0 — 2026-07-26

### Windows

#### Added
- Light layout in LIGHTS for placing WLED, OpenRGB, sACN, Chroma, Hue and Home outputs around the screen, each glowing the colour of its side.
- Individual placement of every OpenRGB and Chroma device, including devices connected later.
- Profiles in APP for saving and loading the whole setup, without machine-specific pairings.
- Media key and remote support for play/pause, next, previous, volume and mute.
- Keys 0–9 jump to 0–90 %, Shift+←/→ steps one frame, Shift+N opens the previous video.
- Phone web remote in OUTPUT, Remote.
- SponsorBlock toggle in stream settings with a note on skipped time.
- Automatic rotation of portrait and rotated videos.
- Chapter list in MEDIA, Chapters.
- Sleep timer in APP, 30/60/90/120 min.
- Stats card on pressing F twice: resolution, decode path, video and render rates, audio format, glitch counter, A/V offset.
- Network permission prompt for lighting outputs and Home Assistant, and a network activity indicator in the menu.
- Crash dump file in the local app data folder after a crash.
- Stream login picker in the menu.

#### Changed
- Auto-resume shows a notice; 0 restarts from the beginning.
- Damaged packets are skipped and playback continues.
- Sound follows a change of the Windows default output device immediately.
- Screenshots (F9) are PNG files of the picture with filters, without seek bar and menus.
- Every tile has a hover explanation; tiles have the same size on every page; keyboard help lists all shortcuts and is translated.

#### Fixed
- RGB keyboards stayed dark in OpenRGB.
- Distortion of loud, wide music with Surround on.
- Permanent silence with some sound drivers.
- Settings lines longer than 160 characters were corrupted.
- Chapter titles and stream quality survive reloads.

## 1.12.0 — 2026-07-24

### Windows

#### Added
- Chroma toggle in LIGHTS for Razer devices via Razer Synapse.
- Hue toggle for Philips Hue lights with automatic bridge discovery and one-time pairing.
- Home toggle for MQTT with Home Assistant discovery as light “VIDEOPLAYER Ambient” and control buttons for play/pause, next, previous, mute and fullscreen.

#### Changed
- RIFE playback no longer blocks the menu and seeking on slower GPUs.

#### Fixed
- FPS readout no longer jumps between 150 and 800 with a frame-rate cap, also on G-Sync and FreeSync displays.

## 1.11.1 — 2026-07-24

### Windows

#### Added
- Chapter marks on the seek bar and Ctrl + ←/→ for previous and next chapter, with chapter title on screen.
- Match Hz toggle in Output that sets the display to a multiple of the video frame rate and restores it afterwards, off by default.
- Title bar shows the file or stream name.
- Click on the time toggles between elapsed and remaining time, saved.

#### Changed
- Libraries load only from trusted locations.

#### Fixed
- Window no longer freezes when quitting during loading.
- Menu category headers are translated.

## 1.11.0 — 2026-07-23

### Windows

#### Added
- Hover help cards for menu tiles, translated.
- HDR passthrough and dynamic tone mapping toggles in the menu.
- AI upscaling for live-action video in export.

#### Changed
- Seek preview stays visible during the whole drag and is larger.
- BACK tile arrow no longer moves.

#### Fixed
- Frame-rate cap is enforced on G-Sync and FreeSync displays.

## 1.10.2

### Windows

#### Changed
- VHS PAL dropouts are hairline flickers instead of thick white bars.

## 1.10.1

### Windows

#### Added
- Aspect ratio control in the honeycomb menu under Picture.

#### Changed
- Tile text scales with the tile size.

## 1.10.0

### Windows

#### Added
- Language picker with 12 languages: English, German, French, Spanish, Italian, Portuguese, Dutch, Polish, Russian, Turkish, Japanese, Chinese.
- Image viewer for PNG, JPG, WebP, BMP and TIFF with zoom and aspect controls.
- Aspect ratio option: fit, crop to fill, stretch.

#### Fixed
- Videos with non-square pixels display at their correct aspect ratio.

## 1.9.5

### Windows

#### Changed
- Retro look names describe each look.

## 1.9.4

### Windows

#### Added
- Border slider for a soft, borderless ambient light edge with rounded corners.

## 1.9.3

### Windows

#### Added
- Adjustable scanline strength for Curved CRT.

## 1.9.0

### Windows

#### Added
- Tape dropouts in the VHS look.

#### Changed
- Ambient light glow is smoother, with clearer labels.

#### Fixed
- Subtitles stay inside the picture with curved screens, retro filters and a shrunk image.

## 1.8.x

### Windows

#### Added
- In-place update with one click and authenticity check before installation.
- Range-based seeking in long streams.
- Kaleidoscope look.
- Ambient light suite with side selection, blur, spread, brightness and colour, combinable with every filter and the curved screen.

#### Changed
- Large sliders and a regrouped menu.

## 1.7.0

### Windows

#### Added
- Accessibility suite: colour-blind correction, dialogue boost, mono downmix, flash guard, low-motion UI and slow playback while subtitles are shown.
- Recently played history.
- Adjustable subtitle position.

#### Changed
- Always-on-top is more reliable.
- Hardware decoding supports more formats.

## 1.6.x

### Windows

#### Added
- Ten screen looks, including CRT, aperture grille, LCD, VHS, NTSC, 35mm film, digital glitch, old handheld and e-paper, plus an anime mode.
- HDR tone mapping for HDR10 and HLG sources on SDR displays.
- Automatic upscaling method selection by GPU and content, with an anime line-art mode.
- Built-in RIFE model for offline interpolation.
- Backup and restore of all settings in one file.
- Manual update check.

#### Changed
- Glass-style menu with an embedded typeface.

## 1.5.x

### Windows

#### Added
- Subtitle loading, automatic download for online sources, styling and export as track or burned in.
- Before/after wipe comparison.
- Export of interpolated and upscaled video, single or batch, with optional neural upscaling.

#### Changed
- More robust playback of online sources and long videos.

#### Fixed
- Player can always be closed.

## 1.2 – 1.5

### Windows

#### Added
- Playback of many file formats and online sources.
- Playback during download.
- Repeat modes and fade-out of the controls.

#### Changed
- Single-window interface.

## 1.0 – 1.1

### Windows

#### Added
- Real-time frame interpolation with GPU-accelerated playback.
- Picture controls for brightness, contrast, saturation, sharpness and warmth.
- Volume and audio options, fullscreen and picture-in-picture.
