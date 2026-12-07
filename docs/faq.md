**[Home](../README.md)** · [Features](features.md) · [Dictation](dictation.md) · [Voice](voice.md) · [Agent](agent.md) · [Privacy](privacy.md) · [Install](install.md) · **FAQ** · [Changelog](changelog.md)

<img src="../assets/pop-thinking@512.png" align="right" width="120" alt="">

# FAQ

## Getting started

<details>
<summary><b>Which Macs does Pop run on?</b></summary>

Macs with Apple Silicon running macOS 26 or later. Intel Macs and older macOS versions are not supported.
</details>

<details>
<summary><b>macOS says it cannot verify Pop. Is it safe?</b></summary>

Pop is self-signed and not notarized by Apple, so macOS shows this message on first launch. Open **System Settings → Privacy & Security** and click **Open Anyway**. You only do it once. Read [Install](install.md) and [Privacy](privacy.md) and decide for yourself. Pop's source code is closed, so you are trusting the developer.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

No. This repository contains downloads and documentation only.
</details>

<details>
<summary><b>Do I need an AI account or API key?</b></summary>

Not for everything. Dictation, hold-to-talk, voice recognition and plain chat with Apple's on-device model work without one. To use the agent on hands-on tasks (apps, web, documents), connect an OpenAI-compatible service in **Settings → AI Model** with its address, model name and key. Features like Reply for me also need it.
</details>

## Features

<details>
<summary><b>Does Pop need the internet?</b></summary>

Speech recognition and dictation run on your Mac. Pop needs the internet for web lookups, for connectors and accounts, for update checks, for the AI service you set up, and to download its speech models the first time.
</details>

<details>
<summary><b>What languages work?</b></summary>

Dictation and voice are built for English and Chinese, including mixed sentences. Translation outputs eight languages: Simplified and Traditional Chinese, English, Japanese, Korean, Spanish, French and German.
</details>

<details>
<summary><b>What are the optional on-device language models?</b></summary>

Pop's basic dictation works on its own. Some extras (re-framing, translation, and the more advanced cleanup of long dictations) use larger language models that run on your Mac and are kept in Pop's folder. When they are not present, Pop falls back to plain transcription, re-framing types what you said, and translation types the original text. They are optional extras and may not be present on a fresh install, so treat these features as advanced.
</details>

<details>
<summary><b>Can Pop pay for things or send messages by itself?</b></summary>

Payments always stay with you. Pop will not complete a purchase. For sending, a card gives you a few seconds to **Undo** or **Send now**. In **Settings → Approvals** you choose between **Always ask**, **Ask when unsure** and **Trust my request**.
</details>

<details>
<summary><b>Can I change the shortcuts?</b></summary>

Yes. Settings → Voice and Settings → Shortcuts. The defaults are Control + Shift + Space (hold to talk), Control + Shift + D (toggle) and Control + Shift + T (translate). Option + Space opens the chat bar and is fixed.
</details>

<details>
<summary><b>Can Pop learn my words and names?</b></summary>

Yes. Add them under **Settings → Voice → Custom words**. Keep the list short and focused.
</details>

## Privacy

<details>
<summary><b>Is Pop always listening?</b></summary>

Only if you turn on **Hey Pop**, which is off by default. Hold-to-talk and the chat bar microphone listen only while you use them. A forgotten microphone is capped by a time limit, and closing the chat bar stops it.
</details>

<details>
<summary><b>What does Pop remember about me?</b></summary>

Memory is off by default. When on, Pop saves only what you ask it to remember, and you can say "forget that" or erase everything in Settings → Knowledge.
</details>

<details>
<summary><b>What gets sent to the cloud?</b></summary>

See [Privacy](privacy.md) for a full table. Short version: voice audio does not leave your Mac, and text goes to your own AI service only for hands-on tasks and a few features.
</details>

## Troubleshooting

<details>
<summary><b>My dictation shortcut does nothing.</b></summary>

1. Check **Settings → Voice**: hold-to-talk dictation must be on.
2. Check that Pop has **Accessibility** and **Microphone** access in System Settings → Privacy & Security.
3. Another app may be using the same shortcut. Pick another in Settings → Shortcuts.
4. Press **Save** in Settings to apply a changed shortcut.
</details>

<details>
<summary><b>"Hey Pop" does not respond.</b></summary>

Make sure it is turned on in Settings → Voice → Hey Pop. Wait for the chime before you speak. If it misses you, move the strictness slider toward Eager. If it wakes by itself, move it toward Strict.
</details>

<details>
<summary><b>Pop's agent says it cannot do something.</b></summary>

Check that an AI service is configured under Settings → AI Model and the key is present. Hands-on tasks need it. Also check Accessibility permission for app control.
</details>

<details>
<summary><b>How do I update?</b></summary>

Pop checks automatically. You can also use **Check for Updates…** in Settings → General. See [Install](install.md#updates).
</details>

<details>
<summary><b>How do I report a problem?</b></summary>

Open an issue on this repository, and include your Pop version (shown in Settings → General) and what you were doing.
</details>
