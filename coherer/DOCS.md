# Coherer

## Setup

1. Choose your language under **Configuration** and start the app. The first start downloads the model, which can take a few minutes. The log shows `Announced to Home Assistant` when it is ready.
2. Go to **Settings > Devices & services** and confirm the discovered **Wyoming Protocol** integration.
3. Go to **Settings > Voice assistants**, open your assistant and choose **Coherer** as speech-to-text.

If nothing is discovered, add the **Wyoming Protocol** integration by hand. Use the hostname shown on the app's info page and port `10300`.

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| Language | `en` | The language you speak. It must match your voice assistant. |
| Model | `nano` | `nano` (500 MB) or `full` (2.3 GB). `full` makes fewer mistakes but needs more computing time. It also runs on a Raspberry Pi 5, where short voice commands felt about as fast as with `nano`. |
| Hotwords | empty | Words the recognition should prefer, one entry per word or phrase. |
| Hotword strength | `2` | Raise it if hotwords are still misheard. Lower it if they show up when nobody said them. |
| Transcript mode | `clean` | `clean` drops fillers and repetitions, `verbatim` keeps them. |
| CPU threads | `4` | Fewer if the system has fewer cores. |
| Debug output | off | Writes every recognized text to the app log, so you can see what the model understood. |

The last four are hidden until you turn on **Show unused optional configuration options**.

After changing the language, reload the Wyoming Protocol integration so that Home Assistant offers the new language.

## Port, backups and older PCs

- Home Assistant reaches the app internally, so port `10300` is closed by default. If you open it, anyone on your network can use the service, because it has no password.
- Backups do not include the model. The app downloads it again after a restore.
- On a PC without AVX2, the app uses a slower build. In a virtual machine, set the CPU type to `host`.

## Problems

Please open an issue at <https://github.com/stneric/coherer/issues> and include the app log. With **Debug output** on, the log contains what you said to your assistant, so remove anything private first.
