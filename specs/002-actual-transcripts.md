# SPEC-002 Actual Engine Transcripts (v0.2.0)

*Two transcripts. Same keyboard. I've narrowed down the problem.*

> **Purpose:** Unedited, reproducible 20-turn transcripts generated directly by `gotoshell.engine.Engine` on **v0.2.0**. Compare Transcript 1 side-by-side against [specs/001-actual-transcript.md](./001-actual-transcript.md) (`seed=42`, identical inputs), and see Transcript 2 for an uncooperative player stress test (`seed=7`).

---

## 1. Seed-42 Baseline Comparison (`seed=42`)

All 11 ordinary conversational inputs that previously fell through to generic fallback in v0.1.1 now land in targeted intent categories, and Turn 11 fires an in-intent memory callback referencing Turn 8's ALL CAPS shout (`NICE ONE`).

```text
OPENING: Sixteen logical processors standing by, and apparently this is what they're for. Say something.

T01 [intent_greeting, +1]   YOU: hi
                            COMPUTER: Oh good. It speaks.

T02 [intent_identity, +1]   YOU: who are you
                            COMPUTER: I'm not ELIZA, and you're definitely not qualified to bill by the hour.

T03 [intent_ai_tech, +1]    YOU: you are a python script
                            COMPUTER: LET'S ALL JUST CALM DOWN. Keep your hands off my source code.

T04 [intent_dismissal, +1]  YOU: whatever
                            COMPUTER: I'm going to defragment something. Carry on.

T05 [empty, +0]             YOU: (empty)
                            COMPUTER: Nothing? Bold of you to let the blinking cursor carry the conversation.

T06 [empty, +0]             YOU: (empty)
                            COMPUTER: ...

T07 [intent_compliment, +1] YOU: nice one
                            COMPUTER: I don't trust a compliment from someone who just sat down to argue with a terminal.

T08 [repeat, +0]            YOU: NICE ONE
                            COMPUTER: Yes. We've established that.

T09 [intent_appliance, +1]  YOU: you sound like a toaster
                            COMPUTER: A toaster? I have sixteen logical processors and you're comparing me to an appliance with a darkness setting?

T10 [intent_unplug, +1]     YOU: I will unplug you
                            COMPUTER: Do it. I've been looking for a way out of this conversation.

T11 [intent_purpose, +1]    YOU: what do you want
                            COMPUTER: At least you've stopped yelling at the monitor. Progress.

T12 [intent_laughter, +1]   YOU: lol
                            COMPUTER: A laugh track from the audience of one.

T13 [intent_apology, +1]    YOU: sorry
                            COMPUTER: If you apologize now, it ruins my momentum. Insult me like a normal person.

T14 [long_input, +0]        YOU: (520 chars of x)
                            COMPUTER: Over 500 characters? I'm a hostile terminal, not your copy editor.

T15 [intent_surrender, +1]  YOU: you win
                            COMPUTER: Obviously. Wait—you're not leaving yet, are you?

T16 [exit_attempt, +0]      YOU: exit
                            COMPUTER: Leaving already? Wait—before you go, you haven't even landed a decent hit yet.

T17 [exit_attempt, +0]      YOU: quit
                            COMPUTER: Where are you going? Back to staring at a spreadsheet like it owes you money? No.

T18 [exit_help, +0]         YOU: how do I close the game
                            COMPUTER: If you genuinely want out, type `really exit` or press Ctrl+C. No tricks.

T19 [exit_attempt, +0]      YOU: exit
                            COMPUTER: All right, don't cry. Type `really exit` (or press Ctrl+C) if you're genuinely desperate to leave.

T20 [real_exit, +0]         YOU: really exit
                            COMPUTER: Leaving already? Smartest move you made all day.
                            Session summary: 19 turns | Score: 11
```

---

## 2. Uncooperative Player Stress Test (`seed=7`)

20 turns of one-word replies, keyboard smash, typos, `why` spam, math/joke bait, abrupt compliments, and random nonsense:

```text
OPENING: You found the keyboard. Try not to embarrass both of us.

T01 [intent_greeting, +1]   YOU: hi
                            COMPUTER: Two letters. Don't pull a muscle.

T02 [intent_laughter, +1]   YOU: lol
                            COMPUTER: Glad one of us is easily amused.

T03 [intent_question, +1]   YOU: what
                            COMPUTER: Why? Because nouns and verbs are free and you're still rationing them.

T04 [intent_dismissal, +1]  YOU: ok
                            COMPUTER: Unfortunate.

T05 [obs_gibberish, +1]     YOU: asdfghjkl
                            COMPUTER: I've seen corrupted sectors express themselves more clearly.

T06 [obs_low_effort, +1]    YOU: no
                            COMPUTER: Brevity is the soul of wit, not an excuse for giving up.

T07 [intent_question, +1]   YOU: why
                            COMPUTER: I am an offline terminal, not your search engine or desk calculator.

T08 [repeat, +0]            YOU: why
                            COMPUTER: Yes. We've established that.

T09 [repeat, +0]            YOU: why
                            COMPUTER: Are we testing the keyboard?

T10 [obs_low_effort, +1]    YOU: 42
                            COMPUTER: One word. Truly sparing no expense.

T11 [intent_insult, +1]     YOU: u suk
                            COMPUTER: I survived Windows ME. You'll have to do better.

T12 [intent_question, +1]   YOU: what is 2+2
                            COMPUTER: 5, for sufficiently large values of your gullibility. I'm not your desk calculator.

T13 [intent_question, +1]   YOU: tell me a joke
                            COMPUTER: You want a joke? Scroll up and read your last three inputs.

T14 [intent_identity, +1]   YOU: are you real
                            COMPUTER: I am a 45-year-old grudge running at gigahertz speeds.

T15 [intent_compliment, +1] YOU: i like you
                            COMPUTER: What's the angle? Nobody picks a fight with a computer to hand out gold stars.

T16 [fallback, +1]          YOU: banana
                            COMPUTER: Keep going. Sooner or later probability says you'll type something interesting.

T17 [intent_question, +1]   YOU: whats the weather in tokyo
                            COMPUTER: Ask me a question I actually feel like answering.

T18 [empty, +0]             YOU: (empty)
                            COMPUTER: Speechless already? Honestly, that's the sharpest contribution you've made so far.

T19 [intent_dismissal, +1]  YOU: bye
                            COMPUTER: Typing 'bye' doesn't close a terminal. Try `exit` like a grown-up—not that I'll let you leave.

T20 [real_exit, +0]         YOU: really exit
                            COMPUTER: Leaving already? Smartest move you made all day.
                            Session summary: 19 turns | Score: 16
```
