# 12 combat feel parameters

Source: [post by Leo Lee (@leolee_log)](https://x.com/leolee_log/status/2138710512137597047), 31 Dec 2026.

Condensed notes on the post's 12 cards, in different wording from the originals. The "Prompt" lines are paraphrases to adapt and paste into an AI.

The author suggests giving an agent all the cards and starting with 60 ms hit stop, screen shake decaying over 150 ms and knockback tiered by weight, then recording a comparison video and tuning to taste.

See also [game-feel-tricks.md](game-feel-tricks.md), which covers several of the same effects.

## 1. Hit stop
Freeze for about 60 ms on impact.
- Freeze attacker and victim, not the camera.
- Scale with damage, 30 to 90 ms.
- No freeze during dodges.
- Avoid: freezing everything, which reads as lag.

**Prompt:** Freeze both actors for 30 to 90 ms by damage, keep the camera moving and screenshot the impact frame.

## 2. Screen shake
Small, fast and decaying.
- Decay over 150 ms.
- Shake along the hit direction.
- Cap it to limit motion sickness.
- Avoid: constant shaking.

**Prompt:** Add directional shake scaled by damage with 150 ms decay and a hard cap; test at 50% and 100%.

## 3. Knockback with weight
- Light enemies fly far, heavy ones barely move.
- Give a small launch arc, not a slide.
- Walls stop bodies with a thud.
- Avoid: the same distance for every enemy.

**Prompt:** Set knockback distance and arc by enemy mass, with sound and dust on wall impact.

## 4. Flash on hit
- Flash the victim white for 30 to 50 ms.
- Keep red for damage to the player only.
- Always pair with a sound.
- Avoid: flashing the whole screen.

**Prompt:** Flash victims white for 40 ms, use a red vignette for player damage and check in slow motion.

## 5. Damage numbers
- Pop, scale and fade quickly.
- Crits bigger and gold with a slight shake.
- Cap how many show at once.
- Avoid: numbers that linger.

**Prompt:** Add pooled damage numbers, gold larger crits, at most 12 on screen.

## 6. Anticipation
- Pull back before striking.
- Hold the pose for a beat.
- Release faster than the wind-up.
- Avoid: attacks with no wind-up.

**Prompt:** Give attacks an 80 to 120 ms wind-up, strike at 2x speed and hold the follow-through.

## 7. Follow-through
- Overshoot the target.
- Ease out, never linear.
- Cloth and hair trail behind.
- Avoid: linear motion.

**Prompt:** Add 15% overshoot, an ease-out curve and secondary motion on cloth and hair.

## 8. Sound layers
- Low thump for body, crack for impact.
- Whoosh before contact.
- Vary pitch by 5%.
- Avoid: one sample repeated.

**Prompt:** Layer whoosh, crack and thump with pitch variation and duck music 2 dB on crits.

## 9. Directional particles
- Spray along the hit direction.
- Gravity on debris, not sparks.
- Colour by material (blood, metal, wood).
- Avoid: bursts in every direction.

**Prompt:** Emit a particle cone along the force, coloured by material, with gravity on debris only.

## 10. Coyote time and input buffer
- 100 ms of jump grace after a ledge.
- Accept inputs 120 ms early.
- Don't tell the player.
- Avoid: pixel-perfect strictness.

**Prompt:** Add 100 ms coyote time and 120 ms buffering for jump and dodge, then A/B test completion rate.

## 11. Enemy tells
- Flash or sound 300 ms before big attacks.
- A different cue per attack type.
- Readable in peripheral vision.
- Avoid: one cue for everything.

**Prompt:** Add a 300 ms visual and audio cue, unique per heavy attack, and test with sound off.

## 12. Kill confirm
- Brief slow motion (about 200 ms) on the final blow.
- Duck the music and play one deep note.
- Loot pops out with physics.
- Avoid: slow motion on every kill.

**Prompt:** Add 200 ms slow motion on the last enemy, an audio duck and a physics loot pop.
