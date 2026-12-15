# One-off repair for Talther's save files

Use this once, after you have uploaded the new rule files and pasted the new instructions.

## Before you start

1. Open the chat "Talther 3" and type `save`. That chat played the landlord scene, which is not in your saved
   files yet. Replace `claude/campaign_log.md` and `claude/character_Talther.md` with what it gives you.
2. Start a new chat in the project and paste the message below. Do not read the Secrets section of the result.

## Message to paste

```
ooc: Before we play, repair the save files. Change nothing in the story, and reveal no secret to me.
Read 24_campaign_log_template.md and 25_character_sheet_template.md, then rewrite claude/campaign_log.md and claude/character_Talther.md so they match the templates exactly. Then save both files.

1. Add the new lines. Use the same "Saved at" line in both files. Session 19 is still in progress, so write "Fortune at next session start: set at end session" and "Short sessions in a row: 0".
2. Move every NPC Skill, Characteristic, Wounds figure, target and build (for example a Haggle value or "built as Human Merchant") out of Important NPCs and GM rulings, and into Secrets.
3. In Secrets, replace any copied Enemy in Shadows secret with the NPC's role and a pointer to the adventure file, as the template comment says.
4. Adventure progress: fill the template fields. List every flag set by its exact name from 38_eis_overview.md (no "and the rest"). Fill in Clues found, Key NPC states and Adventure clock.
5. GM rulings: one ruling per line. Drop lines that only repeat a book rule or give an NPC's stats.
6. XP awarded: one row per session where the chats or log give the figures.
7. Party: give each companion who still travels with Talther their key stats, current Wounds, money and XP. If none travels with him, write "none".
8. Fate history on the sheet: 4 at creation; 1 spent in session 1 (How Did That Miss?); 2 spent in session 12; 1 spent in session 16; now 0.
9. Calendar: check the current date against 19_reikland_setting.md. The month after Pflugzeit is Sigmarzeit, then Sommerzeit. Fix any wrong month name.
10. Money: recheck session 19 from 91 GC 19/4, listing each payment since then. If any difference has no cause, tell me and ask what to do. Write money as "<n> GC · <n> SS · <n> d".
11. Make the sheet agree with the log: time, place, Trappings (including the charcoal rubbing), Wounds, Fortune and money.

Then give me a short list of what you changed, without any secret.
```

## Why

The in-app review of sessions 1 to 19 found these problems in the saved files:

- NPC stats were in places you can read.
- The adventure's own secrets had been copied into the log.
- The flags had turned into prose.
- The sheet's Fate history line was wrong.
- A month name was used wrongly.
- 1/8 of money is missing in session 19.
- The sheet was behind the log.

New files cannot fix a save that already exists, so this message asks the GM to do it once.
