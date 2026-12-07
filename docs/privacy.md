**[Home](../README.md)** · [Features](features.md) · [Dictation](dictation.md) · [Voice](voice.md) · [Agent](agent.md) · **Privacy** · [Install](install.md) · [FAQ](faq.md) · [Changelog](changelog.md)

<img src="../assets/pop-sleeping@512.png" align="right" width="120" alt="">

# Privacy

Pop listens, reads your screen when you ask it to, and can act in your apps, so you should know exactly where your information goes. The short version: **speech recognition and most dictation work happen on your Mac. Anything that needs a big AI model goes to the AI service you choose, and only when you use a feature that needs it.**

Pop's source code is closed, so this page describes how it behaves. It is not an audit.

## At a glance

```mermaid
flowchart LR
    M([Your voice]) --> S[Speech recognition<br/>on your Mac]
    S --> T[Text]
    T --> D[Dictation and translation<br/>on your Mac]
    T --> Q{Chat or task}
    Q -- "simple chat" --> L[Apple's on-device model]
    Q -- "hands-on tasks and documents" --> C[Your AI service]
```

## What stays on your Mac

| What | Where it runs |
|---|---|
| Your voice audio | Recognized on your Mac. Audio is not sent to your AI service. |
| The "Hey Pop" wake phrase | Detected on your Mac. |
| Dictation: restarts, numbers, punctuation, custom words | On your Mac. |
| Translation | On your Mac, with on-device language models. |
| Re-frame (first draft) | On your Mac. It may use text from your screen as context, and that screen text stays local. |
| Reading text from the screen | On your Mac (macOS text recognition). |
| Calculations | On your Mac. |
| Plain chat with Apple's on-device model | On your Mac. Nothing leaves it. |
| Your files in Knowledge | Indexed on your Mac. |
| Memory, chat history, skills, settings, activity logs | Stored on your Mac. |

## What is sent to the AI service you configured

When you choose an OpenAI-compatible service in **Settings → AI Model**, Pop sends it the text it needs for features that go beyond the on-device model:

- **Hands-on tasks and requests that involve your documents.** Your request, the conversation so far, and what Pop read or did while working (web pages, the labels of buttons in an app, passages from your files that match your question).
- **Reply for me.** The conversation text you asked Pop to answer.
- **Skill learning and repair.** The steps of the task involved.
- **Dictation re-frame, only as a retry.** If the on-device draft does not pass Pop's checks, one retry may go to your service. It contains your dictated words and your instruction. Your screen contents are not included.

What you speak reaches the service as **text**, not as audio.

Which company gets this data depends on the service you pick. Check that provider's own privacy policy. Pop does not provide a cloud service of its own and does not choose one for you.

## Other network connections

- **Web lookups and browsing:** Pop visits the sites needed to answer your request, like a person using a browser.
- **Connectors:** When you connect an online service, Pop talks to it directly using the access you granted.
- **Model downloads:** Pop downloads its speech models once. They come from public hosts and are checked against fixed checksums before use.
- **Update checks:** Pop asks GitHub's release list whether a newer version exists. See [Install](install.md#updates).

## Your keys and passwords

- **Your AI service key** is stored in a private file in your home folder that only your macOS account can read. It is kept out of Pop's regular settings file, and Pop never prints it.
- **Website passwords:** Pop **never sees or stores them**. When you add an account, you type the password on the site itself, and Pop keeps only the signed-in session in its own browser.
- **Connector sign-ins** are stored in the macOS Keychain.

## Permissions Pop asks for

| Permission | Why |
|---|---|
| **Microphone** | Dictation and voice. |
| **Accessibility** | Typing dictated text into other apps, and reading and using apps for the agent. |
| **Screen Recording** | Only for reading the screen when other methods fail. |

You can see and change these in Settings → Privacy, or in System Settings → Privacy & Security.

## You are in control

- **Hey Pop is off until you turn it on.** While it is on, macOS shows its microphone indicator.
- **Memory is off by default.** Pop saves only what you ask it to remember, and you can erase all of it in Settings → Knowledge.
- **Approvals are yours to set.** See the [Agent page](agent.md#staying-in-control). Payments always stay with you.
- **Optional advisory service.** Settings has an optional advisory service for approval cards. It is off by default.
- **Open Anyway.** Pop is self-signed rather than notarized by Apple, so macOS asks you to approve it once. Updates are only installed if they are signed by the same identity as the app you are running.
