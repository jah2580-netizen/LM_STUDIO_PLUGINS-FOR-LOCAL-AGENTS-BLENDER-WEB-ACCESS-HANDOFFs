

PLEASE SUPPORT ME Buy Me a Coffee. 


[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/dovakin82914)

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/dovakin82914)

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/dovakin82914)

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/dovakin82914)



FOR WHAT IT DOES VISIT https://www.youtube.com/watch?v=g5T56-fuOwI

HOW TO INSTALL

GO inside each folder. then on the top bar type in CMD then enter, then run this command



npm install && npm run build && lms dev --install


To explain a bit more to make it beginner friendly. You will download the file, unzip it. Better to Put these unzip files in the LM studio Directory. name it something random. 
Then click and open one and on the folder address highlight everything which means for example C:/program files/ lm_studio. You will have to highlight everything and Replace with cmd then press enter. It will open up command prompt then run this command 

npm install && npm run build && lms dev --install

You will have to do for every single plugin. and after that it should appear on the side of LM studio.





ALL done ENJOY. 



# LM Studio Local Agent Plugin Suite

A collection of modular **TypeScript plugins for LM Studio** (`@lmstudio/sdk`) designed to give local AI models web research, computer control, persistent memory handoff, Blender 3D creation, and local media generation.

## Included Plugins

### 1. `lmstudio-web-agent-plugin` (`web-agent-tools`)
Gives local models live internet access tailored for coding, debugging, and documentation research.
- **Multi-provider search:** Auto-starts a local **SearXNG** Docker container (JSON enabled) when available and falls back to **DuckDuckGo** with zero API keys required. Also supports **Serper** (Google results), **Tavily**, **Brave Search**, and legacy **Google Custom Search**.
- **Web Reference Priority mode:** Toggle ON (or prefix prompts with `/web` or `/docs`) to make the model search and read full docs before answering. Bypass once with `/noweb`.
- **Developer tools:** Code-preserving HTML-to-Markdown reader (`fetch_webpage`), live registry lookups (`npm`, `PyPI`, `crates.io`), GitHub repo/file/release inspection (`github_inspect`), and optional read-only `http_probe`.

### 2. `lmstudio-local-agent-plugin` (`local-agent-tools`)
Grants controlled access to your local project files, build tools, terminal, and open desktop windows—no MCP required.
- **Workspace & shell tools:** `get_system_info`, `list_directory`, line-numbered `read_file`, regex `search_files`, `write_file`, targeted `edit_file`, optional `delete_path` (off by default), and `run_command` with timeout protection and optional command allowlists.
- **Desktop window automation:** `list_open_windows`, `focus_window`, `inspect_window_ui` (reads native UI elements and `(x, y)` coordinates), `capture_screenshot`, `gui_click`, and `gui_type` via OS-native APIs (Windows UI Automation/SendKeys, AppleScript, `wmctrl`/`xdotool`).
- **Safety:** Sandboxed to your configured **Workspace Root Directory** by default, with catastrophic command blocking.

### 3. `lmstudio-context-handoff-plugin` (`context-handoff`)
Prevents losing progress when a local model's context window fills up.
- **Auto-handoff slider (10%–95%):** Monitors token usage against the loaded model's context length and automatically saves a structured snapshot (`~/.lmstudio-context-handoff/latest-handoff.json` & `.md`) when your threshold is reached.
- **Auto-resume in a New Chat:** Injects the saved goal, summary, completed/pending tasks, files touched, and recent messages into your first message in a new chat.
- **Commands & tools:** `/handoff`, `/resume`, `/clear-handoff`, `save_handoff`, and `load_handoff`.

### 4. `lmstudio-blender-3d-plugin` (`blender-3d-studio`)
Connects LM Studio directly to **Blender 3.6 / 4.x** via a lightweight companion HTTP add-on (`blender_addon/lmstudio_blender_bridge.py`)—no MCP required.
- **Modeling & reference images:** `blender_get_scene`, `blender_execute_python` (full `bpy`/`bmesh`/`mathutils` with undo support), `blender_load_reference_image`, and optional `blender_image_to_3d` (connects to local Hunyuan3D/TripoSR/Trellis servers).
- **Texturing, rigging & rendering:** `blender_uv_and_pbr_texture` (auto UV unwrap + Principled BSDF PBR wiring), `blender_auto_rig` (Rigify humanoid metarig or simple armature + Automatic Weights), `blender_cinematic_studio` (Cycles/EEVEE Next, AgX, 3-point lighting, optional HDRI), `blender_render_preview`, and `blender_export_model` (`.glb`, `.fbx`, `.obj`, `.blend`).

### 5. `lmstudio-media-studio-plugin` (`media-studio`)
Lets local LLMs generate **images** and **videos** and save them into a separate output directory (`images/` and `videos/` subfolders with timestamped filenames and optional `.json` prompt metadata).
- **Image backends:** Automatic1111 / Forge (`--api`), ComfyUI API-format workflow JSONs (`{{PROMPT}}` placeholders), or OpenAI-compatible Images APIs.
- **Video backends:** ComfyUI video workflows (Wan, CogVideoX, LTX-Video, AnimateDiff, HunyuanVideo) or custom local video HTTP APIs.
- **Tools:** `check_media_backends`, `generate_image`, `generate_video`, `list_generated_media`, and `open_media_folder`.

## Requirements & Installation

- **LM Studio** (with `lms` CLI enabled)
- **Node.js 20+**
- A **tool-use capable local model**

Inside any plugin folder:
```bash
npm install
npm run build
lms dev --install
