# 12 fixes so an AI-made game stops looking cheap

Source: [post by Leo Lee (@leolee_log)](https://x.com/leolee_log/status/2138579163963633759), 31 Dec 2026.

Condensed notes on the post's 12 cards, in different wording from the originals. The "Prompt" lines are paraphrases to adapt and paste into an AI.

## 1. One style everywhere
Menu, hero and icons must look like the same game.
- Write a one-page style guide: palette, line weight, corner radius, light direction.
- Generate every asset against the same reference sheet.
- Reject assets that look wrong as thumbnails beside the hero screen.
- Seen in: Monument Valley, Alto's Odyssey, GRIS.
- Avoid: chasing a prettier hero image that ignores the set.

**Prompt:** Audit every screen against [style guide], regenerate only what breaks it and show before/after. Don't change gameplay.

## 2. Drop the purple gradient
Purple-blue glow reads as default AI output.
- Ban purple-blue gradients, neon glow and glass panels by name.
- Pick two flat colours from your world and repeat them.
- Let one accent carry attention.
- Seen in: Into the Breach, Papers Please, Mini Metro.
- Avoid: swapping purple for teal and keeping the glow.

**Prompt:** Remove gradients, glow and glass panels; rebuild in flat [A] and [B] with [accent] for actions. Keep layout and text.

## 3. Buttons with weight
- Scale to 0.94 and collapse the shadow on press, then spring back with slight overshoot.
- Play the click on touch-down, within 80 ms.
- Give destructive and rewarding buttons different feels.
- Seen in: Balatro, Vampire Survivors, Threes!
- Avoid: animating screen transitions but not the tap.

**Prompt:** Add press weight to every button (0.94 scale, click within 80 ms, 4% overshoot). No silent state changes.

## 4. Sound before polish
- Cover tap, collect, hit, win and lose first.
- Vary pitch by 5% on repeats.
- Duck music under effects, and cut any sound that fights the loop.
- Seen in: Vampire Survivors, Suika Game, Peggle.
- Avoid: leaving audio to the last week.

**Prompt:** List every silent player action, add a short effect for each with 5% pitch variation and report what is still silent.

## 5. Real fonts
- Two fonts at most: a display face and a quiet UI face.
- Titles at least twice body size.
- Embed them and check digits, punctuation and missing glyphs on a real device.
- Seen in: Hades, Persona 5, Slay the Spire.
- Avoid: five fonts on one screen.

**Prompt:** Replace default fonts with one display and one UI font, set a size scale, embed them and list fallbacks still in use.

## 6. Empty space
- Delete decoration that carries no information.
- Keep a margin on all four sides.
- One focal point per screen, findable in under a second.
- Seen in: Monument Valley, Alto's Odyssey, GRIS.
- Avoid: filling corners with badges and banners.

**Prompt:** Remove empty decoration, enforce margins and leave one focal point per screen. Show before/after.

## 7. One hero colour
- Split 60 / 30 / 10: neutral, support, hero.
- Spend the hero colour on buttons, danger and rewards.
- Check screens still work in grayscale.
- Seen in: Mirror's Edge, Persona 5, Journey.
- Avoid: a different gradient on every panel.

**Prompt:** Rebuild the palette around one hero colour (60/30/10), used only for important elements, and check in grayscale.

## 8. Shadows ground objects
- A soft ellipse under every character and object.
- Wider and lighter as height increases.
- One light direction.
- Seen in: Celeste, Super Mario 3D World, Hades.
- Avoid: shadows on UI panels but none under characters.

**Prompt:** Add contact shadows that scale and fade with jump height, with one consistent light direction.

## 9. Animate the reward
- Fly coins to the counter.
- Count the total up over about 0.4 s.
- Pop the number (1.0 to 1.25 to 1.0) with rising pitch.
- Seen in: Vampire Survivors, Candy Crush, Balatro.
- Avoid: polished menus while loot just appears.

**Prompt:** Animate every reward: currency flies to the counter, 400 ms count-up, scale pop and rising pitch.

## 10. Teach in 3 seconds
- One verb on the first screen.
- Show with a ghost finger or arrow and remove it on success.
- Nothing can fail in the first ten seconds.
- Seen in: Crossy Road, Suika Game, Vampire Survivors.
- Avoid: popups before the player has moved.

**Prompt:** Redesign the first 3 seconds: one verb, a ghost-finger hint, no text walls, no failure. Teach the next mechanic after success.

## 11. Cut half the features
- Write the core loop in one sentence and cut what doesn't feed it.
- A small finished game beats a large unfinished one.
- Keep a cut list for later.
- Seen in: Flappy Bird, Suika Game, Vampire Survivors.
- Avoid: keeping a feature only because the AI already built it.

**Prompt:** Rank features by how much they feed the core loop, cut the bottom half and give a line per cut.

## 12. Playtest with strangers
- Watch without explaining.
- Note the first stall, hesitation or wrong tap.
- Fix the top confusion, then test with someone new.
- Seen in: Portal, Hades, Celeste.
- Avoid: testing only on friends who praise it.

**Prompt:** Group playtest stalls and wrong taps, rank by frequency and propose the smallest fix for the top one.
