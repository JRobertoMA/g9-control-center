# Changelog

**English** · [Español](CHANGELOG.es.md)

## 0.11.9 — 2026‑12‑23 (stable)

- **Fixed: Circle to Search inside apps on Android 17.** After the update to Android 17, View + R3 and the handle only opened the search on the home screen. Inside an app, G9 Control thought the navigation bar was hidden, swiped up first to reveal it and brought up the taskbar instead, so the search didn’t open. Now it reads the bar’s state correctly, with the bar visible and in full‑screen apps.
- **Fixed: status bar on light theme.** With the system on light theme, the clock and the status bar icons were black over the app’s dark background. They are now always light, as the app is always dark.

## 0.11.8 — 2026‑12‑09 (stable)

- **Rainbow and Multicolor brightness on every G9 无极.** Two testers passed the 0.11.7 “Pending tests” on their G9 无极 (thanks, [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2)), so the Brightness slider now controls both effects on every G9 无极, without running the tests.
- **Restoring brings back the rainbow brightness too.** “Restore all”, profiles and the guided tests now put back the rainbow brightness even when the rings are on Solid, Breathing or Off, where the controller doesn’t store it. The rings show Rainbow for a moment before the saved effect. Before, it could stay changed: for example, after the factory‑settings test.

## 0.11.7 — 2026‑12‑07 (stable)

- **Rainbow and Multicolor brightness on the G9 无极, with “Pending tests”.** The tester in [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2) confirmed that, on the G9 无极, the Brightness slider did nothing with Rainbow or Multicolor. That was expected: the slider changed the color’s brightness, which those effects ignore. According to its firmware, the G9 无极 keeps their brightness in a separate setting. G9 Control now offers two short tests in the blue **Pending tests** banner on the Controller screen: the rings switch to Rainbow and then to Multicolor, very dim, and you say whether you see it. Your settings are put back afterwards. When both tests pass and you send the diagnostic, the slider controls the brightness of both effects on that tablet.
- **Speed with Multicolor** (G9 无极): the Speed slider is now enabled for that effect too.
- **Fixed:** with Rainbow, the brightness slider’s thumb sat slightly to the left of the Speed thumb at the same value. Both now use the same 0–100 scale; the minimum is still 1 %, because 0 % turns the rainbow off.
- **Pending tests:** the notice shown before starting now lists only the tests that will run. Before, it always said the controller would vibrate, be reset to factory settings and switch to DS5, even when those tests were already done.

## 0.11.6 — 2026‑12‑06 (stable)

- **Tablet shortcuts only answer to Legion G9 controllers.** View + button and the on‑screen handle used to react to any controller from the same maker (GameSir), and to any Xbox 360 controller. Now they only react to the G9 models G9 Control supports, in Android, DS5 or Xbox mode. This lets G9 Control live alongside other shortcut apps, such as G8 Control for the GameSir G8+.
- **Rainbow brightness on the G9 (2025) too.** The reporter of [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2) read the G9 (2025) firmware, and it handles rainbow brightness like the G9 2026. It hasn’t been tried on a real G9 (2025) yet. If you have one, please check it: set the rings to Rainbow, press M + left stick ↑ and tap **Read configuration**. The Brightness slider should change. The G9 无极 stays as before until testers check it.

## 0.11.5 — 2026‑12‑05 (stable)

- **Rainbow brightness (G9 2026):** with the Rainbow effect, the ring’s **Brightness** slider now changes the rainbow’s brightness (1–100 %). The controller stores it in a byte that Solid and Breathing ignore; thanks to the reporter of [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2), who found it in the firmware. Hue and saturation are greyed out with Rainbow, since it doesn’t use them. Profiles and backups saved with Rainbow restore its brightness too. Not yet checked on the G9 (2025) and G9 无极, so there it works as before.
- **Fixed: “Sync” for the rings.** It started off when both rings showed the same effect but kept different colors (for example, two rainbows), so only one ring changed. Now it compares only what the effect uses and stays on after applying.
- **GAME_HUB warning:** Lenovo’s app leaves the controller in a submode (GAME_HUB) in which a back button assigned to Home only works when held: a short press does nothing. G9 Control now warns when it reads that submode (Controller screen and back buttons). Unplugging the controller and plugging it back in returns it to the normal submode.

## 0.11.4 — 2026‑12‑03 (stable)

Thanks to everyone who sent diagnostics. Most of these fixes are for macros longer than 11 steps, made with Lenovo’s app:

- **Reading again keeps the macro events already read.** After a long macro, the controller firmware hangs if macro events are read again. G9 Control stops reading them until you reconnect the controller. Before, reading again also lost the events already read.
- **A clearer status after a read:** it says how many macro events were not read and why, instead of a count like “27/31” that looked like a controller fault.
- **If the controller stops responding, reading stops.** Instead of a list of errors, you get one message: the controller usually restarts by itself in about 20 seconds, and it is read again when it reconnects. This can happen when Lenovo’s app has just read a long macro.
- **Home button light:** no extra correction is sent for the part of the color the controller doesn’t store (the hue of a gray, or any color with brightness 0).
- **Log:** “Controller detected in Xbox mode” (or DS5) appears once, not every time the app checks.

## 0.11.3 — 2026‑11‑19 (stable)

- **New “About” card** at the end of the Controller screen: the app version, a link to the [project website](https://jrobertoma.github.io/g9-control-center/) and an optional link to support G9 Control through PayPal. Support is voluntary and doesn’t unlock anything.
- **Security:** commands sent to G9 Control by other apps are now ignored (they only work in development builds), and the hex console follows each controller’s list of supported commands, the G9 2026 included.
- **Narrow windows and large fonts** (tablet in portrait, split screen, bigger system font):
  - the Advanced screen switches to one column, so the console is usable;
  - each macro event takes two rows, so key names and times no longer get cut;
  - the status line at the top takes two lines at most, and the backup shows only its file name;
  - the controller card puts the drawing above the data.
- **Fixed:**
  - “Current mode” said Android while the controller was in DS5;
  - changing the app language while it was open hid four rows of the controller card until the next read;
  - a light effect the app doesn’t know now shows a note instead of no selection.
- Looked into two requests from the XDA thread, tested on the controller:
  - **Inverting stick axes:** the G9 firmware doesn’t support it (the commands exist in Lenovo’s software, but the controller ignores them). Use each game’s “invert Y” option.
  - **A back button as an Android shortcut:** not reliable. The physical Home button sends the same key, and quick double presses get lost. **View + B = Back** (tablet shortcuts) still works.

## 0.11.2 — 2026‑11‑19 (stable)

Thanks to the first G9 无极 (Wuji) owner who ran the pending tests:

- **G9 无极: switching to DS5 mode, instant vibration and factory defaults are now enabled for everyone.** All three G9 controllers (2026, 2025 and 无极) are now fully supported, so the pending tests band no longer appears.
- **Fixed: false “not verified” when setting a light with low brightness or saturation.** The controller stores colors in RGB, so a dim color can only be stored approximately. The check now allows for that, and still catches real errors.

## 0.11.1 — 2026‑11‑18 (stable)

Thanks to the first G9 (2025) owner who ran the pending tests:

- **G9 (2025): switching to DS5 mode, instant vibration and factory defaults are now enabled for everyone.** No need to run the pending tests anymore.
- The G9 (2025) factory light settings are now known (the same as the G9 2026), and the factory reset checks them.
- Fixed: a harmless “Not sent: 04 00 …” line in the log after the instant vibration test.

## 0.11.0 — 2026‑11‑17 (stable)

Everything from the two 0.11.0 test versions, plus:

- **Simplified Chinese (简体中文).** The app follows the system language, or you can choose it in Settings → Apps → G9 Control → Language.
- **Diagnostics include the app’s signature and installer.** These help tell the official app from modified copies. Unofficial modified APKs don’t receive updates, so download G9 Control only from this repository.

New since 0.10.1, if you’re coming from the stable version:

- **Switch to DS5 mode from the app** (G9 2026). DS5 is the only mode in which games make the controller vibrate, and the app switches it back to Android.
- **Test vibration in Android mode** (G9 2026).
- **Quick Settings tiles and a home screen widget** to switch modes without opening the app. They update by themselves, and the app no longer jumps to the front after a switch. New switch: “Open the app when the controller connects”.
- **Pending tests** for the G9 (2025) and the G9 无极: switching to DS5, instant vibration and factory defaults with automatic restore. What passes is unlocked when you send the results.

## 0.11.0‑beta.2 — 2026‑11‑13 (test version)

- **Quick Settings tiles update by themselves:** after switching between Android and DS5, the tiles no longer both stay “on” until you reopen the panel.
- **Home screen widget** *G9 controller mode*: three buttons (Android, DS5, Xbox). The current mode is highlighted, and the widget updates when the controller connects or changes mode.
- **The app no longer jumps to the front** after switching modes from a tile or the widget. New switch in **Controller → Connection mode**: “Open the app when the controller connects” (on by default). When it is off, Android still opens the app for a moment to give it USB permission, and the app goes straight back to the background.
- **Pending tests** for the G9 (2025) and the G9 无极: a blue band offers to test what is not confirmed on those models yet, which takes about a minute:
  - switching to DS5 and back from the app;
  - instant vibration in Android mode;
  - factory defaults, followed by an automatic restore from the backup.
  
  What passes is unlocked on your tablet **when you send the results** (*Send and unlock*): they decide whether it is enabled for everyone.

## 0.11.0‑beta.1 — 2026‑11‑13 (test version)

Ideas taken from [Consolize](https://github.com/sudo-diego/Consolize), tested on the G9 2026:

- **Switch to DS5 mode from the app** (G9 2026): DS5 is the only mode in which games make the controller vibrate, and the app can switch it back to Android.
- **Quick Settings tiles** *G9: Android*, *G9: DS5* and *G9: Xbox*, to switch modes without opening the app.
- **Test vibration in Android mode** (G9 2026): the app makes the grips vibrate itself, both or each one.
- Documented: holding Home for 5 s turns the controller off; A, B, X, Y or Home turn it back on.

## 0.10.1 — stable

- **G9 无极 (Wuji) fully supported:** mode switching is unlocked after the testers’ guided tests. It no longer shows the experimental warning.
- **Factory defaults:** on the G9 无极, it no longer reports “1 not verified” when the reset worked. The rings’ factory settings depend on the model.

## 0.10.0 — stable

First stable version since 0.8.0. It includes everything from the 0.9 and 0.10 test versions listed below.

- **G9 (2025) fully supported:** lights and the button layout are unlocked after the testers’ guided tests. It no longer shows the experimental warning.
- Messages that named the G9 2026 to every controller are now generic.
- Other Legion controllers (G9 无极, G9 Pro, G7) keep their experimental support, and the G3 is detected only.

## 0.10.0‑beta.4 — 2026‑11‑03 (test version)

- **Fixed: settings did nothing on controllers still marked as experimental** (G9 (2025), G9 无极), unless a backup had been exported first. The only warning was the status line. The app now saves the backup by itself before the first change of each session.
- **Fixed: light ring colors got slightly darker with every write** (introduced in 0.10.0‑beta.3). If your rings look a little dimmer or shifted, set their color again.

## 0.10.0‑beta.3 — 2026‑11‑03 (test version)

Thanks to the first testers (G9 无极 and two G9 (2025)):

- **Unlocked after their guided tests:**
  - **G9 无极:** sticks, vibration, lights (including the multicolor effect) and buttons;
  - **G9 (2025):** sticks, vibration, buttons and mode switching.
  - The other areas stay read‑only until they are verified.
- **Guided test fixes:**
  - areas that passed are now unlocked for the right controller, even if it was left in Xbox mode at the end. The test waits for it to come back in Android mode for the final check;
  - light rings set to multicolor or rainbow are restored with their color: the controller ignores the color sent with those effects, so the app now writes it first in solid mode (you may see the solid color for an instant). Black rings no longer “fail” either;
  - the mode step can no longer pass by itself when extra button presses arrive;
  - each controller only gets the steps it supports (for example, the G7 has no lights, vibration or macros).
- **Vibration:**
  - new *Test vibration* card;
  - the 0–4 labels now sit under their marks;
  - tested: the controller only stores 5 levels (in‑between values are rounded down), and games can only make it vibrate in DS5 mode.
- **Dead zones** use the official app’s ranges: inner/start 0–99 and outer/end 1–100, with the inner one always below the outer one (before, 0–50 and 50–100, so a value set in the official app could not be restored).
- The accessibility service now recognizes the controller in DS5 mode, where Android adds “Sony Interactive Entertainment” to its name.

## 0.10.0‑beta.2 — 2026‑11‑02 (test version)

- **Guided test for experimental controllers** (G9 无极 and other Legion models):
  - it tests each setting step by step: writes a test value, reads it back, asks you to check it (or detects the button by itself) and puts your value back;
  - a backup is saved first, and at the end everything is compared with it;
  - areas that pass are unlocked on your tablet, and the results can be sent with one tap.
- The updater accepts version tags with typographic hyphens.

## 0.10.0‑beta.1 — 2026‑11‑02 (test version)

Includes everything listed under 0.9.0‑beta.2, which was never published as a signed release.

- **In‑app updater:** checks this repository’s GitHub Releases (button, or on app start if you enable it; off by default), downloads the APK, verifies its SHA‑256 and signature, and installs it with Android’s confirmation. Betas are optional.
- **Legion family, read‑only:** G9 (2025), G9 Pro, G7 and G3 are detected. Each one only receives the commands the official app declares for it, and sections it lacks show “Not available on this controller” (for example the G7 has no lights, vibration or macros, and only L4/R4). The G3 is detected only.
- **Safety:** a controller in firmware‑update (DFU) mode is never opened, and the hex console cannot send commands outside the connected model’s list.
- **Headphone jack** documented: it only works in Android mode, and its volume is limited by the controller.
- **Richer diagnostics:** USB interface descriptors and Android audio devices (to help support new controllers and check the headphone jack).

## 0.9.0‑beta.2 — not published (included in 0.10.0‑beta.1)

- **New look:** Material 3 Expressive with your wallpaper colors (Material You), always dark. Side menu like the official app: Buttons, Sticks, Triggers, Vibration, Lights, Controller, Test and Advanced.
- **Dead zones as a two‑thumb slider** (inner–outer, start–end), as in the official app.
- Controller drawing with what each back button is assigned to; light effects as connected buttons.
- **Restore backup** in a floating button in each section. *Watch for changes* and *Export JSON backup* move to **Advanced**, with the raw data and the hex console.
- **Circle to Search** with View + R3 or from the handle (simulated navigation‑bar gesture; gesture navigation only).
- **Send diagnostics:** from the app, with a preview of exactly what is sent, an optional contact (Reddit, Telegram or email) and no chip ID. It is the only use of the internet, and only when you tap Send ([privacy policy](PRIVACY.md)).
- **Home as a back‑button target:** the back button sends the controller’s Guide/Home key right away, so a launcher can bind it (e.g. DroidDeck’s Quick Access Menu).
- **Live test in full screen:** the controller no longer moves the app’s focus while testing. Hold **Home** for about 2 seconds to exit (or use the Back gesture).
- **Using the tablet with the controller attached:** an optional accessibility service with controller combos (hold View + Y/X/LB/A/B/RB: notifications, quick settings, recents, home, back, handle) and an on‑screen handle like the stylus one. It only acts on the G9’s keys and does not read the screen.

## 0.8.0 — 2026‑11‑01

- **Bilingual app:** English and Spanish, following the system language. On Android 13+ the language can be chosen for this app only (*Settings → Apps → G9 Control → Language*).
- **New icon** (adaptive, with a monochrome version for themed icons).
- Labels are translated when shown, so a language change applies without restarting the app.
- **Privacy:** profiles no longer include the controller’s chip ID, so they can be shared without it. Backups still keep it.