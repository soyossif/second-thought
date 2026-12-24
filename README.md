# Second Thought

**An always-on conversation companion for MemoMind One smart glasses.**

Second Thought listens along during real conversations and puts short, timely notes in your line of sight: key facts, questions worth asking, contradictions, counterpoints, emotional cues, and urgent warnings. It doesn't make you pull out a phone, and it doesn't talk over anyone. Say "Hey Second Thought" and a question, and the answer appears on the glasses. After each conversation a recap is ready on the glasses and the phone, and you can ask the glasses about past conversations.

<p>
  <img src="images/hud-urgent.png" width="49%" alt="Urgent note on the glasses: Don't sign yet, the monthly fee is $400, not $40">
  <img src="images/hud-ask.png" width="49%" alt="Question to ask at a doctor visit: Is 20 mg the starting dose or the full dose?">
</p>
<p>
  <img src="images/hud-contradiction.png" width="49%" alt="Contradiction note: said rent was $1,200, now $1,500">
  <img src="images/hud-feelings.png" width="49%" alt="Feelings note: She may feel unheard. Try reflecting back before answering.">
</p>

<p>
  <img src="images/hud-two-notes.png" width="49%" alt="Two notes at once: an urgent warning above a question to ask">
  <img src="images/hud-menu.png" width="49%" alt="The menu on the glasses: pause, past notes, chattiness, how often, mode, model">
</p>
<p>
  <img src="images/hud-answer.png" width="49%" alt="An answer to a spoken question about whether a brake repair quote is fair">
  <img src="images/hud-past-note.png" width="49%" alt="Looking back at a past note, with what each button does underneath">
</p>
<p>
  <img src="images/hud-recap-ready.png" width="49%" alt="Recap ready, with the title of the conversation">
  <img src="images/hud-recap.png" width="49%" alt="The brief recap of a conversation about a brake repair quote">
</p>

*Screens as drawn for the MemoMind One display (600×350, green monochrome), captured in MemoMind's simulator with example data.*

## What it does

- **Answers questions you ask out loud.** "Hey Second Thought, is that a fair price?" It uses the conversation, what Claude knows and, when it needs current facts, a web search. Simple questions get a line, ones that need explaining get more.
- **Catches what you'd miss.** Prices, doses, dates, names and promises, while you're focused on the person in front of you.
- **Suggests the question to ask.** At a doctor visit, a repair quote or a meeting, the question you'll wish you had asked.
- **Spots contradictions.** "Said rent was $1,200 three minutes ago, now $1,500."
- **Warns you before costly mistakes.** Urgent notes skip the queue, for example a quoted price far above normal in a conversation about a purchase.
- **Reads the room.** Gentle emotional cues during heated or sensitive talks.
- **Recaps afterwards.** "Recap ready" comes up on the glasses: a press opens a brief summary and the to-dos, a shake dismisses it. The phone keeps the full recaps, with facts, decisions and action items. You can also ask about past conversations.

It works for everyday talk, appointments, meetings and arguments.

## On the glasses

- **Notes come and go by themselves.** Most fade after several seconds; ones that need you to act stay until you deal with them.
- **Questions clear themselves.** A suggested question goes away once it hears you ask it.
- **Two notes at once** when something urgent arrives on top of another note.
- **Long notes and answers use more of the display**, and a press never does nothing.
- **Always-on top bar:** the glasses' battery and a clock, even while the rest of the display is hidden.
- **Reconnects by itself** when the phone's connection drops.

## Controls

| Move | With a note showing | On the main screen | In the menu |
|---|---|---|---|
| Press | More of the note or answer | Look back through past notes | Next |
| Double press | Open the menu | Open the menu | Pick |
| Nod | Got it | – | – |
| Shake | Skip the note | – | Close |
| Hold | Hide or show the display | Hide or show the display | Hide or show the display |

The menu pauses listening, opens past notes and the last recap, and changes how chatty it is, how often notes appear, the mode and the model. In past notes, a press goes one older and a shake goes back to the main screen; they fade 10 seconds after the last press.

## How it works

```mermaid
flowchart LR
    G[MemoMind One<br/>glasses mics + HUD] <--> P[Phone plugin<br/>MemoMind app]
    P -- audio, private encrypted link --> S
    subgraph PC [My PC]
        S[Local speech-to-text<br/>on the GPU] --> B[Note engine<br/>Claude Haiku / Sonnet / Opus]
        B --> T[Timing gate<br/>quiet unless it matters]
    end
    T -- notes --> P
```

- **Phone plugin** (MemoMind PhoneSDK, HTML/JS) streams the glasses' audio to the PC and draws notes on the HUD.
- **Glasses side** uses MemoMind's Web Bridge glasses plugin for display, buttons and head gestures, with a small addition that reports the glasses' battery and recognizes nods and head shakes.
- **Speech-to-text runs locally** on the PC's graphics card, with speaker labels.
- **Notes come from Claude.** Haiku by default, stepping up to Sonnet for high-stakes moments (money, strong emotion, urgent follow-ups) and to Opus for the highest stakes (money over $200, or health, legal, safety and big decisions). Which models it may step up to is a setting, and the level can be changed by voice.
- **One timing gate** decides when a note is worth showing: everyday notes wait for a pause in the talk, urgent ones go straight through.

## Phone app

<p>
  <img src="images/phone-main.png" width="32%" alt="Main screen: PC and glasses connected, listening, and the last note, an urgent one">
  <img src="images/phone-recaps.png" width="32%" alt="Recaps: a list of past conversations, one opened with its summary, to-dos and key facts">
  <img src="images/phone-settings.png" width="32%" alt="Settings: how chatty, adjust to the situation, how often notes may appear, wait for a pause">
</p>

- **Main screen:** whether the PC, the glasses and the microphone are working, start, stop and pause, the last note and the earlier ones.
- **Recaps:** the latest conversations, each with a summary, to-dos, open questions and key facts.
- **How chatty:** a 0–10 dial, with an option to get quieter or chattier by itself as the conversation changes.
- **How often:** separate sliders for everyday and urgent notes, and whether everyday notes wait for a pause in the talk.

## Status

A personal project, running and tested on real MemoMind One glasses, with note quality tuned over multiple rounds of test conversations.

The source code isn't public. This page describes what the app does.
