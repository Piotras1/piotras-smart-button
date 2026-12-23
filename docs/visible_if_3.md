# 👁️ Conditional Visibility

Use `visible_if` to show or hide a card. The card is shown when the condition is true and hidden when it is false.

This option is not in the visual editor. Add it in the code editor (YAML), at the top level of the card.

## How it works

```yaml
type: custom:piotras-smart-button
entity: switch.socket_1
visible_if: false
```

If `visible_if` is not set, the card is always shown. The card checks the condition again when something that the condition reads changes, so the card appears and disappears on its own when the state changes. See [When the condition is checked](#when-the-condition-is-checked).

## What you can put in `visible_if`

| Value | Result |
|---|---|
| `true` | The card is shown |
| `false` | The card is hidden |
| A template: `p{{{ ... }}}q` | The card is shown when the template returns a true value |

Any other value is treated as true or false by its content. A text such as `"off"` counts as true, so do not use plain text.

## Templates

A template starts with `p{{{` and ends with `}}}q`. Inside is JavaScript. You must use `return`.

In a `visible_if` template, read Home Assistant data through `card._hass`:

| Name | What it is |
|---|---|
| `card._hass.states` | All entities. Use `card._hass.states['binary_sensor.someone_home'].state` |
| `card._hass.user` | The logged-in Home Assistant user. For example `card._hass.user.is_admin` |

Write `card._hass.states['entity_id']?.state` with the `?.` sign. If the entity does not exist, the card is hidden instead of showing an error.

In YAML, write the template as a block that starts with `|-`, as in the examples below. The template goes on the next line, indented.

## Example 1: show the card only when someone is home

```yaml
type: custom:piotras-smart-button
entity: switch.socket_1
name: Washing Machine
icon: mdi:washing-machine
visible_if: |-
  p{{{ return card._hass.states['binary_sensor.someone_home']?.state === 'on'; }}}q
```

When `binary_sensor.someone_home` is `on`, the card is shown. In every other state, it is hidden.

## Example 2: show the card only to administrators

```yaml
type: custom:piotras-smart-button
entity: switch.server_rack
name: Server Rack
icon: mdi:server
visible_if: |-
  p{{{ return card._hass.user.is_admin === true; }}}q
```

The card is shown to users with administrator rights. Other users do not see it.

## When the condition is checked

The card checks `visible_if` together with the rest of its content. It checks it again when:

- an entity that your template reads changes. The card notes which entities the template reads, for example `card._hass.states['binary_sensor.someone_home']`, and watches only those,
- the language, the user or the theme of Home Assistant changes,
- your configuration uses `Date` or `Intl`, for example `new Date().getHours()`. The card then checks the condition at most once per second,
- the template lists all entities, for example with `Object.keys(card._hass.states)`. The card then checks it on every update.

A change of any other entity does not run the template again. The full rule is in [When the card recalculates](configuration_3.md#when-the-card-recalculates).

## Good to know

- You can use more than one entity in a template. For a longer template, use a YAML block with `|`.
- A condition that depends on the clock, for example the hour, is checked at most once per second, and only when Home Assistant sends an update. On a very quiet system, the card can show the old result until the next update.
- A hidden card does not react to taps. It is not displayed.
- `visible_if` hides the card on the dashboard. It does not stop the entity or the actions from working in Home Assistant.
- `visible_if` hides the card for the user who looks at the dashboard. It is not a security feature. Use Home Assistant permissions to protect devices.

## Go further

- 🏷️ [Custom State Labels](custom_states_labels_3.md) — your own text for each state
- 🎛️ [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md) — decide what counts as "on" and lock the card
- 🧩 [Custom Data & Templates](custom_data_guide_3.md) — your own logic in JavaScript
- 🖱️ [Custom Tap](custom_tap_3.md) — clickable elements and your own panels
- ⚙️ [Configuration Reference](configuration_3.md) — the full list of options

> 🔙 Back to the [Main README](../README.md)
