# Zya AI

Zya is a Capacitor Android chat app that connects to an Ollama API running on the same Android device through Termux, or on another reachable computer/server.

## Included
- Capacitor + Vite Android app.
- Ollama server URL setting (default: http://127.0.0.1:11434).
- Model discovery through `/api/tags`.
- Streaming chat through `/api/chat`.
- Conversation history saved locally in the app.
- GitHub Actions workflow to build a debug APK.

## Termux setup (when ready)
Ollama availability on Android depends on the Termux package/release and device compatibility; it is not the standard desktop Ollama Android app. First verify the package is available in your Termux installation:

```bash
pkg update
pkg search ollama
```

If your trusted Termux repository provides the Ollama package, install it and start the local API:

```bash
pkg install ollama
ollama serve
```

In another Termux session, download a small Qwen model suitable for the phone's available memory:

```bash
ollama pull qwen2.5:0.5b
```

Then choose the model in Zya. The app's default server address is `http://127.0.0.1:11434`. Keep the Ollama server running while using Zya. If the package is unavailable or unstable on the device, use a compatible local inference server instead; Zya's current chat client expects Ollama's `/api/tags` and `/api/chat` endpoints.

## Build
The `.github/workflows/android.yml` workflow builds a debug APK and uploads it as the `Zya-AI-debug-apk` artifact.

## Important
The APK does not contain the model weights. The Qwen model is installed separately in Termux, which avoids putting a multi-gigabyte model inside the APK.
