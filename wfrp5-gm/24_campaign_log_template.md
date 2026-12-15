# Campaign Log Template

The GM fills this in when the player types `save` or ends a session. Fill every section; write "none" if empty.
Keep the Secrets section to facts the plot needs; the player agrees not to read it. The player saves it as
`campaign_log.md` in the project (replacing the old one) or pastes it at the start of the next chat.

```
# Campaign Log: <campaign name>

## Settings
- Dice mode: <own dice / GM rolls>
- Fortune offers: <ask / key / never>
- Standing defence: <Dodge / Melee (…)> · Fortune for Advantage on defence: <yes / no>
- Optional rules in use: <none, or e.g. [WoM] Revised Spellcasting> (supplement rules that change core rules; see 26_supplement_conversion.md)
- Sudden Death default for background NPCs: <yes / no> (the GM applies it at the start of each fight and says so; to use the other setting for one fight, the GM asks the player first)
- Fumbles: <drop weapon (p. 165) / Oops! Table> (chosen once per campaign)
- Standing orders (player's own words): <none, or each order quoted, and "paused" if paused>

## Current situation
- Session number: <n>
- Session status: <in progress / ended>
- Saved at: <session n, in-game date and time>   (the character sheet carries the same line)
- Fortune at next session start: <restore / no restore>   Short sessions in a row: <n>   (set at "end session"; applied only at the first scene after it, while Session status is "ended"; 13_corruption_mutation.md, When the Session Ends)
- End-of-session effects done: <e.g. Corruption Test for greatest exposure: Minor, passed>
- Fortune now: <n> of <max>
- In-game date and time (Imperial calendar, p. 289): <e.g. Backertag, 12 Sigmarzeit 2512, evening>
- Location: <place, region>
- Immediate situation: <one or two sentences: where the character is and what is happening>
- Active threats: <who or what is hunting or opposing the character>

## Adventure progress (published adventures, e.g. [EiS] Enemy in Shadows)
- Adventure: <none / Enemy in Shadows>   Solo mode: <companions / several PCs / scaled encounters>
- Current chapter and scene: <e.g. Ch 2 · Inn of the Seven Spokes>
- Flags set: <EiS.flag_name, EiS.flag_name, ...> <!-- A flag whose name holds an NPC name the character has not learnt goes in Secrets until they learn it; never print such a flag in a Logged line. -->
- Clues found (and by whom): <clue: where found>
- Key NPC states: <name: alive/dead, attitude, where>
- Adventure clock: <in-game date, e.g. 26 Jahrdrung 2512 (EiS Day 1); days left before scheduled events>

## Party
- <Player character name> (see character sheet)
- Companions, hirelings, animals: <name, role, key stats or bestiary entry, current Wounds, money, XP current/spent/total for each Henchman>

## Open threads and quests
- <thread>: <what is known, what is next>

## Important NPCs
<!-- Player-facing: no NPC Skills, Characteristics, Wounds or builds here (those go in Secrets). -->
| Name | Who they are | Attitude to party | Notes |
|---|---|---|---|

## Places visited
- <place>: <what happened, anything left behind>

## GM rulings (not in the rules)
<!-- Player-facing: no NPC stats here; NPC builds go in Secrets. -->
- <ruling and the situation it covers>

## XP awarded
| Session | Reason | XP |
|---|---|---|

## Session summaries
### Session <n>
- <bullet summary of key events>

## Secrets (GM only — player agrees not to read)
<!-- Record only what the GM decided in play (NPC builds, rulings, hidden rolls). Never copy a published adventure's own secrets here: name villains by role and point to the adventure files. -->
- <hidden plot facts, NPC motives, upcoming events>
```
