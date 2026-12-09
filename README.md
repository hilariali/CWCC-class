# CWCC AI-Tool Hub

CWCC AI-Tool Hub is a Streamlit application that provides authenticated access to several AI-assisted tools and a school resource directory.

## Main features

The sidebar provides these pages:

- **YouTube Quiz Generator**: Fetches available YouTube captions, summarizes a transcript, generates a multiple-choice quiz, and supports quiz modification. The page is marked beta and requires captions.
- **AI Chatbot**: Maintains a chat session with a selected model from an OpenAI-compatible API.
- **File Chat Tool**: Extracts text from TXT, PDF, DOC/DOCX, and PPT/PPTX uploads and answers questions about the extracted content. It accepts up to 10 files and applies a 400,000-character combined limit.
- **Webpage Summarizer**: Fetches a webpage, summarizes its text, and provides a chat interface about the fetched page.
- **Image Generator**: Uses an OpenAI-compatible chat endpoint to produce image-generation responses, with style, model, size, seed, and refinement controls.
- **Text to Speech**: Requests spoken audio from the Pollinations text-to-speech service and provides in-browser playback and an MP3 download.
- **Training Videos**: Displays the YouTube videos listed in `training_videos.json` in list or grid view.
- **Resources**: Shows the built-in CWCC resource directory and uses an OpenAI-compatible model to match questions to resources.

All pages are behind the Streamlit session passkey check. The sidebar also exposes API base URL, API key, model discovery, connection testing, and default model settings.

## Technology stack

- Python
- Streamlit
- OpenAI Python client with an OpenAI-compatible endpoint
- `streamlit-option-menu` for navigation
- `yt-dlp` and `youtube-transcript-api` for YouTube caption discovery and retrieval
- Requests and BeautifulSoup for webpage fetching and parsing
- PyPDF2, `python-docx`, and `python-pptx` for document text extraction
- Pollinations TTS for speech generation
- JSON data for the training-video list

The declared Python dependencies are in `requirements.txt`. A Python 3.11 Dev Container configuration is provided in `.devcontainer/devcontainer.json`.

## Run locally

From the repository root:

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

The application listens on Streamlit's default port unless the runtime supplies another port. The included `Procfile` runs:

```bash
streamlit run streamlit_app.py --server.port=$PORT
```

### Configuration

The application reads these values from Streamlit secrets when present:

- `general.PASSKEY` for the access passkey
- `OPENAI_API_KEY` for the OpenAI-compatible API key
- `OPENAI_BASE_URL` for the API base URL
- `DEFAULT_MODEL` for the preferred model
- `APP_BASE_URL` for the resource page base URL

The code falls back to passkey `2025` if `general.PASSKEY` is unavailable. The API settings panel also allows a user to enter an API base URL and key during a session and can write the selected base URL and model to `.streamlit/secrets.toml`. The secrets file is ignored by `.gitignore`; create it locally or configure equivalent deployment secrets rather than committing it.

The default API base URL in `streamlit_app.py` points to a Cloudflare Tunnel address. Set `OPENAI_BASE_URL` explicitly for the endpoint that should be used.

## Current limitations

- The YouTube quiz page is labeled beta and works only when captions can be retrieved. YouTube availability, rate limits, private videos, missing captions, and proxy access can prevent retrieval.
- AI features require a reachable OpenAI-compatible chat endpoint and a usable model. The application discovers models from that endpoint and does not include a local model or model server.
- Webpage, YouTube, Google, Drive, Pollinations, and other external resources require network access and may change or become unavailable.
- File chat extracts text only. Scanned or image-only documents are not converted with OCR, and files beyond the configured limits are skipped.
- Training videos and resource-directory entries are maintained as source data or inline records, so links and content can become outdated.
- No automated test suite or dependency lockfile is included in the repository.

## Security notes

Do not deploy the repository in its current state without rotating and removing exposed credentials. `text_to_speech.py` contains a hard-coded Pollinations token, and `resource.py` contains a third-party Canva/Filmora account email and password in the resource data. Treat those credentials as compromised, revoke or rotate them, and move any required secrets to the deployment secret store.

The passkey is a shared application passkey, not per-user identity or authorization. If `general.PASSKEY` is missing, the code uses the fallback value `2025`, so production deployments must configure the secret and should remove the fallback before exposing the application. API keys and submitted document, webpage, and YouTube content are sent to the configured external services or model endpoint as part of normal operation.
