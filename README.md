# Super Life Assets

Art assets for the Super Life Minecraft mod. Folders mirror the mod's resource paths.

## web_slinging (`assets/superlife/textures/entity/`)

| File | Size | Use |
| --- | --- | --- |
| `web_slinging_line.png` | 16x16 | Repeating web line. Fills rows 5-10 (from 0), solid core on rows 7-8. |
| `web_slinging_line_end.png` | 16x16 | Fan at the far end of the line. Uses all 16 rows, same pixel size as the line. |
| `web_slinging_overlay.png` | 16x16 | Tiling webbing drawn over a rooted target. |
| `web_slinging_shot.png` | 32x16 | Box UV for a 5x5x5 cube. Use a cutout layer with back-face culling off. |

Screen overlay: `assets/superlife/textures/misc/web_slinging_screen_overlay.png` (256x256). Draw it over a webbed player's view, stretched to the screen like the powder snow overlay. Fade it in when they get webbed and out when they break free. Use it together with the webbing overlay above.

## Sounds (`assets/superlife/sounds/`)

| File | Use |
| --- | --- |
| `web_slinging_shoot.ogg` | Web shoot "thwip", mono. Vary the pitch in the cue for other uses. |
| `super_strength_roar.ogg` | Play when `strength_transform_roar` starts. A short silence is built in, so the roar hits as he bursts out, about 0.45 s (1.6 s, ends with the animation) |
| `super_strength_transform.ogg` | Plays with `strength_transform_start` (5.0 s): leather stretching, with a bone crunch at the chest and at the legs |
| `magnetism_hum.ogg` | Magnetic field hum, a seamless 4 s loop. Loop it while the field is active. |
| `magnetism_clang.ogg` | Metal clang, for when a metal object hits or is deflected (1.2 s) |
| `magnetism_shield.ogg` | Magnetic Shield hum, a seamless loop. Loop it while the shield is up. |
| `magnetism_metal_groan.ogg` | Metal straining, for pulling something heavy (3 s) |
| `magnetism_metal_crack.ogg` | Metal tearing loose (1.1 s) |

## Animations (`assets/superlife/player_animations/`)

Player Animation Library files. Not tested in game yet. web_slinging is below, super_strength is in its own section.

| Animation id | Loop | Length | Play when |
| --- | --- | --- | --- |
| `web_swing_right` / `web_swing_left` | yes | 1.0 s | Swinging. Alternate on each new web. |
| `web_charge_right` / `web_charge_left` | holds last frame | 1.0 s | Holding the shot. |
| `web_release_right` / `web_release_left` | no | 0.6 s | Letting go. Starts from the full-charge pose. Alternate arms. |
| `web_dodge_hop` / `web_dodge_flip` / `web_dodge_spin` | no | 0.55-0.65 s | Dodge. Pick at random, no repeats in a row. |

Head keyframes are offsets: add the player look direction to the head in code, or the head stops following the camera while these play.

### Wall and ceiling

All loop. They expect the code to turn the player toward the surface.

| Animation id | Play when |
| --- | --- |
| `web_wall_idle_left` / `web_wall_idle_right` | Stopped on a wall for about 1.5 s. Upright side perch, named for the side the wall is on. Blend in over about 5 ticks. Turns the body 90 on Y from facing the wall. |
| `web_wall_crawl` | Moving up or down (play in reverse for down) |
| `web_wall_side_right` / `web_wall_side_left` | Moving sideways, hand over hand |
| `web_ceiling_idle` | Holding still under a ceiling |
| `web_ceiling_crawl` | Moving under a ceiling |

The ceiling files turn the body flat (-90 on X) and raise it 11 pixels. Adjust both if the code already rotates or moves the model.

## super_strength

`assets/superlife/models/super_strength_transformed.json` lays out the transformed body: 13 boxes that stretch the player's own skin. It is a spec for the code, not a loadable model.

Slim skins work too: the arm boxes keep their size and stretch the 3-pixel arm texture.

### Shockwave dust

`particles/shockwave_dust.json` and `shockwave_flash.json`, 8x8 textures with 8 frames each (full puff to scattered bits). On impact, spawn about 500 dust puffs moving outward in a ring about 7 blocks across, lasting 0.7 to 1.5 s, plus about 130 flash puffs in the middle for 0.2 to 0.4 s. The code handles the movement.

### Animations

| Animation id | Play on | Length | Then |
| --- | --- | --- | --- |
| `strength_transform_start` | Normal player model | 5.0 s | Swap to the transformed model at the end. Parts grow one at a time: torso, right arm, left arm, legs. |
| `strength_transform_roar` | Transformed model | 1.6 s | Return to normal poses. |
| `strength_leap_charge` | Transformed model | 0.6 s, holds | Crouch while the leap is charging. |
| `strength_leap_air` | Transformed model | 1.0 s loop | While in the air. The game moves the player. |
| `strength_smash` | Transformed model | 1.2 s | Fists hit the ground at 0.54 s: play the dust, sound and damage then. |

Not tested in game. The feet are kept on the ground with `body` position keys. It also uses the `torso` bone, and per-bone scale and position. The custom model needs the same bone names.

## magnetism

Blue pulls, red pushes. Not tested in game.

| File | Size | Use |
| --- | --- | --- |
| `textures/entity/magnetism_ring_pull.png` | 32x32 | Flat ring on the ground with arrows pointing in. The code shrinks it toward the player, up to about 5 blocks across, two rings half a cycle apart (1.8 s cycle). |
| `textures/entity/magnetism_ring_push.png` | 32x32 | Same, arrows pointing out. The code grows it. |
| `particles/magnetism_field_pull.json` / `magnetism_field_push.json` | 8x8, 4 frames | Crackle particle. Move it toward the player for pull, away for push. |

### Animations (normal player model, right hand)

| Animation id | Loop | Length | Play when |
| --- | --- | --- | --- |
| `magnetism_hold` | yes | 2.0 s | Holding metal in the field. The object floats about 9 pixels past the hand. |
| `magnetism_throw` | no | 0.9 s | Throwing it. Starts from the hold pose; release at 0.47 s. |
| `magnetism_deflect` | no | 0.65 s | Backhanding something away; it bounces off at 0.17 s. |
| `magnetism_levitate_idle` | yes | 2.4 s | Hovering. Raises the model about 8 pixels; drop the `body` position keys if the code already moves the player up. |
| `magnetism_levitate_fly` | yes | 1.6 s | Flying forward. Raises the model about 9 pixels, same note. |
| `magnetism_shield_start` | holds last frame | 0.5 s | Shield opens; show the dome at about 0.22 s. |
| `magnetism_shield_hold` | yes | 1.6 s | While the shield is up, after `_start`. |
| `magnetism_crush` | no | 1.3 s | Field Crush; the squeeze lands at 0.54 s. |

Head keyframes are offsets, so add the player look direction in code.

### Magnetic Shield

`models/magnetism_shield.json` lists the shell: 30 corners, 12 pentagons and 20 triangles, about 5 blocks wide, centered 16 pixels above the feet and closed all around. The code draws it see-through, both sides, with a bright line along every edge.

| File (`textures/entity/`) | Size | Use |
| --- | --- | --- |
| `magnetism_shield.png` | 128x128 | Hexagon pattern, tiles seamlessly. Map flat onto each face at about 1.7 texture pixels per model pixel. |
| `magnetism_shield_lines.png` | 16x64 | One field line, tiles top to bottom. Wrap 8 around the shell and scroll upward. |
| `magnetism_shield_ripple_0.png` to `_7.png` | 32x32 | Hit ripple, about 0.07 s per frame, placed where the projectile strikes. |

Open it at about 0.22 s into `magnetism_shield_start`, growing over 0.3 s with a small overshoot.

## invisibility

Not tested in game. Head keyframes are offsets, so add the player look direction in code.

| Animation id | Loop | Length | Play when |
| --- | --- | --- | --- |
| `invisibility_raise_wall` | no | 1.5 s | Raising the force wall. It starts rising at 0.42 s and is up by 0.72 s. |
| `invisibility_cast_bubble` | no | 1.4 s | Casting the bubble. It starts growing at 0.56 s. |

| File | Size | Notes |
| --- | --- | --- |
| `textures/entity/invisibility_wall.png` | 128x128 | Hexagon panels, tiles seamlessly. About 2 texture pixels per model pixel, scroll upward slowly. Wall is about 48 wide and 40 tall (model pixels). |
| `textures/entity/invisibility_bubble.png` | 128x128 | Same pattern for the bubble faces, about 2.4 texture pixels per model pixel. |
| `models/invisibility_bubble.json` | - | Shell shape: vertices, faces, radius 19, edge color and width. |

Hand orbs while casting (both hands, both casts): the bubble shell at radius about 4.3 model pixels, centred on each hand, using `invisibility_bubble.png`, plus:

| File | Size | Notes |
| --- | --- | --- |
| `textures/particle/invisibility_hand_glow.png` | 16x16 | Soft halo behind each orb, about 16 model pixels wide. |
| `textures/particle/invisibility_hand_ring_0.png` to `_3.png` | 16x16 | Ripple ring, grows and fades, about 0.11 s per frame, 14 to 16 model pixels wide. |

Orbs grow in over 0.2 s at about 0.15 s into the cast and shrink away over the last 0.25 s before it ends.

Sounds: `sounds/invisibility_fade_out.ogg` (1.6 s) when vanishing starts and `sounds/invisibility_fade_in.ogg` (1.2 s) when reappearing starts.

Shield hum: reuse `sounds/magnetism_shield.ogg` as a loop while the wall or bubble is up. There is no shimmer particle.

Done in code, not in the textures: the soft glow along the wall border and bubble outline, and vanishing slowly (about 2.5 s, feet first, with a cyan glow at the fade line) instead of instantly.


## water_mastery

Not tested in game.

| File | Size | Notes |
| --- | --- | --- |
| `textures/item/water_mastery_trident.png` | 16x16 | Inventory icon for the bound trident. |
| `textures/item/water_mastery_trident_model.png` | 16x16 | Gold palette used by the model. |
| `models/item/water_mastery_trident.json` | - | 3D item model for the held and thrown trident. Hand positions are untested guesses. |

The code needs an item definition that shows the flat icon in the inventory and the 3D model in hand.

Water effects (shapes and timings are in `models/water_mastery_shapes.json`):

| File | Size | Notes |
| --- | --- | --- |
| `textures/entity/water_mastery_wave_0.png` to `_3.png` | 32x96 | Tidal wave face, 4 frames. |
| `textures/entity/water_mastery_wave_small_0.png` to `_3.png` | 32x40 | Wave ride wave, 4 frames. |
| `textures/entity/water_mastery_wave_foam.png` | 16x16 | Wake lines behind the wave ride. |
| `textures/entity/water_mastery_spout.png` | 16x32 | Waterspout, and the water circling during the flood. |
| `textures/entity/water_mastery_flood_ring.png` | 32x32 | Ground ring for the flood, spout and splash. |
| `textures/particle/water_mastery_splash_0.png` to `_7.png` | 16x16 | Splash crown. |
| `textures/particle/water_mastery_trail_0.png` to `_3.png` | 8x8 | Foam puffs. |

Player animations (Player Animation Library, `assets/superlife/player_animations/`, not tested in game):

| Animation id | Loop | Length | Play when |
|---|---|---|---|
| `water_mastery_trident_idle` | yes | 4.0 s | Standing still with the trident in hand. Stop it when the player moves. |
| `water_mastery_trident_throw` | no | 0.95 s | Trident is thrown. Spawn it at 0.46 s. |
| `water_mastery_trident_recall` | no | 1.15 s | Recall. The trident should reach the hand at 0.55 s. |
| `water_mastery_waterspout` | hold | 1.0 s | Waterspout tap launch. Lift off at about 0.3 s. |
| `water_mastery_wave_ride` | yes | 1.6 s | Holding the waterspout to ride the wave. |
| `water_mastery_torpedo` | yes | 0.8 s | Torpedo dash in water. |
| `water_mastery_tidal_wave` | no | 1.45 s | Tidal wave cast. Spawn the wave at 0.72 s. |
| `water_mastery_flood_slam` | no | 1.9 s | King's flood. The trident hits the ground at 0.64 s. |

Head keyframes are offsets: add the look direction in code.

Sounds (mono; add each custom one to `sounds.json` with a subtitle):

| Sound | Play when |
|---|---|
| vanilla `item.trident.throw` | Trident is thrown. |
| vanilla `item.trident.return` | Trident recall and catch. |
| vanilla `weather.rain` (loud) | Waterspout and wave ride. |
| `water_mastery_tidal_wave.ogg` | Tidal wave cast starts (2.8 s, the crash lands about 0.75 s in). |
| `water_mastery_flood_slam.ogg` | The trident hits the ground, 0.64 s into the flood slam (3.7 s). |

## luck_manipulation

| File | Size | Notes |
| --- | --- | --- |
| `textures/mob_effect/jinxed.png` | 18x18 | Icon for the custom Jinxed effect. |
| `textures/particle/luck_manipulation_jinx_mark.png` | 18x18 | Same black cat, floats over jinxed targets (needs code). |
| `textures/particle/luck_manipulation_clover.png` | 12x12 | Lucky clover, pops up when luck saves you. |
| `textures/particle/luck_manipulation_die.png` | 14x14 | Die, bursts on casts and bonus drops. |
| `textures/particle/luck_manipulation_coin_0.png` to `_3.png` | 12x12 | Spinning coin, vanilla gold colors. |
| `particles/luck_manipulation_clover.json`, `_die.json`, `_coin.json` | - | Particle definitions (the code registers the types). |
| `textures/gui/sprites/luck_manipulation_jackpot.png` + `.mcmeta` | 320x180, 32 frames | Animated Jackpot screen overlay. Draw it over the whole screen, under the HUD. |

Player animations (not tested in game):

| Animation id | Length | Play when |
|---|---|---|
| `luck_manipulation_jinx` | 1.15 s | Jinx. Apply the effect at 0.48 s. |
| `luck_manipulation_lucky_leap` | 1.35 s | Lucky leap. Lift off at about 0.2 s, land at 0.95 s. |
| `luck_manipulation_head_bounce` | 0.75 s | Landing on a mob's head during a leap. |
| `luck_manipulation_trick_shot` | 1.15 s | Chain reaction. Fire at 0.62 s. |
| `luck_manipulation_jackpot` | 2.0 s | Jackpot activates, at about 1.2 s. |

Dodges reuse the `web_dodge_*` animations.

Sounds (mono; add the custom one to `sounds.json` with a subtitle):

| Sound | Play when |
|---|---|
| vanilla `entity.experience_orb.pickup` | Luck saves you. |
| vanilla `entity.cat.hiss` | Jinx. |
| vanilla `item.trident.riptide_1` | Lucky leap. |
| vanilla `entity.arrow.hit` (pitched up) | Ricochet. |
| `luck_manipulation_jackpot.ogg` | Jackpot, about 1.2 s into the animation (2.7 s). |

## wood_manipulation

Not tested in game.

| File | Size | Notes |
| --- | --- | --- |
| `textures/entity/wood_manipulation_bark_overlay.png` | 64x64 | Bark and vines worn over the player's own skin. Base-layer skin UV; draw it on a slightly bigger player model. |
| `textures/entity/wood_manipulation_vine_arm.png` | 32x16 | Vine arm: bark in the left half, green vine in the right. |
| `models/wood_manipulation_vine_arm.json` | - | Vine arm shape: strands of straight square pieces (code builds it from the fist to the target). |
| (vanilla `leaf_0` to `leaf_11`) | 5x5 | Falling leaves on the vine arm, grow and regrow. Tinted oak green (#77AB2F) in code. |
| `textures/entity/wood_manipulation_root.png` | 16x16 | Bark for the root cage pieces. |
| `textures/entity/wood_manipulation_root_ground.png` | 64x64 | Roots spreading on the ground (4 x 4 blocks). |
| `textures/particle/wood_manipulation_root_chip_0.png` to `_3.png` | 8x8 | Splinters when roots burst out. |
| `models/wood_manipulation_root_cage.json` | - | Root cage shape and timing. |
| `particles/wood_manipulation_leaf.json`, `_root_chip.json` | - | Particle definitions. |
| `models/wood_manipulation_cocoon.json` | - | Guardian cocoon dome shape and timing. Uses the root bark texture and vanilla oak leaves. |
| `textures/particle/wood_manipulation_spore_0.png` to `_2.png` | 8x8 | Tiny golden spores inside the cocoon. |
| `particles/wood_manipulation_spore.json` | - | Spore particle definition. |
| (vanilla `oak_sapling`) | - | Regrow uses the vanilla oak sapling, so there is no custom texture. |
| `player_animations/wood_manipulation_vine_grab.json`, `_grow`, `_root_cage`, `_cocoon_cast`, `_cocoon_hold`, `_regrow` | - | Player animations. Only `cocoon_hold` loops. Grow needs a size change in code. |

## Previews

`previews/` holds pictures and GIFs of the assets for the Notion gallery. They are rough renders, not in-game footage, and are not part of the mod.

## ring_mastery

| File | Size | Use |
| --- | --- | --- |
| `textures/entity/ring_mastery_ring.png` | 32x8 | Square ring: dark bronze with a glowing orange band. |
| `textures/item/ring_mastery_rings_0.png` to `_10.png` | 16x16 | Inventory icon by ring count. 0 is the faded empty slot; 6 to 10 are the packed column. |
| `models/ring_mastery_ring.json` | - | Ring shape and spacing on the arms (5 per arm, or 10 on one). |
| `models/ring_mastery_flying_ring.json` | - | Thrown ring and ten ring barrage. |
| `models/ring_mastery_shield.json` | - | The ten rings circling the player. |
| `models/ring_mastery_whip.json` | - | Rings linked into a whip. |
| `textures/particle/ring_mastery_impact_0.png` to `_5.png` | 32x32 | Ring hit burst, about 0.06 s per frame, full bright, roughly 26 model pixels wide. |
| `particles/ring_mastery_impact.json` | - | Impact particle definition. |
| `player_animations/ring_mastery_*.json` | - | Idle, punch combo, throw, catch, shield, dash strike, ground slam, meteor kick, barrage, whip sweep, step jump and arena cast. Only `idle` and `shield` loop. Dashes and jumps need movement in code. |

## lycanthropy

`models/lycanthropy_werewolf.json` lays out the werewolf body (spec for the code, not a loadable model).

| File | Notes |
| --- | --- |
| `textures/entity/lycanthropy_werewolf_<variant>.png` | 128x64. pale, ashen, black, chestnut, rusty, snowy, spotted, striped, woods. Same layout, only swap the texture. |
| `textures/entity/lycanthropy_pants_rips.png` | 16x16. Tears for the player's own pants. |

The variant is set by the biome of the first transformation and stays. Previews: `previews/lycanthropy_werewolf.png`, `previews/lycanthropy_variants.png`. Not tested in game.

### Transformation

| File | Use |
| --- | --- |
| `player_animations/lycanthropy_transform_start.json` | 1.55 s, the pain phase on the normal player model. |
| `models/lycanthropy_transform.json` | The morph after that: per-part timing, pose, effects and sound cues. Spec for the code. |
| `sounds/lycanthropy_growl.ogg` | 1.75 s, mono. Used twice at different pitches. |
| `sounds/lycanthropy_howl.ogg` | 4 s, mono. End of the transformation, and the howl ability. |

Preview: `previews/lycanthropy_transform.mp4` (a mock-up, not in-game footage). No glowing eyes or howl rings.

### Werewolf animations

| File | Use |
| --- | --- |
| `models/lycanthropy_skeleton.json` | Bones, pivots, which model parts each bone moves, and the rotation convention. |
| `animations/werewolf/lycanthropy_<name>.json` | idle, walk, run, claw_right, claw_left, claw_slam, pounce_crouch, pounce_air, pounce_land, howl. Keys every 0.05 s, with sound cues. |
| `models/lycanthropy_change_back.json` | Change back to human (the morph in reverse). |
| `sounds/lycanthropy_slash.ogg` | 0.4 s, mono. Claw attacks. |

Preview: `previews/lycanthropy_animations.mp4` (a mock-up, not in-game footage). The claw sweep reuses the vanilla sweep attack particle.

### First person

`models/lycanthropy_first_person.json` holds the arm positions and timings: idle, walk, run, claw_right, claw_left, claw_slam, transform and change_back. It uses the werewolf model and textures, so each variant has matching arms. No screen flash or edge darkening.

Preview: `previews/lycanthropy_first_person.mp4` (a mock-up with an empty offhand, not in-game footage).

### Blood scent and blood moon

| File | Use |
| --- | --- |
| `textures/particle/blood_scent_*.png` | 8x8. Foot-sized print, two splats, four droplet frames. |
| `models/lycanthropy_blood_scent.json` | Sizes and timing. Only the werewolf sees the trail. |
| `textures/environment/lycanthropy_blood_moon/<phase>.png` | 32x32. All eight vanilla moon phases recoloured red (derived from Mojang's textures). |
| `models/lycanthropy_blood_moon.json` | Sky colours, light tint and transition. |

Previews: `previews/lycanthropy_blood_scent.mp4`, `previews/lycanthropy_blood_moon.mp4` (mock-ups, not in-game footage).

### Pounce, blood moon and blood scent sounds

| File | Use |
| --- | --- |
| `sounds/lycanthropy_pounce.ogg` | 0.75 s, mono. At the leap. |
| `sounds/lycanthropy_blood_moon.ogg` | 31 s, mono, seamless loop while the blood moon is up. |
| vanilla `entity.warden.heartbeat` | Blood scent. Only the werewolf hears it. |

See Sound credits at the end.

## light_manipulation

- `textures/item/light_manipulation_daggers_0..4.png`: 16x16 dagger item icons, by daggers left (0 = empty outline). Flat item, no 3D model.
- The item is bound to its owner and cannot be lost (code).
- Glow (code): render the daggers full-bright in first and third person, and have the player and daggers cast dynamic light.
- The texture is upright, so the held item needs its own display rotation.
- Preview: `previews/light_manipulation_daggers.png`
- `textures/particle/light_manipulation_{trail,impact,cleanse}_0..3.png`: play frames in order. Size in world: trail about 0.3 blocks, impact about 0.7 blocks, cleanse about 0.2 blocks.
- `textures/particle/light_manipulation_mark_0..3.png`: glow mark above a hit target (about 0.5 blocks, loops), plus the vanilla Glowing outline.
- Preview: `previews/light_manipulation_particles.gif`
- `textures/particle/light_manipulation_flash_burst_0..3.png`: V, Flash burst at the caster (about 1 block, play in order).
- `textures/misc/light_manipulation_flash_overlay_0..11.png`: 256x144 blinding screen for players caught in the Flash. Loop the frames, stretch to the screen; fade in fast, hold about 0.7 s, fade out about 1.5 s.
- Preview: `previews/light_manipulation_flash.gif`
- `textures/entity/light_manipulation_living_light_0..3.png`: 64x64 glow overlay for the ultimate, drawn full-bright over any skin (loop the frames).
- Ultimate (code): soft white-cyan halo, about 4 daggers (single dagger texture) circling the player and firing in fans; allies healing use the cleanse particle.
- Preview: `previews/light_manipulation_ultimate.gif`
- `player_animations/light_manipulation_{throw,purify,purify_self,flash,living_light_start,living_light_float,living_light_volley}.json`: third-person animations. The dagger leaves the hand about 0.3 s into the throw.
- `models/light_manipulation_first_person.json`: first-person arm spec for the code (not converted for any library).
- Preview: `previews/light_manipulation_animations.mp4`
- Sounds (vanilla, no files; code, add subtitles): throw and fan `item.trident.throw` (higher pitch), hit `block.amethyst_cluster.break`, cleanse `block.beacon.power_select`, Flash `entity.firework_rocket.large_blast`, Living Light `block.beacon.activate` / `block.beacon.deactivate`.

## kinetic_charging

- `textures/item/kinetic_charging_deck_0..4.png`: card deck icon by fill level (empty, last card, a few, half, full).
- `textures/item/kinetic_charging_card_0..3.png`: charged card, animate in order.
- `textures/item/kinetic_charging_staff.png` (16x16 icon) and `kinetic_charging_staff_in_hand.png` (32x32), laid out like the vanilla spear; `items/` and `models/item/` JSON reuse `spear_in_hand`.
- Deck and staff are bound items that cannot be lost (code).
- Previews: `previews/kinetic_charging_cards.png`, `previews/kinetic_charging_staff.png`
- `textures/entity/kinetic_charging_card_flying_0..3.png`: thrown card. It flies level and straight, spinning 3 turns a second.
- `textures/particle/kinetic_charging_card_trail_0..3.png`, `kinetic_charging_card_burst_0..3.png`: trail and hit burst.
- `textures/misc/kinetic_charging_trap_0..3.png`: cracks drawn over the charged block or item.
- `textures/entity/kinetic_charging_staff_spin_0..3.png`: spin swirl around the staff.
- `player_animations/kinetic_charging_{card_throw,trap_cast,staff_vault,staff_spin,pickup}.json`, `models/kinetic_charging_first_person.json`.
- Vanilla sounds: card throw `item.book.page_turn` (pitched up); burst `entity.firework_rocket.blast`; trap `block.respawn_anchor.charge` then `entity.generic.explode`; vault `item.trident.riptide_1`; spin `entity.player.attack.sweep`; 52 Pickup quick page turns + `entity.firework_rocket.large_blast`.
- Previews: `previews/kinetic_charging_effects.gif`, `previews/kinetic_charging_animations.mp4`

## shapeshifting

- `textures/entity/shapeshifting_scales.png`: blue scale side of every skin plate (wide-arm layout).
- `models/shapeshifting_scale_flip.json`: how the plates flip, ripple, rename, change into mob shapes and carry held items.
- `player_animations/shapeshifting_{copy,decoy,perfect_copy}.json`, `models/shapeshifting_first_person.json`.
- `textures/particle/shapeshifting_decoy_puff_0..3.png`: puff when the decoy runs off.
- Vanilla sounds: scale flip `entity.armadillo.scute_drop` repeated with the ripple (lower pitch to change back); decoy `entity.illusioner.mirror_move`; Perfect Copy `entity.illusioner.cast_spell` then the flip sound; mob forms use the mob's own sounds.
- Previews: `previews/shapeshifting_transform.mp4`, `shapeshifting_animations.mp4`, `shapeshifting_mob_morph.mp4`, `shapeshifting_heroes.mp4`, `shapeshifting_held_items.mp4`

## HUD bars (`assets/superlife/textures/gui/sprites/`)

All 162x5 (main bar size). `superpower_bar_<name>` is the empty frame, `superpower_bar_full_<name>` the fill.

- `magnetism`: split bar, pull (blue) left, push (red) right, gray separator at x 79..82. One shared energy: draw both halves outward from the separator, `round(79 * energy)` px each.
- `phasing`: Overload, animated fill (16 frames, `.mcmeta`). Fill left to right; magenta starts at 75%.
- `rings`: ten links. Fill one whole link at a time: width for n links is `round(n * 16.1) + 1` px (0 px for none).
- Preview: `previews/hud_bars.gif`

- `water`: animated waves. Drains while dry, refills in water or rain (drying out weakens water_mastery).
- `luck`: Jackpot charge (from crits and dodged hits). Draw `superpower_bar_luck_reels` (19x5, animated) centred over the bar; swap to `superpower_bar_luck_jackpot` when full.
- Preview: `previews/hud_water_luck.gif`

### Extra HUD

- `shapeshifting_disguise_frame` (12x12): left of the main bar while disguised, 8x8 face drawn inside, name beside it.
- marksmanship: selected arrow, using `textures/item/marksmanship_arrow_<type>_item.png`, left of the main bar.
- `ability_bar_right_two_dots` / `_two_dots_full_magenta` (43x5): kinetic_charging traps in the B slot, one segment (21 px) per trap available.
- Preview: `previews/hud_readouts.png`

## the_void

Boss bar and stage indicator (`textures/gui/sprites/`). Heroes inside the Darkness see the same bar.

- `the_void_boss_bar_background`, `_progress` and `_progress_final` (130x5; progress is animated, clip it to the health left; `_final` is used in stage IV).
- `the_void_boss_bar_tendrils_1..4` (162x17, animated): one per stage, drawn over the bar at x-16, y-6.
- `the_void_boss_bar_cracks` (130x5, animated): on top in stage IV.
- `the_void_eye_closed`, `_eye_open`, `_eye_final` (9x7): four in a row under the bar, 10 px apart. One opens per stage; all red in stage IV.
- Preview: `previews/the_void_boss_bar.gif`

### Void Energy bar

Sits where the XP bar normally is (182x5, same as vanilla).

- `the_void_energy_bar_background`, `_progress`, `_full`, `_low` (182x5; all but the background are animated). Clip `_progress` to the energy left. Use `_full` at 100% and `_low`, clipped the same way, when running out.
- `the_void_energy_bar_tip` (1x3): bright edge at the end of the fill, at y+1.
- Every one except the background has a `_final` version (dark red) for stage IV.
- Number: vanilla XP level digits with a black outline, colored `#C48CFF` (`#EE5C7E` in stage IV).
- Preview: `previews/the_void_energy_bar.gif`

### Ability hotbar

Same place and size as the vanilla hotbar.

- `the_void_hotbar` (182x22). Slot n (0 to 8) has its 16x16 icon area at x = 3 + 20n, y = 3.
- `the_void_hotbar_selection` (24x24, animated): draw at x - 1 + 20n, y - 1 from the hotbar's corner.
- `the_void_hotbar_locked` (16x16): over the icon area of a locked slot.
- `the_void_hotbar_cooldown` (16x16) and `_cooldown_edge` (16x1): clip the shade to the time left, from the bottom up, with the edge line on its top row.
- `the_void_hotbar`, `_selection` and `_cooldown_edge` have a `_final` version for stage IV.
- Not enough energy: tint the icon `#3D3052`.
- Preview: `previews/the_void_hotbar.gif`

### Ability icons

16x16, drawn over the slot's icon area. The first 12 are done.

- `the_void_icon_<name>` is the still icon; `_selected` is animated and used while its slot is selected.
- `_final` and `_final_selected` are the dark red stage IV versions.
- Names: `void_burst`, `shadow_movement`, `void_sight`, `void_beam`, `void_shield`, `absolute_distance`, `void_tendrils`, `rift_slash`, `shadow_clones`, `gravity`, `fear`, `absolute_void`.
- Preview: `previews/the_void_icons.gif`

### Ability category tabs

22x20, one per category, in a column flush against the left edge of the screen (x = 0), 22 px apart, centred vertically.

- `the_void_tab_<name>` is the idle tab; `_selected` is animated and reaches 2 px further out inside the same canvas, so draw both at the same position.
- `_final` and `_final_selected` are the dark red stage IV versions.
- Names: `offensive`, `defensive`, `mobility`, `control_utility`, `summoning`, `ultimate`.
- Preview: `previews/the_void_tabs.gif`

### Absolute Distance ring

41x41, centred on the crosshair, shown while the ability is on.

- `the_void_distance_ring` (animated): the two turning circles.
- `the_void_distance_shine` (animated): flickering shine, drawn over the ring only while something is being held back. It points up; rotate it about the centre toward the attacker.
- `_final` versions are dark red for stage IV.
- Arrows held back are vanilla arrows stopped in place.
- Preview: `previews/the_void_distance_ring.gif`

### Darkness size dial

37x37, suggested spot: top right of the screen. All sprites are animated.

- `the_void_darkness_dial_1..4`: the dial at rest in each stage (4 is dark red).
- `the_void_darkness_dial_spread_00..17`: used while the Darkness is spreading. Pick the number from how far it has grown: 00 is stage I size, 06 stage II, 12 stage III; after 17 switch to `_4`.
- Preview: `previews/the_void_darkness_dial.gif`

### Heroes-left counter

One head plus the count, suggested top right above the Darkness dial. It shows the last hero The Void hit.

- The face is that player's own skin (face and hat layer), drawn by the game at x+4, y+4 (8x8) inside the frame.
- `the_void_hero_frame` (16x16), `_frame_hit` for the flash on a new hit, `_frame_fallen`.
- Cracks over the face by health left: none at full, `_cracks_1` above 2/3, `_cracks_2` above 1/3, `_cracks_3` below that.
- Fallen: face, then `_fallen_shade`, then `_cracks_fallen`, with `_frame_fallen`.
- `the_void_hero_hit_flash`: pink over the face for the first 2 ticks or so of a hit.
- Sprite names all start with `the_void_hero`; `_final` versions are for stage IV.
- Count: vanilla font with its normal shadow, `#C48CFF` (`#EE5C7E` in stage IV), like `17/23`.
- Preview: `previews/the_void_hero_counter.gif`

### Screen tendril overlay

Ink silhouettes and thorned tendrils creeping in from the screen edges, on The Void's screen only.

- `the_void_overlay_1..4`: one per stage (4 is dark red). 320x180 per frame, 48 frames, 2 ticks each.
- Stretch it to the whole screen and draw it **below** the rest of the HUD.
- **Draw it at 80% opacity in code.** The textures are fully opaque, so the number can be changed without redoing art.
- Preview (shown at 80%): `previews/the_void_tendril_overlay.gif`

### Border warning

A small warning triangle while The Void pushes against the edge of the Darkness.

- `the_void_border_warning` and `_final` (stage IV): 16x16, 8 frames, 2 ticks each.
- Centre it horizontally, with its top edge 43 px above the middle of the screen (between the boss bar and the crosshair ring).
- Draw it after the other HUD pieces so none of them cover it. Show it only while he is pushing.
- Preview: `previews/the_void_border_warning.gif`

### The offer (final life lost)

The player is moved to an empty, fully black space they can walk on, with two pads far apart. They choose by standing on one. The Void is never named here.

- Files are in `textures/entity/`.
- `the_offer_pad_death_0..31` and `the_offer_pad_life_0..31` (64x64, about 4x4 blocks, flat on the floor). Not auto-animated: the code picks the frame, 2 ticks each, looping.
- `the_offer_pad_{death,life}_charge_1..8`: draw over the pad while someone stands on it. The choice locks only when 8 is reached; stepping off resets it.
- `the_offer_heart_death`, `the_offer_heart_stolen_0` and `_1` (16x16), floating above each pad. Flick to `_1` for a double heartbeat.
- Names and tags are drawn by the code: `ACCEPT DEATH` / `FINAL REST` (left) and `STOLEN LIFE` / `AT A PRICE` (right).
- Sparks rising from the pads are particles made in code.
- Preview: `previews/the_offer_choice.gif`

### Darkness overlay (heroes) and Corruption

What a hero sees inside the Darkness. Stretch to the whole screen and draw **under** the normal HUD. `_final` versions are for stage IV.

- `the_void_darkness_shade` (320x180, 24 frames): the soft shading with a heartbeat. Always on inside.
- `the_void_darkness_shade_racing`: the same at double speed, for 4 minutes and up.
- `the_void_darkness_ink` (320x180, 48 frames): the creeping ink, drawn over the shading. Saved at full strength; the code sets its opacity.
- Preview: `previews/the_void_darkness_overlay.mp4`

**Corruption** (builds with time inside, never kills on its own):

| Time inside | Screen | Effect |
|---|---|---|
| 0 to 1 min | shading only | none |
| 1 min | ink at 60%, effect icon | Weakness |
| 2.5 min | ink at 85% | + Slowness, longer power cooldowns |
| 4 min+ | ink at 100%, racing heartbeat | + no natural health regen |

- Outside, it wears off slowly, at half the speed it built up.
- Near a `light_manipulation` player it wears off about 3 times faster.
- Healing from the light or luck power clears it at once, and the ink pulls back.

### Corruption effect icon

`textures/mob_effect/corruption.png` (+ `.mcmeta`): 36x36, 16 frames, frametime 3. The stolen-life heart with a dark outline, beating, on the ink background that covers all four edges. Drawn by the game at 18x18.

### Fear effect icon

`textures/mob_effect/fear.png` (+ `.mcmeta`): 36x36, 16 frames, frametime 3. The skeleton face in void purples with a dark outline; it stays still and its colour pulses like a heartbeat, on the ink background. Drawn by the game at 18x18.

### Suppression effect icon

`textures/mob_effect/suppression.png` (+ `.mcmeta`): 36x36, 16 frames, frametime 3. A padlock in void purples: dark indigo outline on the light rim, black shadows, on the ink background. Drawn by the game at 18x18.

### The Void's skin

Whatever skin the player has, the code swaps in this one, so they turn fully black with two tiny pupils.

- `textures/entity/the_void_skin.png` and `_final.png` (stage IV, blood red pupils): 64x64, classic player layout, which also covers the slim-arm areas.
- `textures/entity/the_void_skin_eyes.png` and `_final.png`: only the two pupils. Draw it as an emissive layer so they glow in the dark.

### The Void's final form (stage IV)

- `models/the_void_final_form.json`: six low-poly tendrils on the back, with sizes, texture positions and the motion maths. A spec for the code, not a loadable model. Use it with `the_void_skin_final.png`.
- `textures/entity/the_void_tendrils.png`: 64x64, black with muted crimson, like the screen background.
- **The tendrils are dynamic:** they must not go through blocks and stay above the ground.

The preview (`previews/the_void_final_form.gif`) is a mock-up with no ground or block checks, and nothing is tested in game.

### The Darkness spreading

`models/the_void_darkness_spread.json`: growth rules for the code, with no textures. It bursts out about 30 blocks, then creeps 1 block a minute, with fingers, pull-back feelers and a smooth fade into black. In a 300x300 world, starting in the middle, the preview covers everything in about 3h 10m (without kills or slowing).

Previews: `previews/the_void_darkness_spread.gif` (close up) and `the_void_darkness_world.gif` (300x300, made-up map). Both are mock-ups, not tested in game.

## The Void: corrupted sky

Preview: `previews/the_void_sky.mp4` (sped up mock-up). Rules: `models/the_void_sky.json`.
The sky turns violet, the sun becomes an eclipse and vanishes (moon and stars too), and ink with writhing tendrils boils up from The Void's direction as one connected mass.

## The Void: black smoke

Preview: `previews/the_void_smoke.mp4` (mock-up). Particles `void_smoke` and `void_smoke_final` (stage IV), 6 frames of 8x8 each, big to small. For the code: pick the frame by particle age, let it drift upward, hard edges, no blur.

## The Void: ground tendrils

Preview: `previews/the_void_ground_tendrils.mp4` (mock-up). Rules: `models/the_void_ground_tendrils.json`.
The back tendrils resized and rooted in pixelated ink pools. They always point to the closest player or mob, or randomly if nothing is close.

## The Void: Darkness border

Preview: `previews/the_void_border.mp4` (mock-up). Rules: `models/the_void_border.json`.
A stepped wall of plain darkness where the Darkness ends, with tendrils inside it and black smoke rising.

## The Void: light counter

Preview: `previews/the_void_light_counter.mp4` (mock-up). Rules: `models/the_void_light_counter.json`.
Inside a light hero's glow the Darkness slows to a crawl. It never retreats.

## The Void: Void Burst

Preview: `previews/the_void_burst.mp4` (mock-up). Rules: `models/the_void_burst.json`.
A low-poly orb with tendrils curling into it bursts into a dome that opens from the top, with a ring across the ground.

## The Void: Void Beam

Preview: `previews/the_void_beam.mp4` (mock-up). Rules: `models/the_void_beam.json`.
A Minecraft Dungeons style beam in the Void palette: a small spinning core inside flat spinning glow planes, with light on the ground.

## The Void: Void Tendrils attack

Preview: `previews/the_void_tendrils.mp4` (mock-up). Rules: `models/the_void_tendrils.json`.
Three big trunks grow from his back and six thin tendrils grow from their ends. Two tendrils hold one player, bigger mobs need more (max 6), and they never go through each other or through bodies.

## The Void: Rift Slash

Preview: `previews/the_void_rift_slash.mp4` (mock-up). Rules: `models/the_void_rift_slash.json`.
A clawed tendril slashes the air and leaves a jagged crack in space: a pixel rim around a black void with tiny stars, with low-poly shards drifting out. It heals from both ends.

## The Void: Shield

Preview: `previews/the_void_shield.mp4` (mock-up). Rules: `models/the_void_shield.json`.
A retexture of the Magnetic Shield and Invisibility Bubble: the same closed see-through shell (bubble shape, scaled 1.3), same hexagon mapping and ripples, in The Void's violet and ink, with no edge line. Under it a 64x64 pool texture (`textures/particle/the_void_shield_ground.png`) lies flat on the ground and is wider than the shell. Textures: `textures/entity/the_void_shield*.png`.

## The Void: Absolute Distance

Preview: `previews/the_void_absolute_distance.mp4` (mock-up). Rules: `models/the_void_absolute_distance.json`.
Two 64x64 pixel rings turn in opposite directions on the ground under The Void (`textures/particle/the_void_distance_ring_outer.png`, `_ring_inner.png`). Things that enter them slow down more the closer they get, with violet specks around them. A flickering shine (`_shine_0.png`, `_shine_1.png`) lights the ring toward each attacker while something is held back.

## The Void: Afterimage

Preview: `previews/the_void_afterimage.mp4` (mock-up). Rules: `models/the_void_afterimage.json`.
While The Void dashes he leaves copies of himself: violet silhouettes with tiny pale pupils that dissolve in hard checkered steps (`textures/entity/the_void_afterimage_0..7.png`, swap the texture by age). Dark pixel puffs burst at the start and end of the dash.

## The Void: Teleport and flight trail

Preview: `previews/the_void_teleport.mp4` (mock-up). Rules: `models/the_void_teleport.json`.
Teleport: a 64x64 ink hole full of tiny stars opens under him and at the new spot; his body folds into a point and unfolds again while ink wisps spiral in and out. Flight: he tips forward with his arms ahead and leaves ink wisps and small star glints behind (`textures/particle/the_void_trail_wisp_0..5.png`, `the_void_trail_glint_0..3.png`, `the_void_teleport_ground_0..5.png`).

## The Void: Shadow Clone

Preview: `previews/the_void_shadow_clone.mp4` (mock-up). Rules: `models/the_void_shadow_clone.json`.
His shadow peels off the ground, slides away and stands up as a copy of him (`textures/entity/the_void_clone.png`). When it is defeated it collapses back into a flat shadow that dissolves in hard checkered steps (`the_void_clone_shadow_0..3.png`). A 32x32 pool marks the spot (`textures/particle/the_void_summon_ground_0..5.png`).

## The Void: Tendril Creature

Preview: `previews/the_void_tendril_creature.mp4` (mock-up). Rules: `models/the_void_tendril_creature.json`.
A small-bodied spider with long legs that rises from a ground pool and hunts the closest player or mob. Vanilla-style fine texture in dark purples with pale lilac head blotches and violet eyes (`textures/entity/the_void_tendril_creature.png`, `_final.png` for stage IV in wine tones). Eight 3-part legs walk on a smooth wave; the front legs rear up to attack.

## The Void: Absolute Void (Ultimate)

Preview: `previews/the_void_ultimate.mp4` (mock-up). Rules: `models/the_void_ultimate.json`. Aim animation: `the_void_absolute_void_aim`.
He has to aim at each target for 2 s (body tilted, arm pointing, the mark closing in the whole time). An eclipse (a retexture of the vanilla moon, same 8x8 square and same 8 phases, `textures/environment/the_void_eclipse.png` and `_phases.png`) rises over the corrupted sky and the Darkness grows faster near him. He looks at up to 3 players one by one; a lock-on mark (`textures/particle/the_void_ultimate_mark_0..3.png`) closes in, the player vanishes, and only then a flat shadow of them (`textures/particle/the_void_banish_shadow.png`, 32x16) appears on the spot and stays for good. The void dimension and the escape rules are not designed yet.

## The Void: Player animations

Player Animation Library files in `assets/superlife/player_animations/`, mock-up previews in `previews/` (`the_void_casts.mp4` shows all the cast animations). Not tested in game. They use the same bones as the other powers (`body`, `head`, `right_arm`, `left_arm`, `right_leg`, `left_leg`), keyframes every 0.05 s. Head keyframes are offsets, so add the player look direction in code. The body is lifted with `body` position keys: drop them if the code already raises the player.

| Animation id | Loop | Length | Play when |
| --- | --- | --- | --- |
| `the_void_awakening` | holds last frame | 3.6 s | The Awakening. Hunched and trembling until 1.0 s, snaps upright at 1.0 s (eyes flare), rises about 11 px by 2.6 s, settles into the float pose by 3.6 s. Then switch to the float idle. |
| `the_void_float_idle` | yes | 2.4 s | Hovering. Raises the model about 9 px (starts exactly where the Awakening ends). Preview `previews/the_void_float_flight.mp4`. |
| `the_void_flight` | yes | 1.6 s | Flying. Tips forward about 55 degrees, arms straight ahead, legs flutter behind. Raises the model about 9 px. The game moves the player. |
| `the_void_void_burst` | no | 1.2 s | Void Burst. Gathers the orb at the chest, throws both arms wide at 0.6 s (the burst). |
| `the_void_shadow_movement` | no | 0.8 s | Shadow Movement. Folds in, arms crossed, head down, held 0.25 to 0.55 s. The code folds the body into a point (the teleport effect). |
| `the_void_void_sight` | holds last frame | 1.4 s | Void Sight. Right hand to the brow, head up, eyes open wide. Holds while the sight is on; blend back to the float idle when it ends. |
| `the_void_void_beam` | holds last frame | 0.7 s | Void Beam. Both arms straight ahead, hands together, braced. Holds (with a slight shake) while the beam is firing. |
| `the_void_void_shield` | holds last frame | 0.7 s | Void Shield. Arms forward and apart, palms out. Holds while the shield is up. The bubble opens at about 0.25 s. |
| `the_void_absolute_distance` | holds last frame | 0.8 s | Absolute Distance. Turns and holds one hand out flat to stop things, the other arm back. Holds while the slowdown is on; the ring opens at about 0.3 s. |
| `the_void_void_tendrils` | no | 1.4 s | Void Tendrils. Arches back with arms swept behind, shuddering as the three trunks grow from his back (starts at 0.5 s). |
| `the_void_rift_slash` | no | 0.9 s | Rift Slash. Winds up high on the right, slashes down and across, the crack opens at 0.38 s. |
| `the_void_shadow_clones` | no | 1.2 s | Shadow Clones. Points both hands at the ground (0.45 to 0.7 s) while the shadow peels off, then lifts them as the copy stands up (0.95 s). |
| `the_void_gravity` | no | 1.3 s | Gravity. Raises both hands overhead, then pushes them down hard at 0.82 s (crush). |
| `the_void_fear` | no | 1.2 s | Fear. Leans back with arms spread, then lurches toward the target with reaching hands at 0.78 s. |
| `the_void_absolute_void` | holds last frame | 2.4 s | Absolute Void. Rises and throws both arms to the sky, head back, held while the eclipse is on. The eclipse starts at about 1.0 s. |
| `the_void_absolute_void_aim` | holds last frame | 0.8 s | Absolute Void: aim. Aiming at one target for 2 s before the banish lands. The body tilts forward and to the side, the right arm points straight at them. Add the turn toward the target in code (rotate the player to face them); hold until the mark locks. |
| `the_void_final_transformation` | holds last frame | 4.4 s | Final transformation. Clutches himself and convulses (0.5 to 1.9 s, shaking gets harder), straightens, bursts open at 2.3 s (head back, arms wide): grow the six tendrils and play the roar then. Settles into the final-form float pose by 4.4 s. Preview `previews/the_void_final_transformation.mp4`. |
| `the_void_death` | holds last frame | 8.8 s | Death. Hit at 0.3 s, panic and stagger, screams at the sky (2.5 s), convulses, legs give way (4.1 s), slumps (4.9 s), one last trembling reach (5.6 to 6.3 s), topples backward from 6.9 s and hits the ground at 7.55 s (play the thud and dust), bounces, lies still by 8.2 s. Eyes flicker, then fade out from 6.0 to 7.3 s. Then swap to the shadow collapse or the death effect. Preview `previews/the_void_death.mp4`. |

## The Void dimension (concept, TBD)

Concept from Jero, not designed or built yet. Players cannot beat The Void with weapons or armor inside it; they escape by finding each other, pulling each other out of their darkness and reversing the eclipse together.

- **Arrival:** a flat, pitch-black dimension (black fog, almost no light, the square black eclipse overhead). Each player spawns apart, behind their own standing shadow, facing away from the center. Damage, block breaking and pearl or chorus escapes are disabled.
- **Phase 1, break the isolation:** faint particle trails or silhouettes of the other trapped players show through the fog. Walking up and right-clicking (or standing close for a few seconds) breaks the dark tether and pulls both into the same space, with a soft sound.
- **Phase 2, reclaim the standing shadows:** each shadow stays on the ground, stretching away from The Void's gaze. One player stays in his line of sight to hold the lock-on mark while teammates crouch on or use the shadows to stabilize them. A reclaimed shadow stops its stepped dissolve and snaps back to the player's feet, clearing slowness and darkness.
- **Phase 3, force the break:** all reclaimed players gather at the center under the eclipse and sneak together (or right-click the center rift at the same time). Once every player is linked, the eclipse atlas runs backward through its 8 phase cuts from the empty new-moon frame, a screen flash and sound burst play, and everyone goes back to the Overworld.
- **Failure rule:** a player who drifts too far from the group, or stays locked on too long with no teammate stepping in, has their shadow finish its stepped dissolve and is sent back to their starting spawn in the dimension, so a teammate has to pull them out again.

For the failure rule there is a dissolving version of the banish shadow: `textures/particle/the_void_banish_shadow_dissolve_0..3.png` (32x16, same outline, 4 hard checkered steps, swap by age). The Overworld shadow (`the_void_banish_shadow.png`) never dissolves.

Not decided: ranges, timings, how many seconds of standing close, the sounds, the dimension's size, and what the shadow dissolve textures look like in this dimension (the current banish shadow does not dissolve).

### First person

`models/the_void_first_person.json` holds the arm positions and timings for 18 animations (idle, flight, awakening, the 12 casts, the Absolute Void aim, final transformation and death), same names and timings as the third-person ones. Both arms are ink black (the Void skin), the offhand is empty. Keys are every 0.05 s and include the shake. Preview: `previews/the_void_first_person.mp4` (a mock-up, not in-game footage).


## The Void: Void Sight, Gravity and Fear

Preview: `previews/the_void_effects.mp4` (mock-up, one clip with the three). Rules: `models/the_void_sight.json`, `models/the_void_gravity.json`, `models/the_void_fear.json`.
- **Void Sight:** players are drawn through walls as the black Void-skin silhouettes with two violet pupils, pulsing slowly. No new texture.
- **Gravity:** a jagged ink crater decal (`textures/particle/the_void_gravity_crater.png`, 64x64) appears under the targets as he slams his hands down, they are pressed into a crouch, and ink specks fall on them (`the_void_gravity_dust_0..3.png`, 8x8).
- **Fear:** eyes open in the dark around the victim and stare (`the_void_fear_eye_0..3.png`, the same eye as the HUD stage eyes), while the victim cowers.

## The Void: Sounds (vanilla only)

`models/the_void_sounds.json` lists, for every Void event, which vanilla sound to play, when, and at what pitch and volume. There are no new sound files. Everything is kept low (pitch 0.5 to 0.8), dry and sparse so it sounds void-ish and empty; subtitles are the vanilla ones. There is no boss music: the Darkness ambient loop is the music. Not tested in game, so listen and adjust the pitch first.

## Sound credits

All files were edited for the mod (trimmed, mixed, made mono, volume changed). This is a personal, non-commercial project.

| Mod sound (`.ogg`) | Original | Author | Source | Licence |
| --- | --- | --- | --- | --- |
| lycanthropy_blood_moon | "ominous background loop 932bpm" | notsoreal | https://freesound.org/s/845552/ | CC BY 4.0 |
| lycanthropy_pounce | "Lake Monster 27" | Debsound | https://freesound.org/s/332487/ | CC BY-NC 4.0 |
| invisibility_fade_in, invisibility_fade_out | "11342 breath ghost vanish" | Robinhood76 | https://freesound.org/s/670185/ | CC BY-NC 4.0 |
| magnetism_hum | "motor industrial turbine hum metal vibrate2" | kyles | https://freesound.org/s/453475/ | CC0 |
| magnetism_shield | "EnergyShield" | Beussa | https://freesound.org/s/659967/ | CC0 |
| super_strength_transform | "Leather Being Stretched - Foley" | tothrec2 | https://freesound.org/s/596540/ | CC0 |
| super_strength_transform | "Leather Creak / Stretching" | IENBA | https://freesound.org/s/536187/ | CC0 |
| super_strength_transform | "DeathCrunch Gore SFX Blood and Bone" | AKkingStudio | https://freesound.org/s/784768/ | CC0 |
| lycanthropy_growl | werewolf growl (511303) | dragon-studio | Pixabay | Pixabay Content License |
| lycanthropy_howl | wolf howl (140235) | universfield | Pixabay | Pixabay Content License |
| lycanthropy_slash | sword slash 01 (266296) | u_xjrmmgxfru | Pixabay | Pixabay Content License |
| magnetism_clang | ks motion metal hit (351564) | alexis_gaming_cam | Pixabay | Pixabay Content License |
| magnetism_metal_groan | groaning metal (511322) | dragon-studio | Pixabay | Pixabay Content License |
| magnetism_metal_crack | metal crack (606770) | tutmozis | Pixabay | Pixabay Content License |
| water_mastery_tidal_wave, water_mastery_flood_slam | ocean waves (266187) | missywhimsyart | Pixabay | Pixabay Content License |
| luck_manipulation_jackpot | slot machine coin payout 1 (188227) | floraphonic | Pixabay | Pixabay Content License |
| super_strength_roar | Hulk roar | unknown | unknown | no licence known |
| web_slinging_shoot | Spider-Man web thwip | unknown | unknown | no licence known |

Licences: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
