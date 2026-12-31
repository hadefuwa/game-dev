# Game design on one page: tips

Source: [post by David Norman (@1DavidNorman)](https://x.com/1DavidNorman/status/2138721824376512559), 31 Dec 2026. The method is Stone Librande's "One Page Designs".

These are condensed notes on the post's 19 illustrated pages, in different wording from the originals. The "Prompt" lines are paraphrases to adapt and paste into an agent.

Fuller walkthrough by the same author: <https://davidnorman.dev/game-one-pagers/>

## The workflow behind every page

1. Have the agent index the game's systems first.
2. It asks which ones you want drawn (one, several, the whole-game map, or all).
3. It waits for your answer, then draws only those.

## Start here: index the game systems

- One page can cover the whole game, or linked pages can show how each part works.
- Index each system with an ID, the rule it owns, where its output goes and the question its page answers.
- To find page boundaries, trace a session. Keep rules together when they answer the same question, and split where one system hands a result to another.
- Name the owner of each rule, so you know what a change affects.
- A whole-game overview should show the goal, the repeated actions, how players recover and what changes over time.

**Prompt:** Index my game by ID, system, rule, inputs, outputs and page question. Flag gaps, ask which IDs to draw, then wait.

## 1. Anatomy of a game one-pager

- Give each page one reader and one decision.
- Include: reader and revision date, a title phrased as a question, one main drawing, a comparison that varies a single value, and a proposed change to test.
- A vague complaint ("it feels unfair") means a different question for a level designer, UI designer or tester.
- Cut anything the reader doesn't need to check the answer.
- Hand it over without explaining it, have them circle where they hesitate, then redraw that part.

**Prompt:** List my systems with IDs and dependencies and wait for my choice. For each, draw its question, show two cases and label the links.

## 2. Map player progression

- Use a branching timeline: read up for later milestones, across to compare choices.
- Write the player's question and estimated elapsed time at each stage.
- Draw the shared opening first, give each specialty a column and merge columns where paths cooperate.
- Draw an arrow only for a real requirement. Independent choices sit side by side.
- Look for timing conflicts, such as an item promised before its ingredient exists.

**Prompt:** Map the chosen progression path with elapsed times and system IDs. Flag prerequisites that arrive too late.

## 3. Choose the right diagram

| The reader needs to | Draw | Label |
|---|---|---|
| Decide | Flowchart fork | Both outcomes |
| Notice | Storyboard sequence | Visible feedback |
| Travel | Time-and-space map | Time at each stop |
| Track stock | Resource-flow network | Units per transfer |
| Compare | Interaction grid | What each pair does |

- Start with the verb: what must the reader trace, compare or predict?
- Try two quick sketches and keep the one where someone can point to the answer.
- Split the page when the reader or the decision changes.

**Prompt:** Sketch two views for [reader] answering [question], trace one case on each and keep the clearer one.

## 4. From a paper sketch to a screen

- Show two states side by side: what changes, what the player sees and how to continue.
- Circle the first thing tapped and link it to every control that must react. Keep controls in the same place across states.
- Keep preview values separate from saved values.
- Test the exact limit (`<=` versus `<`), and tap twice to check nothing counts twice.
- Disabled controls should say how to recover ("store the rope", not "pack full").

**Prompt:** Draw [screen] before and after [action] with trigger, saved value, preview, disabled message and recovery. Test below, at and above the limit, then repeat the input.

## 5. Show a loop that changes

- Ask what is different on the next pass, and write the value that travels back to the decision.
- Include the cue (input), check (stored value), response (visible action) and return (new value).
- Label both branches with real values.
- Run the loop twice and check no state is a dead end.

**Prompt:** Draw a loop for [mechanic], trace two turns from [start] and flag any state with no way back.

## 6. Route every entrance and exit

- When several screens launch one activity, draw the activity once and record where the player started.
- List what to restore for each entrance (position, selected item, unsaved edits).
- Cross every start with every ending (win, fail, cancel).
- Keep "where to return" separate from "whether to reward".
- Check that replays don't pay twice and previews pay nothing.

**Prompt:** List every entry to and exit from [activity]. For each combination give the return screen, restored state and reward.

## 7. Put the mission on the map

- Pair a map with a numbered objective list using the same numbers. Letter the optional stops.
- Mark entry, goal and every place that changes what the player can do.
- Walk the route backward from the goal: is each key reachable before its lock?
- Draw the return trip as its own line and check it still works (does the gate stay open?).

**Prompt:** Map [mission] out and back, tracking keys, locks and optional stops. Flag any objective that requires itself.

## 8. Put time under the terrain

- Put a time strip under the route map, one row per path, with shared landmarks lined up.
- Record both time per leg and total time since the start.
- Look for shortcuts that skip an item needed later, then try one repair and recalculate.
- Treat times as estimates until playtested.

**Prompt:** Align a map of [level] with one time row per path, mark tools gained and required, and try one repair.

## 9. Compare two possible futures

- Start both from an identical map and resources, then change one decision.
- Keep scale and camera fixed and compare snapshots at matching times.
- Write the expected consequence first, including what number would prove you wrong.
- Subtract local demand from production to find shortages and possible trades.

**Prompt:** Compare two strategies from [start] at three matching times, mark the first difference, calculate shortages and show one feasible trade.

## 10. Storyboard the change in play

- Each panel shows a player action, the visible response and a time budget.
- Keep a panel only when the player gets a choice, sees a result or reuses a skill. Camera moves can wait.
- Teach with a marker, then repeat the skill without it.
- Watch the first unhinted attempt and replace estimates with observed times.

**Prompt:** Storyboard [skill] in six beats with input, result and seconds, add an unhinted second use and name one behaviour to watch.

## 11. Draw a fair attack

- Pair a top-down range drawing with a frame strip: warning, reaction delay, escape, hit check, recovery.
- State what counts as a hit, including whether the boundary counts.
- Calculate distance covered: (hit frame - delay) / frame rate x speed.
- Count from when the warning becomes visible.
- A mathematically possible dodge can still feel unfair, so measure when real players notice and move.

**Prompt:** Draw [attack] to scale with a frame strip, calculate clearance, test exact contact and list what a playtest must verify.

## 12. Follow one resource to its limit

- Put rates on arrows and storage limits on buildings.
- Use one time unit: stock change = deliveries - departures.
- Find where stock piles up and when work stops.
- Break one link (stop the cart), then test each alternate route (export, import) on its own.

**Prompt:** Draw [resource] from source to use with rates, limits, conversions and side effects, then switch off one link and recalculate.

## 13. Plan a roster with a matrix

- Places down the side, roles across the top, a verb in every cell.
- Read a row to see what a player meets, and a column to see how a job varies.
- Mark deliberate gaps (dash) separately from missing designs (question mark).
- Check whether repeated behaviour helps familiarity or just adds nothing.
- Check silhouettes are tellable apart without labels.

**Prompt:** Cross [places] with [roles], mark deliberate and missing gaps, flag repeats and draft one missing brief.

## 14. Find missing interaction rules

- Actions down the side, targets across the top, the resulting state in each cell.
- Check same-type pairs, then reverse each pair, since order can change the result.
- Keep three cases distinct: "no change" (valid), dash (cannot target), question mark (undecided).
- Never fill an undecided cell by guessing. Ask the designer.
- Turn confirmed cells into tests.

**Prompt:** Cross [actions] with [targets], check same-type and reversed pairs, and turn confirmed cells into tests.

## 15. Show thresholds and branches

- Say whether a number means "spend this much" or "reach this total".
- Show who earns points, what carries over and how many branches can be picked.
- Show what each choice locks out.
- Test below, at and above every threshold, and check nothing is granted twice.

**Prompt:** Diagram [upgrade] with owner, earning event, thresholds and carry-over, compare branches at equal cost and check duplicate grants.

## 16. When a grid gets too big

- A compact shape (such as a triangle) can show which outcomes are truly distinct.
- Merge two recipes only if both the result and the future choices match.
- Keep the full table for checking.
- Try to break the shortcut with one exception before relying on it.

**Prompt:** List every ordered recipe for [system], compare effects and next actions before merging, and keep a lookup for exceptions.

## 17. Give each system its own page

- Split when a system makes its own decision.
- Keep an overview that answers the top-level question, with a detail page per system.
- Label the values and units crossing each link, including links to pages you didn't draw.
- Change one input and trace the effect through the linked pages.

**Prompt:** Draw only the selected IDs with one owner per rule, label every link, then change one input and trace its effects.

## 18. Test the page without narrating it

- Give a fresh reader the page and a question, then stay quiet.
- Ask them to predict a result or trace a route, and note their first hesitation or question.
- Tell apart a drawing problem (missing label) from a game problem (broken rule).
- Revise, date it and ask someone new. Then playtest, since the page can't tell you if it's fun.

**Prompt:** Read only this page, answer [question] step by step citing labels, stop at the first missing rule, and separate drawing fixes from gameplay changes.
