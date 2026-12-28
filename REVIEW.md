# gotoShell review guide

**Review snapshot · v0.7.1 code at `e68cbaa` plus local documentation drafts.** Use the supplied snapshot for review. The first review has been incorporated into the plans. The base commit alone omits the license draft, release note and design proposals.

*Please be candid. I have arranged for an independent review of your findings by me.*

## Start with the game

The main question is whether a player wants another exchange after the novelty of being insulted wears off. Try the [checkout instructions](./README.md#play) before reading spoilers. Type `really exit` or press Ctrl+C to leave. Ordinary `exit` can open a fictional PowerShell. Use invented input only.

For a first impression, stop whenever you like. Note the first reply that made you type something unexpected, the first misunderstanding and whether you would come back. For a structured comparison use the [human playtest and session card](./specs/007-comedy-and-playtesting.md#5-human-playtest). Keep the display fixed while comparing writing. Record anonymous paraphrases with consent and omit sensitive exchanges.

## What exists and what needs a decision

| Area | Current position | Feedback requested |
| --- | --- | --- |
| Game | One offline Python character. Specs 001–007 cover conversation, mood, scoring, secrets, false exit and presentation. The [character bible](./persona.md) includes aspirations. | After playing, compare the tested [cooperative](./specs/007-v0.7.1-cooperative-playthrough.md) and [combative](./specs/007-v0.7.1-combative-playthrough.md) routes. Where does the voice break or the game reward guessing a keyword? |
| Engineering | The engine still knows the home computer's jokes. [Character separation](./docs/character-refactor.md) is proposed. | Can the second voice work without duplicating safety, scoring or shell code? Which abstraction would you postpone? |
| Ownership | One source-available freeware license for code and writing is the chosen direction. The [draft](./docs/gotoshell-license-draft.md) grants no rights. No MIT release is planned. | Review the rights questions below before adoption. |
| Distribution | GitHub hosts the project. The [v0.7.2 note](./CHANGELOG.md) is prospective. PyPI, itch.io, the browser build and a standalone site are pending. | Can a stranger install, play and leave? Which platform is worth testing first with nonprogrammers? |
| Funding | Free gameplay, optional itch.io contributions and a possible later website sponsor. No sponsor integration exists. | Review the [sponsor rules](./future-development.md#advertising-experiment) and [fictional examples](./docs/comedy-notebook.md). Deferred until repeat play warrants a website. Keep the examples for later. |

## After the first review

Follow the [single ordered roadmap](./development-plan.md#roadmap). **Start with the [facilitated comedy round](./docs/playtest.md).** No human results have been recorded. A passing test suite cannot tell us whether people want another turn.

The technical review identified three gaps. The revised [contract](./docs/character-refactor.md) assigns cue matching to the character, attaches cues to specific lines and shares the seven moods initially. Challenge those choices using the breakfast trace. The sponsor experiment is parked and has no place in this interface. The [profile guide](./specs/008-retro-display.md) is optional.

## Rights and release review

- Confirm Michael Bagalman as the rights holder for the covered material. Review human authorship and edits, AI-assisted passages, third-party notices, contributions and permissions. Check the title against existing similarly named terminal utilities. The project has no formal name clearance.
- Check whether the draft matches intended uses such as classroom demonstrations, monetized gameplay videos, modified builds shared with testers and third-party browser hosting. Ask counsel whether to replace the itch.io restatement with a narrow reference to platform terms. Check that service-specific player permissions cannot be read as general redistribution rights. Prioritize the human authorship of AI-assisted writing. Verify the platform grants against the [linked terms](./development-plan.md#release-sequence), including redistribution by mirrors and player access after removal.
- Compare [package metadata](./pyproject.toml) and [archive rules](./MANIFEST.in) with the release checklist. The live configuration still includes internal writing notes and has no active license metadata. A temporary rehearsal included the draft in both artifacts, omitted internal plans and writing notes, and passed 838 tests from the unpacked source. Repeat with the adopted terms. Check README links after exclusions and verify only the four selected replays ship.

## Reproduce and report

From the extracted project root with Python 3.11 or later, follow [Develop](./README.md#develop). The [release checker](./tools/check_release.py) tests the unpacked source and both installed commands. It does not yet verify the license text or exclusions. The [CI matrix](./.github/workflows/tests.yml) covers Windows and Ubuntu on Python 3.11 and 3.14. Human playtesting and accessibility review remain open.

For each finding, give a priority (**blocks release**, **before v1.0**, or **later**), file or scenario, observed behavior, expected behavior, suggested change and a way to verify it. Mark proposals separately from reproducible bugs. Include build, OS, Python version and display mode for runtime issues. Use invented examples. Please identify one thing the project should keep.
