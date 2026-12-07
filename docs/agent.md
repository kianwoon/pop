**[Home](../README.md)** · [Features](features.md) · [Dictation](dictation.md) · [Voice](voice.md) · **Agent** · [Privacy](privacy.md) · [Install](install.md) · [FAQ](faq.md) · [Changelog](changelog.md)

<img src="../assets/pop-pointing@512.png" align="right" width="120" alt="">

# Agent

Beyond answering questions, Pop can **do things**. Tell it what you want in the chat bar (or by voice) and it works through the steps with its own tools: the web, your Mac's apps, your files, and online services you have connected.

## How a request flows

```mermaid
flowchart LR
    A([You ask]) --> B[Pop plans the steps]
    B --> C[Looks things up,<br/>uses apps, edits files]
    C --> D{Needs your OK?}
    D -- "payment, or a risky step" --> E[Pop asks you]
    D -- "otherwise" --> F[Pop carries on]
    E --> F
    F --> G([Result in the chat])
```

While it works, a **status line** shows what Pop is doing, with elapsed time and step count. Pop's **cursor glides to every click and keystroke** so you can follow along.

## What you can ask for

**Look things up on the web**
- *"Find the opening hours for the Tate Modern and tell me when it's quietest."*
- Pop uses its own built-in browser, types into search boxes the way you would, and cites what it found. If a site asks you to prove you are human, Pop shows the check in its panel for you to complete.

**Use your Mac's apps**
- *"Open Notes and make a new note called Packing list with these five items."*
- *"Open System Settings and turn on Night Shift."*
- Pop reads an app through macOS accessibility information, the same information screen readers use, and presses buttons and fills fields that way. It does not need to move your mouse. Moving the real pointer is a last resort and is **off by default**.

**Work with files**
- *"Read this PDF and summarize the main points."* (drag it onto Pop first)
- *"Rename these screenshots to include today's date."*
- Drop files or folders on the robot, or add them under **Settings → Knowledge**. Pop searches them and uses only the passages that match your question.

**Do quick calculations and data work**
- *"What is 18% of 2,460?"* · *"How many days between 3 March and 19 July?"*
- Results show in the chat.

**Schedule things**
- *"Every weekday at 9, remind me to check the dashboard."*
- Manage scheduled jobs in the **Scheduler** from the menu bar icon.

**Reply to messages.** See [Reply for me](voice.md).

## Staying in control

You decide how much Pop does on its own.

- **Confirmations** (Settings → Approvals): **Always ask**, **Ask when unsure**, or **Trust my request**. When your own message already clearly asks for the action, Pop does not ask you again, depending on this setting.
- **Payments always stay with you.** Pop will not pay for anything. You do the checkout.
- **Send with a safety net.** Messages and emails wait a few seconds with an **Undo** or **Send now** card.
- **Standing permissions.** Switch on or off whether Pop may act without asking, write files without asking, or reach outside its working folders.
- **Pop will not type into password fields**, and it will not click something it cannot clearly identify.
- **It does not make things up about people.** If a detail is missing, such as a surname or an address, Pop asks you.

<details>
<summary><b>Connectors: Google Docs, Sheets, Slides and Drive</b></summary>

<a id="connectors"></a>

Connectors let Pop work directly in an online service instead of clicking around its web page.

1. Open **Settings → Connectors → Add connector**.
2. Enter a name and the service's connection address.
3. Sign in when your browser opens.

Pop can then read your documents and, with your approval, create and fill them, such as a new Google Doc, a Sheet or a Slides deck. Pop ships with no list of services. You add the ones you want.

Google's services need a little advanced setup: you create your own client ID in Google's developer console and enter it under the connector's Advanced options. If that sounds like too much, Pop can still work in Google Docs through the browser using an [account](#accounts).
</details>

<details>
<summary><b>Accounts: signing in to websites</b></summary>

<a id="accounts"></a>

Under **Settings → Accounts** you can add a website and sign in once. Pop's browser keeps that session, so Pop can work in your account later (reading your orders, or filling a form). **Pop never sees or stores your password**. You type it on the site itself.
</details>

<details>
<summary><b>Skills: Pop learns routines</b></summary>

A skill is a short set of written instructions that Pop follows when a request matches it. Pop can:

- **Learn** a skill from a task it just completed.
- **Repair** a skill that failed.
- **Group** skills so the list stays tidy.

Open **Skills** from the menu bar icon to switch skills on or off, preview them, import a folder or zip, or write your own. Pop makes its own changes visible, and you can undo them.
</details>

<details>
<summary><b>Memory</b></summary>

Memory is **off by default**. When you turn it on (Settings → Knowledge), Pop saves only what you tell it to remember ("remember that my passport expires in May"). Say **"forget that"** right after to undo. You can also let it search earlier conversations and record task outcomes. Each is a separate switch. You can browse, edit and delete what it knows.
</details>

## Which AI does the thinking?

Pop works with two kinds of AI, and you choose in **Settings → AI Model**:

- **Apple's on-device model.** The default. Free, private and fast for plain chat.
- **Any OpenAI-compatible service** that you provide (an address, a model name and your key). Hands-on tasks and requests that need your documents go to this service.

Pop does not come with a cloud account. For the full agent experience you connect your own service. See [Privacy](privacy.md) for exactly what is sent.

## Tips

- Say what you want, not how. *"Book the 9 am slot"* works better than a list of clicks.
- When something is ambiguous, Pop asks instead of guessing. Answer in a few words.
- Watch the cursor and the status line. They show you exactly what Pop is doing and which step it is on.
