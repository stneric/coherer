Icon by [Evergrow](https://github.com/withevergrow/withicons) (with icons, [MIT](LICENSE-icon))

# Coherer

Local speech-to-text for Home Assistant with [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano). It connects through the Wyoming protocol, like the official Whisper app.

Your audio is transcribed on your own machine. The app only goes online to download the model. On a Raspberry Pi 5, the nano model took 0.3 to 0.5 seconds for most short commands.

You can list hotwords, such as room and device names, that the recognition should prefer.

Supported languages: Arabic, Chinese, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Polish, Portuguese, Spanish and Vietnamese.

## Install

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fstneric%2Fcoherer)

1. Click the button above, or add `https://github.com/stneric/coherer` as a repository in the app store.
2. Install **Coherer**, choose your language under **Configuration** and start it. The first start downloads the model (500 MB).
3. Go to **Settings > Devices & services** and confirm the discovered **Wyoming Protocol** integration.
4. Go to **Settings > Voice assistants**, open your assistant and choose **crispasr** as speech-to-text.

You need Home Assistant OS on a 64-bit system (`aarch64` or `amd64`). The [documentation](coherer/DOCS.md) explains every option.

## Credits and licenses

This is an unofficial project, not affiliated with Cohere or Home Assistant.

- The files in this repository: [MIT](LICENSE)
- [CrispASR](https://github.com/CrispStrobe/CrispASR), the speech engine: MIT. Its license and third-party notices, including those for the bundled GCC runtime libraries, are in the image under `/opt/crispasr`.
- Cohere Transcribe 2 by Cohere, [converted to GGUF by cstr](https://huggingface.co/cstr/cohere-transcribe-2.0-nano-GGUF): Apache 2.0. The app downloads it from Hugging Face.
