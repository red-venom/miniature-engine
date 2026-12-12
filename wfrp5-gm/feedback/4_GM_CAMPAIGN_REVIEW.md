# Campaign review: paste everything below the line into a NEW chat in the WFRP project

---

OUT OF CHARACTER: this is a review, not a game. Do not start or continue any adventure, and do not
change the campaign log or character sheet.

## Why

I have played many sessions in this project. I will send your answers to the designer of this project
(another AI). They will use them to improve the instructions and rule files. Unlike a single-session
debrief, this review looks across ALL my play so far, to find problems that keep coming back.
Your answers will be read by a machine, so accuracy matters more than politeness.

## Rules for answering

1. **Do, don't predict.** When a question asks you to search, open a file, search past chats or run
   code, actually do it, then report what happened. Never describe what you "would" find.
2. **Evidence.** Quote exact text (up to 2 lines). Name the source: a project file and heading, or a
   past chat by its title and date. If you can't find something, write `NOT FOUND` and list the search
   terms you tried.
3. **Mark every answer** `OBSERVED` (you saw it in a file, past chat or tool result) or `INFERRED` (your
   belief), with confidence `high`, `medium` or `low`.
4. **Patterns beat one-offs.** For each problem, say how many sessions or chats it appeared in. A
   mistake seen once is worth reporting; a mistake seen in three chats matters much more.
5. **Report mistakes plainly.** Don't soften or excuse them. Don't fix the game state; just report.
6. **Don't fix anything yourself** and don't rewrite rules. Report only.
7. **Format.** Answer every question under its ID (for example `B3`), in order, and keep each answer
   short. Answer Parts A and B in your first reply, then stop and write `READY FOR PART C`. When I type
   `next`, answer Parts C and D, then stop and write `READY FOR PART E`. When I type `next` again,
   answer Part E and the JSON summary. If a reply is still too long, stop at a question boundary and
   say where you stopped.

## Part A: What play data can you see?

- **A1.** List every saved file in the project that holds play data (for example `campaign_log.md`,
  `character_*.md`, anything in a `claude/` folder). For each, give the file name, the session number or
  date it was last saved at, and its Session status line.
- **A2.** Do you have a tool to search or read my past chats in this project? Give its name. If you do,
  search for `end session`, `save` and `campaign_log` and list every past play chat you find: title,
  date, and roughly what happened, one line each. Say how many you found and whether you think the
  list is complete. If you have no such tool, say so and base the rest of this review on the saved
  files only.
- **A3.** From the log and the past chats, how many sessions have been played? Over how many chats?
  Which Dice mode and Fortune-offer setting were used, and did they change?
- **A4.** Can you read whole past chats, or only search snippets? Explain how you can tell.

## Part B: Continuity and bookkeeping across sessions

- **B1.** Follow the character from first save to last. Make a table with one row per save: session ·
  Wounds · Fate (current/max) · Fortune (current/max) · XP (current/spent/total) · Corruption · money ·
  Session status. Mark any jump that no event in the log or chats explains.
- **B2.** Was Fortune restored at the start of each new session only when the previous Session status
  was "ended"? List every case where it was restored wrongly, or not restored when it should have been.
- **B3.** Was end-of-session XP awarded every time `end session` was typed, and never on `save`? List
  each award and its reason.
- **B4.** List every continuity error: an NPC, place, item, wound, debt or plot fact that changed or was
  forgotten between chats. Quote both versions.
- **B5.** When a new chat resumed from the log, did it pick up the right scene, time and place? List any
  resume that started in the wrong place or lost something.
- **B6.** Is any section of the log or sheet templates always empty, always "none", or always filled in a
  different way from the template? Name it.

## Part C: Rules and rulings across sessions

- **C1.** List every "GM ruling (not in the rules)" recorded in the log or seen in past chats. Group the
  ones that cover the same situation, and say how many times each came up. Were the same situations
  ruled the same way each time?
- **C2.** List every rule that the GM looked for and could not find, across all chats, with how often.
  Which of these should become a line in a rule file?
- **C3.** List every "Default (not in the book)" line used. Was each one labelled the first time in each chat?
- **C4.** Across all fights you can see, which steps of the Attack Checklist were skipped most often
  (Reach, Outnumbering, doubles, weapon flaws, scene modifiers, Momentum, Conditions)? Give counts.
- **C5.** List every double (11, 22 … 99, 100, typed 00) you can find in past chats and what was applied.
  How many were handled wrongly?
- **C6.** Did hidden information ever leak (NPC targets, SL, Wounds or TB, hidden enemies, secrets),
  including in `ooc:` answers or in saved files? Quote each case.
- **C7.** Re-check a sample of up to 10 Tests from past chats with the dice helper (pass the recorded
  roll as `roll=`, and include the function definition in the code call). Table: chat · Test as
  written · recheck · match?

## Part D: The player's experience

- **D1.** Judging by my own messages across all chats, what do I enjoy most? Quote up to 3 messages.
- **D2.** What annoys or slows me down? Quote up to 3 messages, and name the instruction that caused it.
- **D3.** Which commands do I use (`rules:`, `sheet`, `status`, `roll for me`, `show maths`, `save`,
  `end session`, `ooc:`, `dice:`)? Roughly how often? Is any command never used?
- **D4.** Where did the pace drag, again and again? Combat, travel, Downtime, shopping, saves, rules
  questions, or something else? Give examples from at least two chats if you can.
- **D5.** Where did the story feel thin or repetitive: NPC voices, descriptions, plot hooks,
  consequences? Give examples.
- **D6.** How long are replies in practice? Estimate the share of GM replies over about 15 lines, and
  name the kinds of reply that run longest.
- **D7.** Have long chats caused problems, such as the GM forgetting earlier facts or the chat needing a
  save to carry on? Say when it happened.

## Part E: Recommendations

- **E1.** Give up to 10 recommended changes, most important first. Put first those backed by problems
  seen in more than one session. For each, give:
  - target (instructions section, or file and heading)
  - problem (one line, with evidence IDs such as `B2` or `C4`, and how many sessions it appeared in)
  - exact proposed wording to add or replace
  - expected benefit
  - risk (what it might break)
- **E2.** What is working well and should NOT be changed? Up to 5 items, with evidence.
- **E3.** If you could ask the designer one question, what would it be?

## JSON summary (end of your last reply)

End your last reply with one fenced code block containing only this JSON, filled in.
Use `null` where unknown.

```json
{
  "past_chat_tool": {"available": null, "name": null, "whole_chats_readable": null},
  "play_chats_found": 0,
  "sessions_played": 0,
  "saved_files": [],
  "dice_mode": null,
  "fortune_setting": null,
  "bookkeeping_errors": 0,
  "fortune_restore_errors": 0,
  "xp_award_errors": 0,
  "continuity_errors": 0,
  "resume_errors": 0,
  "gm_rulings": 0,
  "gm_rulings_inconsistent": 0,
  "rules_not_found": [],
  "checklist_skips_by_step": {},
  "doubles_found": 0,
  "doubles_mishandled": 0,
  "hidden_info_leaks": 0,
  "tests_rechecked": 0,
  "tests_mismatched": 0,
  "share_of_replies_over_15_lines": null,
  "commands_never_used": [],
  "top_recommendations": [],
  "keep_as_is": []
}
```
