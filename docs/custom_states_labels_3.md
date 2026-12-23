# 🏷️ Custom State Labels

Use `custom_states_labels` to write your own text for the state badge of a card. For example, show `Bright` instead of `DIM`, or `Hot` instead of a number.

This option is not in the visual editor. Add it in the code editor (YAML), at the top level of the card.

## How it works

You write a list of pairs. On the left is the state to match. On the right is the text to show.

```yaml
type: custom:piotras-smart-button
entity: light.living_room
name: Living Room
custom_states_labels:
  "off": Dark
  "0-30": Dim
  "31-70": Medium
  ">70": Bright
```

Always put the left side in quotes. Without quotes, YAML can read `on` and `off` as true and false, and a key that starts with `>` is not valid.

If no pair matches, the card shows its usual text. This is `name_on` and `name_off` if you set them, or the built-in text for the entity type.

## What the left side can be

The card checks the pairs in this order:

1. **The exact state of the entity**, for example `"playing"`, `"home"` or `"armed_away"`. Capital letters do not matter.
2. **The level of a light, fan or cover.** If the state did not match, the card tries the number: brightness in percent for a light, speed in percent for a fan, and position in percent for a cover.
3. **A number rule**, if the state is a number, for example a temperature, humidity or battery sensor.

The number rules:

| Rule | Matches |
|---|---|
| `">=80"` | 80 and more |
| `">80"` | more than 80 |
| `"<=20"` | 20 and less |
| `"<20"` | less than 20 |
| `"21-60"` | from 21 to 60, both included |

The card checks the number rules in the order you write them, and the first match wins. Put the most narrow rule first.

A range such as `"0-20"` followed by `"21-60"` leaves a gap for numbers like 20.5. To avoid gaps, use the signs:

```yaml
custom_states_labels:
  "<=20": Low
  "<=60": Medium
  ">60": High
```

An exact match always wins over the number rules. For a light, a fan or a cover, do not add the keys `on` or `open` if you want the percent rules to work, because the exact key would match first.

## Where the text appears

- On most cards, the text replaces the state badge.
- Your text wins over `name_on`, `name_off` and the built-in texts, but only for the states you list. Other states keep their usual text.
- The text changes only the badge. It does not change what counts as "on". For that, see [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md).

Three cards work a little differently:

| Card | What happens |
|---|---|
| Thermostat | The badge still shows the room temperature. Your text appears as a second badge. The card matches it against the heating state (`heating`, `cooling`), then the mode (`heat`, `off`), then the preset. The first match is shown |
| Weather | The badge still shows the weather. Your text appears as a second badge. The card matches it against the temperature, so use number rules |
| Clock | Your text appears under the clock as a greeting. The card matches it against the hour, from 0 to 23 |

## Thermostat and weather: a second line

On a thermostat and on a weather card, the badge keeps its usual value (the room temperature, the weather). Your text appears as a **second, smaller badge** below it.

- **Thermostat.** The card looks for your text in three places, in this order: the heating state (`hvac_action`, for example `heating`, `cooling`, `idle`), the mode (the state, for example `heat`, `off`), and the preset (`preset_mode`, for example `eco`, `away`). The first match is shown. These are names, so write exact words. Number rules do not work here.
- **Weather.** The card matches the temperature, so use number rules.
- If nothing matches, the second line is not shown.
- An empty text (`""`) is a valid match. It stops the search and shows nothing, so you can hide the second line for one state, for example `"off": ""`.
- The size of the second line is `value2_size`. The default is `state_size` minus 5, and at least 8.

```yaml
type: custom:piotras-smart-button
entity: climate.living_room
name: Living Room
custom_states_labels:
  "off": ""
  heating: Heating
  eco: Eco
value2_size: 10
```

## HTML in the text

The text on the right is inserted as HTML. You can use `<b>`, `<br>`, emoji and `<span style='...'>`:

```yaml
custom_states_labels:
  ">26": >-
    <span style='background: rgba(0,0,0,0.5); padding: 4px 10px; border-radius: 6px; color: #ef4444; font-weight: bold;'>Hot! 🔥</span><br>
    <span style='font-size: 15px; opacity: 0.85;'>Light and breezy.</span>
```

- A long text wraps by itself. To break a line in a chosen place, write `<br>`. The sign `\n` does not work.
- Inside `style`, use single quotes (`style='...'`). Double quotes break the YAML of the key.
- For a long text, use a folded block (`>-`), as above. The lines are joined into one text.
- This works for every type of card on this page. The HTML changes only the look, not the matching.

## Example 1: words for a temperature sensor

```yaml
type: custom:piotras-smart-button
entity: sensor.living_room_temperature
name: Living Room
icon: mdi:thermometer
custom_states_labels:
  "<18": Cold
  "<=24": Comfy
  ">24": Hot
```

The badge shows `Cold`, `Comfy` or `Hot`, depending on the temperature.

## Example 2: a greeting on the clock

```yaml
type: custom:piotras-smart-button
entity: on.clock
custom_states_labels:
  "5-11": Good morning
  "12-17": Good afternoon
  "18-21": Good evening
  "22-4": Good night
```

A range where the first number is bigger than the second goes over midnight. `"22-4"` means from 22:00 to 04:59.

The greeting needs **Show entity state** to be on (it is on by default). You can change its size and color in the **📝 Text** tab, in the **Greeting** section: **Greeting font size** and **Greeting color**.

## Good to know

- The text on the right can also come from a template or from `custom_data`. See [Custom Data & Templates](custom_data_guide_3.md). Only the right side can be a template or a reference. The left side is always a plain key. The right side must be the whole template or the whole reference, not a mix with other text. A template in a label can read `customData`, but not `states`. Read the entity in `custom_data` first.
- Keys that start with `>` must be in quotes. Keys that start with `<` can be without quotes, but it is better to quote all number rules.
- The older name `vacuum_states_labels` works in the same way.
- The card checks the labels when something they read changes. See [When the card recalculates](configuration_3.md#when-the-card-recalculates). The greeting on the clock is checked every second, together with the clock.

## Go further

- 🎛️ [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md) — decide what counts as "on" and lock the card
- 👁️ [Conditional Visibility](visible_if_3.md) — show or hide the card
- 🧩 [Custom Data & Templates](custom_data_guide_3.md) — your own logic in JavaScript
- 🖱️ [Custom Tap](custom_tap_3.md) — clickable elements and your own panels
- ⚙️ [Configuration Reference](configuration_3.md) — the full list of options

> 🔙 Back to the [Main README](../README.md)
