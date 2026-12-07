# Talk Bot

A guide to talking with a MetaHuman in Unreal Engine using OpenAI's Realtime API.

[![How we turned ChatGPT into a podcaster](https://img.youtube.com/vi/imhUQQzJGi0/maxresdefault.jpg)](https://youtu.be/imhUQQzJGi0)

In [this video](https://youtu.be/imhUQQzJGi0) (in Spanish) I explain how the project works.

## 1. What this project includes

The system has two parts:

- `src/bridge`: a local Node.js bridge that connects the microphone, OpenAI Realtime and Unreal.
- `unreal`: the Unreal project.

## 2. Requirements

### Operating system

- Windows 11

### Tools

- A recent `Node.js`, with `node` available on `PATH`
- `npm`
- `Python 3` available on `PATH`
- `Git`

### Unreal and C++ build

- `Unreal Engine 5.7`
- `Visual Studio 2022`, or another version with a C++ toolchain compatible with Unreal
- Visual Studio workload: `Desktop development with C++`
- Components:
  - MSVC v143 or later
  - Windows 11 SDK
  - C++ tools for CMake/MSBuild

### Content folder

Extract the `Content` folder into the `unreal/` directory.

### Unreal plugins used by this project

- `LiveLink`
- `LiveLinkControlRig`
- `AppleARKitFaceSupport`
- `PythonScriptPlugin`
- `MetaHuman`
- `MetaHumanCoreTech`
- `MetaHumanLiveLink`

To install them:

- Double-click `unreal/MyProject.uproject`.
- If you are asked to rebuild or update the project, click Yes.
- In the top bar go to Edit → Plugins, search for each one and make sure it is enabled.

### Audio and external utilities

- `FFmpeg`

FFmpeg captures the microphone from `src/bridge/capture-mic.cmd`.

### External service

- A valid key in `OPENAI_API_KEY`

## 3. Set up the bridge

### 3.1 Install dependencies

From `src/bridge/`:

```powershell
npm install
```

If the local `npm` fails because of the Windows environment, use the included wrapper:

```powershell
.\npm-local.ps1 install
```

### 3.2 Configure the variables

1. Copy `src/bridge/.env.example` to `src/bridge/.env` and fill in at least:

```env
OPENAI_API_KEY=your_key
OPENAI_MODEL=gpt-realtime
OPENAI_VOICE=coral
TB_CONTROL_HOST=127.0.0.1
TB_CONTROL_PORT=8765
TB_INPUT_SAMPLE_RATE=24000
TB_OUTPUT_SAMPLE_RATE=24000
TB_TURN_DETECTION=semantic_vad
```

- To try a different voice, change `OPENAI_VOICE`.

### 3.3 Set up microphone capture

Check `src/bridge/capture-mic.cmd`. This script:

- runs `ffmpeg.exe`
- opens a specific DirectShow device
- converts the microphone input to `PCM16`, mono, `24000 Hz`

To use it, update:

- the path to `ffmpeg.exe`
- the name or id of the input device

You can list the microphone ids with:

```powershell
path_to_ffmpeg\ffmpeg-8.1-full_build\bin\ffmpeg.exe -hide_banner -f dshow -list_devices true -i dummy
```

For example:

```powershell
C:\Users\costanahuel\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-8.1-full_build\bin\ffmpeg.exe -hide_banner -f dshow -list_devices true -i dummy
```

### 3.4 Change the character's pre-prompt

The pre-prompt injected before each conversation lives by default in:

- `src/docs/guest-system-prompt.txt`

Other places:

- summarized memory between sessions: `src/bridge/runtime/memory/`, once it exists
- final merge of the instructions at startup: `src/bridge/src/bridge-app.js`

## 4. Run the system

### 4.1 Start the bridge

From `src/bridge/`:

```powershell
npm start
```

or:

```powershell
node src/index.js
```

If everything goes well, the bridge:

- opens a local WebSocket at `ws://127.0.0.1:8765`
- connects to OpenAI Realtime
- starts listening to the microphone
- publishes events to Unreal

The output should look something like this:

```powershell
INFO: Session artifacts will be written to \talk-bot\src\bridge\runtime\sessions\2026-03-27
INFO: OpenAI Realtime voice configured as coral
INFO: Connected to OpenAI Realtime.
INFO: Sent realtime session.update { voice: 'coral', turnDetection: 'semantic_vad' }
INFO: OpenAI session.created default voice alloy
INFO: Starting microphone capture process.
INFO: OpenAI confirmed realtime voice coral
```

### 4.2 Start Unreal

1. Double-click `unreal/MyProject.uproject`.
2. At the bottom there is a section called "Content Drawer". Click it and double-click the `inicio` level. It should open a scene with the MetaHuman.
3. Click the `Play` button at the top.

### 4.3 Try the conversation

With the bridge and Unreal running:

1. Speak into the microphone.
2. Wait for OpenAI to respond.
3. Hana should:
   - play the assistant's audio
   - move her face in real time
   - keep reasonable sync between mouth and voice

## 5. Artifacts and logs

The bridge saves its artifacts in `src/bridge/runtime/`, usually in per-session folders:

- `events.jsonl`
- `transcript.md`
- `assistant-turn-0001.wav`

They help with debugging audio, transcript or lip-sync problems.

Unreal logs usually end up in:

- `unreal/Saved/Logs`

## 6. Common problems

### Unreal won't compile because it says `Live Coding is active`

- close Unreal
- open it again

### No microphone audio

Check:

- the path to `ffmpeg.exe`
- the device set in `capture-mic.cmd`
- that `TB_MIC_COMMAND` points to the right script

### Hana talks but her face doesn't move

Check:

- that `Use Realtime MetaHuman Lipsync = true`
- that `Realtime Live Link Subject Name = TalkBotHanaAudio`
- that the `MetaHuman`, `MetaHumanLiveLink` and `LiveLink` plugins are enabled
- that the level has the right Hana and not a different blueprint

### It runs slowly

First try with lightweight mode enabled. If it is still borderline:

- use `Standalone Game`
- close heavy background processes
- lower the `Screen Percentage` further
- turn off expensive rendering while testing

If you set `Apply Lightweight Runtime Mode` to `false` and still see the same thing, remember that these changes are applied through the console when `Play` starts and do not automatically restore the previous visual state. To compare properly:

- stop `Play`
- reopen the editor if needed
- start again with the desired value already set before clicking `Play`
