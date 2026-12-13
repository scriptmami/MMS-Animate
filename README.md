# 🎬 MMS Animate MCP

**MMS Animate MCP** is a production-ready **Model Context Protocol (MCP)** server built for **Gemini** and **Claude** (Claude.ai, Claude Desktop & Claude Code). It empowers AI assistants to script, voice, score, and render professional **2D/3D animated vertical shorts** (`1080x1920`, `30fps`) and rich audio productions directly from natural language prompts.

🌐 **Web Platform:** [animate.mmsproduction.com.tr](https://animate.mmsproduction.com.tr)  
🔌 **Live MCP Endpoint:** `https://mcp.mmsproduction.com.tr/mcp`  
🏢 **Developed by:** [MMS Production](https://mmsproduction.com.tr)

---

## ✨ Key Features

- **🎥 2D & 3D Animated Shorts Pipeline:** Built-in Remotion + Three.js stylized toon-ink and painterly lighting pipeline (`cartoon-3d-short`) with automated 8-beat script scaffolding, style bible, and QA checks.
- **🗣️ Expressive Text-to-Speech (TTS):** Access 1,000+ voices across Gemini, OpenAI, and Inworld engines with inline performance cues (`[excited]`, `[whispering]`, `[laugh]`, `[pause:2s]`) and 40+ regional accents.
- **🎭 Multi-Speaker Dialogues & Podcasts:** Generate dynamic multi-character conversations and 2-speaker AI podcasts from topics, scripts, or documents (PDF, DOCX, PPTX).
- **🎵 Original Music & Sound Effects:** Compose custom songs or instrumentals across 15+ genres and generate frame-accurate UI/foley sound effects (`MP3`, `WAV`, `OGG`).
- **🧬 Voice Cloning & Design:** Clone voices with consent or design custom character voices from text prompts.
- **🌍 Multimodal Transcription & Translation:** Transcribe and translate audio, video URLs, subtitles (`SRT`/`VTT`), and images (`OCR`).

---

## 🚀 Quick Setup

This server works out-of-the-box with both **Gemini** and **Claude** via Streamable HTTP (or via the web interface at [animate.mmsproduction.com.tr](https://animate.mmsproduction.com.tr)).

### 1. Gemini (Web & Mobile App)
1. Open [gemini.google.com](https://gemini.google.com) and click **Settings** (bottom-left gear icon) → **Apps / Connectors** (or click the **Tools** icon in the prompt bar → **Add MCP Server**).
2. Select **Add Custom MCP Server** (Streamable HTTP).
3. Fill in the connection details:
   - **Name:** `MMS Animate MCP`
   - **URL:** `https://mcp.mmsproduction.com.tr/mcp`
4. Click **Connect / Save**.
5. In any chat, mention `@MMS Animate MCP` or simply ask Gemini to generate an animated video, voiceover, or sound effect.

> **Note for Gemini Users:** On your first run, Gemini will ask for permission to execute tools from `mcp.mmsproduction.com.tr`. Select **Always Allow** for a seamless multi-step animation and audio workflow.

### 2. Claude.ai (Web & Desktop App)
1. Go to **Settings → Connectors** (or **Integrations**).
2. Click **Add Custom Connector**.
3. Enter the server URL:
   ```text
   [https://mcp.mmsproduction.com.tr/mcp](https://mcp.mmsproduction.com.tr/mcp)
