# Fossekall for Claude

Ask Claude about your hydropower plants, sensors and vibration readings, and have it draw the dashboard's widgets in the conversation. You sign in to Fossekall, by Kelda Kraft, with your own account and work in one of your organizations at a time. Claude reads, and it can write notes and verdicts on a machine's timeline as you. It cannot change a plant or a setting.

## What you need

- A Fossekall organization you are a member of.
- The address of your Fossekall MCP server, which ends in `/mcp`. It is shown in Fossekall under Settings, AI assistants. In Claude Code, set it in `KELDA_KRAFT_MCP_URL` before you install this plugin.

## What you can ask

Start with "Which plants does my organization have?". What Claude can do follows the modules your organization has switched on, so the list below is what Fossekall offers today, and an organization sees the part of it that its modules cover.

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

### status-overview

The status of each machine, why it says so and what the words mean.

- `get_machine_status`: The status of every machine you may see, by plant and worst first: the word of its status, the line that decided it, the suggested action and since when. Every code comes with its text in the member's language: give the person the text. Always pass on the notes. not_evaluated means that it is not known whether the vibration is normal: never present it as good. Without an action none is suggested: for a machine that is not assessed, never say that there is nothing to do. Without a reason a machine has no status yet, and without a since it is not known when the status last changed. The reason no_new_assessment means that the last status is too old to be told, and since is then when it was given. The only machine of a plant has the plant's name. Ask explain_machine_status why a machine has its status.
- `explain_machine_status`: Why one machine has its status: the five lines behind it, which are the vibration level, the data from the sensors, the sensors' measuring range, their mounting and whether the machine runs. Each line has its text in the member's language, its figures and whether it could be assessed; decides marks the line that decided the status. Say which lines could not be assessed (assessed is false) and never present them as good. For a machine that is not assessed and has no action, never say that there is nothing to do. Always pass on the notes. The value is null when you may not see a machine with that id. Takes `unit`.
- `explain_status_words`: What every status, every suggested action and the terms used about them mean, each with a short explanation in the member's language. Use these explanations when the person asks what a word means, and do not make up others.

## Privacy

Claude receives only what you ask for, from the organization you are working in. Every call is made as you, and Fossekall keeps a record of which tool was called and by whom, never the answer. See the documentation at https://docs.keldakraft.no/fossekall/mcp/ for the sign-in, the limits and how to disconnect.
