# DS Build

DS Build is a Windows desktop app feature that recreates a Direct Strike spawn in the **Direct Strike Tutorial** map. It reads a DS-FEN string and automates the worker input needed to place the units and research the selected upgrades.

> DS Build controls the mouse and keyboard. Do not use either while a build is running. Use **Cancel** if you need to stop it.

## Requirements

- The Windows dsstats desktop app. DS Build is not available in the browser PWA or on other operating systems.
- StarCraft II running the **Direct Strike Tutorial** map.
- The position 1 and position 4 workers centered in their build areas.
- The position 1 worker assigned to hotkey **1** and the position 4 worker assigned to hotkey **2**.

If input lands in the wrong place, make sure StarCraft II is on the primary display and check the Windows display-scaling setting.

## Build a spawn

1. Open **DS Build** from the desktop app navigation.
2. Paste a DSF1 string into **Player DS-FEN**, or choose **Create FEN** to build one in the visual editor.
3. Select **Build player** and choose position 1 or position 4 as the target side.
4. Choose **Check FENs**. The app shows the commander, unit and upgrade counts, encoded side, target side, and whether mirroring is required.
5. Choose **Start build** and switch to StarCraft II during the five-second countdown.
6. Leave the mouse and keyboard alone until the app reports that the build has finished.

The app automatically reflects the formation when the selected target side differs from the side stored in the DS-FEN. It does not modify the original DS-FEN text.

## Create or edit a DS-FEN

Choose **Create FEN** or **Edit / create FEN** to open the visual spawn editor. Select the commander, side, placement layer, units, forms, and upgrades, then place units on the Direct Strike build grid. Changes produce a DSF1 string that can be validated and built immediately.

DSF1 preserves:

- Commander and original side.
- Separate ground and air placement layers.
- Unit counts and positions.
- Toggle forms such as landed Vikings and Thor AP mode.
- Selected upgrades.

Unit-menu toggles used during construction are returned to their default state after placement.

## Build both sides

Paste a second string into **Opponent DS-FEN (optional)**, enable **Build opponent**, and select its target side. When both builds are enabled, the app prepares them in one run and executes global tutorial preparation commands only once.

## Options

- **Skip upgrades** places units without researching the upgrades stored in the DS-FEN. Use this when the tutorial already has the required research.
- **Clear** clears all units before building.
- **Reset** resets research before building. This is enabled by default.
- **Base** toggles an unkillable base.
- **Vision** enables full-map vision.

## Open a shared build

DS Build accepts `fen` and `opponentFen` query parameters on the `/dsbuild` route. The page loads and validates supplied strings automatically. URL-encode DS-FEN values when constructing a link.

## Troubleshooting

- **Start build is unavailable:** use the Windows desktop app, select at least one non-empty build, and validate the DS-FEN.
- **The DS-FEN is invalid:** check its version, commander, units, positions, forms, and upgrade symbols. The current format begins with `DSF1`.
- **A commander is unsupported:** update the desktop app and retry; support depends on the unit catalog included with that version.
- **Units are placed incorrectly:** recenter both workers, restore hotkeys **1** and **2**, use the primary display, and verify display scaling.
- **You need control back:** choose **Cancel**. Cancellation takes effect at the next safe point in the input sequence.
