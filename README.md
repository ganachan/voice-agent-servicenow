# Voice Agent – ServiceNow AI ITSM Assistant (Python)

This sample demonstrates a voice-first AI agent that integrates **Azure Voice Live** (avatar + speech) with **ServiceNow ITSM** via an **MCP (Model Context Protocol) server** deployed on Azure Container Apps. Users can speak naturally to create, update, resolve, and search ServiceNow incidents — all powered by a real-time avatar.

The **Voice Live SDK logic runs entirely on the server side** (Python/FastAPI), while the browser handles UI, audio capture/playback, and avatar video rendering.

## Architecture

```
┌──────────────────────────────┐         ┌──────────────────────────────┐         ┌──────────────────────┐
│      Browser (Frontend)      │◄──WS───►│    Python Server (FastAPI)   │◄──SDK──►│  Azure Voice Live    │
│                              │         │                              │         │      Service         │
│  • Audio capture (mic)       │         │  app.py                      │         └──────────────────────┘
│  • Audio playback            │         │  • WebSocket sessions        │                   │
│  • Avatar video (WebRTC/WS)  │◄─WebRTC─│  • SDK bridge                │         (WebRTC peer-to-peer)
│  • Tool toggle UI            │         │                              │
│  • SNOW_TOOLS_DEFS (app.js)  │         │  voice_handler.py            │         ┌──────────────────────┐
│  • Chat / transcripts        │         │  • Tool registration         │──HTTP──►│  ServiceNow MCP      │
└──────────────────────────────┘         │  • Function call dispatch    │         │  Server              │
                                         │  • _execute_function()       │         │  (Azure Container    │
                                         │                              │         │   Apps)              │
                                         │  cosmos_store.py             │         └──────────────────────┘
                                         │  • Conversation history      │
                                         │                              │         ┌──────────────────────┐
                                         │                              │──SDK───►│  Azure Cosmos DB     │
                                         └──────────────────────────────┘         │  (conversation log)  │
                                                                                   └──────────────────────┘
```

### Tool Call Flow

1. **Browser (`static/app.js`)** — defines `SNOW_TOOLS_DEFS` (11 ServiceNow function schemas) and sends the enabled tool list to the Python server in the `start_session` WebSocket message.
2. **Python server (`voice_handler.py`)** — registers the tools with the Azure Voice Live SDK when creating the session (`tool_choice=AUTO`).
3. **Azure Voice Live Service** — when the user speaks a command (e.g. *"Show me critical incidents"*), the LLM triggers a `CONVERSATION_ITEM_CREATED` function call event.
4. **`voice_handler.py` → `_execute_function()`** — receives the function name + arguments, makes an HTTP call to the **ServiceNow MCP Server**.
5. **ServiceNow MCP Server** (Azure Container App) — executes the ServiceNow REST API operation and returns the result.
6. **`voice_handler.py`** — submits the result back to Azure Voice Live via `FunctionCallOutputItem`, which triggers a spoken response from the avatar.

### ServiceNow MCP Server

| Item | Value |
|---|---|
| Base URL | `https://snow-mcp-server.wittyglacier-81f2d5ba.eastus.azurecontainerapps.io` |
| Hosting | Azure Container Apps |
| Protocol | REST/HTTP (called from `voice_handler.py`) |

**Supported tools (defined in `static/app.js`):**

| Tool ID | Function Name | Description |
|---|---|---|
| `snow_nowtest` | `nowtest` | Test MCP server connectivity |
| `snow_listIncidents` | `listIncidents` | List incidents (filter by state/priority) |
| `snow_getIncident` | `getIncident` | Get full incident details by number |
| `snow_createIncident` | `createIncident` | Create a new incident |
| `snow_updateIncident` | `updateIncident` | Update an existing incident |
| `snow_resolveIncident` | `resolveIncident` | Resolve an incident with notes |
| `snow_addComment` | `addCommentToIncident` | Add a work note/comment |
| `snow_searchIncidents` | `similarincidentsfortext` | Search incidents by keyword |
| `snow_getUser` | `getUser` | Look up a user by username |
| `snow_listUsers` | `listUsers` | List active users |
| `snow_getCMDB` | `getCMDBItem` | CMDB Configuration Item lookup |

**Key design:** The Python backend bridges the browser and Azure Voice Live. All SDK operations (session creation, tool registration, audio forwarding, function call execution) happen in Python. The browser only handles:
- Microphone capture → sends PCM16 audio via WebSocket
- Audio playback ← receives PCM16 audio via WebSocket
- WebRTC signaling relay for avatar video (SDP offer/answer via Python backend)
- Avatar video rendering via direct WebRTC peer connection to Azure
- WebSocket video mode: receives fMP4 video chunks for MediaSource Extensions playback

### Prerequisites

- Python 3.10+
- An active Azure account. If you don't have an Azure account, you can create an account [here](https://azure.microsoft.com/free/ai-services).
- A Microsoft Foundry resource created in one of the supported regions. For more information about region availability, see the [voice live overview documentation](https://learn.microsoft.com/azure/ai-services/speech-service/voice-live).

### Avatar available locations

The avatar feature is currently available in the following service regions: Southeast Asia, North Europe, West Europe, Sweden Central, South Central US, East US 2, and West US 2.

### Setup and run the sample

1. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

2. **Configure environment (optional):**

   You can optionally set environment variables to pre-fill settings:

   - `AZURE_VOICELIVE_ENDPOINT` - Your Azure AI Services endpoint
   - `AZURE_VOICELIVE_API_KEY` - Your API key
   - `VOICELIVE_MODEL` - Model to use (default: `gpt-4o-realtime`)
   - `VOICELIVE_VOICE` - Voice name (default: `en-US-AvaMultilingualNeural`)

   **Cosmos DB (optional — for conversation history):**
   - `COSMOS_ENDPOINT` - e.g. `https://<account>.documents.azure.com:443/`
   - `COSMOS_KEY` - Primary key (omit to use `DefaultAzureCredential`)
   - `COSMOS_DATABASE` - Database name (default: `voice-live`)
   - `COSMOS_CONTAINER` - Container name (default: `conversations`)

   **ServiceNow MCP Server:**
   - The MCP server URL is hardcoded in `static/app.js` as `SNOW_API_BASE`. Update this value to point to your own ServiceNow MCP Server if you deploy your own.

3. **Run the server:**

   ```bash
   python app.py
   ```

   Or with uvicorn directly:

   ```bash
   uvicorn app:app --host 0.0.0.0 --port 3000 --reload
   ```

4. **Open the browser:**

   Navigate to [http://localhost:3000](http://localhost:3000)

### Build and run with Docker

To run the sample using Docker, navigate to the folder containing this README.md:

```bash
cd ./python/voice-live-avatar/
```

Build the Docker image:

```bash
docker build -t voice-live-avatar-python .
```

Start the container:

```bash
docker run --rm -p 3000:3000 voice-live-avatar-python
```

Then open your web browser and navigate to [http://localhost:3000](http://localhost:3000).

### Configure and play the sample

* Step 1: Under the `Connection Settings` section, fill `Azure AI Services Endpoint` and `Subscription Key`, which can be obtained from the `Keys and Endpoint` tab in your Azure AI Services resource. The endpoint can be the regional endpoint (e.g., `https://<region>.api.cognitive.microsoft.com/`) or a custom domain endpoint (e.g., `https://<custom-domain>.cognitiveservices.azure.com/`).

* Step 2: Under `Conversation Settings` section, configure the avatar:
  - **Enable Avatar**: Toggle the `Avatar` switch to enable the avatar feature.
  - **Avatar Type**: By default, a prebuilt avatar is used. Select a character from the `Avatar Character` dropdown list.
    - To use a **photo avatar**, toggle the `Use Photo Avatar` switch and select a prebuilt photo avatar character from the dropdown list.
    - To use a **custom avatar**, toggle the `Use Custom Avatar` switch and enter the character name in the `Character` field.
  - **Avatar Output Mode**: Choose between `WebRTC` (default, real-time streaming) and `WebSocket` (streams video data over the WebSocket connection).
  - **Avatar Background Image URL** *(optional)*: Enter a URL to set a custom background image for the avatar.
  - **Scene Settings** *(photo avatar only)*: When using a photo avatar, adjust scene parameters such as `Zoom`, `Position X/Y`, `Rotation X/Y/Z`, and `Amplitude`. These settings can also be adjusted live after connecting.

* Step 3: Click `Connect` button to start the conversation. Once connected, you should see the avatar appearing on the page, and you can click `Turn on microphone` and start talking with the avatar with speech.

* Step 4: On top of the page, you can toggle the `Developer mode` switch to enable developer mode, which will show chat history in text and additional logs useful for debugging.

### Deployment

This sample can be deployed to cloud for global access. The recommended hosting platform is [Azure Container Apps](https://learn.microsoft.com/azure/container-apps/overview). Here are the steps to deploy this sample to `Azure Container Apps`:

* Step 1: Push the Docker image to a container registry, such as [Azure Container Registry](https://learn.microsoft.com/azure/container-registry/). You can use the following command to push the image to Azure Container Registry:
  ```bash
  docker tag voice-live-avatar-python <your-registry-name>.azurecr.io/voice-live-avatar-python:latest
  docker push <your-registry-name>.azurecr.io/voice-live-avatar-python:latest
  ```

* Step 2: Create an `Azure Container App` and deploy the Docker image built from above steps, following [Deploy from an existing container image](https://learn.microsoft.com/azure/container-apps/quickstart-portal).

* Step 3: Once the `Azure Container App` is created, you can access the sample by navigating to the URL of the `Azure Container App` in your browser.

## Project Structure

```
voice-live-avatar/
├── app.py                      # FastAPI server, WebSocket endpoint, session routing
├── voice_handler.py            # Voice Live SDK session, tool registration, function call dispatch
├── cosmos_store.py             # Azure Cosmos DB conversation history store
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker container configuration
├── .env                        # Local secrets (not committed)
├── README.md                   # This file
└── static/
    ├── index.html              # Main UI page
    ├── style.css               # Styles
    ├── app.js                  # Client JS: audio, WebRTC, ServiceNow tool defs, UI
    └── app_single_agent.js     # Single-agent variant of client JS
```

### Key Files for Tool Calls and MCP

| File | Role |
|---|---|
| `static/app.js` | Defines `SNOW_TOOLS_DEFS` (11 tool schemas), sends enabled tools in `start_session`, handles `function_call_started/result/error` UI events |
| `voice_handler.py` | Registers tools with Azure Voice Live SDK, handles `CONVERSATION_ITEM_CREATED` function call events, executes `_execute_function()` which calls the MCP server over HTTP |
| `app.py` | Routes `start_session` config (including `tools` and `snowApiBase`) from browser to `VoiceSessionHandler` |

## WebSocket Protocol

### Frontend → Backend

| Message Type | Description |
|---|---|
| `start_session` | Start Voice Live session with configuration |
| `stop_session` | Stop the active session |
| `audio_chunk` | Send microphone audio (base64 PCM16) |
| `send_text` | Send a text message |
| `avatar_sdp_offer` | Forward WebRTC SDP offer for avatar |
| `interrupt` | Cancel current assistant response |
| `update_scene` | Update photo avatar scene settings (live) |

### Backend → Frontend

| Message Type | Description |
|---|---|
| `session_started` | Session ready |
| `session_error` | Error starting/during session |
| `ice_servers` | ICE server config for avatar WebRTC |
| `avatar_sdp_answer` | Server's SDP answer for avatar WebRTC |
| `audio_data` | Assistant audio (base64 PCM16, 24kHz) |
| `video_data` | Avatar video chunk (base64 fMP4, WebSocket mode) |
| `transcript_delta` | Streaming transcript text |
| `transcript_done` | Completed transcript |
| `text_delta` | Streaming text response |
| `text_done` | Text response completed |
| `response_created` | New response started |
| `response_done` | Response completed |
| `speech_started` | User started speaking (barge-in) |
| `speech_stopped` | User stopped speaking |
| `avatar_connecting` | Avatar WebRTC connection in progress |
| `session_closed` | Session ended |
