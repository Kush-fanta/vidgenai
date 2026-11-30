# VidGenAI

VidGenAI is a FastAPI backend that turns a topic or a finished script into a short, faceless vertical (9:16) video. It writes a scene-by-scene script, generates an image per scene, records a voiceover, adds subtitles and background music, and renders the final MP4.

## Pipeline

1. **Script**: an LLM on OpenRouter (default `baidu/ernie-5.5-flash-preview:free`) writes the scenes as JSON: voiceover, visual keywords, overlay text and duration. You can edit or regenerate any scene.
2. **Images**: the text model turns each scene's keywords into an image prompt, then `google/gemini-2.5-flash-image` on OpenRouter draws it. You can also upload your own image.
3. **Voice**: ElevenLabs text-to-speech (`eleven_v3` by default) with male/female voice pools.
4. **Subtitles**: OpenAI Whisper (local `base` model) transcribes the voiceover.
5. **Render**: ffmpeg combines images or gameplay footage, voice, subtitles and background music using one of the layout templates.
6. **Storage**: media goes to Cloudinary. Projects and jobs are kept in memory or in MongoDB.

## Stack

Python 3.12, FastAPI, Uvicorn, Pydantic, the `openai` client against OpenRouter, LangChain Core (prompt templates), ElevenLabs REST API, openai-whisper, ffmpeg, Cloudinary, PyMongo.

## Running the backend

Requirements: Python 3.12 and `ffmpeg`/`ffprobe` on your PATH.

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example app/.env   # then fill in your keys
uvicorn app.main:app --reload
```

Run uvicorn from `backend/` because some default paths are relative to it. The API is served under `/vidgenai` (for example `GET /vidgenai/languages`), and the interactive docs are at `http://127.0.0.1:8000/docs`.

## Environment variables

Settings are read in `backend/app/settings.py` and `backend/app/pipelines/voice.py`. `settings.py` loads `backend/app/.env`. Both `.env` files are gitignored; `backend/.env.example` lists every variable.

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `OPENROUTER_API_KEY` | yes | none | OpenRouter key for text and image generation |
| `OPENROUTER_TEXT_MODEL` | no | `baidu/ernie-5.5-flash-preview:free` | Text model for scripts, scene rewrites and image prompts |
| `ELEVEN_API_KEY` | yes | none | ElevenLabs key for voiceover |
| `ELEVEN_MODEL_ID` | no | `eleven_v3` | ElevenLabs TTS model |
| `ELEVEN_OUTPUT_FORMAT` | no | `mp3_44100_128` | ElevenLabs audio format |
| `ELEVEN_VOICE_POOLS_PATH` | no | `app/pipelines/voice_pools.json` | Male/female voice pool file |
| `SKIP_VOICE_VALIDATION` | no | `false` | Skip checking voice IDs against your account (debug only) |
| `CLOUDINARY_URL` | yes | none | `cloudinary://<key>:<secret>@<cloud>` for media storage |
| `CLOUDINARY_FOLDER` | no | `vidgenai` | Root folder for uploads |
| `CLOUDINARY_BGM_PREFIX` | no | `vidgenai/backgroundmusic` | Where background music tracks are listed from |
| `CLOUDINARY_GAMEPLAY_PREFIX` | no | `gameplay` | Where gameplay clips are listed from |
| `STORE_BACKEND` | no | `memory` | `memory` or `mongo` |
| `MONGODB_URI` | if `mongo` | `mongodb://localhost:27017` | MongoDB connection string |
| `MONGODB_DB` | no | `vidgenai` | MongoDB database name |
| `DEBUG` | no | `false` | FastAPI debug mode |
| `MAX_ACTIVE_JOBS` | no | `50` | Defined in settings; not currently enforced |
| `OUTPUT_ROOT` / `PROJECT_ROOT` / `JOB_ROOT` | no | `outputs`, `outputs/projects`, `outputs/jobs` | Local working directories |

For deployment, set these as environment variables on the host instead of shipping a `.env` file.
