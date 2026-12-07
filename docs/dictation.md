**[Home](../README.md)** · [Features](features.md) · **Dictation** · [Voice](voice.md) · [Agent](agent.md) · [Privacy](privacy.md) · [Install](install.md) · [FAQ](faq.md) · [Changelog](changelog.md)

<img src="../assets/pop-listening@512.png" align="right" width="120" alt="">

# Dictation

Dictation lets you speak into **any app**: Mail, Notes, a browser text box, a chat window. Pop turns your speech into clean text and types it where your cursor is. It works with English, Chinese and a mix of both.

Speech recognition itself runs on your Mac.

## Three ways to dictate

| What you want | Default shortcut | How it works |
|---|---|---|
| Quick phrase or sentence | **Control + Shift + Space** | **Hold** it, speak, let go. |
| Long-form writing or a meeting | **Control + Shift + D** | **Press** once to start, press again to stop. Text is inserted as you go. |
| Speak in one language, paste in another | **Control + Shift + T** | Press to start, press again to stop. See [Translate](#translate-as-you-speak). |

You can change or turn off any of these in Settings → Voice and Settings → Shortcuts. Dictation needs **Accessibility** access (macOS asks the first time) and the microphone.

**Example:** you are in an email, you hold the shortcut and say, *"hi sarah um I can't make it on Thursday uh sorry I can't make it on Thursday can we move to Friday"*. Pop types: *"Hi Sarah, I can't make it on Thursday. Can we move to Friday?"*

## What Pop cleans up

- **Restarts and fillers.** When you stumble and say it again, Pop keeps the version you meant.
- **Spoken asides.** Remarks like "oh wait, never mind" that are not part of the message are dropped.
- **Grammar and punctuation**, including correct punctuation for Chinese and mixed-language text.
- **Numbers as digits.** "Three hundred" becomes "300".
- **Names and tricky words.** Pop uses your custom word list and clues from the app you are typing in, so "Xcode" or a colleague's name come out right.
- **Short clips.** Very short phrases are handled with extra care, since they are the hardest for speech recognition.

You will see a **live preview at your text cursor** while you speak.

<details>
<summary><b>Teach Pop your words</b></summary>

Open **Settings → Voice → Custom words** and add names, products and jargon you use often, separated by commas or new lines. Pop prefers these when it is unsure what it heard.

Tips:
- Add real names of people and companies. Do not paste in a huge list. A short, focused list works better.
</details>

<details>
<summary><b>Cleanup switches in Settings</b></summary>

Under **Settings → Voice** you can toggle things like using sentence context, removing repeated restarts, and an optional punctuation polish. If you would rather have plain transcription, switch them off.

Some of the smarter cleanup steps use extra language models that run on your Mac. When those are not available, Pop falls back to straightforward transcription.
</details>

## Re-frame your words

Re-framing lets you say what you want to say **and** how it should read. It needs the larger on-device language model, which is an optional extra (see the [FAQ](faq.md#what-are-the-optional-on-device-language-models)).

1. Dictate as usual, and **hold Option** at any point while you speak or when you finish.
2. Say how to write it as the **first or last sentence**, for example: *"Make this formal."*
3. Pop rewrites your text to match and pastes it.

**Examples**
- *"Tell Dana the report will be late. Keep it short and friendly."*
- *"We need to push the launch by a week. Make this more formal."*

Pop can use what is on your screen, such as the message you are replying to, to get names and context right. If you do not like the result, say **"original"** or choose the menu bar option to put back exactly what you said.

You can turn re-framing off, or change the modifier key, in Settings → Voice.

<details>
<summary><b>Where does the rewriting happen?</b></summary>

Re-framing is written by a larger language model that runs on your Mac. If its first draft does not pass Pop's checks, Pop can make one more try with the AI service you set up in Settings → AI Model. That request carries only your dictated words and your instruction. Your screen contents are never sent. If the on-device model is not installed, Pop simply types what you said. See [Privacy](privacy.md).
</details>

## Translate as you speak

Use the translate shortcut (default **Control + Shift + T**). Press it, speak in any language, press it again. Pop translates and types the result where your cursor is.

- Output languages: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, French and German. Pick yours in Settings → Shortcuts.
- Translation runs on your Mac, using on-device language models. If translation cannot run, Pop types what you said, untranslated.

## Tips

- **Speak naturally.** Pop is built for how people really talk, with pauses and restarts.
- **Short and long both work.** Hold for a sentence, toggle for a page.
- **A forgotten key cannot leave the mic on.** Hold-to-talk has a hard time limit.
- **Trouble with a shortcut?** Another app may already use it. Pop warns you about conflicts between its own shortcuts. Choose a different combination.
