# 🚀 Release v3.3.0

**A faster card and a faster visual editor. Same features, same options, same YAML.**

v3.3.0 is a performance release. You do not need to change anything in your cards. A card that works in v3.2.x works the same in v3.3.0.

## Summary

| Area | What is better |
|---|---|
| 🃏 Card | Less work on every update of Home Assistant. A card with a clock template (`Date` or `Intl`) is much lighter. `auto` colors, the power bar and the calendar do less work |
| 🖥️ Visual editor | Each change redraws only the open tab, so editing feels faster, also while you drag a color |
| 📚 Documentation | A new guide to when the card recalculates, a few wrong names fixed, and the Custom State Labels guide is complete |

## 🃏 The card

### Cards with `Date` or `Intl` are much lighter

A card whose configuration uses `Date` or `Intl` (for example a template that shows the time, or a color that depends on the hour) was recalculated on **every** update of Home Assistant, from any entity. On a busy system, that is many times per second for every such card.

Now the card recalculates at most **once per second**, and **at once** when an entity that it reads changes. The result on the screen is the same, because the clock itself changes no faster than once per second.

### Less work for each update

- The card goes through only the options that really contain a template or a reference to `custom_data`, not through the whole list each time.
- The color of your theme (for `auto`) is read once for each update, not once for each option.
- The helper that turns a color name into a color (`auto` on the bar color and on the clock tile) is created once and remembers its results, not created again every time.
- The objects that watch which entities a template reads are reused during one update.
- The check "is this update important for this card?" no longer creates temporary lists. It runs for every card on every update, so it must be cheap.

### Less work on the screen

- The background and the icon color variables are written only when the value has changed.
- The power bar of a socket is not rebuilt when its value has not changed. A bar that is above the warning level (`con_warning`) now keeps its pulse smooth, instead of starting the pulse again on every update.
- The calendar does not redraw a grid that is exactly the same as before.
- The time formatter of the "last change" text (person, device tracker) is created once for each language.

## 🖥️ The visual editor

- **Only the open tab is built.** Before, the editor built all ten tabs on every change, and showed one. Now it builds the open tab. A tab opens as fast as before, and a change in a field redraws much less.
- **The style sheet is loaded once.** Before, it was read again on every change.
- **One set of controls.** Before, the editor connected hundreds of listeners to the fields after every change. Now three listeners work for all the fields, and they stay in place.

The editor writes the same YAML as before. The tabs, the fields, the colors, the filters and the actions work in the same way.

## 📊 Measured

These numbers come from a test setup in a simulated browser (jsdom), where the old and the new version run the same scenarios. In a real browser the times are different, but the ratio shows the direction.

| Test | v3.2.x | v3.3.0 |
|---|---|---|
| A card update caused by its own entity (a card with `auto` colors and templates) | 1.37 ms | 0.57 ms |
| Reads of the theme style for `auto` colors, in 1500 such updates | 15 000 | 3 000 |
| Canvases created for color conversion, in 1500 such updates | 3 000 | 0 |
| An update of a card with `Date` in a template, when another entity changed | about 80 µs | under 1 µs |
| One redraw of the visual editor | about 17 ms | about 2 ms |
| Elements in the editor, with one tab open | about 480 | about 70 |

## ✅ What did not change

- Every option, every default value and every YAML you have.
- The look of every card type.
- What the editor writes to the YAML.

To check this, the output of the old and the new files was compared. For the card, 17 scenarios gave the same HTML: lights, sockets with a power bar, persons, temperature sensors, calendar, clock, weather, fan, cover, media player, climate, vacuum, blank card, `visible_if` and templates with `Date`. For the editor, 16 configurations were tested, and every tab, field, switch, select, color, filter slider and action was used. The HTML of the open tab, and every configuration that the editor sends, were the same in all 1908 compared steps.

## ⚠️ Three small differences

1. **`Date` and `Intl` are checked once per second.** If your template shows something that changes faster than once per second, it is shown at most once per second.
2. **The power bar pulse is smooth.** It no longer starts again with every update.
3. **The editor error appears in the open tab.** Because only the open tab is built, a wrong value (for example text where a number is expected) can show the message only when you open the tab with that option. See [Visual Editor](edytor_3.md#if-the-editor-shows-an-error-message).

## 📚 Documentation

**New**

- [When the card recalculates](configuration_3.md#when-the-card-recalculates) — the exact rule of when a template, `custom_data` and `visible_if` are calculated again. [Conditional Visibility](visible_if_3.md#when-the-condition-is-checked) has its own short version.
- [Custom State Labels](custom_states_labels_3.md) is now complete: the second line of a thermostat and a weather card, `value2_size`, HTML in the text, empty text, and the rules for templates in labels. The old page `custom_states_labels.md` now only points to the new guide, so old links keep working.
- `blank_card` is in the [Configuration Reference](configuration_3.md), and the [Blank Card](blank_card_3.md) guide is in the README.
- The [community index](card_guides_3.md) is in the README.

**Corrected**

- The error messages in the console start with `[PSB]`, not with `[piotras-smart-button]` ([Custom Data & Templates](custom_data_guide_3.md), [AI helper](ai_helper_3.md)).
- `background_gradient` and `icon_off` are removed from the list of options that accept a template. The card has no such options that work. The option for the gradient is `background_gradient_angle`.
- [Calendar](calendar_3.md): `name_size` is the size of the grid, and `state_size` is the size of the event details, as in the editor. The description of the card size is corrected.
- The font size of a clock goes up to 60 px, not 40.
- The broken link in [Blank Card](blank_card_3.md) is fixed, and the height of an empty canvas is described exactly.
- The text that told you that the card recalculates "on every update" is corrected in the guides of Custom Data, Custom State Labels, Custom States On & Blockade and Conditional Visibility.
- The AI helper text says version 3.3. The new editor message `[PSB editor] listeners failed` is in the list of messages.
- The guides of the light, the vacuum, the cover, the gate and the fan use the same style for the names of the editor fields. The headers of the weather, person, socket, script and navigation guides have the same icons as in the README.

## 🔄 How to update

1. **HACS:** open Piotras Smart Button and press **Update**. Then hard reload your browser (`Ctrl+Shift+R`).
2. **Manual:** replace `piotras-smart-button.js` and `piotras-smart-button-editor.js` in `config/www/piotras-smart-button/`. In **Settings → Dashboards → Resources**, change the resource to:

```
/local/piotras-smart-button/piotras-smart-button-loader.js?v=3.3.0
```

> 💡 After every update, change the number after `?v=` (or clear the browser cache), otherwise the browser may keep running the old file.

## 🐞 If something looks different

Open the browser console (F12). A message that starts with `[PSB]` tells you what to check. If you see a difference from v3.2.x, open an issue on GitHub and add the YAML of the card.

> 🔙 Back to the [Main README](../README.md)
