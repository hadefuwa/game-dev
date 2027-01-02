# 20 tricks for enemies that seem smart

Source: [post by Legrain (@Legrainx)](https://x.com/Legrainx/status/2139043991522082892), 1 Jan 2027. The cards themselves are signed @molodoykiskaeb.

Condensed, in different wording. The post says the numbers are already tested; we have not checked that, or the claims about the games named, so tune them in your own game.

## Looking smart

### 1. Tougher looks smarter (Halo)
Give enemies time and reason to show choices. The card reports "very intelligent" ratings rising from 8% to 43% in playtests with tougher enemies.
- Survive about 5 s of the player's real damage (a leader 10 s).
- Kill a player standing in the open in about 6 s.
- On sight and every 1.5 s, make a visible choice: cover, dodge, throw, shout or retreat.
- Avoid: extra health alone.

### 2. Say the plan out loud (F.E.A.R.)
- Voice line 0.3 s before the action, answered by a second enemy within 1 s.
- At least 3 s between exchanges; play only the most important.
- Lines can explain failure, and the last survivor calls for backup.
- Avoid: random shouting.

### 17. Everyone has a name (The Last of Us Part II)
- Unique first names per level, used in calls and warnings.
- A friend within 20 m shouts the name 0.5 to 1.5 s after a death; a close one pauses 2 s or charges.
- Avoid: names floating over heads.

## Playing fair

### 3. The fair ambush (Half-Life)
- If unseen for 5 s and then found from behind, signal for 1.2 s before the first shot.
- Skip the signal if the player is already looking.

### 4. The first bullet misses (BioShock)
- Miss by 0.5 to 1 m where the player is looking, with visible sparks.
- Second shot 0.6 s or more later at 30%, then +10% a shot up to 70%.
- Reset after 5 s unseen.

### 10. Take a ticket (DOOM 2016)
- 2 melee and 3 ranged attack tokens, returned 0.5 s after an attack.
- A visible enemy may steal a token from an off-screen one that hasn't started.
- The rest circle and roar rather than stand still.

### 12. Run, but not far enough (Spec Ops: The Line)
- Enemies within 5 m of a grenade shout after 0.4 s and run at 4 m/s, stopping 5 m from it.
- Blast radius 7 m, 2.5 s fuse, damage falling from 100% to 30%, blocked by walls.
- One in five gets fully clear.

## Tactics

### 5. Four hunters, four plans (Pac-Man)
- One targets the player, one 4 tiles ahead, one doubles a line from the first through a point 2 tiles ahead, one chases only beyond 8 tiles.
- Every 20 s all retreat to corners for 7 s.

### 8. The wide flank (The Last of Us)
- One flanker only. Cells in the player's view (60°, 25 m) cost 10 times more to path through.
- Goal 4 m behind the player, repath every second; others keep shooting.
- If the player watches the flanker for 1 s, pass the role on.

### 14. Pin them down (Killzone)
- Shoot where a hidden player would lean out (within 2 m), not at the cover.
- Bursts of 5 with 1 s gaps for 6 s while another enemy advances.
- A player leaning out during a burst is hit half the time.

### 19. The wounded man (Far Cry 2)
- 40% fall wounded and call for help, once per enemy.
- A friend within 15 m drags them to cover at 1 m/s, tends them 5 s and cannot shoot.
- The wounded one returns at half health; nobody comes while the player is within 5 m.

## Adapting to the player

### 6. Punish the sip (Elden Ring)
- React to the visible drinking animation within 12 m, not the button press.
- Respond after 0.25 s with one long attack landing 0.7 s later. Drink 1.6 s, heal at 1.2 s.
- At most once every 10 s, never during or within 2 s of the boss's own attack.

### 7. They bought helmets (Metal Gear Solid V)
- A tactic used in over half a mission goes up a level (max 6); unused ones drop.
- Each level gives 12% of guards the counter, visible from 50 m.
- Always leave one of the player's tricks working.

### 11. You taught them that (ECHO)
- Enemies start with walk, look and grab, and learn what they see you do.
- A 20 s blackout every 4 minutes applies the changes and records nothing.
- Show learned skills as icons.

### 13. Your ghost (Splinter Cell: Conviction)
- Show an outline at your last known position; enemies act only on that.
- Fire for 3 s, send two, then search within 15 m for 20 s.

## Awareness and mood

### 9. Kill the leader (Halo)
- One obvious leader per 4 to 8 small enemies, courage 0 to 100.
- Seeing the leader die costs 70, a friend 15. Below 40 they flee for 6 s, then recover to 60.

### 15. Fear spreads (Batman: Arkham Asylum)
- Shared fear 0 to 100: +10 per missing guard, +10 when the body is found, -1 every 10 s.
- Under 30 patrol alone, from 30 in pairs, from 70 back to back and shooting at noises.

### 16. The missing report (Metal Gear Solid 2)
- Guards radio in every 60 s. After two unanswered calls 5 s apart, a team of three arrives 30 s later and searches 60 s.
- The team goes to the guard's post, not to the player.

### 18. Almost seen (Thief)
- Suspicion 0 to 100: look at 30, walk over at 60, attack at 100.
- In full light it rises 100/s within 5 m, 40 at 10 m, 10 at 20 m, scaled by light level.
- Falls 10/s when unseen.

## A living world

### 20. Life without you (S.T.A.L.K.E.R.)
- Characters have goals: find, carry, trade, rest.
- Full AI within 150 m; beyond that a dot on a road graph updated once a second, with fights settled by dice.
- Switch back to simple at 180 m, and report news by radio.

## Using these with an AI

```text
Read smart-enemy-tricks.md. My game is [genre, camera, enemy types]. Pick three
tricks that fit, say what my code needs for each, and put every number in a
config file. Build one and tell me how to test it. Wait for my choice first.
```
