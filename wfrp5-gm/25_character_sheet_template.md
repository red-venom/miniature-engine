# Character Sheet Template

Based on the 5th edition character sheet (pp. 377–378). The GM keeps this up to date and outputs it
on `sheet` or `save`. The player saves it as `character_<name>.md` in the project.

Hit locations (reverse the digits of the successful attack roll, p. 164; see `10_combat.md`): 01–09 Head · 10–24 Left (secondary) arm ·
25–44 Right (primary) arm · 45–79 Body · 80–89 Left leg · 90–00 Right leg.

Money: 1 Gold Crown (GC) = 20 Silver Shillings (SS) = 240 Brass Pennies (d). Normalise money on every save
(12 d = 1 SS, 20 SS = 1 GC).

Output every section, writing "none" if empty.

```
# <Name>

- Saved at: session <n>, <in-game date and time>   Session status: <in progress / ended> (same as the campaign log)

## Identity
- Species: <...>   Class: <...>   Appearance: <...>
- Career: <career> — Level <1–4>: <level title>   Status: <Brass/Silver/Gold n>
- Career path history: <earlier careers and levels>
- Personal ambition: <...>   Party ambition: <... or "none (solo)">
- Known languages: <...>

## Characteristics
| | WS | BS | S | T | I | Ag | Dex | Int | WP | Fel |
|---|---|---|---|---|---|---|---|---|---|---|
| Initial | | | | | | | | | | |
| Advances | | | | | | | | | | |
| Current | | | | | | | | | | |
| Bonus | | | | | | | | | | |
Career characteristics this level: <list>
Initial = rolled 2d10 + species modifier + creation points + any Talent +5 (Savvy, Suave, Nimble-fingered,
Very Strong and so on; the p. 24 sample puts these in Initial). Advances = +5 per Characteristic Advance
bought with XP only. Current = Initial + Advances, always.

## Fate and Fortune
- Fate: <n>   Fortune: <current>/<max>  (max = species Fortune, +1 if the first species roll was accepted,
  +1 per Luck Talent (max +3), plus or minus temporary event effects)

## Movement
- Movement <M> · Walk <M×2> · Run <M×4>

## Wounds
- Max Wounds = SB <n> + 2×TB (<n>) + WPB <n> (+TB if Hardy) = <total>
- Current Wounds: <n>
- Critical Wounds and Injuries: <list with effects and healing progress>
- Conditions: <list>

## Experience
- Current XP: <n>   Spent: <n>   Total: <n>
- Career Advancement Tracker (level <n>): <boxes ticked> / <10, 12 or 14 needed> (one box per career
  Characteristic or Skill Advance, career Talent, or next-level Trapping acquired)

## Skills (Characteristic · Advances · Total)
- Basic: Art (Dex); Athletics (Ag) <adv> <total>; Bribery (Fel); Charm (Fel); Charm Animal (WP); Climb (S);
  Consume Alcohol (T); Cool (WP); Dodge (Ag); Drive (Ag); Endurance (T); Entertain (Fel); Gamble (Int);
  Gossip (Fel); Haggle (Fel); Intimidate (S); Intuition (I); Leadership (Fel); Melee (Basic) (WS);
  Melee (other) (WS); Navigation (I); Outdoor Survival (Int); Perception (I); Ride (Ag); Row (S);
  Stealth (Rural/Urban/Underground) (Ag)
  [List only skills with advances, plus their totals. Untrained basic skills use the bare Characteristic. If an old sheet gives totals only, Advances = (total - Characteristic) / 5 and say so once.]
- Advanced (only if trained): <skill (spec) · char · adv · total>

## Talents
Doom (from the Doomed Talent): <text>
| Talent | Times taken | Effect summary |
|---|---|---|

## Spells and Prayers
| Name | CN | Range | Target | Duration | Notes |
|---|---|---|---|---|---|

## Armour (AP by location)
| Head | L arm | R arm | Body | L leg | R leg | Shield |
|---|---|---|---|---|---|---|
Armour worn: <name, locations, AP, qualities, Enc>

## Weapons
Use each weapon's exact name from `20_equipment_prices.md` (Sword, Hand Weapon, Dagger, Halberd ...), never
"Hand Weapon (sword)", because qualities and flaws differ.
| Name | Group | Enc | Range/Reach | Damage | Qualities and Flaws |
|---|---|---|---|---|---|
Ammunition: <type and count>

## Trappings
- <item> (Enc <n>)
- Encumbrance total <n> / Max <SB+TB, adjusted by Talents such as Sturdy and Strong Back> (worn armour, clothing, a strapped-on
  backpack and a slung sling bag count Enc −1 each;
  see `20_equipment_prices.md`) · Effect: <none / overburdened ...>

## Wealth
- <n> GC · <n> SS · <n> d

## Corruption and Mutation
- Corruption Points: <n>   Mutations: <list with effects>

## Religion
- Deity / cult: <...>   Sin Points: <n>   Blessings / Miracles known: <...>

## Notes
- <contacts, debts, reputations, enemies, property>
```
