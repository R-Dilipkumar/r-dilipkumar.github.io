# Dilipkumar Ravichandran | Portfolio

> AI & Software Developer · LLM & Agent Workflows · Enterprise Automation · On-Device AI · Mechatronics

Source of my portfolio website: **https://r-dilipkumar.github.io/**

📄 **[Download my resume (PDF)](https://r-dilipkumar.github.io/media/Dilipkumar_Ravichandran_Resume.pdf)**

---

## About Me

I build what I need, and I read up before I write code: LLM and agent workflows, enterprise automation, and apps for phone, web and Windows. Net One Tap started as a write-up on how Android controls the mobile radio; LiveSub came from wanting subtitles for films in any language, kept fully offline. My degree is mechatronics (B.E., 8.29 CGPA); Android, on-device AI and LLM tooling I taught myself from documentation, open-source code and research papers.

---

## Released Apps

| App | What it does | Links |
|---|---|---|
| **Rodeai** | An AI agent that runs offline on the phone and makes its own tools: a local model, NVIDIA Nemotron 3.5 Bolt E4B (llama.cpp over JNI), starts with ten building blocks, and when you ask for something new it finds the app, reads what it accepts, tries the steps and saves the ones that worked as a tool for next time. Asks before risky actions, and recalls earlier chats from plain Markdown files. | [GitHub](https://github.com/R-Dilipkumar/rodeai) · [Case study](https://r-dilipkumar.github.io/rodeai.html) · [Download APK](https://github.com/R-Dilipkumar/rodeai/releases/latest) |
| **LiveSub** | Private, offline live subtitles and translation over any Android app. Hears 56 languages and writes subtitles in 59. Speech recognition (Sherpa-ONNX) and translation (Google ML Kit) run fully on the phone. | [GitHub](https://github.com/R-Dilipkumar/LiveSub-Offline-Translator) · [Download APK](https://github.com/R-Dilipkumar/LiveSub-Offline-Translator/releases/latest) |
| **Offline Reel Captions** | Offline auto subtitles for Tamil, Tanglish, Telugu, Kannada, Malayalam, Hindi and English videos. Captions in the original script, in English letters by sound, or translated (Whisper + IndicTrans2), then exported as MP4 or `.srt`. | [GitHub](https://github.com/R-Dilipkumar/offline-reel-captions) · [Download APK](https://github.com/R-Dilipkumar/offline-reel-captions/releases/latest) |
| **Artisan NPR Studio** | Offline photo editor: 1,011 one-tap looks (film stocks, instant prints, 2000s digicams, movie grades), Auto fix, pro editing tools and 134 art filters such as pencil sketch, oil paint and halftone. OpenGL ES shaders, no AI and no internet. | [GitHub](https://github.com/R-Dilipkumar/photo-art-filters-android) · [Download APK](https://github.com/R-Dilipkumar/photo-art-filters-android/releases/latest) |
| **Live Wallpaper Maker** | Design your own live wallpaper: layer videos, GIFs, photos, gradients, particles and a live clock, add tilt and swipe parallax, looks and keyframes, and switch scenes with 3D transitions. One-tap 3D photos (ML Kit subject cut-out), tap ripples, lock-screen scenes, and export as video or GIF. 1.2 adds a photo editor that splits a photo into 3D layers; 1.3 brings still photos to life, adds tilt-to-switch scenes, reactions and a battery mode. Videos are baked into seamless loops with MediaCodec and OpenGL ES; the wallpaper uses no CPU when hidden. | [GitHub](https://github.com/R-Dilipkumar/live-wallpaper-maker-android) · [Download APK](https://github.com/R-Dilipkumar/live-wallpaper-maker-android/releases/latest) |
| **Net One Tap** | Shows a silent per-SIM notification when the phone is really on 5G Unlimited (NR connected on the high band, the same values as the hidden `*#*#4636#*#*` screen), and fixes stuck mobile data in one tap by restarting only the mobile radio, with no airplane mode. | [GitHub](https://github.com/R-Dilipkumar/one-tap-network-reset) · [Research page](https://r-dilipkumar.github.io/one-tap-network-reset/) · [Download APK](https://github.com/R-Dilipkumar/one-tap-network-reset/releases/latest) |
| **App Control** | Shows which app is using the phone's RAM (each app's real RAM, without what's in swap), closes paused apps from a button or a Quick Settings tile, keeps self-restarting apps like Instagram closed until you open them, and frees RAM while a picked game is on screen. Uses Shizuku, no root. | [GitHub](https://github.com/R-Dilipkumar/shizuku-app-control) · [Download APK](https://github.com/R-Dilipkumar/shizuku-app-control/releases/latest) |

All seven are open source (MIT). Rodeai needs Android 12+, the others Android 10+. Net One Tap started as a [research write-up](https://r-dilipkumar.github.io/one-tap-network-reset/) on how Android controls the mobile radio, and the app came after the answers.

## Web App

| App | What it does | Links |
|---|---|---|
| **ASIAN MOBA 5v5 Tournament** | Sign-ups, team forming and brackets for a Mobile Legends (MLBB) 5v5 tournament, in one phone-friendly web app. Players upload stats screenshots that Gemini 3 Flash (Vertex AI) reads and checks, pay by UPI, form teams with a 6-digit code, check in for matches and report results with screenshots. Admins run payments, reviews, refunds, seeded brackets (shown as a tree), disputes, match-day alerts and emergency substitutes. Built with React, TypeScript and Firebase (Auth, Firestore, Storage, Cloud Functions). | [Open app](https://sea-moba-tournament.web.app) |

## AI Agent Setup and Skills

| Tool | What it does | Links |
|---|---|---|
| **Preflight Agent Skill** | Makes AI coding agents (Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor) research before they build: official docs, deprecation, device support and licence. After every bug it saves one short "before doing X, check Y" lesson for the next project, and keeps a `session.md` per project. Plain Markdown in the open Agent Skills (SKILL.md) format. | [GitHub](https://github.com/R-Dilipkumar/preflight-agent-skill) · [Download skill](https://github.com/R-Dilipkumar/preflight-agent-skill/releases/latest/download/preflight.skill) |
| **Agent House Rules** | A lean, portable rules setup for AI coding agents: one short global rules file, one workspace manual, skills that load only when needed, and a session.md handoff in every project, with size caps. Moving my own rules to it cut what loads at the start of a chat from 23.5 KB to 14.8 KB. Markdown, plus one optional hook that logs web research. | [GitHub](https://github.com/R-Dilipkumar/agent-house-rules) |
| **Code Unslop** | An agent skill that cleans up a codebase without changing what it does: it writes down what the app does, runs the stack's own scanners first, then removes dead code and merges real copies in small commits, with a before and after report. Markdown only. | [GitHub](https://github.com/R-Dilipkumar/code-unslop) |
| **Insta Search** | Lets Claude read Instagram reels: the caption, the speech as timed text (faster-whisper, on your PC) and only the frames that matter, then write checked research notes with a build prompt per idea. A local MCP server (Python, yt-dlp, ffmpeg) plus a Claude skill. Reels are read logged out. The turning letters of the name at the top of the site came from its notes. | [GitHub](https://github.com/R-Dilipkumar/insta-search) · [Research page](https://r-dilipkumar.github.io/insta-search/research.html) · [Release](https://github.com/R-Dilipkumar/insta-search/releases/latest) |

---

## Chrome Extension

| Extension | What it does | Links |
|---|---|---|
| **Job Form Autofill** | Fill in a job application once, and the next ones fill themselves from answers saved only on your computer. It reads each field's label, fills text boxes, dropdowns (including Greenhouse and Workday-style ones), radio buttons and place boxes, lists new questions in the popup to answer once, and saves your answers when you press Submit or Next. Never submits, never fills passwords, ID numbers or consent boxes. No AI, no server. Tested on 10 live forms (Greenhouse, Lever, Ashby, Workable, Teamtailor). Plain JavaScript, Manifest V3. | [GitHub](https://github.com/R-Dilipkumar/job-form-autofill) · [Download](https://github.com/R-Dilipkumar/job-form-autofill/releases/latest) · [Privacy](https://r-dilipkumar.github.io/job-form-autofill/privacy.html) |

---

## Windows Apps

| App | What it does | Links |
|---|---|---|
| **Mouse Config** | Set up any mouse on Windows, then close the app. It finds the mouse, names its maker from the USB ID, tests every button and measures the report rate, and changes Windows' pointer and scroll settings. For mice with a plugin (first: Sunplus `1BCF:08A0`, sold as Redgear) it saves buttons (any click, media key or shortcut), DPI and lighting inside the mouse, with a backup and a read-back check. Built with C#, .NET 10 and WPF, using Windows Raw Input and USB HID feature reports. | [GitHub](https://github.com/R-Dilipkumar/universal-mouse-config) · [Research page](https://r-dilipkumar.github.io/universal-mouse-config/research.html) · [Download .exe](https://github.com/R-Dilipkumar/universal-mouse-config/releases/latest) |
| **DriveMate** | A learning project from my automation years. Sets up simulated factory devices (a servo drive and an I/O module) over real Modbus TCP: every write is checked and read back, with a live graph, saved setups and a fault log. Device types are plugins. An offline helper answers from the PDF manual with its page, using Phi-4-mini on the PC, and refuses what the manual doesn't cover. No real hardware. Built with C#, .NET 10 and WPF. | [GitHub](https://github.com/R-Dilipkumar/drivemate-modbus) · [Demo video](https://r-dilipkumar.github.io/drivemate-modbus/) · [Download .zip](https://github.com/R-Dilipkumar/drivemate-modbus/releases/latest) |

## Experience

- **Zenardy Technologies**, Associate Developer / NetSuite Consultant (Jan 2026 – Jun 2026), promoted from Technical Intern (Sep 2025 – Jan 2026): SuiteScript 2.1 automation for procurement and billing, a fix to Crunchyroll's ten-year-old change-order Suitelet (12 linked files), Coupa invoice and payment sync, Filevine / Litify / Zapier to NetSuite pipelines, OAuth 2.0 data extraction, client ledgers for three clients, and Suitelet and client-side JavaScript customizations. Closed Jira epics that had been open for 6–7 months and for about a year.
- **Titan Engineering & Automation Limited (TEAL)**, Mechatronics Engineering Intern (Apr 2024 – Jun 2024): FANUC robot calibration, end-effector testing and PLC-driven automation.
- **Kongu Engineering College**, Coding Coordinator & Campus Leader (Aug 2022 – Mar 2024): ran coding events and mentored 20+ students.

---

## Skills

- **AI & LLMs:** LLM APIs with structured prompts (Python), MCP servers (Python), agentic workflows with ICM (Interpretable Context Methodology), AI-assisted development with coding agents, reusable agent skills (SKILL.md), Gemini vision for reading screenshots into structured data, graph-based RAG over Markdown knowledge bases, local LLMs with llama.cpp and tool calling, Hugging Face.
- **On-device AI & Android:** Sherpa-ONNX, Whisper, Silero VAD, ONNX Runtime, IndicTrans2, Google ML Kit, Kotlin, Jetpack Compose, Room, Media3, MediaCodec, OpenGL ES / GLSL, WallpaperService, Shizuku, JNI / NDK, accessibility services.
- **Web & cloud:** HTML, CSS, JavaScript, React, TypeScript, Tailwind CSS, Three.js, Vite, Firebase (Hosting, Auth, Firestore, Cloud Storage, Cloud Functions), security rules, Cloud Scheduler, Vertex AI (Gemini vision), Firebase Emulator Suite, Chrome Extensions (Manifest V3), WCAG accessibility checks.
- **Enterprise ERP:** SuiteScript 2.1 (Suitelets, RESTlets, Client, User Event and Scheduled Scripts), SuiteFlow, SuiteAnalytics, Saved Searches, client ledgers, Coupa, Filevine, Zapier, OAuth 2.0, Google Apps Script.
- **Robotics & embedded:** FANUC, Allen-Bradley PLCs, SolidWorks, ESP32, Arduino, LabVIEW, PCB design, USB HID protocols (Windows Raw Input, HID feature reports).
- **Languages:** Python, Kotlin, TypeScript, JavaScript, Java, C# (.NET 10, WPF), C, Embedded C, SQL.

---

## Contact

Currently open to new roles (on-site, hybrid or remote), while building new projects. Based in Komarapalayam, Tamil Nadu, India.

- Email: rdilipkumar2203@gmail.com
- Phone: +91 75388 79358
- LinkedIn: https://linkedin.com/in/r-dilipkumar
- GitHub: https://github.com/R-Dilipkumar

---

## About This Site

A single `index.html` built with Tailwind CSS (CDN) and a Three.js animated background. No build step. The resume PDF lives at `media/Dilipkumar_Ravichandran_Resume.pdf`; replace that file to update every resume button.

- **First screen:** a small "Open to work" tag, the name, a fixed title, a two-line intro and a dated "Now" line edited by hand (`id="now"` in `index.html`), a "Get in touch" button and a resume download.
- **Projects:** the six strongest show first (Rodeai first); "More projects" opens the other eight and the hardware builds, and a filter chip or a link to a hidden project opens them too. Each project is a compact row: three screenshots fanned out, the name, tags, one line on what it's for, and its release status. Click a row to open it: a gallery of screenshots of it working (one step per picture, with a caption), how it works, what it's built with, and links. One project is open at a time; Esc or Close shuts it, and a link like `/#livesub` opens that project. Chips above the list filter by kind (Android, AI, web, Windows, hardware), and smaller finished ones sit under "Also built". Row colour shows the kind (cyan: Android apps, pink: AI tools, amber: web, Windows and hardware).
- **Rodeai demo:** inside the open Rodeai project, a phone frame holds a muted 38-second screen recording of Rodeai making itself a tool (`media/rodeai-demo.mp4`, recorded with adb on my phone). It loads and plays only when tapped, at 0.75x speed, and pauses when the project closes. If the video can't load, three Rodeai screenshots show in its place.
- **Background focus:** the 3D background stays bright while visitors browse. While an open project sits in the middle of the screen, the background dims so the text is easy to read, and comes back when the project is closed or scrolled away.
- **Gallery:** moves on by itself while it's on screen; visitors can swipe, drag, use the arrows or dots, pause it, or tap a picture to see it full size.
- **Releases:** status tags and download buttons ask GitHub for each project's latest release when the page loads (11 requests per visit; GitHub allows 60 an hour per IP address). If GitHub doesn't answer, the tag says "Released" and the button opens the releases page. Clicking a download shows a short "Downloading" note.
- **Scroll slider:** a slider on the right edge shows where you are on the page, with a mark for each section. Drag it, click a mark or the track, or use the keyboard (arrow keys, Page Up/Down, Home, End). Hidden on phones; on wider screens the page keeps a margin for it so it never covers text.
- **Other pages:** `rodeai.html` (the Rodeai case study) and `writing-tool-calls.html` (a post, still a draft and hidden from search engines) share `page.css`.
- **Link previews:** Open Graph and Twitter tags point to `media/og-card.png` (1200x630: name, title and Rodeai screenshots), rendered from an HTML template with headless Chrome.
- **See more:** the Zenardy card shows three results first, and "See all the work" opens the rest. Each skill group shows six skills and a "+N more" button.
- **Screenshots:** WebP files in `media/shots/<project>/`, all from the projects actually running: LiveSub, Net One Tap (with Shizuku and a simulated 5G network), Offline Reel Captions, Artisan NPR 1.0 and Live Wallpaper Maker on the Android emulator; Artisan NPR 2.0 and Rodeai on a POCO X7 Pro; ASIAN MOBA on the local Firebase emulators with test players; Preflight rendered from the skill's own files.
- **Menu:** a frosted bar on computers, plain dark on phones and tablets.
- **Mouse effects (computers):** the letters of the name at the top turn in 3D to face the mouse. A soft light follows the mouse over cards and project rows; the other rows fade a little and the hovered row's screenshots spread out. While you scroll, and on phones, the project row in the middle of the screen lights up the same way. On computers, a cyan ring spreads through the 3D background like a touch on water where the mouse comes to rest for a second, and again where it starts moving; on phones, a tap sends one. The text above it never bends. No extra libraries.
- **Motion:** visitors whose system asks for reduced motion (on Windows: Settings › Accessibility › Visual effects › Animation effects off) get no scroll-in animations, no autoplaying demo video, no smooth page glides, and the pulsing dots stop. What a visitor starts (opening a project or "see more", hover effects, filters) still moves for everyone, and so do the 3D background (which slowly turns to night as you scroll down: brighter stars, dimmer ribbons, a deeper blue network) and the turning name letters. On phones the background draws at a lower resolution to save battery, and it pauses while the contact panel or video player is open.

To run it locally:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## License

The site code (HTML, CSS, JavaScript) is MIT licensed. The text, resume, photos, screenshots and videos are not: all rights reserved. See [LICENSE](LICENSE).
