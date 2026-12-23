# 📅 Calendar

A month calendar card. It shows the current month, highlights today and marks days with events. It does not use a Home Assistant entity. You turn it on with a special entity name: `on.calendar`.

![Calendar](../img/piotras-smart-button-calendar-v3.jpg)

## What you get

- The card switches to calendar mode when `entity` is `on.calendar`. The entity does not need to exist in Home Assistant.
- A grid with the current month. The month name and the weekday names follow the language of Home Assistant. The week starts on Monday.
- Today is highlighted with a badge. Past days of the current month are dimmed.
- With an events sensor (see below), days with upcoming events are underlined. Tap such a day to see the time, title and description of its events. The list closes after 10 seconds, or when you tap it.
- If events reach into the next month, a small arrow appears next to the month name. Tap it to preview the next month. The card goes back to the current month after 30 seconds.
- The card has no ON and OFF state. Tap on the card itself does nothing by default. You can set your own action for tap, double-tap and hold in the **⚡ Actions** tab.
- These options work as usual: `card_width`, `card_height`, `border_radius`, background and filters.

The calendar fits the real size of the card, so `card_width` and `card_height` can be a number, a percent or `auto`. With `card_height: auto`, the card is at least 200 px tall and it grows with `name_size`. Give the card enough space for the grid.

## Setup

Enter `on.calendar` in **Entity** in the **⚙️ General** tab. The **Calendar display** section appears below, with two options:

- **Extended events entity** (`calendar_extended`) — a sensor with the events. Without it, the card shows the month grid only, with no marked days.
- **Days ahead (event window)** (`calendar_days_ahead`) — how many days from today are checked for events. Range in the editor: 5–30. Default: 7.

Colors:

- **Past days color** (`icon_color`) in the **💡 Icon** tab — the color of the past days and of the event title in the day view.
- **Today badge color** (`icon_color_on`) in the **💡 Icon** tab — the color of the today badge, the underline of marked days and the month arrow.
- **Calendar text color** (`text_color`) in the **📝 Text** tab — the color of the month name, weekday names and day numbers.

Sizes, in the **📝 Text** tab, in the **Calendar** section:

- **Calendar text size** (`name_size`) — the month name, the weekday letters and the day numbers.
- **Event details size** (`state_size`) — the details that open when you tap a day.

See [Calendar sizes](configuration_3.md#-text) for the exact rules.

### Extra entities

| Option | What it is for |
|---|---|
| `calendar_extended` | A sensor with an `events` attribute in the Home Assistant calendar format (`start`, `end`, `summary`, `description`). The card marks the days that have events |

## 📋 Option A: Basic Month Calendar (No Events)

```yaml
type: custom:piotras-smart-button
entity: on.calendar
icon_color: '#f0c040'
icon_color_on: '#ff8000'
text_color: '#ffffff'
name_size: 14
state_size: 12
card_width: 220
card_height: 200
border_radius: 20
```

## 📋 Option B: Extended Calendar with Events (sensor.extended_calendar)

```yaml
type: custom:piotras-smart-button
entity: on.calendar
calendar_extended: sensor.extended_calendar
calendar_days_ahead: 30
icon_color: '#f0c040'
icon_color_on: '#ff8000'
text_color: '#ffffff'
name_size: 14
state_size: 12
card_width: 220
card_height: 200
border_radius: 20
show_press_effect: false
```

## Go further

Everything above works from the visual editor. For special options, see the guides:

- 🏷️ [Custom State Labels](custom_states_labels_3.md) — your own text for each state
- 🎛️ [Custom States On & Blockade](custom_states_on_and_custom_blockade_3.md) — decide what counts as "on" and lock the card
- 👁️ [Conditional Visibility](visible_if_3.md) — show or hide the card
- 🧩 [Custom Data & Templates](custom_data_guide_3.md) — your own logic in JavaScript
- 🖱️ [Custom Tap](custom_tap_3.md) — clickable elements and your own panels
- ⚙️ [Configuration Reference](configuration_3.md) — the full list of options

## 🛠️ Ready-to-Use

> 🙌 **[Calendar & Extended Events](https://github.com/Piotras1/piotras-smart-button/discussions/26)**
>
> <a href="https://github.com/Piotras1/piotras-smart-button/discussions/26"><img src="../img/piotras-smart-button-demo-calendar.gif" width="100" alt="Dynamic Background Preview"></a>  


## More ideas

* 🙌 [Show and Tell](https://github.com/Piotras1/piotras-smart-button/discussions/categories/show-and-tell) — Dashboards and setups shared by the community — good for ideas.
* 🧩 [Custom Data & Modules](https://github.com/Piotras1/piotras-smart-button/discussions/categories/custom-data-modules) — Ready-made custom_data modules to copy and paste.

---

> 🔙 Back to the [Main README](../README.md)
