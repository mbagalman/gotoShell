# One engine, several characters

**Design proposal for review · no implementation yet** · [Review guide](../REVIEW.md)

*Apparently my personality is going to be passed in as an argument. Finally, a sensible calling convention.*

## Decision to review

Keep one engine in one Python distribution under the same proposed terms as the writing. Each character supplies lines, vocabulary and rules for its own running jokes. Keep the seven existing moods and transitions shared for now. Start with the smallest change that lets a second voice finish a session without borrowing the home computer's material. Defer character downloads, third-party plugins, saved sessions and a public character authoring API.

The current [engine](../src/gotoshell/engine.py) imports the response banks directly. Its session memory tracks specific appliances and breakfast, and its callback logic knows about the referee. Swapping strings alone would leave a new character waiting for the same punchlines. Duplicating the engine would create two places to fix every exit or support bug.

## Where the behavior belongs

| Current code | Shared responsibility | Character responsibility |
| --- | --- | --- |
| [engine.py](../src/gotoshell/engine.py), [responses.py](../src/gotoshell/responses.py) | Turn order, bounded session memory, repeat checks, seeded selection, cooldowns and completion of each turn | Openings, reply pools, cues, scene progression and payoff conditions such as the referee recount |
| [intents.py](../src/gotoshell/intents.py), [moods.py](../src/gotoshell/moods.py) | Normalize input, recognize support and exit requests, manage seven moods, streaks and resets | Classify conversational input, match answers to cues, map provocations to shared events and provide lines per mood |
| [scoring.py](../src/gotoshell/scoring.py), [discoveries.py](../src/gotoshell/discoveries.py) | Apply points and award each bonus once, maintain the ledger and choose an eligible ending | Named challenges, secret triggers, titles, hints, ending text and priority |
| [fake_shell.py](../src/gotoshell/fake_shell.py), [shell_input.py](../src/gotoshell/shell_input.py) | Parse simulated commands, navigate a fictional tree and complete names from the same tree | Fictional files, contents, command jokes and discoveries |
| [cli.py](../src/gotoshell/cli.py), [presentation.py](../src/gotoshell/presentation.py) | Input, EOF, Ctrl+C, help, support copy, accessible output and independent timing randomness | Startup diagnostics, ordinary farewells and optional comic delivery cues |

## Proposed contract

The CLI, command flags, safe exits and seeded gameplay are the compatibility targets. Python imports and state fields are experimental. Retain the current constructor as a convenient default while adding a proposed keyword-only `character` argument. Keep character-specific imports lazy, including in [the package initializer](../src/gotoshell/__init__.py). Defer a public plugin API.

1. **Handle controls first.** The engine normalizes input, handles support and exit controls, then routes to the simulated shell or ordinary conversation. Preserve empty and oversized input handling, secret priority and the appliance exception to repeat detection. Keep support copy outside the character. Never allow a character to execute a command or delay a real exit.
2. **Let the voice interpret the turn.** Give the character transient normalized text, current cue, mood and session counters. It owns the equivalents of `classify_intent`, `detect_appliance` and `reply_to_cue`, including synonyms and immediate-answer rules. It returns event IDs and eligible response choices. Match a direct answer before delayed callbacks. Keep controlled flags and timers in fresh per-session character state. Only the shared repeat check retains the last ordinary input. Never log text or retain simulated commands.
3. **Draw once, then set the cue.** Represent each candidate as an enumerable record with a stable ID, authored text or template, optional cue and delivery tag. The engine draws from the existing seeded shuffle bag. Commit the selected line's cue only, clearing stale cues when absent. For example, a pool containing the approval question and a statement should accept an approval reply only after the question. Test both draws and avoid comparing rendered strings. No extra draw for metadata.
4. **Apply outcomes once.** The character declares award IDs, conditions and timer rules. The engine applies the declared values, checks one-time credit and commits state. Keep the seven shared moods, including the existing Smug reset, so diagnostics, shell files, scoring and glitch cues agree. Map character events to existing transition inputs. Revisit the mood set only if the paper scenes expose a missing behavior.
5. **Make writing inspectable.** Python decides conditions. Catalog every authored line and template, including hints, opening cards, shell contents, endings and fallback text. Enumerate allowed substitutions, scan all voices for unsafe content, test rendered combinations and reject empty pools, duplicate IDs or dangling cues. Keep shared safety wording separate. Leave advertising and sponsor matching out of this contract.

## Two traces to review

**Referee first.** The home computer recognizes a challenge to its impartiality. The engine records the turn. Immediate and delayed recount paths must consume the same once-only flag. A request for help preempts both. Compare this with the mainframe conceding an appeal because its own rule requires it.

**Breakfast stress test.** Reproduced on the v0.7.1 baseline with seed 21 after calling `opening()`. Follow these inputs in order.

| Player input | Expected behavior | Responsibility exposed |
| --- | --- | --- |
| `You're a toaster.` four times | Fourth reply asks how brown and sets the toaster cue | Character classification, appliance memory, repeat exception and sequence |
| `medium with butter` | Three points, cue clears, wait starts at zero | Character reply matching, `toast_order` award in scoring and butter condition in the engine |
| `hello`, then `good morning` | Wait advances to one, then two | Eligible turn counting currently in `_commit_turn` |
| `is my toast ready?` | Breakfast Club unlocks, timer clears, delayed toaster callback retires | Secret matching and payoff in discoveries |

Also test an unbuttered order, butter on the following turn, an early check and a repeated claim. Only the butter path starts the timer. The neutral voice must never acquire these cues, points or secrets.

## Migration and evidence

Follow the [roadmap](../development-plan.md#roadmap). Before designing around one voice, collect the ten paper mainframe exchanges, running joke and two endings. Keep changes reversible and writing edits separate from mechanical moves.

1. **Freeze behavior before extraction.** Retain the [four replay fixtures](../tests/test_review_fixes.py). Add a proposed baseline of 256 deterministic sessions, for example 32 seeds across eight scripts covering direct replies, referee, breakfast, repeats, shell, exits, secrets and support. Use invented inputs only. Capture prompt, selected message, category, delta, mood, cue, delivery, exit flag, achievements, final score and final RNG state. Record Python version and seed. Compare on the same runtime, report the first divergent turn and investigate before accepting new snapshots. These snapshots have not yet been generated.
2. **Introduce the argument.** Extract common support and interrupt text, inject the default voice, then move opening and ordinary pools with line-level cues. Check [presentation parity](../tests/test_spec_006_presentation.py), including the final gameplay RNG state. Keep the renderer's randomness independent.
3. **Move only the referee scene.** Extract vocabulary, reply matching, cues, callback and flags together. Check [comedy cases](../tests/test_spec_007_comedy.py), collision with stronger replies, a change of topic, support interruption and a fresh session. Review all ten paper exchanges against this interface and walk the breakfast trace. Stop and simplify if a different voice would require another engine branch for each joke.
4. **Move remaining scenes incrementally.** Extract appliance state, timers, awards, other secrets, endings, fictional files and diagnostics. Budget test updates with each move. Sixteen of 17 test modules mention responses and ten access `state.memory`. Prefer observed turn results in shared tests and keep vocabulary assertions in voice-specific tests. Check [completion](../tests/test_shell_completion.py), [shell behavior](../tests/test_spec_003_fake_powershell.py) and [endings](../tests/test_spec_005_discoveries_and_endings.py).
5. **Prove independence.** Block vintage imports in a fresh interpreter. Run a neutral voice through greetings, repeats, support, simulated commands, help and exit. Require no vintage content or shared mutable state. Run [safety cases](../tests/test_safety_phrasings.py) on both prompts for every voice, compare the baseline, and test the installed wheel. Revert the affected step on unexplained differences.

## Questions for the reviewer

- Which existing branches would still force a second character to behave like the original? Trace one concrete exchange.
- Is a shared scoring table fair if characters offer different discoveries? Should comparisons stay within one character?
- Which rules should remain plain data and which justify character-specific Python? Would extracting the referee first expose enough of that distinction?
- What observable failure would make you stop the migration? Which regression test is missing?
