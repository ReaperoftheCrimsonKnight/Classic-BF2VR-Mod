# Fork notes

This fork of [addvans/Classic-BF2VR-Mod](https://github.com/addvans/Classic-BF2VR-Mod) keeps the original VR mod and adds remappable controls, a new default button layout, and two weapon gestures. Hand placement is unchanged.

Open the in-game VR panel by holding **Y** in a match (or use the panel beside the menu screen). Settings are saved in `GameData\bf2vr_settings.txt`.

The owner already uses `move_direction 0` (headset-relative movement) and `head_hud 1`. Those keys are unchanged. With `head_hud 1`, this fork also turns on the visor HUD unless `head_hud_visor` is set to 0.

## New default layout

On foot, this fork ships with:

| Control | Default |
|---|---|
| Turn stick up | Jump |
| Turn stick down | Unassigned |
| B | Unassigned |
| Turn stick left / right | Snap or smooth turn (unchanged) |
| Everything else | Same as upstream |

While the scope is up, turn stick up / down still change scope zoom instead of jumping.

**Reset to default** in the panel restores this layout. **Upstream classic** restores the original mapping: B jumps, turn stick up / down cycle primary / secondary weapons.

Vehicles keep the classic physical buttons (B still jumps / lands, the turn stick still steers, left grip still opens the vehicle layer). On-foot remapping does not change vehicle steering.

On a droideka, roll up / deploy still uses the turn stick click while the droideka is on vehicle controls. With `droideka_roll_on_sprint` on (the default), the input assigned to sprint also rolls or deploys. That click does not also sprint or boost. Other vehicles and starfighters are unchanged. Droideka movement is unchanged.

| Key | Default | Meaning |
|---|---|---|
| `droideka_roll_on_sprint` | 1 | Droideka roll / deploy also uses the sprint input |

## Remappable controls

In the VR panel, **Controls** lets you assign each game control to a controller input:

- Game controls: fire, secondary fire, reload, jump, use, crouch, sprint, pause, squad command, next primary, next secondary, zoom / scope, lock target.
- Inputs: A, B, X, Y, weapon trigger, off-hand trigger, weapon grip, off-hand grip, move stick click, turn stick click, menu, and both sticks' up / down / left / right. **Unassigned** is allowed.

Turn stick left / right still turn even if you also assign a game control to those directions. Move stick directions still walk.

Long-press behaviour:

- Hold **Y** in a match still opens the VR panel, even if Y is remapped.
- If reload is on a button (not a stick direction) and lock target is unassigned, a short press reloads and a hold of 0.5 s locks the target.
- A dedicated lock button on Index / HP controllers still works.
- Vehicle left-grip combos are unchanged.

### Settings keys

Bindings are integers. `0` is unassigned.

| Key | Default | Meaning |
|---|---|---|
| `bind_fire` | 5 | Weapon trigger |
| `bind_secondary_fire` | 6 | Off-hand trigger |
| `bind_reload` | 1 | A |
| `bind_jump` | 12 | Turn stick up |
| `bind_use` | 3 | X |
| `bind_crouch` | 10 | Turn stick click |
| `bind_sprint` | 9 | Move stick click |
| `bind_pause` | 4 | Y |
| `bind_squad` | 11 | Menu |
| `bind_next_primary` | 0 | Unassigned (use the shoulder gesture, or assign a button) |
| `bind_next_secondary` | 0 | Unassigned (use the hip gesture, or assign a button) |
| `bind_zoom` | 7 | Weapon grip |
| `bind_lock` | 0 | Unassigned (hold reload) |

Input numbers: 0 none, 1 A, 2 B, 3 X, 4 Y, 5 weapon trigger, 6 off-hand trigger, 7 weapon grip, 8 off-hand grip, 9 move stick click, 10 turn stick click, 11 menu, 12–15 turn stick up/down/left/right, 16–19 move stick up/down/left/right.

## Gestures

Toggle these in the VR panel under **Gestures**.

### Weapon switch

Uses the **free hand** (the hand that is not holding the gun). After a hand swap, that is the other controller. The gun hand's grip stays the scope.

- Hip + grip: next secondary weapon (pistol, launcher, …).
- Over the shoulder + grip: next primary weapon (rifle, heavy, …).

The zones use a yaw-only body frame, so looking down does not move them. Heights scale with the current head height, including seated play.

- Hip: free hand below about chest height, out to either hip, not near the gun.
- Shoulder: free hand behind the head, around shoulder height, on either side.

**Show weapon-switch zones** in the VR panel is on by default. It draws a small glowing ring at each hip and each shoulder. Hip / secondary rings are orange. Shoulder / primary rings are cyan. The ring nearest the free hand grows and brightens while that hand is inside the zone. Turn the toggle off to hide the rings.

The gesture is ignored while two-handing, while the hands are together for a hand swap, while a grenade is held, and while the free hand is near the gun. A haptic pulse plays on success. There is a cooldown so one grab does not cycle twice.

The game only has next-primary and next-secondary, so the gesture cycles.

| Key | Default |
|---|---|
| `gesture_weapon_switch` | 1 |
| `gesture_hip_radius` | 0.32 |
| `gesture_shoulder_radius` | 0.28 |
| `gesture_switch_cooldown` | 0.45 |
| `gesture_show_zones` | 1 |

### Reload

Grab near the gun with the free hand's grip and pull **down or back**, like a magazine or charging handle. A still grab stays the two-hand hold. Shake-to-cool and weapon bash use the gun hand, so they do not start this reload. The reload button still works.

| Key | Default |
|---|---|
| `gesture_reload` | 1 |
| `gesture_reload_distance` | 0.14 |
| `gesture_reload_near` | 0.22 |

Grenade throw (`gesture_throw`, default 1) is unchanged: hold the off-hand trigger, swing, let go.

## Helmet visor HUD

The flat head-locked HUD is still available. This fork adds an optional **visor** mode that draws the same head HUD on a curved cylinder in front of the eyes, so the edges wrap toward the periphery like a clone trooper visor.

In the VR panel, under **HUD**:

- **Helmet visor** on/off. Default on in this fork. Turn it off for the original flat panel.
- **Visor wrap**: how strongly the HUD curves, in degrees. The HUD keeps the flat head HUD's width and height; wrap only changes the curve.
- **Visor distance**: how far the visor sits in front of the eyes.
- **Visor opacity**: slight transparency of the HUD on the glass.
- **Visor tint**: a subtle dark wash.
- **Visor edge frame**: a thin rim around the visor.

The crosshair still sits on the gun and is cut out of the head HUD, same as before. Wrist HUD is unchanged.

Defaults are chosen for comfort: the visor centre stays near the old 1 m head HUD, and the distance cannot go below 0.70 m, which is close enough to feel like a visor without the usual near-eye strain or doubling.

| Key | Default | Meaning |
|---|---|---|
| `head_hud_visor` | 1 | Curved visor when the head HUD is on |
| `head_hud_visor_wrap` | 70 | Curvature, degrees (25–110). Does not change HUD proportions |
| `head_hud_visor_distance` | 0.95 | Metres in front of the eyes (0.70–1.40) |
| `head_hud_visor_opacity` | 0.90 | HUD opacity on the visor (0.40–1.00) |
| `head_hud_visor_tint` | 0.16 | Dark visor glass (0–0.50) |
| `head_hud_visor_frame` | 1 | Thin edge frame |

`hud_size` still scales the visor. `head_hud` still turns the head HUD on or off. The HUD size slider now goes up to 2.0, which also enlarges in-match objective and message text on the head HUD. Wrist message panels stay small; enlarging only those regions is possible later, but the head HUD scale is the practical control.

## Menu screen

Menus are drawn once into a rectangle with the game's UI aspect, then shown on the virtual screen at that same aspect. The pointer maps across that image, and a yellow dot shows where a click will land.

The desktop resolution is not used for this. Shader Patch normally sizes the 800x600 interface from the monitor, which made menus stretch and overlap on an ultrawide desktop. In VR the interface stays 4:3, and the cursor is mapped in the game's UI pixels. A resolution the game itself requested, such as `/resolution 1152 864`, is kept.

| Key | Default | Meaning |
|---|---|---|
| `screen_width` | 3.0 | Virtual screen width, metres (1.2–5.0) |
| `screen_distance` | 1.6 | Distance in front of the head, metres (0.8–3.5) |

Larger and closer makes menu text easier to read. The old fixed screen was 2.4 m wide at 2.0 m.

## Install a test build

This fork builds `d3d9.dll` in GitHub Actions. Download the `d3d9-dll` artifact from the successful **Build** run.

1. Close the game.
2. In `GameData` (the folder with `BattlefrontII.exe`), copy the current `d3d9.dll` somewhere safe, for example `d3d9.dll.bak`.
3. Copy the new `d3d9.dll` over `GameData\d3d9.dll`.
4. Start the game as usual.

To restore the previous mod, copy the backup back to `GameData\d3d9.dll`.

The rest of the mod files (`openxr_loader.dll`, `data\shaderpatch`, and so on) stay as they are. This DLL is only the replacement for the existing VR `d3d9.dll`.

## Building locally

Same as the README: Visual Studio 2022, Windows SDK 10.0.26100, vcpkg at `501e463505cdd76b425e145208dc815d99443c69`, then `.\scripts\build.ps1 -VcpkgRoot C:\vcpkg`. The result is `bin\Release\d3d9.dll`.
