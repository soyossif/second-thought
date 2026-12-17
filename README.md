# Second Thought

**An always-on conversation companion for MemoMind One smart glasses.**

Second Thought listens along during real conversations and puts short, timely notes in your line of sight: key facts, questions worth asking, contradictions, counterpoints, emotional cues, and urgent warnings. It doesn't make you pull out a phone, and it doesn't talk over anyone. After each conversation it shows a recap, and you can ask the glasses questions about past conversations.

<p>
  <img src="images/hud-urgent.png" width="49%" alt="Urgent note on the glasses: Don't sign yet, the monthly fee is $400, not $40">
  <img src="images/hud-ask.png" width="49%" alt="Question to ask at a doctor visit: Is 20 mg the starting dose or the full dose?">
</p>
<p>
  <img src="images/hud-contradiction.png" width="49%" alt="Contradiction note: said rent was $1,200, now $1,500">
  <img src="images/hud-feelings.png" width="49%" alt="Feelings note: She may feel unheard. Try reflecting back before answering.">
</p>

*Notes as they appear on the MemoMind One display (600×350, green monochrome), rendered by the plugin.*

## What it does

- **Catches what you'd miss.** Prices, doses, dates, names and promises, while you're focused on the person in front of you.
- **Suggests the question to ask.** At a doctor visit, a repair quote or a meeting, the question you'll wish you had asked.
- **Spots contradictions.** "Said rent was $1,200 three minutes ago, now $1,500."
- **Warns you before costly mistakes.** Urgent notes skip the queue, for example a quoted price far above normal in a conversation about a purchase.
- **Reads the room.** Gentle emotional cues during heated or sensitive talks.
- **Recaps afterwards**, with facts, decisions and action items, and you can ask the glasses about any past conversation.

It works for everyday talk, appointments, meetings and arguments.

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
- **Glasses side** uses MemoMind's Web Bridge glasses plugin for display, buttons and head gestures (nod = got it, shake = skip, double press = more).
- **Speech-to-text runs locally** on the PC's graphics card, with speaker labels.
- **Notes come from Claude.** Haiku by default, stepping up to Sonnet for high-stakes moments (money, strong emotion, urgent follow-ups). The intelligence level can be changed by voice or in settings, and Opus only runs when chosen.
- **One timing gate** decides when a note is worth showing: everyday notes wait for a pause in the talk, urgent ones go straight through.

## Phone app

<p>
  <img src="images/phone-main.png" width="32%" alt="Main screen: PC connected, glasses connected, listening, last note">
  <img src="images/phone-settings.png" width="32%" alt="Settings: how chatty, how often, urgent notes">
</p>

A 0–10 "how chatty" dial, sliders for how often notes may appear, and an automatic mode that gets quieter or chattier as the conversation changes.

## Status

Built and tested in MemoMind's Desktop Studio simulator. Note quality has been tuned over multiple rounds of test conversations. Waiting for access to real-device testing through MemoMind's developer program.
