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

With **Enable Stream** turned on, four settings control CPU, battery and bandwidth use. Changes apply while the stream is running.

* **Frame Rate (FPS)**: caps frames per second (default `15`).
* **Max Width**: caps stream width in pixels on high-resolution displays (default `1280`).
* **Resolution Scale**: scales the screen before **Max Width** applies (default `75%`).
* **JPEG Quality**: sets image compression (default `Medium`).

Quality and resolution may drop temporarily if your device falls behind the target frame rate. Capture runs only while a viewer has the stream page open.

## Safety notes

Anyone with the stream link can view the shared screen. Keep it private, avoid sharing it publicly, and disable the stream when you no longer need it.

## Troubleshooting

* **The macro says cloudflared is not installed:** Install it using the command for your operating system, then fully close and reopen Fuzzy Macro.
* **No Discord link appears:** Confirm your bot or webhook delivery setup is working first, then check the macro’s Discord destination settings.
* **`/streamurl` is empty:** wait about 15 seconds after starting the stream and try again.
* **The link will not open:** Stop and restart the stream. Temporary links can expire after the stream stops.
