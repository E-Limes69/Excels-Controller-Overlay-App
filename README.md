[README.md](https://github.com/user-attachments/files/35880724/README.md)
# Excels-Controller-Overlay-App
All Encompassing Controller Viewer which has over 90 skins 
# Excel's Controller Overlay App — V1.1 Launch Version

**Runs 100% offline.** No internet, no server, nothing to install. Double-click `Launch Controller Overlay.bat` (or just open `Excels Controller Overlay App.html` in Chrome/Edge).

A standalone input display for streams. Plug in a pad, fight stick, hit box or retro USB controller, and every press, stick movement and trigger pull shows on screen live. You can capture it in OBS (or any streaming software) with a transparent or chroma-key background.

*Vibecoded By E.Limes*

---

## What's new in V1.1 (launch version)

- **94 controller skins.** New this version: Steam Controller, 8BitDo Ultimate 3C+ / 64 / GC / Pro 3, GameSir G7 Pro, ROG Raikiri II, Logitech RumblePad 2, Brawler64, HORI Fighting Stick Mini and α (Tekken 8 colours), Thrustmaster Ferrari formula and 458 Spider wheels, Densha de GO! controllers and a dance mat. PlayStation 1–4 pads were retraced from photos.
- **Collapsible skin lists:** group by brand or by controller type (modern pads, retro, fight sticks, wheels, train & rhythm, handheld). Groups remember whether they're open, and searching opens every match.
- **Moving parts:** wheels turn with steering and show pedal meters, and train controller levers slide and swing.
- **Keyboard & mouse panel** in a NohBoard style (see the limits below).
- **Your own logos** on PlayStation, Xbox, Xbox 360 and original Xbox buttons, plus an optional classic coloured PS logo.
- **Fully offline single HTML file:** no server, works as an OBS *Local file* browser source.
- **Fixes:** logos no longer disappear, cleaner Xbox 360, smoother traced outlines, Jaguar buttons inside the body, the mapping list now always fills in, every skin is offered for XInput pads, and no colour-field console warnings.
- **Preview images** are in the `previews` folder.

## Quick start

1. Unzip the folder anywhere (Desktop is fine). Keep the files together.
2. Double-click **`Launch Controller Overlay.bat`**. It opens in a clean app window using Chrome or Edge.
   - You can also just open `index.html` in Chrome, Edge, Opera or Firefox.
3. Plug in your controller and **press any button**. Browsers only reveal a controller after its first press.
4. The right skin is chosen automatically. Pick a different one under **Controller skin** whenever you like.
5. Press **H** for **Overlay mode**, which hides all the menus. Press **H** or **Esc** to bring them back.

No install and no internet needed. Your settings save automatically.

## Built-in skins (94)

| Brand | Skins |
|---|---|
| Microsoft | Xbox Series X\|S (Carbon Black / Robot White), Xbox Elite Series 2, Xbox One (black / white), Xbox 360 (white / black), Original Xbox "Duke", Original Xbox Controller S |
| Sony | PlayStation (original digital), PS1 DualShock (grey / Island Blue), PS2 DualShock 2 (black / Satin Silver / Ocean Blue clear), PS3 DualShock 3 (black / Metallic Blue / Classic White / Deep Red), PS4 DualShock 4 (black / Magma Red / Glacier White / Wave Blue / Midnight Blue), PS5 DualSense (white / Midnight Black / Cosmic Red / Starlight Blue / Volcanic Red), DualSense Edge |
| Nintendo | Switch 2 Pro, Switch Pro, Switch (Joy-Con grip), Wii U GamePad, Wii U Pro, Wii Classic Controller Pro, Wii Remote, GameCube, N64, SNES / Super Famicom (PAL/JP), SNES (US), NES, Famicom, Game Boy, Game Boy Advance |
| 8BitDo | Pro 2, **Pro 3 (G Classic)**, SN30 Pro, M30, **Ultimate 3C+ (Frost White / Avocado Green / Stealth Black)**, **8BitDo 64 (White / Grey)**, **GC Bluetooth (Purple)**, Arcade Stick |
| GameSir | G7 SE, **G7 Pro (Ocean Breeze / Sunset BLVD)** |
| Valve | Steam Controller (black / white) |
| ASUS ROG | Raikiri II Pro (black / white), Raikiri II (Xbox) |
| Logitech | Cordless RumblePad 2 |
| Retro Fighters | Brawler64 (grey / black) |
| Sega | Mega Drive / Genesis 3- and 6-button, Master System, Saturn (black / Japanese grey), Dreamcast |
| Atari / NEC / SNK | 2600 joystick, Jaguar, TurboGrafx-16 / PC Engine, Neo Geo AES stick |
| Arcade & leverless | HORI Fighting Stick α, HORI Fighting Stick α (Tekken 8 edition colours), HORI Fighting Stick Mini (white / black), Mad Catz TE2, Victrix Pro FS, Qanba Obsidian 2, 8BitDo Arcade Stick, Razer Kitsune, generic Vewlix stick, Hit Box |
| Wheels | Thrustmaster Ferrari formula wheel, Thrustmaster Ferrari 458 Spider (both turn with steering and show pedal meters) |
| Train & rhythm | Densha de GO! one-handle (Zuiki), Densha de GO! two-handle (Takara/Taito), dance mat (DDR style) |
| Generic | Generic / XInput pad, Retro USB pad |

**Button mapping notes for the new pads**
- **8BitDo 64 / Brawler64:** the C buttons are read from the right stick (that's how these pads report them on PC and Switch Online), Z is the left trigger.
- **8BitDo pads in general:** the mode you start the pad in (X-input, D-input, Switch, macOS) changes the button numbers the browser sees. X-input mode maps perfectly with no setup; for other modes use *Button mapping*.
- **GameSir G7 Pro, Ultimate 3C+, Raikiri II:** standard Xbox layout; extra back paddles are not reported to browsers unless you assign them to a normal button in the pad's own software.
- **Wheels / Densha de GO! / dance mats:** these report levers and pedals differently between models and adapters. Defaults: wheel steering axis 0, pedals axes 1/2/5; Densha one-handle lever axis 1; two-handle power lever axis 1, brake axis 2.

### Changing the skin
Click the **Skin** button at the top (or press **S**), type to search (e.g. `ps2`, `cube`, `saturn`), and pick one with the mouse or arrow keys + Enter. The choice is saved **for the controller that's connected**, so each pad/stick remembers its own skin. Choose **Auto-detect** to go back.

**New controllers:** Steam Controller (black/white), Retro Fighters Brawler64 (grey/black), Logitech Cordless RumblePad 2, ROG Raikiri II Pro (black/white) and Raikiri II (Xbox), Thrustmaster Ferrari formula wheel (the whole wheel turns with steering, plus Clutch/Brake/Gas meters that learn each pedal's resting position), a DDR-style dance mat, Densha de GO! one-handle (Zuiki, sliding notch lever EB→P5) and the classic Densha de GO! two-handle (Takara/Taito, sliding power lever + swinging brake handle).
Note: wheels, pedals and train controllers report their levers differently depending on the model and adapter. The wheel uses axis 0 for steering and axes 1/2/5 for pedals; the Densha one-handle lever uses axis 1, the two-handle power lever axis 1 and brake axis 2.

**More fight sticks & wheels:** HORI Fighting Stick Mini (white/black), HORI Fighting Stick α in Tekken 8 edition colours (navy body, pink/violet storm panel, PlayStation button labels), and the Thrustmaster Ferrari 458 Spider wheel (turns with steering, Brake/Gas meters).

**Logos:** the PS button, the printed PlayStation logos, the Xbox guide buttons, the Xbox 360 guide sphere and the original Xbox jewels use the logo images you supplied. Settings → Look & display → *Classic coloured PlayStation logo* swaps the PS1/PS2 printed logo to the coloured version.

**PlayStation 1–4 (retraced):** each body is traced from a straight-on photo and made exactly symmetric. L1/R1 and L2/R2 are separate shapes that sit behind the body, so the outline never breaks or overlaps, and every button, stick and logo is placed from the same photo.

**Accuracy:** most pads are traced from straight-on reference photos and drawings (your supplied images, Wikimedia Commons studio photos of the DualShock 1/2/3, DualShock 4, Xbox 360, SNES, NES, Saturn and Wii U, plus manufacturer product shots for the Duke, Controller S, Switch Pro, Switch 2 Pro, 8BitDo Pro 2/SN30 Pro/M30, Mad Catz TE2 and Victrix Pro FS). Every stick, button and d-pad is placed from the same reference. Bumpers and triggers follow each controller's real top edge. The outlines for the PS1–PS5, Xbox 360/One/Series/Duke, GameCube, N64, SNES, Switch, Wii U GamePad, Dreamcast, Mega Drive/Genesis, Saturn and Jaguar skins are traced from reference artwork, and their buttons, sticks and d-pads are placed from the same references.

**Auto-detect** reads the controller's name and USB vendor/product ID. Windows reports every XInput pad as "Xbox 360 Controller", so choose which skin those use (Series, One, 360, fight stick…) under *Controller skin → Xbox/XInput pads auto-use*.

## Features

- **Live display:** buttons light up, sticks move inside their gates, and analog triggers fill as you pull them (optional % meter).
- **Fight sticks and hit boxes:** the lever follows the D-pad, left stick or DirectInput POV hat. Button labels can show Xbox, PlayStation, Street Fighter (LP/MP/HP/LK/MK/HK), Tekken (1/2/3/4), Guilty Gear (P/K/S/H/D) or numbers. The ball-top colour is customisable.
- **Input history / frame log:** a fighting-game-style log with numpad directions, button chips and frame counts at 60 fps. It can sit on the right, on the left or below the pad (horizontal).
- **Multiple players:** show one controller (last used, or a fixed P1–P4), or all connected controllers side by side.
- **Press effects & glow:** six press styles (glow + colour, neon outline glow, keep-colour aura, colour only, outline only, brighten + push). Colour modes: solid colour, RGB cycle, per-button RGB rainbow, or each button's own colour. Sliders for glow size, glow strength, outline width, press shrink and RGB speed, plus an **Idle neon** mode where every button is softly lit. One-click presets: Neon, RGB gamer, **LED pad**, Clean.
- **Constant RGB glow:** always-on LED rings around the sticks, d-pad and face buttons, plus an optional edge light strip, like RGB controllers (e.g. PowerA Advantage). Strength slider included, and it works with every colour mode.
- **Look:** size, opacity, body colour, hide the body (buttons only), stick values, stick direction lines, deadzone and travel.
- **Backgrounds:** a one-click **BG bar** at the top of the stage: Transparent, Chroma green, Chroma blue, Chroma magenta, Black, White, Dark, Custom colour and your own background image. Press **B** to cycle through them.
- **Custom skin image:** load your own controller artwork (PNG). It replaces the drawn body or lays over it, and you can size, move and fade it. The live buttons from the selected layout are drawn on top.
- **Button mapping:** for sticks and pads that report buttons in an odd order. Click *Set*, then press the physical button. You can map buttons, triggers on axes, POV hats and stick axes (with invert). Mappings save per controller.
- **Device tester:** shows raw buttons, axes, mapping type and detected skin for every connected device.
- **Demo inputs:** preview any skin with no controller plugged in (press **D**).

## Works in the background (unfocused) and in OBS

The app keeps reading your controller while you're in your game, while it's behind other windows, and inside an OBS Browser Source.
- **Always start it with `Launch Controller Overlay.bat`.** The launcher opens its own Chrome/Edge window with Chrome's background-throttling switched off. It uses a separate profile, so your normal browser isn't affected.
- A small **● live** pill (bottom-left, hidden in overlay mode) shows the update rate. It also says *"unfocused ✓ still tracking"* when the window isn't focused.
- **Don't minimise the window.** Windows treats a minimised window as hidden, and browsers stop reporting controllers to hidden pages. Leave it open behind your game, or put it on a second monitor. The OBS Browser Source (below) never minimises, so it's the most reliable option.

## Performance: 1000 Hz polling, low CPU

- **Polling:** the controller is read up to **1000 times a second** (Look & display → *Controller polling*: 1000/500/250/125 Hz). Every new reading goes into the input history, so even a 1 ms tap is never missed.
- **Drawing is separate:** the controller is redrawn once per screen refresh, or at a cap you set (*Redraw rate*: 144/120/60/30). Only the parts that actually changed are updated, so holding still costs almost nothing.
- **Glow:** every control has a single soft halo that sits behind the button, never on top of it, so there's no ghosting or doubled outlines. It switches on and off instantly and costs almost nothing to draw.
- **The live pill** (bottom-left) shows the poll rate, new controller readings per second and the redraw fps.
- **Browser limit:** browsers decide how often they refresh controller data internally, so "new data" can read lower than the poll rate. Polling at 1000 Hz guarantees the app never misses an update the browser has.

## Using it in OBS (fully offline, no server)

1. In OBS, add a **Browser** source and **tick "Local file"**.
2. Browse to **Excels Controller Overlay App.html** (the file in this folder).
3. Set Width 1920, Height 1080 (or 1280 × 720). Leave **Custom CSS** empty, because OBS's default CSS can stop transparency working.
4. Right-click the source, choose **Interact**, press any controller button, then press **H** to open the menus inside OBS.
5. Pick your skin, glow and background (**Transparent**). Press **H** to hide the menus, then close the Interact window.

Inside OBS the app starts with its menus hidden automatically. OBS remembers these settings itself, so they survive OBS restarts and "Refresh cache".

**Copying your setup into OBS:** in the app window open **OBS setup**, click **Copy settings code**. In OBS's Interact window press **H**, open **OBS setup**, paste into the box and click **Apply pasted code**.

**Updating the app:** replace `Excels Controller Overlay App.html` with the new version and right-click the source, then choose **Refresh cache of current page**. Your OBS settings are kept.

**The `source` folder** holds the editable code (index.html, css, js). You only need it if you want to modify the app; the single HTML file already contains everything.

## Keyboard & mouse panel (NohBoard-style)

Settings → **Keyboard & mouse panel**. Outlined keys and a mouse that fill with colour while pressed, styled after NohBoard.
- **Layouts:** gaming block (1–5, Q–T, A–G, Z–B, Ctrl/Alt/Space) or full 60% keyboard + arrow keys.
- **Mouse:** left, right, middle, both side buttons, scroll up/down flashes.
- **Options:** position (left / right / below the pad), size, keep-lit time for quick taps, lit colour (or follow the glow colour), outline colour, dark or see-through keys.
- While the panel is on, plain key presses are just displayed, so the app's letter shortcuts need **Alt** (Alt+H, Alt+B …). Esc still leaves overlay mode.

### Why it can't react while the app is unfocused

> *This was wishful thinking at best as it was requested by 2 viewers, but unfortunately may not be possible in the way expected due to the architecture of the app itself.*

The controller side of this app works in the background because of how browsers handle gamepads: the **Gamepad API** reads the controller hardware directly, so Chrome, Edge and OBS can keep polling it even when the window isn't focused (that's what the background-throttling flags in the launcher protect).

Keyboards and mice are different on purpose. A web page only ever receives **keyboard and mouse events for its own focused window**. The moment you click into your game, Windows sends every key press and click to the game, and the browser (or OBS browser source) gets nothing at all. There is no permission, flag or setting that lets a web page read keys typed into other programs. If there were, any website could secretly log passwords, so this is a deliberate security wall in every browser, not a bug in the app.

Programs like **NohBoard** get around this because they are native Windows programs that install a system-wide *keyboard/mouse hook*, something only installed software can do. This app is deliberately a single offline HTML file with no server and nothing to install (that's what makes it work as a simple OBS Local file), so it can't install a hook.

**What does work:**
- The panel lights up while the app window, or OBS's *Interact* window, is focused: good for demos, tutorials, browser games, or showing a control scheme.
- **To show your keys while you're in a game:** run NohBoard (free, open source) alongside, then add it in OBS as a **Window Capture** next to this overlay. Use a dark/purple NohBoard style and it matches the panel.
- A system-wide version built into this app would mean shipping a small native helper program plus a local connection back to the overlay. That's the server setup we removed because it was unreliable, so it's left out on purpose.

## Keyboard shortcuts

| Key | Action |
|---|---|
| H / Esc | Toggle overlay mode (hide menus) |
| + / − / 0 | Zoom in / out / reset |
| B | Cycle background |
| I | Toggle input history |
| C | Clear input history |
| D | Toggle demo inputs |
| G | Cycle press style |
| R | Toggle RGB colour cycle |
| S | Open the skin picker |

With the keyboard & mouse panel switched on, hold **Alt** with these keys (e.g. Alt+H).

## Troubleshooting

- **Nothing shows up:** press a button on the controller. Browsers hide pads until then. Check *Connected devices / tester*.
- **Wrong skin:** pick it manually, or change the XInput default skin.
- **Buttons light up the wrong thing (common on fight sticks in PS3/DirectInput mode):** use *Button mapping*. Many sticks also have a mode switch (XInput/PS4/Switch). XInput mode usually maps perfectly with no setup.
- **PS4/PS5 pads over Bluetooth:** these work in Chrome and Edge directly. Steam Input can also re-expose them as XInput.
- **Reset everything:** OBS & backup → Reset all.

## Files

`previews/` holds preview images: the skins showcase, a PS5 with RGB glow, the app and skin picker, the LED glow, a fight stick with the keyboard panel, a racing wheel, multiple controllers, and Densha de GO! with the dance mat.


```
index.html                     the app
css/style.css                  layout and press effects
js/traced.js                   outlines traced from reference artwork
js/photo.js, js/photo2.js      outlines traced from reference photos
js/skinkit.js                  shoulder/trigger band geometry
js/skins2.js                   accuracy-overhaul skins and new brands
js/logos.js                    logo artwork you supplied (PS mark, classic PS logo, Xbox / 360 / original Xbox), embedded for offline use
js/ps_traced.js                PS1-PS4 outlines and control positions (retraced)
js/new_traced.js               outlines traced from photos for the new controllers
js/new_skins.js                new controllers (Steam, Brawler64, RumblePad 2, Raikiri II, Ferrari wheel, dance mat, Densha de GO!)
js/new_skins2.js               HORI Fighting Stick Mini, α Tekken 8 colours, Ferrari 458 Spider wheel
js/new_skins3.js               8BitDo Ultimate 3C+, 8BitDo 64, 8BitDo GC, Pro 3, GameSir G7 Pro
js/kbm.js                      keyboard & mouse panel
js/ps_skins.js                 PS1-PS4 skins built from that data
img/ada.png                    Ada Ayaya logo (also embedded in the single HTML)
js/skins.js                    all 54 controller skins
js/render.js                   SVG drawing engine
js/app.js                      gamepad polling, detection, mapping, history, settings
Launch Controller Overlay.bat  one-click launcher
```

## Credits

- App: **Excel's Controller Overlay App**. *Vibecoded By E.Limes.* The credit is built in and cannot be removed.
- Engine approach (Gamepad API polling, template skins, OBS URL configuration) inspired by the MIT-licensed [e7d/gamepad-viewer](https://github.com/e7d/gamepad-viewer) and [gamepadviewer.com](https://gamepadviewer.com/).
- Button, stick and trigger placement for the Xbox One/Series, Xbox 360, PS3, PS4, DualSense, GameCube, NES, N64 and fight stick skins follows the real-controller geometry used by gamepadviewer.com and e7d/gamepad-viewer. The other skins are laid out from the real hardware.
- All controller drawings in this app are original vector art. Brand and console names identify which controller each skin represents. This is a fan-made app and is not affiliated with Microsoft, Sony, Nintendo, Sega or 8BitDo.

<img width="1920" height="1080" alt="06-Multiple-controllers" src="https://github.com/user-attachments/assets/8cf6ca8b-1824-480b-9f04-afc5c6c0c120" />
<img width="1920" height="1080" alt="07-Densha-de-GO-and-dance-mat" src="https://github.com/user-attachments/assets/0e3e5a1a-6498-4612-b322-4e3996bd7b31" />
<img width="2400" height="7422" alt="00-Skins-showcase-V1 1" src="https://github.com/user-attachments/assets/db009555-f052-4bab-8968-107f8c5677ba" />
<img width="1920" height="1080" alt="01-PS5-RGB-glow" src="https://github.com/user-attachments/assets/990e3368-21c8-4291-b51d-6b5b14ea1015" />
<img width="1920" height="1080" alt="04-Fight-stick-plus-keyboard-mouse" src="https://github.com/user-attachments/assets/1b3e063c-7f3e-4e56-8dfa-a30568f88517" />
<img width="1920" height="1080" alt="05-Racing-wheel-turning" src="https://github.com/user-attachments/assets/c3734a02-bcc1-403b-9490-1bb549e95cd6" />
