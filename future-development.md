# gotoShell future development

**Idea list for review · v0.7.1 baseline**

See the [review guide](./REVIEW.md) for the proposed order of work and the [character refactor](./docs/character-refactor.md) for what the two voices would share.

*I found “second personality” in the budget. Am I training my replacement?*

The [optional profile guide](./specs/008-retro-display.md) uses existing controls. Keep its visual comparison separate from the [comedy playtest](./specs/007-comedy-and-playtesting.md). The current switches are in the [README](./README.md#pick-your-presentation).

## Release plan

The [development roadmap](./development-plan.md#roadmap) sets priorities. These channel notes describe possible builds.

Keep **gotoShell** free to play and its source public. One [draft license](./docs/gotoshell-license-draft.md) covers the engine and creative content. Follow the [release checklist](./development-plan.md#release-sequence) before publishing. Use `gotoshell` for the Python distribution, package and command. Recheck registry availability and review potential naming conflicts.

| Channel | First release | Check before launch |
| --- | --- | --- |
| GitHub | Source, issue tracker, tagged releases and install instructions | Test a clean checkout and link directly to playable builds. |
| PyPI | Offline CLI from the same release tag | Check the distribution name again, install the wheel in a clean environment and run both launchers. |
| itch.io | Playable browser game with optional tips and a downloadable build | Try the Python engine in a browser worker. Check load time, keyboard focus, phone input, screen readers and a visible Quit control. Verify the fake shell stays inside the game. |
| Optional website | Reuse the browser build if players want a direct link | Keep the game local. Check that typed text never leaves the game and test on mobile before promoting it. |

### Advertising experiment

**Parked.** Keep sponsorship out of the engine contract, release checklist and current playtests. Start ad-free. If the website attracts repeat visits, test one clearly labeled static sponsor placement on the landing page. Choose the sponsor before play begins. Keep third-party scripts out of the game and offline builds ad-free.

When the player mentions the disclosed sponsor by name or asks who sponsors the game, let the current character answer in its own voice. Match the name and approved aliases locally. A generic product mention such as “my keyboard broke” should get ordinary dialogue. Player input must never select or refresh an ad, trigger a tracking request or reach a sponsor. Support and real exit requests always take precedence.

The [comedy notebook](./docs/comedy-notebook.md) keeps the sponsor exchanges, alternate takes, subscription jokes and title ideas together. Here's the preferred take for the fictional sponsor, in response to “Are you really being sponsored by Acme Keyboards?”

> **Home computer:** I would tell you that their E key sticks, but Acme Keyboards pays the bills. Their products are absolutely eeeeeexcellent.
>
> **Corporate mainframe:** Yes. Acme Keyboards sponsors this department. Your question has been forwarded to Legal, along with the six extra E's.

For a real campaign, agree on the jokes with the sponsor before release. Test the same prompts with sponsorship disabled or expired, with an unrelated brand, and alongside a request for help or an immediate exit. None should produce a sponsor line.

### Personality development

- Give the current computer a longer memory. If a player challenges its impartiality and later asks for the score, let it produce a signed ruling from itself. Store a flag, never the player's words. Test the callback once per session and verify that a new game resets it.
- The home computer uses bureaucracy to win an argument, then breaks its own rules to keep you talking. The proposed mainframe obeys procedure even when it costs it the argument. Give it a reason to care about the player beyond filling forms. Include scenes without office jargon in the paper comparison.
- Proposed selection after validation: keep the home computer as the no-flag default. Offer `--character mainframe` at startup only. This flag does not exist today. Prototype a fictional handover desk on the mainframe's first ordinary exit using the shared simulator, with a different directory and payoff. Test whether returning players notice. Preserve real exit, help and support. Drop the prank for that voice if it feels recycled.
- Give playtesters both voices in alternating order. See whether they can identify each machine from unlabeled lines, name a moment worth repeating and discover a different ending on their own.

| Player | Current computer | Corporate mainframe |
| --- | --- | --- |
| Did you miss me? | Your key was sticking. I noticed when it stopped. | Your absence was approved for three days. It has been four. |
| Can we be friends? | I suppose I could stop clearing your chair. | You already listed me as your emergency contact. |
| Would you bend the rules for me? | I already gave you a point for spelling. | I have to report that question. Would you like me to spell your name wrong? |

## 1. Optional display

See the [profile guide](./specs/008-retro-display.md) and [offline palette study](./docs/retro-palettes.html). The game leaves terminal configuration alone.

## 2. Further ideas worth testing

| Idea | Smallest useful experiment | Keep it if… |
| --- | --- | --- |
| More running jokes | Bring back one embarrassing statement several turns later using a controlled event ID. | Players remember what prompted it and try another comeback. |
| Reluctant affection | Give a cooperative player one rare, unembellished moment of kindness. | The computer still sounds like itself. |
| Alternate startup cards | Ask whether players remember the five current diagnostic jokes on repeat launches. | A new card adds variety without delaying the first prompt or revealing secrets. |
| Standalone Windows build | Produce a local test build and run it on a clean Windows account without Python. Check launch, Ctrl+C, console restoration, offline operation, redistribution notices and uninstall. | A first-time player can start and leave without troubleshooting or administrator rights. |
| A second interface | Prototype the existing engine behind an accessible, keyboard-first window only if terminal setup proves a barrier. | It preserves the shell joke, ordinary text selection, plain mode and immediate exit. |

Keep sound and speech experiments parked. Revisit audio only if players ask for it, with explicit opt-in, original material and full text equivalents.

## 3. Proposed v1.0 readiness review

- A stranger can start a game from the instructions, recognize the premise within ten seconds and leave without help.
- The opening five exchanges earn a genuine reaction. A twentieth exchange can still surprise a returning player.
- At least one hidden detail is discoverable without a walkthrough. Record what a player actually noticed.
- The computer sounds consistent when challenged, complimented, ignored or caught cheating. A supportive response always takes precedence.
- Record terminal, width, mode and outcome on Windows Terminal, a Windows console without color and a non-Windows terminal. Try plain, retro and redirected output, 40/80/120 columns, wrapping, scrollback, selection, prompt changes, support, Tab completion where available, EOF, Ctrl+C and real exit. Check that the original console settings survive.
- Try enlarged text, keyboard-only navigation and a screen reader. Check that prompts, help and exit instructions make sense without color. Inspect cursor and selection contrast if using the optional profile.
- Clean installation, automated tests, package contents, version numbers and documented commands agree. No player transcript is stored.
- Players can name something they would like to try on a second launch.

Use these as review questions. A build number or a passing test count alone cannot answer the comedy questions.
