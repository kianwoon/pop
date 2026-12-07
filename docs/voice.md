**[Home](../README.md)** · [Features](features.md) · [Dictation](dictation.md) · **Voice** · [Agent](agent.md) · [Privacy](privacy.md) · [Install](install.md) · [FAQ](faq.md) · [Changelog](changelog.md)

<img src="../assets/pop-speaking@512.png" align="right" width="120" alt="">

# Voice

Pop is also a voice assistant. You can talk to it from the chat bar, or go fully hands-free with the wake phrase **"Hey Pop"**. Pop answers out loud, briefly, and puts the details on screen.

## Talk from the chat bar

Open Pop (click the robot or press **Option + Space**) and use the microphone button on the robot's toolbar. Speak your question and Pop transcribes it live. Press the mic again to stop. Closing the bar always stops the microphone.

## Hands-free with "Hey Pop"

Hey Pop is **off until you switch it on**, because it needs the microphone to be listening all the time. Turn it on in **Settings → Voice → Hey Pop**.

1. Say **"Hey Pop"**.
2. Wait for the chime.
3. Ask your question.

Pop answers out loud and on a card, then listens for a moment for a follow-up, so you can keep talking without saying "Hey Pop" again.

**Examples**
- *"Hey Pop, how do I find my Wi-Fi password?"*
- *"Hey Pop, what is 18 percent of 240?"*
- *"Hey Pop, open the Notes app and start a new note."*

### Things worth knowing

- **Talk over it.** If Pop is mid-answer, just start talking and it stops. Echo cancellation keeps Pop from hearing itself.
- **Short spoken answers.** Spoken replies stay to a couple of sentences. Longer detail appears on screen ("Details are on screen").
- **Closing it.** Say "ignore", "dismiss" or stay quiet, and Pop ends the conversation.
- **Not for Pop?** On a follow-up, if what it heard sounds like you talking to someone else, Pop stays out of it.
- **Your language.** Pop keeps the language you are speaking, English or Chinese, even for very short sentences.
- **Fixing mishearings.** Before answering, Pop checks and repairs what it heard, using the conversation so far. The question you see on screen is the corrected one.
- **Strictness slider.** If Pop wakes by mistake, make it stricter. If it misses you, make it eager.
- **Your own phrase.** You can change the wake phrase in the same settings section.
- **Microphone light.** While Hey Pop is on, the orange microphone indicator in macOS stays lit. That is macOS being honest about the always-on listening. See [Privacy](privacy.md).

<details>
<summary><b>Reply for me</b></summary>

Pop can help you answer a message.

1. Click into the reply box of a chat or email.
2. Say **"Hey Pop"** and ask for a reply, for example *"Hey Pop, reply to this and say yes, Thursday works."*
3. Pop reads the conversation on screen and offers a few options.
4. Say which one you want. Pop pastes it into the box.

This needs Hey Pop to be on. Pop reads the conversation using the macOS accessibility features, so it needs **Accessibility** permission. To write the options, Pop sends the conversation text to the AI service you set up in Settings → AI Model, so a provider with a key is required for this one.
</details>

<details>
<summary><b>Meeting mode</b></summary>

The robot's toolbar has a meeting button. When it is armed, Pop shows a live transcript and advisory answers on screen. Nothing is sent or spoken out loud while it is armed.
</details>

## Setting up speech recognition

Pop recognizes your speech **on your Mac**. It downloads its speech models once, the first time you need them, and checks each file against a fixed checksum. After that, recognition does not need the internet.

Grant the **Microphone** permission when macOS asks. For dictation and for reading the screen you will also be asked for **Accessibility** and, in some cases, **Screen Recording**.

## Tips

- Speak at a normal pace and wait for the chime before asking.
- Ask one thing at a time, then use follow-ups.
- Spoken replies are short on purpose. The full answer is always on the card.
