**[Home](../README.md)** · [Features](features.md) · [Dictation](dictation.md) · [Voice](voice.md) · [Agent](agent.md) · [Privacy](privacy.md) · **Install** · [FAQ](faq.md) · [Changelog](changelog.md)

<img src="../assets/app-icon.png" align="right" width="100" alt="Pop app icon">

# Install

## What you need

- A Mac with **Apple Silicon** (M1 or later)
- **macOS 26** or later
- A microphone, for dictation and voice (every Mac has one)
- Optional: an account with an OpenAI-compatible AI service, for the full agent ([details](agent.md#which-ai-does-the-thinking))

## Step by step

1. **Download.** Go to the [latest release](https://github.com/kianwoon/pop/releases/latest) and download **Pop-v1.11.zip**. Double-click the zip to unpack it.
2. **Move it.** Drag **Pop.app** into your **Applications** folder.
3. **Open it once.** macOS will say it cannot verify Pop. That is expected, so close the message.
4. **Allow it.** Open **System Settings → Privacy & Security**, scroll to the message about Pop, and click **Open Anyway**. Confirm when asked.
5. **Say yes to the permissions** Pop asks for as you use each feature: Microphone, Accessibility and, when needed, Screen Recording. [Why?](privacy.md#permissions-pop-asks-for)

You only do steps 3 and 4 the first time. Updates after that install in place without the prompt.

### Why does macOS warn me?

Pop is **self-signed and not notarized by Apple**. Notarization is Apple's malware scan for apps shared outside the App Store. Pop skips it, so macOS asks you to approve the app yourself. If you would rather not, you do not have to use Pop. Updates are only installed if they carry the same signature as the version you already run.

## First launch

1. The robot appears on your desktop. Click it or press **Option + Space** to open the chat bar.
2. Try dictation: click into any text field, **hold Control + Shift + Space**, say something, and let go.
3. Open **Settings** from the menu bar icon (the robot's head) to explore. Useful starting points: **AI Model** (connect a service), **Voice** (dictation and Hey Pop), **Approvals** (how much Pop may do on its own).
4. Optional: in **Settings → General**, turn on **Launch at login** so the robot is always there.

## Updates

<a id="updates"></a>

Pop checks for new versions automatically.

- When one is found, a window offers **Install**, **Later** or **Skip This Version**.
- Turn automatic checks off, or check by hand, in **Settings → General** (**Automatically check for updates** and **Check for Updates…**).
- You can also download a new zip from the [releases page](https://github.com/kianwoon/pop/releases) and replace the app yourself.

## Uninstall

Quit Pop from the menu bar icon, then drag **Pop.app** from Applications to the Trash. Pop keeps its settings, downloaded speech models, chat history and logs in its own folder inside your user Library. Delete that folder if you want a complete removal.

## Trouble?

See the [FAQ](faq.md).
