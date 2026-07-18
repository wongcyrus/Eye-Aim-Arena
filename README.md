# 👁️ Eye Aim Arena

A fully client-side, real-time shooting game controlled entirely by **eye gaze** or neck movement. Designed specifically as an engaging, accessible tool to help children with physical or motor impairments (such as Cerebral Palsy or spasticity) practice gaze control, focus, and visual-motor coordination.

## ▶ Play the game now
https://wongcyrus.github.io/Eye-Aim-Arena/

```mermaid
graph TD
    S[Settings and LocalStorage] --> T[Tracking Pipeline Config]
    T --> W[Webcam Frame]
    W --> M[MediaPipe or WebGazer]
    M --> C[Calibration Transform]
    C --> E[EMA Smoothing Sensitivity Invert]
    E --> G[Game Loop]
    G --> H[Hit Miss Dwell Timer Events]
    H --> Q[Aria Event Queue]
    Q --> L[LiteRT LM Conversation]
    L --> U[Aria Subtitle Panel]
    L --> V[Speech Synthesis TTS]
    G --> X[HUD Targets Particles]
    S --> P[Theme Audio Accessibility Runtime]
    P --> G
    L --> K[Model Cache in Cache Storage]
    S --> I[Assets in IndexedDB Images Music]
    I --> G
```

### 🧠 System flow (plain explanation)
1. **Settings drive runtime**: Tracking mode, smoothing, assist, Aria controls, theme, and audio are loaded from `localStorage`.
2. **Tracking pipeline**: Webcam input goes through MediaPipe/WebGazer, then calibration transform, then smoothing/inversion/amplification to produce stable screen gaze coordinates.
3. **Game loop**: Gaze updates targets, shooting logic (blink/auto/dwell), scoring, timers, and session metrics every frame.
4. **Event-driven Aria**: The game emits structured events (start, streaks, jitter, milestones, time warnings) into a priority queue.
5. **LLM response path**: Queue events are converted into prompts for LiteRT-LM; output is shown in subtitle UI and spoken through browser TTS.
6. **Persistence layers**: LiteRT models are cached in Cache Storage; custom images/music are stored in IndexedDB; settings/calibration are persisted in localStorage.

---

## 🎮 How to Play

1. **Open the Game**: Open `index.html` in a modern, secure browser.
    > [!IMPORTANT]
    > **Secure Context Required**: MediaPipe and WebGazer require webcam access, which modern browsers restrict to `https://` or `localhost`. Use the included HTTPS serve script for local deployment.
2. **Allow Camera Access**: Allow camera permissions when prompted.
3. **Calibrate Gaze**: Click **Recalibrate eye tracking** and follow the central and surrounding yellow stars with your eyes until they turn blue.
4. **Play**: Choose a game mode and aim by looking at the targets!

---

## ✨ Pediatric & Rehabilitation Features

This game contains several specialized enhancements designed to make it highly engaging and accessible for children with spastic neck/eye movements or motor limitations:

### 🧩 Child-Friendly Visual Themes
Engage children and encourage visual tracking with three custom-styled themes:
- **Pastel Bubbles**: Relaxing, soft pastel circles that expand and contract.
- **Friendly Animals**: Target sprites rendered as cute animal emojis (`🐶`, `🐱`, `🐻`, `🐸`, `🐼`).
- **Glowing Stars**: Glowing, high-contrast stars (`⭐`, `🌟`, `✨`) perfect for low-vision users.

### 🎯 Custom Interaction Triggers
Traditional inputs like mouse clicks or keyboard clicks are often impossible for children with motor limitations. The game supports:
- **Auto-Shoot (Dwell Trigger)**: Simply gaze at a target for a short duration (dwell modes: `Short (0.5s)`, `Medium (0.8s)`, `Long (1.2s)`) to shoot automatically. **No blink or keypress required!**
- **Blink-to-Shoot**: Built-in Eye Aspect Ratio (EAR) solver detects intentional eye blinks.
- **Physical Fallback**: Pressing the `Spacebar` or clicking the screen still serves as a tactile fallback.

### 🗣️ Female-First Multi-Language Speech Assistant
VERBAL praise and vocal feedback are critical for motivating children during therapy sessions.
- **Supported Languages**: English, Cantonese (廣東話) (Default), and Mandarin (普通話).
- **Asynchronous Preloading**: Automatic background initialization solves cold-boot voice delays in modern browsers.
- **Premium Voice Scoring**: Uses a smart heuristics algorithm that scores all system voices to select the highest-quality, friendliest **female neural voice** available on the current platform:
  - **macOS / iOS**: Prioritizes `Sin-ji` (Siri Cantonese Female) and `Mei-Jia`.
  - **Windows / Edge**: Prioritizes `Microsoft Hiuting Online (Natural)` and `Microsoft Tracy Online (Natural)`.
  - **Chrome / Android**: Prioritizes `Google 粵語` (Google Cantonese Female).
  - Explicitly penalizes robotic male fallback voices to guarantee a warm, comforting pediatric experience.
### 🤖 Aria: AI Adaptive Therapist & Personal Gaze Copilot
The game features **Aria**, an integrated AI co-pilot designed to act as an adaptive virtual therapist. Aria monitors real-time gaze metrics (e.g., spastic jitter, rolling targets hit/miss ratios) and actively assists the child during gameplay:

- **Dynamic Difficulty Adjustment (DDA)**: 
  - If a child misses 2 targets in a row, Aria automatically enlarges all targets to **1.6x** size to reduce frustration.
  - If a child sustains 6 consecutive hits, Aria returns targets to standard size (**1.0x**) to encourage motor skill progression.
- **Automated Tremor Filter**: If the child's gaze presents high jitter for 4 consecutive seconds, Aria automatically activates the **Heavy Gaze Smoothing** filter, smoothing out neck and eye spasms so they can aim comfortably.
- **Personalized Dialogue via LiteRT-LM (Local Browser Runtime)**:
  - Aria uses **LiteRT-LM** in-browser inference to generate custom, real-time encouragement during therapy milestones.
  - **100% Privacy Compliant**: Inference runs locally in-browser, so gaze metrics, camera frames, and therapist dialogue prompts never leave the local machine.
- **Therapist Persona System Prompt**:
  - Therapists or parents can customize Aria's virtual therapist persona in the Settings dashboard (e.g., *"Speak to Timmy in a cheerful voice. Mention dinosaurs, and encourage him on his therapy goals."*).
  - LiteRT-LM combines this persona with real-time gameplay scenarios (e.g., target enlargement, tremor filter engagement) to generate completely unique, encouraging spoken words.
- **Colloquial Multi-Language Generation**: Synthesizes natural, friendly, colloquial sentences tailored specifically to the user's selected language: **Cantonese (廣東話)**, **Mandarin (普通話)**, or **English**.
- **Explicit Opt-In for Performance Safety**: Aria AI is **OFF by default** and must be enabled manually in Settings because not all devices (especially mobile) have enough compute for local LLM inference.
- **LiteRT-LM Inference Controls in Settings**: Model Selection (Gemma 4 E2B / E4B from Hugging Face / litert-community), **Download Selected Model** button, Total Cached size + Clear All, Context Length, Max Gen, Sampler (Greedy / Top-K / Top-P), Temp, Top-P, Top-K, and Thinking toggle.
- **Event-Driven Aria Dialogue**: Aria no longer depends on user chat input; it speaks from structured gameplay events (session start, streaks, milestones, jitter alerts, and time-remaining events) to keep coaching continuous.

#### 🔧 How to Enable Aria LiteRT-LM
To unlock Aria's real-time localized dialogue generation:
1. Use a browser/device with **WebGPU** support and secure context (`https://` or `localhost`).
2. Open **⚙️ Settings** and enable **AI Adaptive Therapist & Gaze Copilot (Aria, LiteRT-LM)**.
3. Keep Aria disabled on weak/mobile devices if capability check warns about performance.
4. Start a session; the status badge shows LiteRT-LM readiness and initialization errors.

### 🛡️ Motor Control Accessibility Settings
- **Safe Area Margin**: Shrinks the target spawning boundary (up to 38% inset). Useful for children who cannot comfortably scan the extreme outer corners of the screen.
- **Gaze Smoothing (Normal / High / Heavy)**: Filters out rapid spastic eye or neck micro-movements using a customizable Exponential Moving Average (EMA).
- **Target Scale (1.0x to 2.5x)**: Magnifies targets and their hitboxes to make them easier to aim at. Large targets automatically clamp spawn positions so they remain fully visible on screen.
- **Aim Assist**: Magnetic pull-to-target assist helps stabilize gaze.

---

## 🆕 New Personalization & Accessibility Features

### 📋 Pre-Calibration Setup Guidance
Before each calibration session begins, an optional setup checklist modal appears with clear physical alignment instructions:
- **Eye level**: Keep eyes approximately horizontal with the camera lens.
- **Distance**: Sit 40–70 cm (16–28 in) from the camera for best tracking accuracy.
- **Face centering**: Keep face centered in the camera frame.
- **Lighting**: Use even, front-facing light; avoid strong backlights.
- **Head stability**: Keep head as still as possible during calibration.

Toggle this modal on/off in **Settings → Calibration Guidance**.

---

### ⏱ Configurable Gaze Dwell Time
Shooting Mode now includes a **Custom Dwell Trigger** option:
- Select **Dwell Trigger (Custom Duration)** in the Shooting Mode setting.
- A slider appears allowing values from **1.0 s to 4.0 s** in 0.25 s increments.
- 1.5 s suits standard users; 3.0 s is recommended for users who need more deliberate focus control.
- The custom value persists across page reloads.

Preset modes remain available: 0.5 s (Easy), 1.0 s (Recommended), 1.5 s (Steady Focus).

---

### ⏳ Configurable Round Timer & Grace Period

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| **Time Attack Duration** | 30–300 s | 60 s | How long a Time Attack round lasts. |
| **Grace Period** | 0–15 s | 5 s | Window at game start during which no lives are lost. |

Adjust both sliders in **Settings → Game Duration**. The HUD timer shows a `⏳ Grace: Ns` countdown during the grace window.

---

### 🖼 Custom Target Images
Replace the default bubbles with your own photos:
1. Open **Settings → Custom Target Images**.
2. Click **Upload Images** and select PNG, JPG, or WebP files (max 2 MB each, max 10 images).
3. Thumbnails appear in the settings panel. Click the **✕** button to remove any image.
4. Enable **Use custom images as targets** to switch from default bubbles.
5. Images are stored in the browser's **IndexedDB** and persist across reloads.
6. Falls back to default bubble targets if no images have been uploaded.

**Supported formats:** PNG, JPEG, WebP.

---

### 🎵 Custom Background Music
Upload your own MP3 as background music:
1. Open **Settings → Background Music**.
2. Click **Upload Music** and select an MP3 file (max 20 MB).
3. Adjust **Volume** (0–100 %), toggle **Mute**, and toggle **Loop**.
4. Music starts automatically when a game mode is launched (respecting browser autoplay policy — music begins on user interaction).
5. Music pauses when the game is paused and resumes when resumed.
6. The audio file is stored in **IndexedDB** for persistence. Remove it with the **🗑 Remove Music** button.
7. Volume, mute, and loop preferences are saved to `localStorage`.

---

## 🕹️ Game Modes

| Mode | Target Limit / Timer | Mechanics & Intent |
|------|-------------|--------------------|
| **Zen Practice** | Unlimited | **No timer, no lives, no stress.** Designed for pure neck and eye exercise. Celebrates milestones every 5 hits. |
| **Time Attack** | Configurable (default 60 s) | Hit as many targets as possible before time runs out. Duration adjustable in Settings. |
| **Survival** | 5 Lives | Fast-paced. Targets move quicker and escape; lose a life if a target escapes (grace period available). |
| **Precision** | 20 Rounds | Targets shrink; scores are heavily weighted by gaze centering and accuracy. |

---

## 🛠️ Advanced Settings Dashboard

Access the **⚙️ Settings** panel on the main menu to customize the tracking and accessibility profile:

### Core Tracking
- **Tracking Mode** (`trackingModeSelect`):  
  `MediaPipe` (iris/head hybrid) or `WebGazer` (screen gaze prediction).
- **Webcam** (`cameraSelect`):  
  Select the active camera device.
- **MediaPipe Confidence Thresholds** (`mpDetectConfSlider`, `mpPresenceConfSlider`, `mpTrackingConfSlider`):  
  Tune detection/presence/tracking confidence (0.10–0.95) to reduce face-loss when looking toward lower screen regions.
- **Aim Assist** (`aimAssistSelect`):  
  Hitbox expansion level: `high`, `normal`, or `off`.

### Shooting / Trigger
- **Shooting Mode** (`triggerModeSelect`):  
  `blink`, `auto`, `dwell_short`, `dwell_medium`, `dwell_long`, or `dwell_custom`.
- **Custom Dwell Time** (`gazeDwellSlider`, shown only when `dwell_custom`):  
  1000–4000 ms in 250 ms steps.

### Rehabilitation & Accessibility
- **Calibration Quality** (`calibrationPointsSelect`):  
  Fixed 9-point calibration for full-screen accuracy.
- **Eye-Tracking Smoothing** (`gazeSmoothingSelect`):  
  `normal`, `high`, `heavy` tremor filtering.
- **Movement Sensitivity** (`gazeSensitivitySelect`):  
  Range amplification multiplier (1.0x–2.2x).
- **Comfortable Spawn Area** (`safeAreaMarginSelect`):  
  Limits how close targets can spawn to screen edges.
- **Target Size** (`targetScaleSelect`):  
  1.0x / 1.5x / 2.0x / 2.5x.
- **Target Visual Theme** (`targetThemeSelect`):  
  `bubbles`, `emojis`, `stars`.
- **Visual Contrast Theme** (`gameThemeSelect`):  
  Default / high-contrast black-white / high-contrast blue-green.
- **Background Transition Speed** (`themeTransitionMsSlider`):  
  80–420 ms. Controls how quickly theme background/filter transitions animate.
- **Item Color Transition Speed** (`itemTransitionMsSlider`):  
  0–400 ms. Controls smoothing speed for UI item color transitions (buttons, panels, HUD accents).
- **Invert left-right** (`invertXCheckbox`) and **Invert up-down** (`invertYCheckbox`):  
  Flips axis mapping for calibration/tracking alignment.

### Voice & Aria
- **Voice Guide & Milestones** (`voiceGuidanceCheckbox`):  
  Enables spoken guidance via browser TTS.
- **AI Adaptive Therapist (Aria)** (`aiCoachCheckbox`):  
  Enables LiteRT-LM event-driven coaching (off by default).
- **Aria Personalization Prompt** (`aiSystemPrompt`):  
  Custom therapist persona/system prompt.
  - Include the child/player name and preferred tone directly, for example:
    - `You are Aria. Speak to Timmy by name. Use a warm, playful, encouraging tone. Keep each response under 15 words.`
    - `You are Aria. Speak to Mei by name. Use a calm, gentle rehab-coach tone. Be concise and supportive.`
  - Tuning tips:
    - Add **name usage**: “Call the player Alex.”
    - Add **tone style**: “cheerful”, “calm”, “energetic”, or “gentle”.
    - Add **response constraints**: short sentences, no markdown, no prefixes.
- **Model Selection** (`aiModelSelect`):  
  Choose LiteRT-LM model (Gemma 4 E2B / E4B from Hugging Face / litert-community).
- **Download Selected Model** (`aiDownloadModelBtn`):  
  Pre-download selected model into browser cache.
- **Total Cached / Clear All** (`aiTotalCached`, `aiClearCacheBtn`):  
  View cached model size and clear all cached models.
- **Context Length** (`aiContextLengthInput`):  
  LLM context token budget.
- **Max Gen** (`aiMaxGenInput`):  
  Max generated tokens per Aria response.
- **Sampler** (`aiSamplerSelect`), **Temp** (`aiTempInput`), **Top-P** (`aiTopPInput`), **Top-K** (`aiTopKInput`):  
  Decoding configuration for response style/variance.
- **Thinking** (`aiThinkingCheckbox`):  
  Toggles thinking metadata behavior (default off).
- **Aria Status** (`promptApiStatus`):  
  Capability, download, init, and runtime status/error line.
- **Speech Language** (`voiceLanguageSelect`):  
  Shared language used by both TTS and Aria output (`en`, `zh-HK`, `zh-CN`).

### Game Duration
- **Time Attack Duration** (`roundDurationSlider`):  
  30–300 seconds.
- **Grace Period** (`gracePeriodSlider`):  
  0–15 seconds without penalties at round start.

### Custom Targets
- **Upload Images** (`targetImageUpload`):  
  PNG/JPG/WebP, max 2 MB each, up to 10 files.
- **Preview/Error UI** (`targetImagePreviews`, `targetImageError`):  
  Shows uploaded images and validation failures.
- **Use custom images as targets** (`useCustomTargetsCheckbox`):  
  Switches gameplay targets to uploaded assets.

### Background Music
- **Upload Music** (`bgMusicUpload`):  
  MP3, max 20 MB.
- **Track/Errors** (`bgMusicInfo`, `bgMusicError`):  
  Shows loaded file status and validation errors.
- **Volume** (`bgMusicVolumeSlider`), **Mute** (`bgMusicMuteCheckbox`), **Loop** (`bgMusicLoopCheckbox`):  
  Real-time playback controls.
- **Remove Music** (`removeBgMusicBtn`):  
  Deletes custom track from runtime + IndexedDB.

### Calibration Guidance
- **Show setup checklist before calibration** (`showCalibrationGuideCheckbox`):  
  Toggles the pre-calibration instruction modal.

### Global Actions
- **Reset All Settings to Defaults** (`resetSettingsBtn`):  
  Restores defaults, reapplies runtime settings, and resets active Aria session.  
  Custom uploaded images/music are preserved.
- **Save / Cancel** (`settingsSaveBtn`, `settingsCancelBtn`):  
  Save commits changes; Cancel restores pre-open settings snapshot.
- **Live Preview Panel** (`settingsCameraOverlay`, `settingsEyeStatus`):  
  Real-time camera + eye position preview while editing settings.

---

## 💾 Persistent Storage & Calibration Badge

To eliminate the frustration of recalibrating the tracker every time the page is refreshed:
1. **Auto-Save**: The 9-point affine-transform matrix is automatically merged and written to `localStorage` upon calibration completion.
2. **Visual Calibration Status**: A live status badge (`Calibrated ✅` or `Not Calibrated ❌`) appears on the main menu right beside the calibration button to instantly reassure therapists and parents that calibration has loaded successfully.

---

## 📁 Project Structure

```
Eye-Aim-Arena/
│
├── index.html            # Main markup & premium sci-fi HUD layout
├── serve_https.py        # Custom Python server to serve locally over HTTPS (with SSL certificates)
├── cert.pem / key.pem    # Auto-generated SSL certificates for local testing
│
├── css/
│   └── style.css         # Styling, layout, neon colors, and settings dashboard
│
└── js/
    ├── webgazer.js       # Fallback browser gaze tracker
    ├── eyetracker.js     # MediaPipe FaceMesh parser, EAR blink detection
    ├── calibration.js    # Affine transform mathematics & merge-read-write persistence
    └── game.js           # Core game engine, TTS selection, and UX controller
```

---

## 🚀 Local Setup & Secure Hosting

Because webcam access requires a **Secure Context (HTTPS)**:

1. **Serve locally over HTTPS**:
   An offline-friendly Python HTTPS server script is bundled with the project. Run it to preview locally:
   ```bash
   python3 serve_https.py
   ```
2. **Access the game**:
   Open a browser and navigate to:
   ```
   https://localhost:8000
   ```
   *(Accept the self-signed certificate warning in your browser to proceed).*

---

> Designed with care to support inclusive, engaging, and effective pediatric oculomotor rehabilitation. 👁️✨
