# 🖼️ Blank Card (Clean Canvas)

Set `blank_card: true` to turn the card into an empty canvas. The whole surface of the card shows only the `name`, and you build everything inside it yourself with HTML, CSS and SVG. Use it for dashboards, diagrams, button panels and any layout the normal card cannot draw.

This option is in the visual editor (General tab, **Blank card (clean canvas)**) and in the code editor (YAML).

## How it works

```yaml
type: custom:piotras-smart-button
card_width: auto
card_height: 120
blank_card: true
show_shadow: false
name: Hello
```

When `blank_card` is `true`, the card:

| What | Result |
|---|---|
| The 9-position grid (`icon_mode`, `name_mode`, `value_mode`) | Ignored. There are no positions |
| Icon, state text, slider, player | Not drawn. `show_icon`, `show_state`, `show_more` and `show_player` are always `false` |
| `name` | The only content. It fills the whole card |
| `entity` | Optional. See [Entity](#entity-optional) |
| Clock, calendar and weather mode | Not used. An entity `on.clock`, `on.calendar` or `weather.*` is ignored |

`blank_card` is `false` by default. Write it as `true` without quotes. The text `"true"` does not turn the mode on.

## Options

| Option | Default | What it does |
|---|---|---|
| `blank_card` | `false` | `true` turns the card into a clean canvas |
| `name` | none | The content of the canvas. HTML, a template `p{{{ ... }}}q`, or a reference such as `customData.name` |
| `show_name` | `true` | `false` hides the canvas |
| `name_size` | `14` | Base font size of the canvas in px. Use `em` inside your HTML to scale from it |
| `text_color` | `#ffffff` | Color of the text |
| `font_style` | `1` | `1` normal, `2` small caps, `3` monospace, `4` uppercase with letter spacing |
| `text_shadow` | `true` | `false` removes the shadow of the text |
| `card_width` | `140` | A number in px, or `auto` to fill the available width |
| `card_height` | `120` | A number in px, or `auto`. See [Height](#height) |

`name` must be the whole value of the field. A template inside a longer text does not work. For a longer template, put it in [Custom Data](custom_data_guide_3.md) and use `name: customData.name`.

## The canvas

The canvas fills the card inside the border. It is a column that works like this:

- the content is centered vertically
- every block is as wide as the card. Use `margin:auto` or `align-self:center` on a block that should be narrower
- the text is centered and wraps to the next line
- the canvas does not scroll. Content that is too tall is cut off. A block with its own height may also be squeezed to fit. Add `flex:none` to a block that must keep its height
- the `name` is inserted as HTML, so `<b>`, `<div>`, `<svg>` and `style="..."` work as written. Text that comes from entities should be escaped, for example with an `esc()` helper

## Height

| `card_height` | Result |
|---|---|
| A number, for example `200` | The card is exactly this tall. The canvas is smaller by the border, for example `198` px with `border_width: 1` |
| `auto` | The card is as tall as your content, plus the border |

With `auto`:

- the height is measured again when the width of the card changes, so text that wraps to more lines makes the card taller
- the height is measured again when an image inside the canvas finishes loading
- when the content has no height, for example an empty canvas or only an image that is not loaded yet, the card is `icon_wrap_size` + 32 px tall, which is `80` px with the default `icon_wrap_size`
- `height:100%` inside the canvas does not stretch anything, because the card takes its height from the content. Use a number for `card_height` when you need `height:100%`

## Clicks and actions

The canvas itself ignores the pointer, so a click on the card goes to the card. The actions work as in every other card:

| Action | Result in a blank card |
|---|---|
| `tap_action` not set, with an `entity` | The entity is switched on and off (light, switch, fan, cover and similar). Other entities, for example a sensor, open the more-info window |
| `tap_action` not set, without an `entity` | Nothing happens |
| `tap_action: {action: none}` | Nothing happens |
| `double_tap_action`, `hold_action` | Do nothing until you set them. They work when set |
| `tap_action` set by you | Always used, also without an `entity`. For example `navigate` and `call-service` |

Elements with [Custom Tap](custom_tap_3.md) are clickable on their own. A click on such an element runs only its own action and not the action of the card.

Anything else you want to click, scroll or drag inside the canvas needs `pointer-events:auto` in its style. Without it the click goes through to the card.

## Entity (optional)

You do not need an `entity`. Set one when you want:

- the default tap action in the table above
- different background images for on and off (see below)

The entity does not change the colors of the background. Only the background images change.

| Entity state | Background image |
|---|---|
| On | `background_image_on` |
| Off | `background_image_off`. When it is not set, `background_image_on` is used |
| No `entity` | Counts as off |

Background images need `show_image: true`.

## Background, border and shadow

| Option | Default | What it does |
|---|---|---|
| `background_color1`, `background_color2`, `background_color3` | `#1a1a2e`, empty, empty | One color is solid. Two or three colors make a gradient. `auto` uses the background of the Home Assistant card |
| `background_gradient_angle` | `135` | Angle of the gradient in degrees |
| `show_image`, `background_image_on`, `background_image_off` | `false`, none, none | Background image. See [Entity](#entity-optional) |
| `border_width`, `border_color`, `border_radius` | `0`, `rgba(255,255,255,0.2)`, `12` | Border of the card |
| `show_shadow` | `true` | A dark gradient over the card. Set `false` for a clean canvas. The layer is then removed |

## In the visual editor

Turn on **Blank card (clean canvas)** in the General tab. The editor then:

- writes `blank_card: true`, `show_icon: false` and `show_state: false`
- removes `entity`, `show_more` and `show_player`
- hides the **Icon**, **Layout** and **Slider & Power** tabs, and the **Show icon** and **Show entity state** switches
- renames the field **Display name** to **Canvas content (name)**
- keeps the **Entity** field, because the entity is optional

When you turn it off, the editor removes `blank_card`, `show_icon` and `show_state`. In the same editing session it also puts back `entity`, `show_more` and `show_player`. After you close and open the editor again, the `entity` is not restored.

The name field in the editor is one line long. Write longer HTML and templates in the code editor (YAML).

## Example 1: a text

```yaml
type: custom:piotras-smart-button
card_width: auto
card_height: 120
blank_card: true
show_shadow: false
name: Hello
```

The card shows `Hello` in the middle.

## Example 2: a value from Custom Data

```yaml
type: custom:piotras-smart-button
card_width: auto
card_height: auto
blank_card: true
show_shadow: false
custom_data:
  temperature: |-
    p{{{
      const value = states['sensor.living_room_temperature']?.state ?? '--';
      return `
        <div style="padding:16px">
          <div style="font-size:3em;font-weight:800">${value}°C</div>
          <div style="opacity:.7">Living room</div>
        </div>`;
    }}}q
name: customData.temperature
```

The card is as tall as the two lines. When `sensor.living_room_temperature` changes, the value changes with it.

## Example 3: buttons

```yaml
type: custom:piotras-smart-button
card_width: auto
card_height: 90
blank_card: true
show_shadow: false
custom_data:
  buttons: |-
    p{{{
      const button = (label, tap) =>
        `<div ${tap} style="flex:1;padding:14px 0;border-radius:10px;background:rgba(255,255,255,.12);cursor:pointer">${label}</div>`;
      return `
        <div style="display:flex;gap:8px;padding:0 12px">
          ${button('Light', customTap.id({ action: 'toggle', entity: 'light.living_room' }))}
          ${button('Details', customTap.id({ action: 'more-info', entity: 'sensor.living_room_temperature' }))}
        </div>`;
    }}}q
name: customData.buttons
```

**Light** switches the light, and **Details** opens the more-info window of the sensor. The card has no `entity`, so a click next to the buttons does nothing.

## Example 4: pictures for on and off

```yaml
type: custom:piotras-smart-button
entity: light.living_room
card_width: auto
card_height: 160
blank_card: true
show_shadow: false
show_image: true
background_image_on: /local/living_room_on.jpg
background_image_off: /local/living_room_off.jpg
name: Living room
```

The picture changes with the light. A click on the card switches the light.

## Example 5: a list that scrolls

```yaml
type: custom:piotras-smart-button
card_width: auto
card_height: 200
blank_card: true
show_shadow: false
custom_data:
  list: |-
    p{{{
      const rows = Array.from({ length: 12 }, (_, i) =>
        `<div style="padding:10px;border-bottom:1px solid rgba(255,255,255,.1)">Item ${i + 1}</div>`
      ).join('');
      return `<div style="flex:1;min-height:0;overflow-y:auto;pointer-events:auto;overscroll-behavior:contain">${rows}</div>`;
    }}}q
name: customData.list
```

The canvas does not scroll, so the list has its own scroll area. `flex:1;min-height:0` makes it as tall as the card, and `pointer-events:auto` lets the mouse wheel and the finger reach it.

## Good to know

- The card calculates its content again only when something it depends on changes, for example an entity that your template reads. A change of any other entity does not touch the canvas, unless your configuration uses `Date` or `Intl`. See [When the card recalculates](configuration_3.md#when-the-card-recalculates) for the full rule.
- The canvas is replaced only when the HTML that your template makes is different. Animations in SVG and CSS keep running while the HTML stays the same. When the HTML changes, for example because a displayed value changed, the animations start again.
- `visible_if` works in a blank card as in every other card. See [Conditional Visibility](visible_if_3.md).
- The `name` is inserted as written. Do not put text from outside, for example the name of an entity, into your HTML without escaping it.

## Go further

- 🧩 [Custom Data & Templates](custom_data_guide_3.md) — your own logic in JavaScript
- 🖱️ [Custom Tap](custom_tap_3.md) — clickable elements and your own panels
- 👁️ [Conditional Visibility](visible_if_3.md) — show or hide the card
- ⚙️ [Configuration Reference](configuration_3.md) — the full list of options

> 🔙 Back to the [Main README](../README.md)
