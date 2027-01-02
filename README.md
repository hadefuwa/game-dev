# game-dev

A small knowledge base on game design, game feel, visuals and retention, written so that you can hand it to an AI coding agent while building a game.

"Make the combat feel better" leaves an AI guessing. "Add 60 ms of hit stop, scaled by damage, following `combat-feel.md`" gives it something it can build and you can check.

- [Contents](#contents)
- [Set up your AI agent](#set-up-your-ai-agent)
- [The workflow](#the-workflow)
- [Prompts to copy](#prompts-to-copy)
- [Where the notes disagree](#where-the-notes-disagree)
- [What the AI can't judge](#what-the-ai-cant-judge)

## Contents

### Design and planning
| File | What's in it | Source |
|---|---|---|
| [Game design on one page](game-design-one-pagers.md) | System index plus 18 one-page design lessons: progression, maps, economy, rules, playtesting | [@1DavidNorman](https://x.com/1DavidNorman/status/2138721824376512559) |
| [Five systems to check](systems-checklist.md) | Core loop, daily loop, economy, progression and stuck players | [@leolee_log](https://x.com/leolee_log/status/2139064203847831914) |

### Game feel and combat
| File | What's in it | Source |
|---|---|---|
| [12 game feel tricks](game-feel-tricks.md) | Hit stop, screen shake, coyote time, input buffering and more | [@boilerplatedev](https://x.com/boilerplatedev/status/2138417351036985623) |
| [12 combat feel parameters](combat-feel.md) | Timings for hits, knockback, sound, enemy tells and kill confirms | [@leolee_log](https://x.com/leolee_log/status/2138710512137597047) |
| [36 ways to put emotion in the controls](emotion-in-controls.md) | Making actions express grief, mastery, suspense and more | [@1DavidNorman](https://x.com/1DavidNorman/status/2139138691150889448) |
| [8 engineering techniques](engineering-techniques.md) | Pooling, fixed timestep, camera follow, spatial partitioning, state machines | [@wojakcodes](https://x.com/wojakcodes/status/2139006227896291672) |
| [20 smart enemy tricks](smart-enemy-tricks.md) | Fair attacks, flanking, suspicion, morale and enemies that adapt | [@Legrainx](https://x.com/Legrainx/status/2139043991522082892) |

### Look and polish
| File | What's in it | Source |
|---|---|---|
| [Stop AI games looking cheap](ai-games-look-cheap.md) | 12 fixes for style, colour, fonts, sound and first-time experience | [@leolee_log](https://x.com/leolee_log/status/2138579163963633759) |
| [3D visual prompts](3d-visual-prompts.md) | Lighting, depth and material tricks for 3D scenes | [@leolee_log](https://x.com/leolee_log/status/2138494356038250517) |
| [Realistic 3D scenes](realistic-3d-scenes.md) | Skin, shop windows, weathered walls and patterned sunlight | [@Cardgames](https://x.com/Cardgames/status/2138453285317083631) |
| [20 visual tricks](visual-tricks-ai-games.md) | Colour, fog, weather, speed, interface and hit effects | [@ericdjav](https://x.com/ericdjav/status/2138976034402062694) |
| [20 camera tricks](camera-tricks.md) | Framing for cutscenes, trailers and in-game cameras | [@0xclayo](https://x.com/0xclayo/status/2139119777423708246) |

### Retention and product
| File | What's in it | Source |
|---|---|---|
| [10 player retention hooks](player-retention-hooks.md) | Reasons for players to come back | [@leolee_log](https://x.com/leolee_log/status/2138731920565702669) |
| [20 product psychology principles](product-psychology-principles.md) | Behaviour principles for products, not only games | [@Abdraza33602160](https://x.com/Abdraza33602160/status/2138402020180582413) |

## Set up your AI agent

**1. Put the notes where the agent can read them.** If your game is a git repository, run this in its root:

```bash
git submodule add https://github.com/hadefuwa/game-dev docs/game-dev
```

If you use a chat window instead of a coding agent, attach or paste only the file you need.

**2. Tell the agent when to use them.** Add this to your game's `CLAUDE.md`, `AGENTS.md` or whichever instruction file your agent reads:

```markdown
## Game design notes
Reference notes live in docs/game-dev/. Read docs/game-dev/README.md first,
then only the files that match the task.

- Name the file and card you are applying before you change anything.
- Make one change at a time, so I can test it.
- Put timings, strengths and odds in one config file, not scattered in code.
- Treat the numbers in the notes as starting points, not facts.
- Don't add a feature just because a note describes it.
- Tell me what I need to check by playing the game.
```

## The workflow

| Step | Ask the AI to | Notes to use |
|---|---|---|
| 1. Map | List your game's systems and wait for you to choose some | [One-pagers](game-design-one-pagers.md) |
| 2. Design | Draw the chosen systems and flag missing rules | [One-pagers](game-design-one-pagers.md), [five systems](systems-checklist.md) |
| 3. Feel | Fix the foundations, then improve one core action | [Engineering](engineering-techniques.md), [game feel](game-feel-tricks.md), [combat](combat-feel.md), [emotion](emotion-in-controls.md), [enemies](smart-enemy-tricks.md) |
| 4. Look | Audit style, colour, fonts and lighting | [Polish](ai-games-look-cheap.md), [3D](3d-visual-prompts.md), [realism](realistic-3d-scenes.md), [visual tricks](visual-tricks-ai-games.md), [camera](camera-tricks.md) |
| 5. Return | Pick no more than three hooks that suit the game | [Retention](player-retention-hooks.md), [psychology](product-psychology-principles.md) |
| 6. Test | Turn your playtest notes into the smallest fix | [One-pagers, lesson 18](game-design-one-pagers.md#18-test-the-page-without-narrating-it) |

Get the core action feeling good before working on retention. A reason to come back does little for a game that isn't fun yet.

## Prompts to copy

**Find the gaps in your design**
```text
Read docs/game-dev/game-design-one-pagers.md. Index my game's systems by ID,
rule, inputs, outputs and open questions. Don't draw anything yet. Ask which
IDs I want, then wait.
```

**Audit the game feel**
```text
Read docs/game-dev/game-feel-tricks.md and combat-feel.md. For my main attack,
make a table: effect, do we have it, current value, suggested value, file to
change. Don't edit code until I pick the rows.
```

**Add one effect properly**
```text
Add hit stop from docs/game-dev/combat-feel.md. Put the duration in the config
file with an on/off switch, so I can compare. Tell me how to test it.
```

**Stop it looking cheap**
```text
Read docs/game-dev/ai-games-look-cheap.md. Take screenshots of every screen,
score each against the 12 cards and list the five worst problems. Fix nothing
yet.
```

**Light a 3D scene**
```text
Read docs/game-dev/3d-visual-prompts.md and realistic-3d-scenes.md. For this
scene, suggest three changes, with their performance cost on my target device.
Make them one at a time, with before and after screenshots.
```

**Think about retention**
```text
Read docs/game-dev/player-retention-hooks.md. Pick up to three hooks that fit
this game. For each, say why, what it would take to build and how it could
annoy players. Wait for my choice.
```

**Check the five core systems**
```text
Read docs/game-dev/systems-checklist.md. Check my game against one system at a
time, starting with the core loop. For each finding, name the file or value that
shows it, then suggest a fix.
```

**Give an action some emotion**
```text
Read docs/game-dev/emotion-in-controls.md. The moment I describe should feel a
certain way. Suggest two entries that fit, the smallest prototype of each and
the playtest question. Wait for my choice.
```

## Where the notes disagree

The files come from different authors. Choose one value, keep it in your config and tune it by playing.

| Setting | [Game feel](game-feel-tricks.md) | [Combat feel](combat-feel.md) |
|---|---|---|
| Hit stop | 3 to 6 frames (50 to 100 ms at 60 fps) | 30 to 90 ms |
| Screen shake fade | Within 0.5 s | 150 ms ([engineering](engineering-techniques.md) says 100 to 300 ms) |
| Attack wind-up | Enemy 0.3 to 0.8 s, player under 0.1 s | 80 to 120 ms, plus a 300 ms cue before big enemy attacks |
| Critical damage numbers | Red | Gold (red is kept for damage to the player) |
| Sound pitch variation | About 5% | 5% ([engineering](engineering-techniques.md) says up to 10%) |

## What the AI can't judge

- **Feel and fun.** An agent can set a timing but can't feel it. Play each change with it on and off.
- **Real players.** Watch someone new play without explaining anything.
- **Performance.** Check effects such as particles, fog and blur on the slowest device you support.
- **Comfort.** Offer switches for screen shake, flashes and motion blur.
- **Player trust.** Limited-time events, random drops and streaks can feel manipulative. Check the rules of your store and audience, especially if children play.

## A note on accuracy

These are condensed notes in different wording from the original posts. Their numbers, statistics and game examples are the authors' claims and have not been checked.
