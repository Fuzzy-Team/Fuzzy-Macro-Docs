---
description: Share a live view of your screen to Discord from Fuzzy Macro using cloudflared on macOS or Windows.
---

# Stream setup

Fuzzy Macro can share a live view of your screen through a temporary link. The link is sent to Discord when the stream starts.

{% hint style="info" %}
Set up the [Discord bot](discord-bot-setup.md) first. Bot mode is the recommended way to receive the stream link and use `/stream` or `/streamurl` remotely.
{% endhint %}

## Install cloudflared

From 1.5.0 the dependency installer does this for you. Do it by hand on 1.4.0, or if the macro says cloudflared is missing.

### macOS

If you do not already have Homebrew, install it from [brew.sh](https://brew.sh). Then open Terminal and run:

```bash
brew install cloudflared
```

### Windows

Open PowerShell or Command Prompt and run:

```powershell
winget install --id Cloudflare.cloudflared
```

If `winget` is not available, install it through the Microsoft Store’s **App Installer**, then run the command again.

## Enable the stream

1. In Fuzzy Macro, open **Config → Setup & Messages** and find the **Stream** section.
2. Enable **Enable Stream**.
3. Start the macro. It creates the stream and posts its link to your configured Discord destination.
4. Open the link from a trusted device to view the live screen.

> ![](../.gitbook/assets/discord/stream-settings.png)

With Discord Bot mode, you can also use `/stream enable`, `/stream disable`, `/stream status`, and `/streamurl`. The bot's replies to those commands are visible only to you.

## Pinning the stream link

The **Pin Stream URL in Discord** setting requires **Use Both** delivery mode: a webhook posts the stream message and the bot pins it. Configure both the bot and webhook guides before enabling this option.

## Stream quality and performance

With **Enable Stream** turned on, four settings control how much CPU, battery, and bandwidth the stream uses. Changes apply while the stream is running, so you do not need to restart it.

* **Frame Rate (FPS)** caps the frames sent per second. Options are `5`, `10`, `15` (default), `30`, and `60`.
* **Max Width** caps the stream width in pixels on Retina and other high-resolution displays. Options are `960`, `1280` (default), `1920`, and `Full` (no cap).
* **Resolution Scale** scales the screen before **Max Width** applies. Options are `35%`, `50%`, `75%` (default), and `100%`.
* **JPEG Quality** sets image compression. Options are `Low`, `Medium` (default), and `High`.

If your device falls behind the target frame rate, the stream temporarily lowers quality and resolution, then raises them back once it catches up. When the screen stays still, the stream skips unchanged frames instead of re-encoding and re-sending them.

Screen capture runs only while a viewer has the stream page open. Hiding the browser tab or locking your phone pauses the video feed, and switching back resumes it.

## Safety notes

Anyone with the stream link can view the shared screen. Keep it private, avoid sharing it publicly, and disable the stream when you no longer need it.

## Troubleshooting

* **The macro says cloudflared is not installed:** Install it using the command for your operating system, then fully close and reopen Fuzzy Macro.
* **No Discord link appears:** Confirm your bot or webhook delivery setup is working first, then check the macro’s Discord destination settings.
* **`/streamurl` is empty:** wait about 15 seconds after starting the stream and try again.
* **The link will not open:** Stop and restart the stream. Temporary links can expire after the stream stops.
