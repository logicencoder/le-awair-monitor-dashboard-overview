# Awair Monitor Dashboard

![Awair Monitor Dashboard with the air score, main metrics and 24-hour trend](assets/awair-monitor-dashboard-desktop.png)

I found nothing like this. The manufacturer of the Awair Element moved to a cloud service that was too complicated for me. Then I found out that the device has an API of its own, so I made my own dashboard for the browser.

The air in a room changes all day, but the device itself shows only what it measures now. Awair Monitor Dashboard asks it directly over the home network, without the cloud, and remembers every reading. So you have the score, eight measurements, trends, daily summaries and alerts in one place.

You can watch a room live, look back up to seven days, compare measurements that move together, save a period to a file and get a message when a value crosses the limit you set. It can look after several sensors at once.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, uvicorn |
| Interface | Svelte 5, SvelteKit, Vite |
| Charts | Chart.js |
| Data | SQLite |
| Integrations | Awair Element local API, webhook (Discord and Slack), ntfy |
| Platform | Browser, installable as a standalone web app |

## Air quality score

Is the air good now? The **Score** ring at the top answers it with a number from 0 to 100 and a colour: normal from 80, elevated from 60, high below that. Next to it is the name of the sensor, the time of the last update and a **LIVE** tag that blinks while data are coming. If the sensor cannot be reached, you still see the last stored values, and the tag says "last available reading (sensor offline)".

Then come three big numbers, **Temperature**, **CO2** in ppm and **Score**, each with the average, minimum and maximum for the chosen period. **Sensor uptime** tells you how many attempts to read the sensor succeeded in the last seven days. You choose the period for the whole page with the buttons **1H, 3H, 6H, 12H, 24H, 3D** and **7D**, or with the keys 1 to 7.

## Measurement cards

Every measurement in **Main metrics** has its own card: Temperature, Humidity, CO2, VOC, PM2.5, Dew point, Abs. humidity and PM10 (est.), in °C, %, ppm, ppb and µg/m³ or g/m³. A small line in it draws the last 20 samples of the period, and above the cards you see how many samples there are and what time they cover.

A number alone does not tell everybody whether it is a lot. So CO2 is marked **Normal**, **Elevated** or **High**, and VOC and PM2.5 Normal or Elevated, by the limits from Settings. An arrow shows whether the value has been rising, falling or stable for the last 30 minutes. When a rising value would reach its limit within six hours, the arrow turns amber, so you can open a window in time. Drag the cards into the order you like and it is remembered.

## Trend chart and export

![Awair Monitor Dashboard seven-day trend of CO2, VOC, temperature, humidity and PM2.5, correlation chips between metrics, raw sensor values and the 30-day daily score chart and table](assets/awair-monitor-dashboard-trend-correlations-daily.png)

The **Trend** chart, titled **History from local database**, draws what has been stored for the chosen period. You switch the lines on and off above it. CO2 and VOC are there from the start, and you can add temperature, humidity, PM2.5, PM10 (est.), dew point, absolute humidity and the baselines of CO2 and VOC.

Two lines with different units each have their own real axis. With three or more, only the first keeps real units and the others are drawn from 0 to 100 percent, so you can compare their shape, but when you point at them, you always see the real value. You choose whether the real axis is on the left or on the right. Long periods are averaged into about 480 points, so even seven days can be read.

If you want to go on with the data somewhere else, **CSV** and **JSON** download the readings of the chosen period and sensor, from 1 hour to 7 days.

## Correlations

Does CO2 go up together with the temperature? **Correlations between metrics** goes through the pairs of CO2, VOC, PM2.5, Temperature and Humidity and puts those that move together most on top. For each you see whether the link is strong (0.7 and above), moderate (0.5 and above) or weak, whether it goes the same way or the opposite one, and the number itself. The six strongest pairs are shown. A pair needs at least ten readings, and until then the page says that there is not enough data yet.

It only says that two values change together. It does not say that one causes the other.

## Raw sensor values

When some card looks strange, you can look under the lid. **Sensor diagnostics — raw and derived values** lists five internal values straight from the device: co2_est in ppm, co2_est_baseline, voc_baseline, voc_h2_raw and voc_ethanol_raw. If the sensor did not send one, there is --. They are refreshed together with the rest of the page, and the baselines can be drawn in the Trend chart too.

## Daily overview

**Daily overview (last 30 days)** is for looking back. The chart **Average daily score (last 30 days)** comes first and under it is a table with Date, Temp, CO2 and Score, each with the lowest, average and highest value of the day. Point at a row and you see VOC and PM2.5 as well. Temperature is in the unit you chose. On the first day there is nothing to show yet, so the page asks you to come back tomorrow.

## Look, language and units

What you change often is right at the top: the look (**Aurora** or **Nexus**), the language (**SK** or **EN**) and the temperature (**°C** or **°F**). If you have more sensors, you switch between them there as well. Nexus shows the same data as if you were on the bridge of a spaceship, with a drawn sensor, rings around the gauge and, if you like, frames in the corners and a grid on the floor.

The **kiosk** button, or the K key, opens it over the full screen, for example for a tablet on the wall, and Esc ends it. Press ? for the list of keys.

## Settings

**Settings** is divided into panels:

- **Sensor connection** is where you add, edit and remove sensors by name (1 to 100 characters) and address; at least one always stays. **History save interval** says how often a reading is saved (15 seconds, can be 5 to 3600) and **Keep history for** how many days it is kept (14, can be up to 3650).
- **Appearance & language** has the look, language, temperature unit, **Default chart time range** (24 hours), 24-hour or AM/PM clock, the side of the axis and the effects of Nexus.
- **Custom colors** changes the accent and the colours for normal, elevated and high. What you leave empty stays as the look has it.
- **Refresh** says how often the page asks for new data (every 10 seconds, at least 3).

![Awair Monitor Dashboard settings with three sensors, appearance and language, custom colours, refresh, alert thresholds and notifications (lab copy, invented data)](assets/awair-monitor-dashboard-settings-sensors-appearance-language.png)

> **About this screenshot:** the sensor names and addresses are invented, because the real ones are private. The app itself is fully working and runs on my own server.

## Alerts

You decide what is too much. In **Alert thresholds** CO2 is elevated from 800 ppm and high from 1200 ppm, VOC is elevated from 400 ppb and PM2.5 from 12 µg/m³, and you can change all of them; only the high limit of CO2 has to stay above the elevated one. The numbers are a rough guide. For questions about health, see the [WHO air quality guidelines](https://www.who.int/publications/i/item/9789240034228) and what the maker of the device recommends.

To get a message, turn on **Enable notifications** in **Notifications** and fill in a **Webhook URL** (works with Discord and Slack) or an **ntfy.sh URL**. It comes when the level changes, also when it is back to normal, and again every 30 minutes while the value stays elevated or high. Try it with **Send test notification**. When you do not want to be disturbed, **Temporary snooze** gives you 1h, 4h or 24h of quiet. There can also be one message a day with yesterday's minimum, average and maximum of CO2 and VOC and the average score.

## Connection logs

If there is a gap in the data, the **Connection logs** page tells you why. You open it from the top bar and it has the last 200 attempts to reach the sensor, with **Time**, **Status** (OK or Failed) and **Detail**, where the error is written. It reloads every five seconds and goes 90 days back.

## Scope and limits

The dashboard reads the Awair Element directly over its own interface at home. It has history only from the time when it was running, and what is older than you set is deleted. PM10 is an estimate and is labelled so. The marks, trends and correlations are hints, not a diagnosis, and the app does not give medical advice; for that there is the WHO link above.

## All of it together

So it goes from one look at the ring, through the cards and the chart, to what the air was like on each day of the last month. The period, sensor and units stay the same all the way, so you can follow one number from now back into its history. And the data stay at home with you.

---

Private code: [le-awair-monitor-dashboard](https://github.com/logicencoder/le-awair-monitor-dashboard)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
