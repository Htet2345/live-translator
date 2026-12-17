# LiveBridge — local YouTube translator

Watch an English, Myanmar (Burmese), or Chinese video and show floating translated text.
The current version runs speech recognition and translation on your Windows PC.
**No API key, Google account, paid API, or audio upload is required.**

## Test now

Open `D:\live translator` in VS Code and run:

```powershell
.\.venv\Scripts\python.exe app.py
```

You can also double-click `run.bat`.

1. Play a YouTube video with clear English dialogue and unmute it.
2. The default settings are **English → Myanmar** and **6-second** audio segments.
3. Choose the speakers/headphones playing YouTube. **Check YouTube audio** checks local sound without translating.
4. Click **Start live translation**. The first start loads the two local models.
5. Drag and resize the floating window. Adjust text size or hide the original text.
6. Click **Stop** to end listening. Change source/target to test other directions.

The optional **Sample preview (no listening)** button shows three fixed examples once.
It does not listen to YouTube. Use **Start live translation** for real speech.

## First-time setup on another development PC

Install Python 3.13 x64, then run `setup.bat`. It installs dependencies and downloads
about **1.1 GB** of data-only model files into `models/`. Internet is needed for setup,
but local inference works offline afterwards. Downloads use pinned revisions and
verify model-weight SHA256 checksums. Partially downloaded files can resume.

No system-wide Python packages or Windows audio settings are changed. VS Code launch
configurations select the project's `.venv` interpreter.

## What to expect

- Default pipeline: multilingual Whisper small, then NLLB-200 distilled 600M int8, both on CPU.
- Output arrives after the segment length plus CPU processing time. This is not synchronized subtitle playback.
- If CPU processing falls behind, old queued segments are dropped to catch up. First startup is slower while loading models.
- English speech is the initial test target. Burmese recognition may be inaccurate; model support does not guarantee useful accuracy for every language or accent.
- Chinese output uses simplified Chinese. This is text translation, not voice dubbing or screen OCR.
- Captures all sounds playing on the selected output, including notifications. No audio is saved by the normal app.
- Session text stays in memory unless you export a UTF-8 transcript.
- Use windowed/borderless video playback; exclusive fullscreen can cover desktop overlays.
- Stop and refresh audio devices if you reconnect headphones.

## Models, attribution, and distribution

Speech: [OpenAI Whisper](https://github.com/openai/whisper), MIT, converted by
[Systran/faster-whisper-small](https://huggingface.co/Systran/faster-whisper-small).

Translation: Meta AI's [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M),
CC-BY-NC-4.0, using the data-only int8 conversion by
[mydubber-org](https://huggingface.co/mydubber-org/nllb-200-distilled-600M-ct2-int8).
The model's LICENSE and conversion README are kept alongside its files.
NLLB is a research model licensed for noncommercial use; this configuration is for
the personal prototype. A commercial phone release requires a suitable model/license choice.

This version is a Windows prototype. An Android APK is a separate next phase after
the YouTube test is satisfactory. These desktop models are not automatically an Android implementation.

The updated Windows app is `dist/LiveBridge/LiveBridge.exe` and uses local models.
Packaging is available with `build.bat`; share its entire output directory, including
`_internal` and `models`. Models add about 1.1 GB to the portable app.

## Validation

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\python.exe app.py --smoke-test
.\.venv\Scripts\python.exe verify_local.py .artifacts/check-en.wav
```

The first two checks validate control flow, model language tags, preview behavior,
and UI startup. `verify_local.py` runs actual local speech recognition and translation
on a WAV/MP3/video file and prints output and timing. No cloud calls are made.
Old Gemini service code remains in `translator.py` for reference/tests; the app no longer uses it.

# live-translator
