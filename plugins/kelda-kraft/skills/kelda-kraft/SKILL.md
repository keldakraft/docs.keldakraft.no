---
name: kelda-kraft
description: Use when the user asks about their wind turbine plants, sensors, vibration readings, sensor health or the Kelda Kraft dashboard widgets, and the Kelda Kraft connector is available.
---

# Kelda Kraft

Kelda Kraft monitors wind turbine plants. The connector answers questions about one organization at a time and can draw the dashboard's widgets in the conversation. As a signed-in organization member, you can read the machine timeline, write timeline notes and give or change verdicts on warnings. These tools do not control plants or change sensors or settings.

## How to use it

1. Start with `get_organization` to learn which organization the call works in, then `list_plants`. Every result says which organization served it; say so when it matters to the answer.
2. Ask for what the question needs, not for everything. Velocity is RMS in mm/s. A sensor is reporting when it sent a reading in the last 10 minutes.
3. When the user asks to see something, call the tool that draws it (a tool whose description says it draws a view). The host shows the widget when it supports MCP Apps; the tool always returns the data too, so describe the numbers when no widget appears.
4. A person may belong to several organizations. `list_organizations` shows them. Which one a call works in is chosen by the client's `X-Organization` header before the call reaches the server, so tell the user to connect once for each organization rather than trying to switch.
5. If a tool the user expects is missing, the organization has not switched on the module that offers it. Say that, do not guess an answer.

## What the connector offers

The platform's own tools are offered in every organization. Each module an organization has switched on adds its own tools and views, so the list below is everything Kelda Kraft offers and an organization sees the part its modules cover.

### Every organization

- `get_organization`: The organization this call works in: its name and how many plants and sensors it has. Start here.
- `list_organizations`: The organizations you belong to, and which one this call worked in.
- `switch_organization`: Switch which of your organizations your assistant works in. It is remembered for you: your next calls work in it, until you switch again. A call that names an organization in its X-Organization header still works in that one. Takes `organization`.
- `get_system_status`: The state of the system for this organization: how many sensors are reporting right now, which are silent and when each last reported, per plant. Use it to answer whether everything is running.
- `list_plants`: The plants of the organization, each with its turbine unit names and ids and the MAC addresses of its sensors.
- `get_latest_readings`: The most recent velocity RMS reading (mm/s, per axis and resultant) of each sensor that reported during the last day. Optionally for one plant, by name or id. Takes `plant` (optional).
- `get_velocity_trend`: How the resultant velocity RMS (mm/s) of each sensor developed: average and peak per time bucket over the last minutes, up to 24 hours. Optionally for one plant, by name or id. Takes `plant` (optional), `minutes` (optional).
- `show_velocity_chart`: Shows a chart of how the velocity RMS (mm/s) of each sensor developed, in the host's chat, when the host can display it. Also returns the data. Optionally for one plant, by name or id. Takes `plant` (optional), `minutes` (optional).
- `show_live_vibration`: Shows the dashboard's Live vibration widget in the host's chat, when the host can display it: every sensor of the plants with its newest velocity RMS reading (mm/s, per axis and resultant), whether it is reporting, and a trace of the last minutes. Also returns the data. Optionally for one plant, by name or id. Takes `plant` (optional), `minutes` (optional).
- `show_sensors_reporting`: Shows the dashboard's Sensors reporting widget in the host's chat, when the host can display it: how many sensors are reporting, per plant, and which are silent. Also returns the data, the same as get_system_status.
- `get_monthly_report`: Read a plant's report for a complete Oslo calendar month as an organization member: status coverage, runs, warnings, notes and marked moments per turbine unit. Takes `plant`, `month` (optional).
- `get_machine_timeline`: Read a turbine unit's timeline as an organization member: machine runs, notes, status changes and warnings with verdict counts and your own verdict. Takes `unit`, `from` (optional), `to` (optional).
- `add_timeline_note`: Write a note on a turbine unit's timeline as the signed-in organization member. Supply and reuse the same note_id and at to retry the same note. Takes `unit`, `text`, `at` (optional), `note_id` (optional).
- `mark_moment`: Mark a moment on a turbine unit's timeline as the signed-in organization member and keep the raw sound of its sensors from five minutes before to five minutes after the moment for good. Takes `unit`, `at` (optional), `note` (optional).
- `judge_warning`: Record your verdict on a warning visible to you as an organization member. To change your verdict, call again with a new submission id. Takes `unit`, `warning`, `verdict`, `comment` (optional), `submission_id` (optional).

### engine-results

What the Engine modules found out about your sensors: the newest value of each indicator.

- `get_engine_results`: The latest value of every indicator the analysis Engines found for each sensor of the organization, with its level, its quality and the reason when a value cannot be trusted. Shown in the host's chat when it can display it. Also returns the data.

### plants-overview

Your plants and how many sensors each one has.

- `show_plants_overview`: Shows the dashboard's Plants overview widget in the host's chat, when the host can display it: the plants you may see with how many sensors each has. Also returns the data.

## Limits

- One organization per call. Never combine answers from two organizations into one figure.
- A list longer than 500 rows is cut and says so (`truncated` and `total`); say that the answer is partial.
- Do not offer to change plants, sensors, thresholds or alarms. Direct the user to Kelda Kraft for that.
