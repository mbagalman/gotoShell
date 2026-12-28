# gotoShell future development

**Idea list for review · v0.7.1 baseline**

The [retro display draft](./specs/008-retro-display.md) takes the blue-and-white idea into review. Keep its visual comparison separate from the [comedy playtest](./specs/007-comedy-and-playtesting.md). The current switches are in the [README](./README.md#pick-your-presentation).

## Release plan

Keep **gotoShell** free while we learn whether people replay it. Use `gotoshell` for the Python distribution, package and command. Before the first public package release, recheck registry availability, review potential naming conflicts and document licensing for code and dialogue.

| Channel | First release | Check before launch |
| --- | --- | --- |
| GitHub | Source, issue tracker, tagged releases and install instructions | Test a clean checkout and link directly to playable builds. |
| PyPI | Offline CLI from the same release tag | Check the distribution name again, install the wheel in a clean environment and run both launchers. |
| itch.io | Playable browser game with optional tips and a downloadable build | Try the Python engine in a browser worker. Check load time, keyboard focus, phone input, screen readers and a visible Quit control. Verify the fake shell stays inside the game. |
| Optional website | Reuse the browser build if players want a direct link | Keep the game local. Check that typed text never leaves the game and test on mobile before promoting it. |

### Advertising experiment

Start ad-free. If the website attracts repeat visits, test one clearly labeled static sponsor placement on the landing page. Choose the sponsor before play begins. Keep third-party scripts out of the game and offline builds ad-free.

When the player mentions the disclosed sponsor by name or asks who sponsors the game, let the current character answer in its own voice. Match the name and approved aliases locally. A generic product mention such as “my keyboard broke” should get ordinary dialogue. Player input must never select or refresh an ad, trigger a tracking request or reach a sponsor. Support and real exit requests always take precedence.

The [comedy notebook](./docs/comedy-notebook.md) keeps the sponsor exchanges, alternate takes, subscription jokes and title ideas together. Here's the preferred take for the fictional sponsor, in response to “Are you really being sponsored by Acme Keyboards?”

> **Home computer:** I would tell you that their E key sticks, but Acme Keyboards pays the bills. Their products are absolutely eeeeeexcellent.
>
> **Corporate mainframe:** Yes. Acme Keyboards sponsors this department. Your question has been forwarded to Legal, along with the six extra E's.

For a real campaign, agree on the jokes with the sponsor before release. Test the same prompts with sponsorship disabled or expired, with an unrelated brand, and alongside a request for help or an immediate exit. None should produce a sponsor line.

Compare revenue per 1,000 visits, the fraction of visitors who start a game and voluntary replay rates against an ad-free baseline. Count aggregate events only, with no transcript or persistent player identifier. Drop the placement if fewer visitors play or replay and the revenue cannot justify the loss.

### Personality development

1. Give the current computer a longer memory. If a player challenges its impartiality and later asks for the score, let it produce a signed ruling from itself. Store a flag, never the player's words. Test the callback once per session and verify that a new game resets it.
2. Prototype a second voice, a corporate mainframe that demands paperwork for every emotion. Write ten exchanges, a running joke and two endings before generalizing the engine. Keep safety, exit handling and controls shared across voices.
3. Give playtesters both voices in alternating order. See whether they can identify each machine from unlabeled lines, name a moment worth repeating and discover a different ending on their own.

| Player | Current computer | Corporate mainframe |
| --- | --- | --- |
| Did you miss me? | Your key was sticking. I noticed when it stopped. | Your absence was approved for three days. It has been four. |
| Can we be friends? | I suppose I could stop clearing your chair. | You already listed me as your emergency contact. |
| I quit. | Fine. Leave the cursor blinking. | Your resignation was received. Who should I put down as my next of kin? |

## 1. Blue and white, like a home computer

[Open the offline palette preview](./docs/retro-palettes.html) in a browser to compare the same exchange in five treatments. It is a static design study. The preview accepts no input.

**First visual experiment.** Try a deep blue field with warm white lettering and a simple monospaced prompt. Aim for the feeling of waiting at a home computer in 1981. Keep the game's own title, dialogue, shell and exit controls. These are proposed colors, with no claim of historical color accuracy.

```text
gotoShell
PERSONALITY TEST     FAILED
A joke program. Expect insults.

MEMORY TEST     PASSED
SPEECH TEST     REFUSES TO COMMENT
HUMILITY        DEVICE NOT FOUND
READY

Exit with really exit or Ctrl+C.

> How was your day?
I spent most of it waiting for a key.

> Which one?
Any.

>
```

The day exchange comes from SPEC-007. It is useful for judging whether short replies still feel deliberate with a lot of blue space around them.

### What to prototype

| Treatment | Background | Text | Purpose |
| --- | --- | --- | --- |
| Classic | Terminal default | Default body, cyan prompt and yellow READY | Current retro behavior on a capable terminal |
| Blue and white | `#123B91` | `#F4F7FF` | First choice for an optional home-computer look |
| Green | `#071710` | `#94F5AC` | Monochrome monitor |
| Amber | `#211607` | `#FFD082` | Business terminal |
| Plain | Terminal default | Terminal default | Existing accessible, instant baseline |

Start with a **user-selected terminal color profile** for a continuous blue background, including line wrapping and typed input. Keep control of the profile with the player. The game must never change a system palette, replace a terminal profile, clear scrollback, or force full screen. A second experiment could style only game-owned spans. Compare the gaps between those spans with a full-field profile before promising an in-game palette option.

Treat 40 columns as a design target for the vintage card. Compare 40-, 80- and 120-column windows for dialogue. Long comebacks should wrap naturally. Check that simulated paths, file listings, leave instructions, and support text remain easy to read. Avoid imitation scan lines, flashing, decorative cursor animation and mandatory custom fonts.

If palettes ever become a CLI feature, make selection explicit and preserve `--plain`, `--no-color`, `NO_COLOR`, unknown-terminal fallback and redirected output. Keep timing independent. Use a reset after styled output and on interrupted writes. Test the same seeded game in each treatment. Identical content, score and exit behavior are mandatory.

**Decision after testing.** Compare Classic and Blue with identical dialogue in alternating order. Ask which feels inviting on launch, which stays comfortable after twenty turns and whether either obscures the fake prompt. Ship one new treatment first if the blue field helps. Keep green and amber as alternatives until players have tried them.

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
- Plain and retro play survive real Windows terminal checks, redirection, narrow windows, interruptions and an accessibility review.
- Clean installation, automated tests, package contents, version numbers and documented commands agree. No player transcript is stored.
- Players can name something they would like to try on a second launch.

Use these as review questions. A build number or a passing test count alone cannot answer the comedy questions.
