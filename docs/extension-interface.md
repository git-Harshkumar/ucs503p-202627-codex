# Extension message interface and design limits

Read from the source in `code/extension/` (manifest version 1.0.3). Nothing here was run against a live YouTube or Gemini session. The extension has only had static and jsdom checks.

## Components

| File | Role |
|---|---|
| `background.js` (MV3 service worker) | Calls Gemini, fetches transcripts, runs the note pipeline, talks to the optional backend, opens pages, downloads files |
| `content.js` | Runs on YouTube pages. Reads player state, captions and the page, renders the in-page panel |
| `player_bridge.js` | Runs in the page's own context (`world: MAIN`) at `document_start` to reach player data |
| `sidepanel.js`, `popup.js` | Side panel and popup UI. Key entry and settings |
| `studio.js`, `print.js` | Notes studio and print pages, opened from the background |

All messages are `chrome.runtime.sendMessage` / `chrome.tabs.sendMessage` objects of the form `{ action: "NAME", ...fields }`. Replies are objects with `ok: true|false` and, on failure, an `error` string.

## Messages handled by the background worker

| `action` | Fields used | What it does |
|---|---|---|
| `OPEN_SIDE_PANEL` | (sender tab) | Opens the side panel for the sender tab |
| `TOGGLE_NATIVE_SIDE_PANEL` | (sender tab) | Toggles the native side panel |
| `RUN_LECTURE_PIPELINE` | request object | Runs the full lecture pipeline (transcript, notes, timeline, sticky notes) |
| `CALL_GEMINI` | `apiKey`, `prompt`, `systemPrompt`, `model` | One Gemini call. Fails with `No Gemini API key provided.` if no key |
| `ASK_NOTES_AI` | `apiKey`, `question`, `notes` | Answers a question from the supplied notes only |
| `TEST_GEMINI_KEY` | `apiKey` | Checks that a key works |
| `FETCH_TRANSCRIPT_URL` | `url` | Fetches a caption track URL |
| `FETCH_CAPTION_TRACKS` | `videoId` | Reads the caption track list from the YouTube player response |
| `GET_VIDEO_TRANSCRIPT` | `videoId` | Returns `{ ok, transcript }` |
| `SYNC_LOCAL_APP` | `payload` | Posts a lecture to the local Flask prototype |
| `UPLOAD_RENDERED_PDF` | `payload` | Sends a rendered PDF to the optional backend (`/api/extension/upload-pdf`) |
| `OPEN_PRINT_PAGE` | `data` | Stores data in `chrome.storage.local` and opens `print.html` |
| `OPEN_STUDIO_PAGE`, `OPEN_NOTES_STUDIO` | `data` | Stores data and opens `studio.html` |
| `SCORE_MCQ_FIB` | `mcqAnswers`, `fibAnswers` | Scores practice answers kept in `chrome.storage.session` |
| `GENERATE_PRACTICE_QUESTIONS` | notes | Asks Gemini for practice questions |
| `EVALUATE_LONG_ANSWERS` | answers | Asks Gemini to evaluate long answers |
| `DOWNLOAD_FILE` | `url` or `text`, `mimeType`, `filename` | Saves a file with the downloads API |
| `SAVE_NOTE_TO_AWS` | `payload` | Caches note chunks in `chrome.storage.local`, then posts to the backend (`/api/cloud/save-note`) |
| `SEARCH_AWS_NOTES` | `payload.query` | Searches the backend (`/api/cloud/search`). On failure, searches the locally cached chunks |
| `GET_SAVED_LECTURES` | none | Lists lectures from the backend (`/api/cloud/saved-lectures`) |

## Messages handled by the content script

Sent by the background, popup or side panel to the YouTube tab.

| `action` | Reply |
|---|---|
| `RECALL_AI_PING` | `{ ok: true }` (the background pings after a YouTube tab finishes loading) |
| `GET_VIDEO_STATE` | Current video state for the popup and side panel |
| `SEEK_VIDEO` | `{ ok: true }` or `{ ok: false }` |
| `TOGGLE_LIVE_MODE` | `{ ok, isLiveMode }` |
| `TOGGLE_RECALL_SIDEBAR` | `{ ok, open }` |

## Design limits seen in the code

- **No remote backend by default.** `DEFAULT_AWS_EC2_URL` is empty. A backend is used only if the user enters an address in the popup (`aws_backend_url`). The old built-in address is ignored if found in storage.
- **Gemini key in the browser.** The key is held in `chrome.storage.local` and sent from the extension straight to `generativelanguage.googleapis.com`. There is no proxy.
- **Output size.** Gemini calls set `temperature: 0.2` and `maxOutputTokens: 4096`. Some inputs are cut before sending (for example chapter hints at 3000 characters, transcript feed text at 9000, practice notes at 7000, backend error text at 100).
- **Backend calls time out** through an `AbortController`. Search falls back to local cached chunks when the server is unreachable.
- **Transcripts depend on YouTube.** They come from the player response and `timedtext` caption URLs, so videos without captions give no transcript, and YouTube changes can break extraction.
- **Size and structure.** `sidepanel.js` (3,649 lines), `content.js` (2,582) and `background.js` (1,729) are large single files with some duplicated logic (for example caption parsing appears in both `content.js` and `sidepanel.js`). There is no automated test suite for the extension.
- **Not verified.** An end-to-end run on real YouTube with a real Gemini key has not been done.

## Manifest permissions (review, no change made)

`manifest.json` lists these host permissions: `https://www.youtube.com/*`, `https://generativelanguage.googleapis.com/*`, `https://image.pollinations.ai/*`, `https://*.pollinations.ai/*`, `http://localhost:5000/*`, `http://127.0.0.1:5000/*`, plus the wildcards `http://*/*` and `https://*/*`.

From the code, the named hosts match the calls the code makes (YouTube player and timedtext, Gemini, Pollinations images, local Flask sync). The two wildcards are likely there because the optional backend address is typed by the user and can be any host. Narrowing them would probably mean moving them to `optional_host_permissions` and requesting access when the user saves a backend address. That would change runtime behaviour and has not been tested, so `manifest.json` is unchanged.
