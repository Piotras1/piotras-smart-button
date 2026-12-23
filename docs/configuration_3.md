# ⚙️ Configuration Reference

The full list of options of the card. The options are in the same groups as the tabs of the visual editor. At the end are the options that exist only in YAML.

Every card starts with:

```yaml
type: custom:piotras-smart-button
```

If you do not write an option, the card uses the default value from the tables.

## The `auto` value

Many options accept `auto`. The card then takes the value from Home Assistant, so it fits your theme. In the visual editor, these fields have an **Auto** button.

| Option | What `auto` does |
|---|---|
| `card_width` | The card fills the available width |
| `card_height` | The card fits its content. See [Size](#-size) |
| `background_color1`, `background_color2`, `background_color3` | The card color of your Home Assistant theme |
| `icon_color`, `icon_color_on` | The color of the entity, for example the current color of a light. If the entity has no color, the default color |
| `text_color`, `value_color` | The text color of your theme. It follows light and dark mode |
| `border_color` | The border color of your theme. See [Size](#-size) |
| `bar_color` | A soft tint of the text color of your theme |
| `bar_icon_color`, `slider_label_color` | The text color of your theme |
| `clock_tile_bg` | A soft tint of the text color |

The colors that follow your theme change at once when you switch the theme.

## ⚙️ General

| Option | Default | What it does |
|---|---|---|
| `entity` | none | The entity of the card. Use `on.clock` for a clock and `on.calendar` for a calendar. A card can also work without an entity |
| `name` | none | The name shown on the card |
| `show_icon` | `true` | Shows the icon |
| `show_name` | `true` | Shows the name |
| `show_state` | `true` | Shows the state badge |
| `show_press_effect` | `true` | The card shrinks a little when you press it. Set `false` to turn it off |
| `blank_card` | `false` | Turns the card into a clean canvas that shows only the `name`, as HTML. Write `true` without quotes. See [Blank Card](blank_card_3.md) |

## 📐 Size

| Option | Default | What it does |
|---|---|---|
| `card_width` | `140` | Width. A number in px, a percent such as `100%`, or `auto` (fills the available width) |
| `card_height` | `120` | Height. A number in px, or `auto` (fits the content) |
| `border_radius` | `12` | Rounded corners in px. Range in the editor: 0–80 |
| `border_width` | `0` | Border width in px. Range in the editor: 0–20. If `border_color` is `auto` and you do not set `border_width`, the card uses the width of the Home Assistant card border, usually 1 px. Set `0` for no border |
| `border_color` | `rgba(255,255,255,0.2)` | Border color. Use `auto` for the border color of your Home Assistant theme |
| `box_shadow` | none | Outer shadow, as a CSS value. For example `0 0 12px rgba(0,0,0,0.8)` |

**Auto height.** With `card_height: auto`, the card measures its content: the icon, the name, the state and the bottom bar. It grows when the content needs more space, for example with a bigger font or with the bar turned on. It is never lower than `icon_wrap_size` + 32 px. A calendar needs at least 200 px, and it grows with `name_size`. In a Sections view, the card also fills the whole cell when the cell is taller than the content.

**Auto border.** `border_color: auto` uses the border color of your theme (`--ha-card-border-color`). If your theme does not set it, the card uses a soft tint of the text color of your theme, so the border is visible in light and dark mode.

## 🖼 Background

| Option | Default | What it does |
|---|---|---|
| `background_color1` | `#1a1a2e` | The background color. Use `auto` for the card color of your Home Assistant theme |
| `background_color2` | empty | A second color. With it, the background becomes a gradient. It can be `auto` too |
| `background_color3` | empty | A third color for the gradient. It can be `auto` too |
| `background_gradient_angle` | `135` | The direction of the gradient. Range in the editor: 0–360 |
| `show_image` | `false` | Uses an image as the background instead of the colors |
| `background_image_on` | none | The image when the card is on. For example `/local/images/on.jpg` |
| `background_image_off` | none | The image when the card is off. If empty, the card uses the image for on |
| `show_filter` | `false` | Turns on the filters of the **🎨 Filters** tab |
| `show_shadow` | `true` | The inner shadow of the card |

With only `background_color1`, the background is a solid color. With two or three colors, it is a gradient.

## 🎨 Filters

Filters change the whole background: colors, gradients and images. They work when `show_filter` is `true`.

| Option | Default | What it does |
|---|---|---|
| `image_filter_on` | `brightness(1) saturate(1.1)` | The filter when the card is on |
| `image_filter_off` | `brightness(0.45) saturate(0.2) grayscale(0.5)` | The filter when the card is off |

In the editor, you set each filter with three sliders: **Brightness** (0–2), **Saturate** (0–2) and **Grayscale** (0–1). The editor writes the result as text in the form above.

## 💡 Icon

| Option | Default | What it does |
|---|---|---|
| `icon` | none | The icon, for example `mdi:lightbulb`. If empty, the card shows `mdi:lightning-bolt`. Battery, temperature, humidity, weather and cover cards choose their own icon |
| `icon_on` | none | The icon when the card is on. If empty, the card uses `icon` |
| `icon_color` | `#f0c040` | The icon color when the card is off. Use `auto` to take the color from the entity |
| `icon_color_on` | `#ffffff` | The icon color when the card is on. Use `auto` to take the color from the entity |
| `icon_size` | `28` | Icon size in px. Range in the editor: 10–100 |
| `icon_wrap_size` | `48` | The size of the circle or square behind the icon, in px. Range in the editor: 20–120 |
| `icon_style` | `circle_color` | The shape behind the icon: `circle_color`, `circle`, `square_color`, `square` or `none` |
| `show_icon_full` | `true` | Keeps the icon inside the card. Set `false` to let it go over the edge |
| `icon_over_size` | `4` | How much the icon goes over the edge, when `show_icon_full` is `false`. A higher value gives a smaller overlap. Range in the editor: 2–10 |
| `cover_type` | `auto` | The type of a cover, for the automatic icon: `auto` (taken from the `device_class` of the cover), `shutter`, `blind`, `curtain`, `garage`, `gate`, `door` or `window`. It works only when `icon` and `icon_on` are empty |

With `auto`, the color comes from the entity: for a light, its `rgb_color` or `hs_color`. If the entity has no color, the card uses the default.

On a calendar card, `icon_color` and `icon_color_on` are the colors of the past days and of the today badge. With `auto`, the card uses the default colors. The number of today changes its color by itself when it would be hard to read on the badge. See [Calendar](calendar_3.md).

**Automatic icon of a cover.** When `icon` and `icon_on` are empty, a cover card chooses the icon by the type and the state of the cover: one icon for closed, one for open, and an arrow while the cover is opening or closing. A cover that is only partly open uses the open icon. An icon that you set always wins.

| Type | Closed | Open |
|---|---|---|
| `shutter` (also the default) | `mdi:window-shutter` | `mdi:window-shutter-open` |
| `blind` | `mdi:blinds` | `mdi:blinds-open` |
| `curtain` | `mdi:curtains-closed` | `mdi:curtains` |
| `garage` | `mdi:garage` | `mdi:garage-open` |
| `gate` | `mdi:gate` | `mdi:gate-open` |
| `door` | `mdi:door-closed` | `mdi:door-open` |
| `window` | `mdi:window-closed` | `mdi:window-open` |

While the cover is opening, the icon is `mdi:arrow-up-box`. While it is closing, the icon is `mdi:arrow-down-box`.

**Spinning icon of a fan.** A fan card turns its icon while the fan is on. See `fan_spin` in [Fan](#fan).

## 📝 Text

| Option | Default | What it does |
|---|---|---|
| `font_style` | `1` | `1` normal, `2` small caps, `3` monospace, `4` uppercase. Range in the editor: 1–4 |
| `text_shadow` | `true` | The shadow under the text. Set `false` to remove it. It helps on a bright background, where the dark shadow looks dirty |
| `name_size` | `14` | Name font size in px. Range in the editor: 6–40 (6–60 on a clock card). On a calendar card, it is the size of the calendar text: the month name, the weekday letters and the day numbers |
| `state_size` | `12` | State badge font size in px. Range in the editor: 6–40. On a calendar card, it is the size of the event details |
| `text_color` | `#ffffff` | The color of the name. Use `auto` for the text color of your Home Assistant theme |
| `value_color` | the value of `text_color` | The color of the state badge. Use `auto` for the text color of your theme |
| `text_shadow_color` | none | The color of the shadow. If empty, the shadow is dark. For dark text on a bright background, try `rgba(255,255,255,0.8)`. The shape of the shadow stays the same |
| `name_on` | none | The text of the state badge when the card is on |
| `name_off` | none | The text of the state badge when the card is off |

`name_on` and `name_off` work only when both are set.

In the visual editor, the color options of this tab are together in the **Colors** section: the text color, the value color and the shadow color.

**The shadow.** `text_shadow` and `text_shadow_color` change the shadow under the name and under the state badge. On a clock card, they change the shadow under the digits of the **Digits** style (`clock_mode: 1`). The other clock styles and the calendar have no text shadow, so the editor does not show the option for them. The two options do not change the text on the bars, the countdown or the outline of the icon.

On a clock card, `name_size` and `text_color` are the size and color of the clock, and `state_size` and `value_color` are the size and color of the greeting. See [Clock](clock_3.md).

**Calendar sizes.** On a calendar card, the two sizes work like this:

- `name_size` sets the main page: the month name (it is 2 px larger), the weekday letters and the day numbers. If the value is too big for the height of the card, the three sizes are limited together, so they always match. With `card_height: auto`, the card grows with `name_size`.
- `state_size` sets the event details, which open when you tap a day. The title and the time of the event have this size. The date at the top is 2 px larger, and the description is 80% of it.

`text_color` is the color of the calendar text. See [Calendar](calendar_3.md).

## 🔲 Layout

The card has nine places, numbered like this:

| | | |
|---|---|---|
| ↖ `1` | ↑ `2` | ↗ `3` |
| ← `4` | · `5` | → `6` |
| ↙ `7` | ↓ `8` | ↘ `9` |

| Option | Default | What it does |
|---|---|---|
| `icon_mode` | `5` | The place of the icon |
| `name_mode` | `5` | The place of the name |
| `value_mode` | `5` | The place of the state badge |

Elements in the same place stack: icon, then name, then state.

When the bottom bar is shown (`show_more`), elements placed in the bottom row (`7`, `8`, `9`) move up one row (to `4`, `5`, `6`), so the bar has room. If the entity has no bar, nothing moves.

## 🎚 Slider & Power

This tab sets the bar at the bottom of the card. For a vacuum, the tab is called **🧹 Vacuum Buttons**. The settings of a fan and of a cover are in this tab too.

| Option | Default | What it does |
|---|---|---|
| `show_more` | `false` | Shows the bar at the bottom of the card. What it shows depends on the entity: a slider, the power, the battery level, the comfort value, the thermostat buttons, the last change, humidity and wind, the date on a clock, or the buttons of a fan, a cover or a vacuum. It works only for an entity that has a bar. For other entities, and for a card without an entity, the option is ignored. See [Which entities have a bar](#which-entities-have-a-bar) |
| `slider_height` | `26` | Bar height in px. For a fan, a cover and a vacuum, it also sets the size of the buttons and of their icons. Range in the editor: 16–60. For buttons, 24 or more is a good choice |
| `slider_label_color` | `rgba(255,255,255,0.85)` | The color of the text on the bar. Use `auto` for the text color of your theme |
| `bar_color` | none | The background of the bottom bars. See [Bar colors](#bar-colors) |
| `bar_icon_color` | none | The color of the icons and buttons on the bar. See [Bar colors](#bar-colors) |
| `show_player` | `false` | Shows the player buttons of a media player |
| `player_mode` | `1` | The layout of the player bar: `1` volume at the bottom and buttons above, `2` buttons left and volume right, `3` volume left and buttons right |
| `player_height` | `28` | The size of the player buttons of a media player in px. Range in the editor: 16–80. A fan, a cover and a vacuum do not use it, they use `slider_height` |
| `entity_battery_state` | none | The sensor with the charging state of a battery. If the sensor does not exist, the card ignores it: the bar shows the battery level without the charging state |
| `comfort_min` | none | The lowest comfortable value of a temperature or humidity sensor. Range in the editor: -50 to 100 |
| `comfort_max` | none | The highest comfortable value of a temperature or humidity sensor. Range in the editor: -50 to 100 |
| `entity_watts` | none | The power sensor of a socket. If the sensor does not exist, the bar shows `0W` |
| `max_watts` | `2000` | The power in watts that fills the whole power bar. Range in the editor: 100–10000 |
| `con_warning` | `80` | The percent of the power bar above which it pulses. Use `false` to turn the warning off. Range in the editor: 1–100 |

In the visual editor, the colors of the bar are together in the **Bar colors** section: `slider_label_color`, `bar_color` and `bar_icon_color`.

The buttons of a fan, a cover and a vacuum show only when `show_more` is `true`. A vacuum card has no power options, so the **🧹 Vacuum Buttons** tab shows only the switch and the bar height.

### Which entities have a bar

| Entity | What the bar shows |
|---|---|
| `light`, `fan`, `cover`, `media_player` | Sliders and buttons |
| `climate` | The `−` and `+` buttons |
| `vacuum` | The buttons |
| `person`, `device_tracker` | The last change |
| `weather` | Humidity and wind |
| `switch`, `input_boolean`, `script`, `automation` | The power bar. It needs `entity_watts` |
| A sensor with `device_class` `battery`, `temperature` or `humidity` | The battery level or the comfort range |
| `on.clock` | The date |

For other entities (for example `lock`, `binary_sensor` or a sensor with another `device_class`), and for a card without an entity, `show_more` does nothing. The visual editor locks the **Slider & Power** tab for them. See [Visual Editor](edytor_3.md#when-the-bar-is-not-available).

### Bar colors

| Option | Default | What it does |
|---|---|---|
| `bar_color` | none | The background of the bottom bars: the slider, the bar of buttons and the countdown bar. If empty, the bars are dark and a little transparent. Any CSS color works, for example `#112233` or `rgba(10,20,40,0.8)`. Use `auto` for a soft tint of the text color of your theme |
| `bar_icon_color` | none | The color of the icons and buttons on the bar: the buttons of a fan, a cover, a vacuum and a media player, and the `−` and `+` of a thermostat. If empty, the icons on the buttons use `icon_color` when the card is off and `icon_color_on` when it is on. Use `auto` for the text color of your theme |

`bar_icon_color` does not change the main icon of the card, the colored icons of a person or a temperature bar, or the text on the bar. The text uses `slider_label_color`. The visual editor shows `bar_icon_color` only for a bar that has buttons or icons.

### Fan

These options work for an entity of the `fan` domain.

| Option | Default | What it does |
|---|---|---|
| `fan_control` | `slider` | How the bar controls the fan: `slider`, `buttons` or `plusminus` |
| `fan_step` | `10` | The step of the `−` and `+` buttons, in percent. Range in the editor: 1–50. It is used when the fan has no steps of its own, which means `percentage_step` below 5 |
| `fan_spin` | `true` | Turns the icon while the fan is on |

The three modes of `fan_control`:

| Mode | What you see |
|---|---|
| `slider` | A slider for the speed in percent, as before. If the fan has preset modes, a second slider chooses the preset |
| `buttons` | A power button and one button for each speed. The button of the current speed is highlighted. It needs a fan with 2 to 6 speeds, which the card reads from `percentage_step`. For other fans, the card uses `plusminus` |
| `plusminus` | A `−` button, the current percentage and a `+` button. A tap on the percentage turns the fan on or off. The step is `percentage_step` of the fan if it is 5 or more, otherwise `fan_step`. When the speed gets to 0%, the fan turns off |

A fan with preset modes keeps its preset slider under the buttons.

**Spinning icon.** With `fan_spin`, the icon turns about once in 3 seconds at a low speed and once in 0.6 seconds at 100%. If the fan does not report the speed, the turn is 1.2 seconds. When the fan has `direction: reverse`, the icon turns the other way. The card does not spin the icon when your system uses the option to reduce motion.

```yaml
type: custom:piotras-smart-button
entity: fan.living_room
show_more: true
slider_height: 30
fan_control: buttons
fan_spin: true
```

### Cover

These options work for an entity of the `cover` domain: a shutter, a blind, a curtain, a garage door or a gate.

| Option | Default | What it does |
|---|---|---|
| `cover_control` | `slider` | How the bar controls the cover: `slider`, `plusminus` or `buttons` |
| `cover_step` | `10` | The step of the `−` and `+` buttons, in percent of the position. Range in the editor: 1–50 |
| `cover_up_action` | none | Your own action for the ▲ button, instead of opening the cover |
| `cover_stop_action` | none | Your own action for the ■ button, instead of stopping the cover |
| `cover_down_action` | none | Your own action for the ▼ button, instead of closing the cover |

The three modes of `cover_control`:

| Mode | What you see |
|---|---|
| `slider` | A slider for the position. It needs a cover that reports `current_position` |
| `plusminus` | A `−` button, the position in percent and a `+` button. A tap on the position opens or closes the cover, or stops it while it moves. It needs a cover that reports and can set the position. For other covers, the card uses `buttons` |
| `buttons` | The buttons ▲ open, ■ stop and ▼ close. It works also for covers that have no position |

**Buttons.** The card shows only the buttons that the cover supports, which it reads from `supported_features`. A cover without a stop function has no ■ button. While the cover moves, the button of the direction is highlighted. The ▲ button is dimmed when the cover is fully open, and the ▼ button when it is closed. A dimmed button still works.

**Your own actions.** Each of the three options takes an action in the form below. If you leave an option empty, or write `action: none`, the button calls the service of the cover. A button with your own action shows even when the cover does not support that function. This is useful for a gate that you control with scripts.

| Field | What it does |
|---|---|
| `action` | `call-service` or `none` |
| `service` | The service to call, for example `script.gate_open` |
| `service_data` | The data of the service. It exists only in YAML |

```yaml
type: custom:piotras-smart-button
entity: cover.gate
show_more: true
slider_height: 30
cover_control: buttons
cover_type: gate
cover_up_action:
  action: call-service
  service: script.gate_open
cover_down_action:
  action: call-service
  service: script.gate_close
```

**State of a cover.** A card is active (lit) also while the cover is `opening` or `closing`. The state badge shows `OPENING`, `CLOSING`, `CLOSED`, `OPEN`, or the position in percent when the cover is only partly open. Your `custom_states_labels` and `name_on` / `name_off` still have priority. If you use `custom_states_on`, add `opening` and `closing` to the list, to keep the card lit while the cover moves. See [Custom State Labels](custom_states_labels_3.md) and [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md).

### Vacuum

A vacuum card with `show_more: true` shows the buttons start, pause and base. The size of the buttons and of the bar follows `slider_height`. The color of the bar and of the icons follows `bar_color` and `bar_icon_color`. See [Vacuum](vacuum_3.md) for the states and the labels.

## 📄 Service

| Option | Default | What it does |
|---|---|---|
| `show_service` | `false` | Shows a countdown after a **Call service** action |
| `blockade_card` | `false` | Locks the card during the countdown |
| `time_service` | `10` | The length of the countdown in seconds. Range in the editor: 5–60 |
| `service_style` | `circle` | `circle` or `bar`. With `show_more` on, the card always uses the bar |

## ⚡ Actions

| Option | Default | What it does |
|---|---|---|
| `tap_action` | `toggle` | A short tap |
| `double_tap_action` | `none` | Two taps one after another |
| `hold_action` | `none` | A press of half a second. If it is `none`, a long press works like a normal tap |

Each action has these fields in the editor:

| Field | What it does |
|---|---|
| `action` | `toggle`, `more-info`, `navigate`, `call-service` or `none` |
| `navigation_path` | The path to open, for `navigate`. For example `/lovelace/0` |
| `service` | The service to call, for `call-service`. For example `light.turn_on` |

## 🕒 Clock

| Option | Default | What it does |
|---|---|---|
| `clock_mode` | `1` | `1` digits, `2` flip tiles, `3` analog, `4` LED |
| `clock_tile_bg` | none | The background of the tiles, the analog face or the LED panel. Use `auto` for a soft tint of the text color |
| `clock_12h` | `false` | 12-hour format with AM/PM |

## 📅 Calendar

| Option | Default | What it does |
|---|---|---|
| `calendar_extended` | none | The sensor with the events |
| `calendar_days_ahead` | `7` | How many days from today are checked for events. Range in the editor: 5–30 |

The calendar fits the real size of the card, so `card_width` and `card_height` can be a number, a percent or `auto`. The sizes of the text are set by `name_size` and `state_size`, see [Calendar sizes](#-text).

## 🌐 Language

The card follows the language of Home Assistant.

- **State names.** For a vacuum, an alarm panel and every entity that uses `custom_states_on`, the state badge shows the state name from Home Assistant, in capital letters. In a Polish Home Assistant, a docked vacuum shows `ZADOKOWANY`. If Home Assistant cannot give the name, the card shows the state as it is, for example `DOCKED`. Your `custom_states_labels` and `name_on` / `name_off` always have priority.
- **Short texts.** The tooltips of the buttons (start, pause, return to base, turn on, turn off, previous, next) and the texts of the calendar ("No details", the name of an event without a title) are in English, Polish, German, French, Spanish, Italian and Dutch. For other languages, the card uses English.
- **Other badges.** `ON`, `OFF`, `DIM`, `PLAY`, `HEAT`, `OPEN` and `CLOSED` stay short English labels. To change them, use `name_on` / `name_off` or `custom_states_labels`.

The names from Home Assistant can be longer than the old short labels. If a label is too long for a narrow card, set your own text with `custom_states_labels`.

## Options only in YAML

These options are not in the visual editor.

| Option | What it does | Guide |
|---|---|---|
| `custom_data` | Reads entities and calculates values with JavaScript | [Custom Data & Templates](custom_data_guide_3.md) |
| `custom_tap` | Your own clickable elements inside the card | [Custom Tap](custom_tap_3.md) |
| `custom_states_labels` | Your own text for each state, or for each range of numbers | [Custom State Labels](custom_states_labels_3.md) |
| `custom_states_on` | Which states count as "on" | [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md) |
| `custom_blockade` | In which states the card is locked | [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md) |
| `value2_size` | The font size of the second line of a thermostat and a weather card, which shows your own text from `custom_states_labels`. The default is `state_size` minus 5, and at least 8 | [Custom State Labels](custom_states_labels_3.md#thermostat-and-weather-a-second-line) |
| `visible_if` | Shows or hides the card | [Conditional Visibility](visible_if_3.md) |

More values that you can write only in YAML:

| Option | What you can write |
|---|---|
| `tap_action`, `double_tap_action`, `hold_action` | `service_data` for `call-service`, and `entity` for `toggle` and `more-info`. Without `entity`, the action uses the entity of the card |
| `cover_up_action`, `cover_stop_action`, `cover_down_action` | `service_data` for `call-service`. These actions have no `entity` |
| `max_watts` | The name of a sensor instead of a number, for example `sensor.socket_max_power`. The card takes the maximum from the state of that sensor |
| `time_service` | Two numbers, for example `"5/10"`. The countdown starts at 5 seconds of 10 |

Older names that still work: `vacuum_states_labels` (the same as `custom_states_labels`) and `vacuum_states_on` (works only for entities that are not a vacuum).

## Templates

You can use a template or a reference to `custom_data` in most of the options above. See [Custom Data & Templates](custom_data_guide_3.md) for the list.

If a template has an error, the card writes a message in the browser console and keeps working. When you read an entity in your code, write it in a safe way, for example `states['sensor.x']?.state`. Then a missing entity does not stop your code.

## When the card recalculates

The card does not redraw on every message from Home Assistant. It recalculates its templates, `custom_data` and `visible_if` only when something it uses has changed:

- **An entity that the card reads:** the `entity`, `entity_battery_state`, `entity_watts`, `calendar_extended`, a sensor written in `max_watts`, and every entity that your templates read with `states[...]`.
- **The language, the user or the theme** of Home Assistant.
- **The clock, if your configuration uses `Date` or `Intl`,** for example a template that shows the time or the hour. The card then recalculates at most once per second, and at once when an entity that it reads changes. Before v3.3.0, it recalculated on every update of Home Assistant.
- **Every update,** if a template lists all entities, for example with `Object.keys(states)`. The card cannot know which entities matter, so it checks them all.
- **Relative time.** When a bar shows the time since the last change (a person or a device tracker), the card also recalculates on the first update that comes more than 30 seconds after the previous one.
- **Your own code.** A function of `customTap.id_js` recalculates the card when it calls `card._updateState()`.

A change of any other entity does not touch the card. This keeps a dashboard with many cards fast.

## Messages in the browser console

The card never stops working because of a wrong entity or a wrong value. When something needs your attention, it writes a short message in the browser console (F12). Every message starts with `[PSB]`.

| Message | What it means |
|---|---|
| `[PSB] entity_battery_state "…" was not found in Home Assistant` | An entity id in `entity`, `entity_battery_state` or `entity_watts` does not exist. Check the id. The card keeps working without it. The message appears once, about 1.5 seconds after you stop typing in the editor |
| `[PSB] … failed, the rest of the card keeps working` | A part of the card had a problem. The rest of the card is not affected. If it repeats, open an issue on GitHub and add this line and the YAML of the card |
| `[PSB] Syntax error in p{{{ }}}q block`, `Template block execution error`, `Unsupported template syntax` | A template has a mistake. See [Custom Data & Templates](custom_data_guide_3.md) |
| `[PSB] Error in custom_data['…']`, `Error in custom_tap['…']`, `Error in custom_tap (JS)` | A `custom_data` code, a `custom_tap` entry or the function of a `customTap.id_js` element has a mistake |
| `[PSB] custom_tap["…"] is not defined in the card config` | An element uses a `custom_tap` name that you did not define |
| `[PSB editor] render failed` | The visual editor cannot show the configuration. See [Visual Editor](edytor_3.md#if-the-editor-shows-an-error-message) |
| `[PSB editor] listeners failed` | The visual editor could not connect its controls. Reload the page. If it repeats, open an issue on GitHub |

## Guides by type of entity

| Entity | Guide |
|---|---|
| Light | [Light & Auto-Dimmer Slider](light_3.md) |
| Socket and switch | [Socket & Power Monitoring](socket_3.md) |
| Thermostat | [Thermostat](thermostat_3.md) |
| Person and device tracker | [Person & Device Tracker](person_3.md) |
| Battery | [Battery](battery_3.md) |
| Temperature sensor | [Temperature Comfort](temperature_3.md) |
| Humidity sensor | [Humidity Comfort](humidity_3.md) |
| Media player | [Media Player](media_3.md) |
| Script | [Script Button](script_3.md) |
| Alarm | [Advanced Alarm Status](alarm_3.md) |
| Weather | [Mini Weather Card](weather_3.md) |
| Fan | [Fan](fan_3.md) |
| Vacuum | [Vacuum](vacuum_3.md) |
| Gates & garage doors | [Gates & garage doors](garage_3.md)|
| Blinds & shutters | [Blinds & shutters](blinds_3.md)|
| Clock | [Clock](clock_3.md) |
| Calendar | [Calendar](calendar_3.md) |
| Small buttons | [Chip Buttons](chip_3.md) |
| Menu of views | [Navigation Mode](navigation_3.md) |

## Go further

- 🏷️ [Custom State Labels](custom_states_labels_3.md) — your own text for each state
- 🎛️ [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md) — decide what counts as "on" and lock the card
- 👁️ [Conditional Visibility](visible_if_3.md) — show or hide the card
- 🧩 [Custom Data & Templates](custom_data_guide_3.md) — your own logic in JavaScript
- 🖱️ [Custom Tap](custom_tap_3.md) — clickable elements and your own panels

> 🔙 Back to the [Main README](../README.md)
