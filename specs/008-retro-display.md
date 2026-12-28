# SPEC-008 — Leave the cursor on

*I remember when blue came with the computer.*

**Optional setup guide · Works with v0.7.1**

Can the screen feel like a home computer waiting for its next instruction and still be comfortable after twenty turns?

[Open the offline palette study](../docs/retro-palettes.html) and switch between Classic and Blue and white. The study uses the same words in every treatment. It illustrates the intended look. It cannot show how a real console handles input, scrolling or selection.

## Choose a look

Use a separate terminal profile if you want the whole tab blue. No new game flag or installation is needed.

| Treatment | Background | Text | How to try it |
| --- | --- | --- | --- |
| Classic | Player's usual theme | Default body with cyan and yellow accents where supported | `gotoshell --retro` |
| Blue and white | Deep blue `#123B91` | Warm white `#F4F7FF` | Select the separate profile, then run `gotoshell --retro --no-color` |
| Plain | Player's usual theme | Terminal defaults | `gotoshell --plain` |

The values are an artistic choice. Avoid claims of authentic Atari color reproduction. Keep Green and Amber in the preview for later consideration. Keep the current title, diagnostics and surprise of the fake PowerShell.

### First minute

1. In a terminal that supports separate profiles, make an optional copy of the usual profile. Give the copy a recognizable name such as **Terminal Blue**. Leave the default profile alone.
2. In that copy only, select the two colors above. Check the cursor, selected text and typed letters against the blue. Keep the player's normal font, size and keyboard settings.
3. Start a tab using the copy. Run `gotoshell --retro --no-color` or `python -m gotoshell --retro --no-color`. Add `--instant` for immediate responses. The terminal supplies both colors. Disabling game color keeps the existing cyan and yellow accents out of the way.
4. Leave with `really exit` or Ctrl+C. The tab stays blue because the profile belongs to the terminal. Return to the usual tab or close the separate tab. To undo the change permanently, delete only the optional copy in your terminal settings.

If the terminal lacks separate profiles, keep your usual theme and use the offline preview. No administrator access, profile installation, font download or configuration change is required to play.
