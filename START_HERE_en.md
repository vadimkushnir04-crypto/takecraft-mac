# Your First Edit in Takecraft

**You can edit locally for free.** Models are downloaded separately. To follow written instructions with **On This Mac**, Takecraft needs a compatible language model. You can download one through LM Studio. Speech recognition downloads its own model on first use. Without a language model, rule-based editing can still produce a draft, but it cannot interpret your brief or judge which take tells the story better.

**Language.** On first launch Takecraft uses Russian if the system language is Russian and English otherwise. In the Mac menu bar, open **Language** (Язык), choose **English** or **Русский**, and restart Takecraft. Changing the interface language leaves your recording and captions untouched. Use Whisper for English speech.

Start with a 30–60 second recording you have permission to share with your chosen service. Keep API keys out of prompts, chats, filenames, screenshots and bug reports. Anyone with your key may be able to spend money on your account.

## Choose a Setup

| What you have | Choose in Takecraft | What you need |
| --- | --- | --- |
| Models on your Mac and a preference for local editing | On This Mac | Speech recognition and language models. No API key required |
| A Codex account | Via MCP → Automatic via Codex CLI | Sign in to Codex on this Mac. If you sign in with ChatGPT, leave the API key out of Takecraft |
| LM Studio, Ollama or another compatible server | Custom API | Server address, model ID and a key if the server requires one |
| Claude Code with paid API access | Via MCP → Automatic via Claude Code | Claude Code installed and an Anthropic key in the app environment |
| An assistant that supports local MCP tools | Via MCP → Other MCP Client (Manual) | Configure the assistant itself |

MCP lets the assistant read the editing task from Takecraft and return an edit plan. A CLI is a command-line tool installed on your computer. In automatic mode Takecraft starts the tool after transcription. Your account’s usage limits and rates apply.

### What Stays on Your Mac

Speech recognition and video assembly run on the Mac. An external editing assistant receives your instructions and can read the transcript, speaker labels and audio annotations. If those details must remain private, prepare local models and select **On This Mac** separately for editing and chat.

In general chat, MCP and Custom API send your current question and the attachments you select, including their titles, timecodes and complete phrases. The list of projects, settings and previous messages stay on the Mac. For help with the entire edit, open the project chat. That mode may send project data and the chat history to the external assistant.

Remove names, file paths, transcripts and keys before sharing screenshots or reports.

## Start Editing

1. On the start screen, click the model name by the prompt or the indicator at the top. Pick your model. The question mark next to the editing assistant opens setup instructions. Chat has its own model selector under the gear icon.
2. Add a recording. Try a short request such as “Remove false starts and long pauses. Keep all examples intact.”
3. Click **Start Editing** or press Return. Takecraft transcribes the recording, then prepares the edit plan. In automatic mode you do not need to message the assistant yourself.
4. Listen to several cuts. Check important qualifiers and words like “not”. Export a short MP4 for a first review. Premiere XML refers to the source files, so leave those in place.

**Length and review.** Under editing settings, enter a target length in minutes or let the content determine it. This guides the model. Takecraft does not stretch short footage or invent new speech. The second editorial pass is enabled by default. With automatic Codex editing it checks the story, transitions and repetitions. Extra requests count toward your assistant’s usage limit.

**On-screen text.** Enable subtitle preparation to get SRT and VTT files. With proofreading enabled, Codex or a built-in local model can check titles and key points against the transcript. Look for ambiguous cases in the report. Takecraft trims a comma at the end of a caption while keeping commas within it. Text already embedded in an image or video must be corrected in that file.

In the editor, **Media** opens the source list, file paths and project details. Edit plan token counts appear here when the model reports them. **Audio** and **Color** open the corresponding MP4 finishing controls. **Export** or ⌘E opens the format picker. Opening these panels does not start a render.

## On This Mac

Open **Takecraft → Settings…** (⌘,) or click the gear in the editor. You can also use the setup button below the local model list in the editing assistant panel.

* **Editing** selects the model that decides where to cut. Automatic shows the detected model when available.
* **Transcription** selects the speech model. A size in MB means it needs a download. Takecraft may use Whisper Turbo if the selected model does not support the language.
* **Chat** can use the editing model or a different local model. Save your changes to apply them to the next task. Wait for an active edit to finish before changing models.
* **LM Studio** and **Ollama** open Custom API with a local server address. Start the server in the selected app and test the connection. When you select Custom API in the assistant panel, cancelling the setup keeps that mode selected. If you see “Not configured”, enter your details or switch modes. Cancelling changes to a working connection keeps its previous settings.

Open **Application** to change the interface language, open projects in the editor or use the space beside the camera housing in full screen. Restart Takecraft to apply a language change.

* **Editing** sets a target length, a second pass through MCP and eight options for future edits. Leave the length blank to let the editor decide. Check the speaker’s name before you start. You can also change these options on the Home screen.
* **Cut Rules** controls pauses, breaths and laughter, repeated takes, fillers and tangents. Choose Follow preset to inherit the cutting style again. These settings apply to future edits.
* **Application → Mac workload** adjusts priority and preview concurrency for new tasks and affects the next launch of the built-in model. Gentle does not cap GPU usage during transcription or change external servers.
* **Editor** controls clip thumbnails, audio waveforms, the arrow key seek interval in the player and title snapping. Changing the guide margin leaves existing titles in place.
* **Export** sets finishing defaults for MP4 with sound and no file size limit. You can override them for one video in the export window. Music and artwork stay with each export. For exports requested in chat, ask for finishing explicitly.

Select **On This Mac**. For offline work, prepare the video tools, speech recognition model and language model in advance. GigaAM is suitable for Russian speech. Whisper supports multiple languages. Allow internet access and enough free storage for the initial downloads.

The built-in engine reads compatible GGUF and MLX models from the default LM Studio models folder. If you have none yet, download a text instruct model from the [LM Studio catalog](https://lmstudio.ai/docs/app/basics/download-model) into its default folder. Reopen Takecraft. Choose a model that fits your Mac’s memory. You do not need to start an LM Studio server for this mode. Support depends on the model format and available memory. The built-in MLX engine requires macOS 26.2 or later. Automatic setup of every component on a new Mac has not been fully verified.

## Codex

1. If Codex CLI is missing, see [OpenAI’s macOS setup instructions](https://developers.openai.com/codex/cli/). Takecraft also looks for the bundled tool in installed Codex and ChatGPT apps.
2. For a separate CLI installation, open Terminal via Spotlight, type `codex` and press Return. Choose ChatGPT sign-in and finish in the browser. Run `codex login status` to check. If the command is missing, check your CLI installation. The bundled tool may not be available as a Terminal command.
3. In Takecraft choose **Via MCP** and automatic Codex CLI mode. You do not need to configure an MCP server manually for this mode.
4. After transcription, check that the assistant starts. If access is denied, check sign-in and remaining usage. API-based Codex usage can be billed separately from your subscription. See [Codex authentication](https://developers.openai.com/codex/auth/).

When resuming an interrupted MCP edit, choose the saved-responses-only option to prevent new requests. A normal resume may request missing decisions and use more of your allowance. Check the result again if you changed the model or instructions.

## Custom API

**Where to enter settings.** Click the assistant name next to the prompt on the start screen and select **Custom API**. The form opens even before you add a file. If already selected, use the configuration or connection editing button. Set up chat separately.

1. **Connection.** Choose LM Studio, Ollama or your own server. The LM Studio section below covers that setup in detail.
2. **API address.** Ollama on this Mac usually uses `http://127.0.0.1:11434/v1`. For a remote server, use the provider’s HTTPS base URL ending in `/v1` or `/api/v1`. Takecraft appends `/chat/completions`. The server must support Chat Completions with JSON responses.
3. **Model.** Test the connection, then open the list beside the model field. Pick a text chat model. If the server does not list models, enter its model ID manually. For Ollama include the version tag. Do not enter a file path.
4. **Key.** Check the server address first. If authentication is required, create a key in your provider’s API Keys section. Paste only its value with ⌘V. Takecraft adds `Bearer` automatically and clears the key when the address changes. Keep keys out of prompts, URLs and chats.
5. **Request limit.** The default is 20. The allowed range is 1–1,000. The edit can stop at the limit. Cost depends on the provider and amount of text.
6. **Save.** Connection settings stay in memory until you quit Takecraft. Keys are not saved to the project. Reconnect after relaunching.

**What a connection test proves.** Takecraft requests the model list through `GET /v1/models` or `/api/v1/models` for bases ending in `/api/v1`. The selected server receives the entered key. No project content is sent and no generation starts. Some servers allow public listing but check access on the first generation. Others support generation without a model list.

**Start an edit.** Add a short recording without personal details, click **Start Editing**, review the server and model, and confirm. The server receives your prompt and transcript. The original video is processed on your Mac. This mode does not support a second Codex pass or resuming an interrupted edit through the same API.

**Connect chat.** In general or project chat, open the gear menu, go to the model selector and pick **Custom API**. You can reuse the editing connection on first setup. Confirm the address and model, then enable chat. Select **Custom API** again to change it. Your editing settings stay separate.

**What the server receives.** Before sending, Takecraft shows the destination, model and data involved. General chat sends the current question and selected attachments. Project chat can include project text, conversation history and timeline data. Each confirmed message sends one request. Takecraft asks you to shorten oversized input. Review proposed edits before applying them.

**Connection problems.** For access errors, check the key and permissions. If the model list is unavailable, compare the address and ID with your server settings. If Save is disabled, read the hint below the fields. The model endpoint must support Chat Completions. Providers may charge for requests.

## LM Studio

**Already have a model?** Choose **On This Mac** to use compatible files with Takecraft’s own engine. To run requests in LM Studio itself, choose **Custom API** and leave LM Studio open until the edit finishes.

1. Open LM Studio. Download and load a text chat model that supports JSON responses.
2. In [Developer, start the local server](https://lmstudio.ai/docs/developer/core/server). For use on this Mac you can leave local network access off.
3. Next to the Takecraft prompt, choose **Custom API → LM Studio**. The usual address is `http://127.0.0.1:1234/v1`. If you changed the port in LM Studio, replace 1234.
4. At the standard address without a key, Takecraft requests the [model list](https://lmstudio.ai/docs/developer/openai-compat/models) automatically. If exactly one model is available and the field is empty, it fills in that ID. Otherwise choose a model from the list. An existing entry is preserved. If you changed the address or started the server after opening the form, run the connection test.
5. **Usually leave Key empty.** If you enabled [authentication](https://lmstudio.ai/docs/developer/core/authentication), open Server Settings → Manage Tokens → Create Token in LM Studio. Paste the token into Key and test the connection.
6. If the list is empty, copy the ID from Developer. Without authentication you can check `http://127.0.0.1:1234/v1/models` in a browser. In Takecraft the address must end in `/v1`. Save, add a short recording and confirm the edit. After transcription, requests should appear in Developer.

**Cannot connect?** Check that the server is running, the port matches and the right model is loaded. The address 127.0.0.1 always points to this Mac. For another computer, use HTTPS or a local tunnel you have already configured.

## Claude Code

Automatic mode requires [Claude Code](https://code.claude.com/docs/en/quickstart) and paid API access. Create a separate key under [API keys in the Anthropic console](https://platform.claude.com/settings/keys). Signing in to Claude alone is insufficient for this mode.

There is no dedicated Anthropic key field in Takecraft. To avoid Terminal, use the manual connection below with an MCP-capable assistant you have already signed into.

If your app is named Takecraft and installed in Applications, quit it completely. Open Terminal with the default zsh shell and paste this entire block. Enter your key only at the prompt and press Return. Input stays hidden. The key is passed to the running app without entering it into the command line. Leave Terminal open until you finish.

```zsh
(
  read -rs 'secret?Anthropic key > ' || exit 1
  printf '\n'
  [[ -n "$secret" ]] || exit 1
  ANTHROPIC_API_KEY="$secret" "/Applications/Takecraft.app/Contents/MacOS/Roughcut"
)
```

Choose **Via MCP** and automatic Claude Code mode. The temporary key will not be passed along the next time you open the app normally from Finder.

## Connect Another Assistant Manually

1. Choose manual MCP client mode and copy the stdio settings for another client.
2. In your assistant’s local MCP server settings, add the copied entry without replacing existing connections. If asked for individual fields, copy `command` and the `args` list. Keep the entry private because it contains local paths.
3. Restart the assistant. Check that the `roughcut` tool and its `read_project` command are available.
4. Start the edit in Takecraft. Once it is waiting, tell your assistant “Read the current Takecraft task with read_project and send the completed result back to the app.”

## Multiple Cameras, Audio and Color

1. Add angles from the same shoot and any separate microphones. Right-click a file card and choose Camera for an angle or Microphone for a separate voice recording. Describe each shot, for example “Wide shot” or “Close-up”.
2. Mark the main speaker’s microphone with ★. Takecraft uses that recording to align files and transcribe speech. If two microphones share one stereo file, split the channels into separate tracks. If you only need one channel, choose left or right.
3. In editing settings, enable camera changes based on what is being said. Check lip sync at the beginning and end of each angle. Automatic sync can be inaccurate when cameras share no common audio.

**Audio.** To use a single track, open its context menu in the editor and select it as the primary sound. Cleaning audio at the start creates a separate WAV. To process speech in the video itself, open Export → Finishing → Voice. Voice runs locally without a model or internet connection. It processes the audible mix and preserves stereo. Choose a target from −24 to −14 LUFS. Start with −16 LUFS for a short spoken clip. Peak protection may limit gain.

Music selected in Finishing is added after leveling. Music and effects on the timeline are already part of the mix. If the soundtrack is already mastered, leave Voice off. When using a processed copy, mute the original track so the voice plays only once.

**Color.** For gentle matching across cameras, enable automatic color in Finishing. Takecraft applies a single correction per camera. Check skin tones and brightness when cutting back to a shot, especially if lighting changed during recording.

**Finishing** works for H.264 or HEVC MP4 files with audio and no file size cap. It affects this export and takes extra time and disk space. A PNG appears for six seconds. An opening MOV or MP4 overlay runs for up to ten seconds. An end card can add up to 30 seconds. Opening visuals play without their own audio. Use only material you have the right to include.

**Cut checks.** Enable cut checking. Next to the MP4, look for a report ending in `.стыки.txt`. Listen to flagged pauses of 0.45 seconds or longer. The check does not shorten the edit and may miss breaths or clipped sounds.

## Restore a Phrase and Make Changes

**The assistant removed something important.** Switch from the player to the editor. Open the list of cut phrases on the right, select the line and restore it. Listen to the cuts on both sides. Review other uncertain decisions in the flagged list. The phrase list requires a transcript.

**Undo a manual change.** Click the timeline to leave any text field. Press ⌘Z to undo or ⇧⌘Z to redo. While a text field is active, these shortcuts affect the text.

**Ask for a second opinion.** Open project chat at the top. Describe what should stay or go. Try “Find the two places where I explain the same rule. Suggest removing the shorter repetition and keeping the example.”

Check the project name and proposed changes, then apply the edits. Use undo and redo to compare versions before another request or manual adjustment.

**Editable titles.** Text cards, lists and speaker names remain editable project objects. Select a title on the timeline, change its text or appearance, then check when it starts and ends. The layers are flattened in the MP4. Keep the project and source files for future changes.

### Editing Scripts

**Check without AI.** In the editor, use the Scripts menu to mark hidden automatic titles. Review locations where a title could not be placed. Confirm to add markers while keeping the titles unchanged. You can also mark the starts of selected clips to inspect cuts. Existing markers remain in place. Press ⌘Z to undo the entire operation.

**Edit map for an assistant.** Select clips or titles, then create an AI edit map from the Scripts menu. The AI-…json file describes the current edit in seconds before any new changes, including selection, playhead, track numbers, framing, title states and markers. It omits spoken text, names, paths and title text. Matched video and audio clips with identical editing parameters share an entry in `pairedClips` but retain separate IDs. Share the map only if this data exchange is appropriate.

**Example request**

> Zoom the selected video clips to 135%. Leave everything else unchanged. Return JSON with version, snapshot and operations. Copy the first two fields from the map. Use set_zoom only for the selected video.

Save the response as a separate .json file. In Scripts, choose the option to validate and apply JSON. If there is an error, send the message and command number back to your assistant. Check the project and operations before applying them. A single invalid command stops the entire change.

**Create a script template.**

1. Open the editor and use Scripts to create a template from the timeline. Finder shows the new JSON. The example adds a marker at the first free frame. You can keep your own tools alongside the template.
2. Share a copy with your local assistant or edit it yourself. Keep `version` and `snapshot`. The `context` field includes duration, frame rate, tracks, clip and title IDs, and a dictionary of supported commands. Time is in seconds from the start of the edit. The response only needs `version`, `snapshot` and `operations`.
3. For a video longer than five seconds, try `[{"kind":"add_plate","start":2,"end":5,"text":"Key idea"}]` as the value of `operations`. If the row is omitted, Takecraft finds an open one. Replace the command to do something else. Use up to 64 actions per file and keep the response under 2 MB.
4. In Scripts, validate and apply the JSON. Review the changes, then confirm. Press ⌘Z on the timeline to undo the batch. After changing the edit, create a fresh template. An old snapshot cannot be applied to a different edit or project.

Takecraft reads the data only when you request it. It does not execute programs in the scripts folder. Review third-party scripts separately before you run them. Templates stay on your Mac until you delete them.

## Shorts and Export

**Vertical video.** In the player choose 9:16 → Find Shorts. Set the number of clips and maximum duration. Search the entire episode or specified ranges. The search uses the transcript.

Open a card and review its boundaries, framing and subtitles. Export one clip directly or select several cards and export them together. Choose 16:9 to return to the episode.

**Finished MP4.** In the episode player, press ⌘E or click Export on the result toolbar. In custom settings choose video with audio and H.264. Check the .mp4 extension, filename and folder. Open Finishing for speech processing, color, music, opening graphics and pause checks. Export, then open the video and check the sound, cuts and closing credits.

**Continue in Premiere Pro.** In the export window choose Open in Premiere. You need Premiere Pro installed. Takecraft passes the edit through an XML file referencing the original media. When moving the project, include the source files. Compare cut positions and titles with the MP4 because effects can differ.

## Troubleshooting

- **The project changed on disk.** Save your version separately before opening the changed one. This protects edits made in another session.
- **The XML contains several sequences.** Export the desired active sequence from Premiere to a separate XML. Changes in an open tab reach the file only after you export again.
- **Start Editing is unavailable.** Wait for the engine to start and add a file. If the app says the engine is missing, entering an API key will not fix it.
- **Takecraft is waiting for an assistant.** Check whether automatic mode is selected. In manual mode, ask your assistant to pick up the task.
- **The service rejected a request.** Check sign-in, model access, key expiration and account balance. Restarting from scratch may use additional quota. If responses were saved, check whether you can resume the interrupted project.
- **The exported video still has the original audio.** Enable Voice in Finishing before exporting the MP4.
- **A key appeared in a screenshot or chat.** Revoke it with your provider and generate a replacement.
- **I cannot find the key field.** On the start screen, open the assistant selector and choose Custom API. To reconfigure it, edit the connection.
