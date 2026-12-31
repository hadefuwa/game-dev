# 12 game feel tricks

Source: [post by Artun (@boilerplatedev)](https://x.com/boilerplatedev/status/2138417351036985623), 30 Dec 2026.

Condensed notes on the post's 12 cards, in different wording from the originals. The "Prompt" lines are paraphrases to adapt and paste into an AI.

## 1. Hit stop
Freeze briefly on contact so the player feels the hit connect.
- Pause attacker and target together.
- Heavier hits pause longer.
- Keep reading input during the freeze.
- Seen in: Street Fighter.
- Avoid: pausing on every minor event.

**Prompt:** Freeze attacker and target for 3 to 6 frames on hit, scaled by damage, while still reading input.

## 2. Screen shake
Jolt the camera when something big happens.
- Scale with the event (small for shots, large for explosions).
- Fade out within half a second.
- Offer an off switch for motion sickness.
- Seen in: Nuclear Throne.
- Avoid: constant shaking.

**Prompt:** Add camera shake with strength and duration settings, small for shots, big for explosions, quick fade and a toggle.

## 3. Coyote time
Allow a jump just after walking off a ledge.
- About 0.1 s of grace.
- One jump only; it ends after jumping or landing.
- Keep it invisible.
- Seen in: Celeste.
- Avoid: a window so long it feels like floating.

**Prompt:** Allow jumping for 0.1 s after leaving a ledge; reset on landing and clear after a jump.

## 4. Squash and stretch
Deform characters to show speed and impact.
- Stretch along fast movement.
- Squash for a few frames on landing.
- Preserve volume (taller means thinner).
- Seen in: Cuphead.
- Avoid: using it on walls or UI.

**Prompt:** Scale the player sprite with velocity, squash on landing and keep width x height constant.

## 5. Input buffering
Remember an early button press and use it as soon as it is allowed.
- Hold the press for about 0.1 to 0.15 s.
- Fire on the first possible frame.
- Clear it after use.
- Seen in: Tekken.
- Avoid: a long buffer that fires stale presses.

**Prompt:** Buffer jump and attack presses for 0.12 s, run them on the first free frame, then clear.

## 6. Anticipation
A short wind-up before big actions makes them readable.
- Crouch, pull back or glow.
- Bigger attacks get longer wind-ups.
- Player moves stay snappy; enemies telegraph.
- Seen in: Dark Souls.
- Avoid: long wind-ups on the player's own moves.

**Prompt:** Give enemy attacks a 0.3 to 0.8 s wind-up (longer when stronger); keep player wind-up under 0.1 s.

## 7. Impact particles
Burst sparks, dust or debris where a hit lands.
- Spawn at the contact point, not the enemy's centre.
- Send them along the blow's direction.
- Gone in under half a second.
- Seen in: Hades.
- Avoid: particles that hide the enemy.

**Prompt:** Spawn 8 to 15 particles at contact, moving along the hit direction, fading within 0.4 s.

## 8. Layered sound
Build key sounds from a sharp click, a body and a low thump.
- Play the layers together.
- Vary pitch slightly.
- Duck the music on big hits.
- Seen in: DOOM (2016).
- Avoid: one flat sample for everything.

**Prompt:** Layer three sounds for hits and explosions, randomise pitch about 5% and briefly lower the music.

## 9. Smooth camera
Follow with slight delay and look ahead.
- Ease toward the target each frame.
- Show more in the direction of travel.
- Use a dead zone to stop jitter.
- Seen in: Super Mario World.
- Avoid: easing so slow the player leaves the screen.

**Prompt:** Ease the camera toward the player, offset it in the facing direction and add a small dead zone.

## 10. Knockback
Visible force reads stronger than numbers.
- Push away from the attacker.
- Scale with power.
- Hit stop first, then launch.
- Seen in: Super Smash Bros.
- Avoid: knocking the player around until they lose control.

**Prompt:** On hit, push the target away with force scaled by damage, right after a short hit stop.

## 11. Damage numbers
Pop damage out of the target.
- Scale up, float and fade.
- Make crits bigger, a different colour, with a short shake.
- Merge rapid small hits.
- Seen in: Borderlands.
- Avoid: covering the fight in numbers.

**Prompt:** Floating damage numbers fading over 0.6 s, large red crits, merge hits on one target within 0.2 s.

## 12. Juicy buttons
Menus should react too.
- Shrink and darken on press.
- Overshoot slightly on release.
- Add a soft sound.
- Seen in: Balatro.
- Avoid: animations that slow the player or block input.

**Prompt:** Scale buttons to 0.92 on press, bounce to 1.05 then 1 over 0.15 s on release, with a click sound.
