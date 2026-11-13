# **Welcome to the ears wiki!**

Ears is a 100% local, private CCTV and IP camera audio captioning utility for Windows, Linux, and bone-stock macOS with no Homebrew required.

Most security cameras and NVRs already have microphones built in, but reviewing hours of video footage just to find out when someone said something, or what was said, is tedious. Ears listens to your camera RTSP streams on your local network, transcribes spoken audio in real time on your own hardware, and gives you a searchable plaintext record (plus optional inline audio playback) of whatever is being said under your cameras.

No cloud subscriptions, no external API keys, and zero audio or text ever leaves your network.


 

## **How it works under the hood**

Ears is built around five core pieces of technology:

### **Component 1**: Zero-Gap Overlapping RTSP Audio Capture (FFmpeg + PCM Tail Stitching)

If you slice an audio stream into naive 30-second chunks, anyone speaking right at the 30.0-second mark gets cut in half, and the speech-to-text model mangles the words on both sides of the cut.

**Relay Segmenting**: Ears runs an overlapping FFmpeg relay for each enabled camera channel. Segment N+1 starts recording 2 seconds before Segment N finishes.

**1.5-Second PCM Tail Stitcher**: Before feeding Segment N+1 into the transcription engine, Ears prepends the final 1.5 seconds of raw 16 kHz mono PCM audio from Segment N (buffered in a RAM disk when available to avoid SSD wear).

**Boundary Seam Deduplication**: Once transcribed, Ears compares the timestamped word seam between consecutive chunks and strips duplicate words from the overlap window so sentences read naturally without dropped or doubled words.

### **Component 2**: Automatic Hardware Scaling (faster-whisper / CTranslate2)

Every time Ears starts up, it probes your system's CPU, system RAM, GPU, and available VRAM:

**NVIDIA CUDA GPUs**: Automatically selects large-v3-turbo (float16) when sufficient VRAM is available, or scales down to small (int8_float16) on lighter cards.

**Apple Silicon & Multi-Core CPUs**: Automatically selects small or base (int8 quantized) so transcription stays faster than real-time without bogging down your machine.

**Instant Overrides**: Need your GPU back for gaming, rendering, or local LLMs? You can switch hardware profiles or pause captioning on the fly from the System Tray / macOS Menu Bar or the Web UI.

### **Component 3**: 5-Second Two-Pass LAN NVR & Camera Discovery

You don't need to hunt down obscure RTSP URL paths for your cameras:

**Pass 1 (Network Discovery)**: Pre-warms the local ARP table, sends UDP broadcast discovery probes (Dahua, Hikvision SADP, ONVIF WS-Discovery, Reolink, Uniview, Xiongmai, Vivotek, UniFi, SSDP), and performs a fast TCP port sweep across your local subnet in ~5 seconds while filtering out non-CCTV web servers.

**Pass 2 (Channel Import)**: Queries your NVR directly (Dahua CGI, Hikvision ISAPI, Uniview LAPI, Reolink CGI, ONVIF) to pull all channel numbers and friendly camera names (Driveway, Front Porch, Living Room) so you can simply toggle on the microphones you want to caption.

### **Component 4**: Dual Storage (SQLite + Daily Plaintext) and Predictive Space Meter

**Plaintext First**: Every caption is written immediately to a human-readable daily text log (YYYY-MM-DD_camX_audio.txt) so your records are never trapped in a proprietary format.

**Fast Timeline Search**: Captions are simultaneously indexed in a local SQLite database (ears.db) with a 5-second paragraph grouping window, instant keyword search across one or all dates, and .TXT/.CSV export.

**Predictive Disk Estimator**: Moving the Retention Days slider (7 days to 1 year) calculates your projected disk footprint in real time based on your active camera count and whether audio snippet saving is enabled—before you even click Save.

### **Component 5**: Local-First Security Architecture

Even though Ears is designed for your private LAN, it treats local network and browser security seriously:

**Post-Install / Pre-Config Lockdown**: All API endpoints remain locked until first-run setup is completed. On desktop/laptop installs, initial setup can only be completed locally on 127.0.0.1 so nobody else on a shared network can race you to the setup screen.

**Drive-By & DNS-Rebinding Protection**: Strict Origin and Host header validation prevents random websites open in another browser tab from querying your local Ears instance.

**RTSP URI & Storage Path Hardening**: Blocks system/dotfile directories from being used as storage paths, enforces strict rtsp:// / rtsps:// schemes, and URL-encodes camera credentials to prevent RTSP URI injection.

**Owner-Only Permissions & Server-Side Password Masking**: Config files, databases, and RAM-disk buffers are locked to owner-only (0600/0700) permissions on Linux/macOS, and saved NVR passwords are masked (********) by the API so they never leave the server again.

**NIST-Aligned Login Rate Limiting**: Enforces per-IP brute-force cooldowns on login attempts (6 failed attempts per 60 seconds—though this is open source, so feel free to adjust).

**Canonical Path Traversal Guards**: Uses strict canonical path matching (os.path.commonpath) on all audio and static file routes.

**Localhost-Only Native OS Folder Picker**: Clicking Browse on 127.0.0.1 opens your OS's native folder picker, while remote LAN sessions get a safe text prompt instead of popping a window up on the host machine.


 

# **Important Disclaimers**

### **Disclaimer 1**: Automatic Transcription Can Make Mistakes and Provides No Standalone Evidentiary Value

Speech-to-text models have come a long way, but automatic captions are a search and indexing aid—not a certified transcript:

* Camera microphones are often mounted high up, outdoors, or far from speakers, and background noise (wind, traffic, TVs, machinery) can cause the AI model to mishear words, drop negations ("did" vs. "didn't"), or hallucinate phrases.

* Evidentiary Value: Unverified AI-generated captions do not have standalone evidentiary value in court, HR disputes, or formal investigations. The actual evidence is the underlying audio recording itself.

* If you leave "Save Audio Files Alongside Transcripts" turned off to save disk space, make sure your NVR is separately recording and retaining the original audio stream for the same time window if you might ever need to prove what was actually said.  Off is the default here.

### **Disclaimer 2**: Comply With All Wiretapping, Eavesdropping & Multi-Party Recording Laws

Capturing, recording, or transcribing spoken conversations is regulated by federal, state, provincial, and local wiretapping and eavesdropping laws—and these laws vary widely depending on where you live:

* Many jurisdictions follow two-party (or all-party) consent rules, where recording or transcribing audio in areas where people have a reasonable expectation of privacy is illegal without their consent.

* Even on your own property or at a business, local laws may require clearly visible signage (for example: "Notice: Audio and Video Monitoring / Recording in Progress") or explicit disclaimers before you turn on camera microphones.

* Check your local laws before deploying Ears. You are solely responsible for ensuring that your cameras, microphones, signage, and retention policies comply with all applicable laws in your area.


   

# **Open Source and Licensing**

Ears is open source and built to be inspected, tweaked, and self-hosted without lock-in:

* **Why Open Source Matters for Security Tools**: If software is going to sit on your LAN with access to your NVR credentials and microphone streams, you shouldn't have to take anyone's word for what it's doing. Every line of Python, Bash, PowerShell, and JavaScript in Ears is readable right here in the repository.

* **Manifest-Tracked Clean Uninstallers**: All three platforms record any system packages Ears had to install in .install_manifest. If you uninstall Ears, it removes only what it added and leaves your pre-existing Python, FFmpeg, or Homebrew setup untouched.

* **Underlying Open-Source Stack**: Ears builds on great open-source projects including faster-whisper / CTranslate2 (MIT), OpenAI's Whisper models (MIT), FastAPI & Uvicorn (MIT/BSD), pystray & Pillow, and FFmpeg (LGPL/GPL).


***
