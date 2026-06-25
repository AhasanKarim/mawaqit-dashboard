# Mawaqit Display — Home Assistant Prayer Times Dashboard

A clean, single-column **prayer times dashboard** for [Home Assistant](https://www.home-assistant.io/),
built entirely from the **Markdown card** so it works on phones, tablets, and wall-mounted
displays without any custom (HACS) cards.

It shows the mosque name, a live clock and date, a live countdown to the next prayer,
Shuruq and Jumu'a times, and a row of the five daily prayers with their **Adhan** and
**Iqama** times. The current prayer is marked with a 🟢 dot.

![Mawaqit Display dashboard](docs/dashboard.png)

---

## What's in this repo

| File | Purpose |
|------|---------|
| `mawaqit-display.yaml` | The full Lovelace dashboard configuration. |
| `docs/dashboard.png`   | Screenshot of the rendered dashboard. |

---

## Requirements

1. **Home Assistant** (any recent version — the dashboard uses the built-in `sections` layout).
2. The **[Mawaqit integration](https://github.com/mawaqit/home-assistant)** installed via
   [HACS](https://hacs.xyz/) and configured with your mosque. This integration creates the
   prayer-time sensors the dashboard reads.
3. The built-in **Time & Date** integration enabled (provides `sensor.time`, used to keep
   the clock and countdown ticking). In Home Assistant go to
   **Settings → Devices & Services → Add Integration → Time & Date** and enable the `time` sensor.

### Sensors used

The dashboard expects these entities (all provided by the Mawaqit integration, except `sensor.time`):

```
sensor.time
sensor.next_salat_time      sensor.next_salat_name
sensor.shurouq_time
sensor.jumua_adhan          sensor.jumua_2_adhan
sensor.fajr_adhan           sensor.fajr_iqama
sensor.dhuhr_adhan          sensor.dhuhr_iqama
sensor.asr_adhan            sensor.asr_iqama
sensor.maghrib_adhan        sensor.maghrib_iqama
sensor.isha_adhan           sensor.isha_iqama
```

> **Tip:** Your entity IDs may differ slightly depending on your Mawaqit version or mosque name.
> Open **Developer Tools → States** and search for `salat`, `adhan`, or your mosque slug to
> confirm the exact IDs, then update the YAML to match.

---

## How to use it

### Option A — Paste it as a new dashboard (quickest)

1. In Home Assistant, go to **Settings → Dashboards → Add Dashboard → New dashboard from scratch**.
   Give it a name (e.g. *Prayer Times*) and open it.
2. Click the **pencil ✏️ (Edit)** icon in the top-right → the **⋮ three-dot menu** →
   **Edit in YAML** (also called *Raw configuration editor*).
3. Delete whatever is there and **paste the entire contents of `mawaqit-display.yaml`**.
4. Click **Save**, then exit the editor. Done.

### Option B — YAML-mode dashboard (version-controlled)

If you manage Home Assistant config in files, register the dashboard in `configuration.yaml`:

```yaml
lovelace:
  dashboards:
    mawaqit-display:
      mode: yaml
      title: Prayer Times
      icon: mdi:mosque
      show_in_sidebar: true
      filename: mawaqit-display.yaml
```

Copy `mawaqit-display.yaml` into your Home Assistant `config/` folder and restart
(or reload the dashboards). It will appear in the sidebar.

---

## Customising it

- **Change the mosque name / emoji** — edit the text in **Row 1** (`## 🕌 Ummah Masjid & Community Centre`).
- **Different entity names** — find/replace the `sensor.*` IDs in the YAML with your own
  (see the *Sensors used* note above).
- **12h vs 24h time** — the dashboard uses `'%I:%M %p'` (e.g. `01:17 PM`).
  Switch to `'%H:%M'` for 24-hour time (e.g. `13:17`).
- **The 🟢 "current prayer" dot** — each prayer card decides it's *active* when
  `now()` is between its own Adhan time and the next prayer's Adhan time. Isha stays active
  from its Adhan onward. Adjust the `{% set active = ... %}` lines if you want different logic.

---

## How to build your own from scratch

The whole dashboard is just **Markdown cards** with Jinja2 templates — no custom cards required.
The pattern for each value is:

```jinja
{{ as_local(as_datetime(states('sensor.fajr_adhan'))).strftime('%I:%M %p') }}
```

- `states('sensor.x')` reads the raw value of a sensor.
- `as_datetime(...)` turns an ISO timestamp string into a datetime.
- `as_local(...)` converts it to your Home Assistant timezone.
- `.strftime('%I:%M %p')` formats it as a readable time.

To make the clock and countdown update every minute, each card references `sensor.time`
once (`{% set _ = states('sensor.time') %}`). Markdown cards re-render whenever an entity
they reference changes, so touching `sensor.time` forces a refresh on the minute.

Start with one Markdown card, get a single sensor printing, then duplicate the card for each
prayer. The `sections` view with `max_columns: 1` keeps everything in a single centered column,
and `horizontal-stack` places the prayer cards side by side.

Useful docs:
- Markdown card: https://www.home-assistant.io/dashboards/markdown/
- Templating reference: https://www.home-assistant.io/docs/configuration/templating/
- Sections view layout: https://www.home-assistant.io/dashboards/sections/

---

## License

Released under the [MIT License](LICENSE). Use it, change it, share it.
