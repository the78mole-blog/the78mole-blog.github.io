---
title: "Retiring the PiXtend – An ESP32-S2 M-Bus Concentrator in a Day and a Bit"
date: '2026-12-19'
description: 'My heat meter gateway was dying of SD card rot. Its replacement cost a few euros, came without a datasheet and without PSRAM, and still ended up with a web UI, OTA updates and a live log.'
image: /images/blog/2026/12/mbus-concentrator-hero.jpeg
categories:
  - M-Bus
  - Embedded
  - Hardware
  - Smart Home
tags:
  - m-bus
  - esp32-s2
  - heat-meter
  - landis-gyr
  - home-assistant
  - kicad
  - platformio
  - pioarduino
  - ota
  - claude
---

Every SD card dies eventually. Mine chose to do it slowly, one sector at a time, inside the PiXtend that has been reading my heat meters since the [Node-RED days](/blog/2023/code-red-on-fire-or-heat-metering-with-node-red). The first bad sectors showed up in the kernel log, and I know how that story ends: one morning the little Pi-based PLC will not boot, Home Assistant will show flat lines, and I will be crawling through the cellar with a card reader and a bad mood.

Down there hang three Landis+Gyr Ultraheat T230 heat meters: one on the heat pump, one on each of the two heating circuits. They speak wired M-Bus and nothing else. So far a libmbus script on the PiXtend polled them and pushed the values to Home Assistant via MQTT. Instead of flashing yet another SD card, I decided to dig a new tunnel: smaller, self-contained, no SD card at all. An ESP32-S2, a cheap TTL-to-M-Bus module from the Far East, a web UI that does everything I need day to day, and MQTT messages that Home Assistant cannot tell apart from the old ones.

I did not dig this tunnel alone. Meet **Claudia**, my AI tunnel-boring robot (built on Claude, if you want the specs). She has no fur to get dirty, she does not need sleep, and she happily bores several tunnels at once (one project, several parallel threads). Claudia wrote, built and tested. Through a Remote Control session on my notebook she could even flash the firmware herself and check the result on the real device. I measured, re-plugged wires, decided and reviewed. This post tells how that went, dead ends included.

**Result:** [github.com/the78mole/M-Bus-Concentrator](https://github.com/the78mole/M-Bus-Concentrator)

## The Stack

| Component | What it does here |
|-----------|-------------------|
| **Olimex ESP32-S2-DevKit-Lipo (Rev. B)** | Wi-Fi, USB, LiPo charger, RGB LED. Mine turned out to have **no PSRAM**, which shaped the project more than anything else. |
| **TTL-to-M-Bus master module** | Six pins (TTLVCC, OVERLOAD, TXD, RXD, GND, VIN) and two pads for the bus. No datasheet anywhere, and every IC has its marking ground off. |
| **A retired Zenner zelsius** | Lies dry on my desk and serves as the test meter. |
| **pioarduino** | Community fork of the PlatformIO ESP32 platform with Arduino core 3.x. |

![Test setup on the desk: the green TTL-to-M-Bus module on the left, the red Olimex ESP32-S2-DevKit-Lipo on the right, wired with jumper leads](/images/blog/2026/12/mbus-concentrator-closeup.jpeg)

![System overview: three heat meters on the M-Bus, the TTL module, the ESP32-S2, the browser and MQTT to Home Assistant](/images/blog/2026/12/mbus-concentrator-system.png)

The whole thing took from the morning of December 18th to the following noon. Here is how the digging went.

## Day 1, Morning: A Module Without a Datasheet and 15 Instead of 27 Volts

### The First Schematic

It started with a simple request: a KiCad project with a schematic for the DevKit and the module. A few minutes later it was in the repo, with custom symbols for both boards and a wiring table. Claudia read the header pinout off a photo of the board silkscreen, because the Olimex website was not reachable from the cloud sandbox.

I sent two things straight back:

1. **No net labels.** A schematic where everything is connected by name is an insult to human eyes. Real wires, please.
2. **VIN on 5 V?** No datasheet, only shop blurbs and forum posts. But the inductor and the 50 V electrolytic cap on the photo hinted at a boost converter on the module, which should be able to make the bus voltage from 5 V.

For the GPIOs, Claudia deliberately ignored my suggestion: on the Lipo board, GPIO18 drives the RGB LED. She settled on GPIO12 (TX), GPIO13 (RX) and GPIO14 (OVERLOAD), neatly side by side on EXT1, while avoiding strapping pins, the 32 kHz crystal, USB, the PSRAM line and the log UART.

### Reverse Engineering From Two Photos

A second thread ran in parallel: can you derive a schematic from photos of the board? Honest answer: not completely. All ICs and transistors are ground off, and many traces disappear under parts. What came out is a block-level functional schematic with a parts list and a confidence rating for each point:

- **Boost converter:** 100 µH inductor, regulator in SOT-23-6, Schottky diode, 10 µF/50 V.
- **Transmit stage:** SOT-89 and SOT-223 transistors, two 1N4007 ("M7"), a 5.1 Ω sense resistor for the overload cut-off.
- **Receive:** 27 Ω shunt (2512) and a comparator in SOT-23-5.
- **The rest:** about 13 SOT-23 transistors for level shifting and logic.

The reference was the well-known mini master from the University of Paderborn, reproduced in [libmbus (`hardware/MBus_USB.pdf`)](https://github.com/rscada/libmbus/blob/master/hardware/MBus_USB.pdf). Boost converter and transmit stage match almost 1:1. Receive path and overload detection are considerably more elaborate on the module: a comparator instead of a single BC337, plus the OVERLOAD output.

![Block diagram of the TTL-to-M-Bus module derived from photos](/images/blog/2026/12/mbus-concentrator-module.png)

### First Measurement: Only 15 Volts

I powered the module from 5 V and measured the bus: 15 V. Far too low – idle should be 24 to 30 V. Claudia had two suspects: either the transmit input sits low and the module permanently sends "space" (30 V minus the 12 V swing), or 5 V is not enough for the converter.

Instead of guessing, we built a **test firmware**: TX forced high, TX forced low, a continuous 0x55 pattern, SND_NKE and REQ_UD2 to arbitrary addresses, an address scan and an OVERLOAD indicator. It would not build in the cloud, because the PlatformIO registry is blocked there. So Claudia built and flashed it on my notebook via Remote Control.

The measurement series was short and educational:

| State | Expected | Measured |
|---|---|---|
| GPIO12 forced high | ~27–30 V | 27 V |
| GPIO12 forced low | ~15 V | **27 V** |
| swapped with `x`, GPIO13 forced low | ~15 V | 15 V |

Case closed: **the module is labelled from the host's point of view.** Its "TXD" is the input where the ESP's TX belongs. The 15 V from the start came from that input floating or being low. I swapped the wires, Claudia fixed the schematic. And on the side: OVERLOAD is high in normal operation, so it is active low.

### The First Meter Answers

Then the Zenner went onto the bus. 2400 baud, 8E1, broadcast address 254: E5 on SND_NKE, and on REQ_UD2 a 116-byte telegram with a valid checksum. Inside: **114 513 kWh, exactly what the display says.** Plus volume, flow and return temperatures, due-date values and an operating time of roughly ten years. The photo shows exactly that moment: 27.5 V on the multimeter, 114 513 on the meter's display, and a tangle of jumper wires in between. Hardware understood, bus alive. Time for real firmware.

![Test bench: multimeter showing 27.5 V on the bus, the M-Bus module and the ESP32-S2 board, and the Zenner zelsius displaying 114513 kWh](/images/blog/2026/12/mbus-concentrator-testbench.jpeg)

## Day 1, Noon: A Real Firmware

My wish list: a web UI to scan the bus, select meters and set a polling interval. Wi-Fi credentials for development from a `.env` that never touches the repo, and for releases via [Improv](https://www.improv-wifi.com/) over USB.

### Which Toolchain?

Before starting for real, I asked about alternatives to PlatformIO. The background: since the fallout with Espressif, the official PlatformIO ESP32 package is stuck on Arduino core 2.0.x. The options were pioarduino (community fork with Arduino 3.x), official PlatformIO, plain ESP-IDF, or ESPHome. I went with **pioarduino**.

The first on-device build had three stumbling stones:

- pioarduino "stable" now points to Arduino 4.0, and the S2 does not build with it. Pinned to **55.03.313 (Arduino 3.3.13)**.
- The Improv library from the registry drags in the Arduino WiFi Shield library, which shadows the ESP32 core's `WiFi.h`. The library now lives directly in the repo.
- `PIN_RGB_LED` is a core macro in Arduino 3.x, so our own constant had to be renamed.

After that the firmware ran: Wi-Fi, bus polling, 114 513 kWh plus 24 monthly values from four follow-up telegrams. The repo had no `main` branch yet, so Claudia created it from the working branch. From then on everything went through pull requests.

### Tests and CI

Claudia moved the M-Bus decoder into an Arduino-free library (`lib/mbus_proto`), with Unity tests for `pio test -e native`: 24 at first, fed with the four real zelsius telegrams (91 records), the Landis+Gyr MWh format and deliberately broken frames. More followed later. GitHub Actions runs the tests and builds `dev` and `release`. Renovate keeps the dependencies fresh, with a dependency dashboard like in my other repos.

My review of PR 1 had one core message: **no switch or if-else chains for mappings** – use constant tables and iterate over them. Claudia did that for medium names and VIF tables, and then, unasked, applied the same rule to NTP error texts, baud rates and the test firmware commands, whose help text is now generated from the table. That is the kind of initiative I like.

## Day 1, Afternoon: The UI Grows, the Heap Shrinks

### Tabs, Charts, NTP

The UI got tabs: **Overview** (hardware, network, system), **Bus devices** (a slim panel per meter, expandable with charts) and **Settings**. A few iterations later:

- Counters that only ever go up (energy, volume, operating time) sit at the top as big numbers. Charts only for what actually moves: flow, return, ΔT, power, flow rate.
- The charts sit in a **2×2 grid**, flow and return share one.
- A tiny **SNTP client** asks the default gateway first and falls back to a configurable server (default `pool.ntp.org`). The overview shows which server currently delivers the time.

![Bus devices tab with charts (demo data)](/images/blog/2026/12/mbus-concentrator-bus.png)

### Secondary Addresses

Several T230 on one bus often all have primary address 0. So a **secondary scan with wildcard search** came in: on collisions, the address is fanned out digit by digit. Each meter found shows its primary address next to a number field and a "Set" button to change it in the meter. "Apply → secondary/primary" adds it to the polling list. The scan later moved into the settings, right below the meter list.

The secondary scan found the Zenner in 5 seconds. One quirk: it refuses primary address 0. Anything from 1 to 250 works.

![Bus scan (demo data)](/images/blog/2026/12/mbus-concentrator-scan.png)

### Bus Activity and Duty Cycle

Two small wishes that pay off in daily use: the RGB LED flickers blue whenever bytes cross the bus. And the overview shows the **measured bus occupancy** – the average duration of one polling run divided by the interval. The Zenner really needs 4.5 s for its four telegrams, which at a 60 s interval is 7.5 %. Selecting by secondary address costs about 0.7 s extra.

### No PSRAM: The Turning Point

Then the page went dead, the LED glowed yellow, and the board rebooted every 20 to 30 seconds. Not the power supply – a stress test by Claudia: two meter entries, 10 s interval, fetches every 2 s. The boot log said it plainly: **"PSRAM chip not found"**. That leaves about 60 kB of heap for everything, and one decoded meter took about 15 kB.

That turned into an architecture decision:

- Per meter, the ESP only keeps the **raw telegrams** (~1 kB) and decodes on request. `/api/readings` is sent in chunks.
- **The browser collects the history** in `localStorage`, not the ESP. That idea was mine, and it was right: with three meters at a 20 s cadence the device ran 5 minutes without a reboot, minimum heap 55 instead of 37 kB.

### Two Access Points and a Sleepy Receiver

Wi-Fi was surprisingly weak, although the access point hangs three metres away in line of sight. My suspicion that it picked the wrong AP was correct: my SSID is broadcast on 2.4 GHz by two APs, channel 11 (near) and channel 6 (far). The Arduino fast scan takes the first hit, not the strongest.

The first fix (sorting the scan by signal strength) did not reliably take effect in the Wi-Fi driver. The second one did: the firmware scans by itself and **connects explicitly by BSSID and channel** to the strongest AP. The overview now has a table of all APs for that SSID, the connected one marked, plus a "Pick strongest AP" button.

Then the next surprise: on the near AP the web server accepted connections but did not answer for minutes. Ping and meter polling kept working. The culprit was the ESP's **Wi-Fi modem sleep**, which simply slept through incoming packets. Switched off, and 29 of 30 status requests came back in 14 to 32 ms. The missing one landed on an announced reboot.

This phase also taught us something about working together: long on-device tests that I did not know about locked me out while I was trying things. Since then Claudia announces every flash and every test beforehand, with duration and the window in which the page will be gone, and keeps tests short. Also worth knowing: every time you open the serial monitor, the ESP resets.

## Day 1, Evening: Password, OTA, English and a Fight With TLS

### Access Control and Flash Layout

The UI got an optional **password** (user `admin`, stored as a salted hash). With a checkbox, status and readings stay readable without the password – for scripts and other curious surface-dwellers, for example.

For OTA the question was whether the flash is big enough. With the default partition table the firmware filled 82.5 % of its slot. The new table has **two app slots of 1.75 MB each** (60.8 % used) and its own NVS partition `config`, where each meter is stored separately. Updates work by file upload or `pio run -e ota`. **Internationalisation** came along too: German and English, the browser language decides, English otherwise.

### Updates From GitHub Releases

My next wish: a dropdown with the GitHub releases, newest first, "latest" preselected. And a URL field for PR builds. GitHub artifacts, however, can only be downloaded with a login. A token on the device would have worked, but we did not want that. Instead, every PR publishes its firmware as a pre-release `pr-<number>` that shows up in the dropdown.

Then the fight with TLS on an ESP without PSRAM began:

1. **"connection refused":** The TLS timeout was set to `20` – and in Arduino 3.x that is milliseconds, not seconds.
2. **Certificate validation fails:** Root certificates added, including Let's Encrypt for the download server.
3. **"SSL - Memory allocation failed":** The certificates are fine, but there is not enough memory for the TLS handshake with an RSA chain. github.com serves ECDSA sometimes, RSA other times.
4. **SHA-256 instead of certificates:** The firmware is checked against the checksum published on GitHub before switching slots. Still, free memory dropped to 9 kB during the download, and the device hung.

The solution was to take TLS off the device entirely. The browser does TLS without breaking a sweat, but GitHub's download server sends no CORS headers. **GitHub Pages does.** So:

![Update sequence: GitHub Actions publishes to Pages, the browser fetches the firmware and uploads it to the ESP with its SHA-256](/images/blog/2026/12/mbus-concentrator-ota.png)

All TLS code left the firmware; the device itself can now only fetch `http://` URLs in the LAN. Pages is deployed via Actions, without a `gh-pages` branch (that mattered to me). Because the `github-pages` environment does not allow deployments from PR runs, a `workflow_run` on `main` triggers the deployment. On the device it worked: a wrong checksum was cleanly rejected, and with the right one the update was done in 11 seconds. During the update the LED rolls from red through blue to green.

![Firmware update tab (demo data)](/images/blog/2026/12/mbus-concentrator-update.png)

### The Most Stubborn Bug: The Page Never Arrives

After the update, the web server only answered for about 10 seconds at a time. After that it still processed requests within milliseconds, but the responses never reached the browser. My screenshots from the UniFi controller showed that the AP considered the ESP connected (−32 dBm), but only talked to it at 1 Mbit/s and rated the "signal balance" as poor.

I did not want to change anything in my Wi-Fi, so the firmware had to deal with it. Three measures fixed it:

- **Transmit power from 20 down to 8.5 dBm:** at three metres the ESP was simply shouting the AP deaf. Afterwards: 50 of 50 pings, 4 to 33 ms.
- **Web UI gzip-compressed from flash:** The page had grown to 56 kB and was copied into RAM for every request. Without PSRAM there is no contiguous block that big, so an empty page arrived. Streaming made it worse, because then the Wi-Fi driver ate too much RAM. Now it is 19 kB with an ETag. On reload the device answers 304 in 2 ms.
- **Link watchdog:** It pings the gateway regularly and reconnects when the radio goes quiet.

## Day 2: Releases, README, Live Log

### PR 1 Merged, Releases Automated

Shortly after midnight I merged the big PR 1. Then came releases: [paulhatch/semantic-version](https://github.com/PaulHatch/semantic-version) counts every push to `main` as a patch, `feat|fix|refactor|perf` as minor and anything with `!` as major. Each release ships the firmware, a factory image for USB flashing and `SHA256SUMS`. The first release was **v0.0.14**.

Two releases (v0.0.13 and v0.0.15) failed with a 403 when being created. The cause took some digging: the run wanted to tag a commit that was no longer the head of `main`, and workflow changes had landed in between. Tagging that would need a permission GitHub does not give the workflow token. Now only the head of `main` gets released.

PR test builds are now named `pr-<number>-<commit count>`, e.g. `pr-12-5`. Before, several builds of one PR on the same day were hard to tell apart.

### A README Without Private Data

I wanted screenshots for the README. They do **not** come from the real device, because that one shows SSIDs, IP addresses and meter numbers, and the repo is public. Instead, `docs/screenshots/` contains a mocked API with made-up data and a script that renders the images in light and dark. All screenshots in this post come from that mock.

![Overview tab (demo data)](/images/blog/2026/12/mbus-concentrator-overview.png)

### An "Outage" That Wasn't

In the middle of the night the Zenner suddenly stopped answering. Claudia diagnosed read-only, ruled out the firmware, and cautiously suggested a longer interval in case the meter locks itself after too many requests. The real cause: **the power plug of the M-Bus adapter had slipped out.** Plug in, meter back. Some bugs live in the firmware, some in the cable tunnel.

### Log Tab and WebSocket

Last came a **log tab**: everything the firmware used to print only on serial now shows up in the browser, with filter, auto-scroll, pause and export as `.txt`. The device keeps the last ~6 kB in RAM.

I do not like polling, so it became **one WebSocket per browser** on port 81. All tabs share that single connection via a SharedWorker. Status and log lines arrive instantly. The readings are fetched once via REST after a hint over the socket, because a full set is about 15 kB of JSON and has no business squeezing through the socket without PSRAM. Two extra connections only lower the heap from 56 to 51 kB. If a password is set, the browser first fetches a one-time ticket, since Basic Auth does not apply on the other port.

The final polish was about the time right after an update: the countdown to the next poll keeps running locally in the browser, the page reloads as soon as the device answers again, and the ESP disconnects cleanly from Wi-Fi before every reboot. That saves about 5 seconds on boot.

## Day 2, Afternoon: MQTT, the Tunnel I Almost Forgot

With the post nearly written, it hit me: Home Assistant does not read REST at all. It gets everything via MQTT, from the libmbus script on the PiXtend. Without MQTT the new concentrator would be a very pretty web page and the old PiXtend would have to keep digging. So one more round with Claudia.

The goal was a **drop-in replacement**: Home Assistant has template sensors on `mbusmeters/<secondary address>`, and none of them should notice that a different machine is talking. That sounds easy until you look at what libmbus-based setups actually send: libmbus' XML converted to JSON, every value a string, values unscaled with the scale hidden in the unit text (`"Flow temperature (1e-1 deg C)"`), XML entities kept (`"Landis &amp; Gyr Ultraheat T230"`), pretty-printed with two spaces. Ugly, but it is *my* ugly, and my sensors depend on it.

So Claudia ported the libmbus record split and its unit, value and function strings into `lib/mbus_proto/src/libmbus_fmt.cpp`. A native test (`test/test_libmbus`) compares the output **byte for byte** with a real message from my broker. If libmbus would write it differently, the build goes red.

| Topic | Payload |
|---|---|
| `<base>/<secondary address>` | the reading after every successful poll (base `mbusmeters` by default, retained only if "Retain" is ticked) |
| `<client id>/status` | `online` / `offline` (last will, retained) |
| `<client id>/cmd/poll` | any message polls all meters right away |

A few things are there because of the missing PSRAM, again:

- **Own task:** The MQTT client runs separately, so a slow or unreachable broker never blocks the web server. It reconnects with backoff from 5 s up to 5 min.
- **Streaming:** One reading is 5 to 15 kB of JSON. Instead of building that in RAM, the payload goes out in 512-byte chunks.
- **Plain TCP only:** A TLS session would need about 40 kB of RAM. We already learned that lesson with the firmware updates. The broker sits in my LAN anyway.

The settings live in the web UI under *Settings → MQTT*: host, port, user, password (write-only in the API), client ID, base topic and retain. Dev builds take `MQTT_*` from the `.env` as defaults until the settings are saved on the device. To watch it work, or to give it a nudge:

```bash
mosquitto_sub -h broker.local -t 'mbusmeters/#' -v
mosquitto_pub -h broker.local -t "$CLIENT_ID/cmd/poll" -m now
```

Once the concentrator publishes, the old reader can be switched off, and Home Assistant just keeps drawing its lines.

### Home Assistant Discovery on Top

Compatibility keeps my old sensors alive, but nobody else wants to write template sensors for libmbus' unit strings by hand. So the same afternoon the concentrator learned **MQTT discovery** (on by default, prefix `homeassistant`). It announces itself and every meter as retained discovery configs:

| Config topic | Entity |
|---|---|
| `<prefix>/binary_sensor/mbus_concentrator_<client id>/status/config` | connectivity of the concentrator (from `<client id>/status`) |
| `<prefix>/sensor/mbus_<secondary address>/<key>/config` | one sensor per measured value of a meter |

Each meter becomes a device of its own in Home Assistant – name from the web UI, manufacturer, model and serial number from the telegram – hanging off the concentrator via `via_device`. The sensors come from the instantaneous, storage-0, untariffed records: `energy` (or `energy_gj` for GJ meters), `volume`, `power`, `flow`, `flow_temp`, `return_temp`, `ext_temp`, `temp_diff` and `pressure`. The mapping table lives in `lib/mbus_proto/src/ha_entities.cpp`, a table, of course, not an if-else chain.

The nice trick: there is no second payload. The state topic is the libmbus reading itself, and a value template picks the record by its unit text and applies the scale (`* 0.1` for `1e-1 deg C`). The old consumers see exactly the same bytes as before, the new entities get proper numbers with units.

Configs go out once per connection and again when a meter's name or its set of values changes; a failed announcement is retried every 30 s. Switching discovery off, or changing the prefix or client ID, publishes empty configs, so Home Assistant cleans up after itself. Only a meter deleted from the concentrator keeps its HA device until I delete it there by hand.

## What I Take Away

- **Measuring beats guessing.** The test firmware with "TX forced high/low" settled in ten minutes what photos and forum posts could not.
- **An ESP32-S2 without PSRAM is a narrow tunnel.** 60 kB of heap is enough for M-Bus, web server and Wi-Fi, but not for TLS on the side, not for 56 kB pages in RAM and not for history data. Work the browser can do belongs in the browser.
- **Compatibility beats elegance.** A byte-for-byte libmbus clone is not pretty, but it means not a single Home Assistant sensor has to change. Discovery on top gives everyone else clean entities from the very same bytes.
- **Wi-Fi problems are often radio problems.** Wrong AP, modem sleep and too much transmit power all looked like a hanging web server.
- **With an AI on the team, collaboration is what counts.** It worked best when Claudia laid her assumptions open, announced tests beforehand, and I pushed back early: on net labels, on the gh-pages branch, on the if-else chains.

## What's Next

- **Installation in the cellar** with the three T230, a measurement of the bus voltage under load, and switching MQTT over from the old reader. Then the PiXtend finally gets its well-earned retirement – before its SD card decides for it.
- **Full module schematic:** For that I still need a backlit photo, a photo of the bottom side and a few continuity measurements.
- **A carrier board** for DevKit and module.

## Links

- Repository: [the78mole/M-Bus-Concentrator](https://github.com/the78mole/M-Bus-Concentrator)
- Releases: [github.com/the78mole/M-Bus-Concentrator/releases](https://github.com/the78mole/M-Bus-Concentrator/releases)
- Reference circuit: [libmbus `hardware/MBus_USB.pdf`](https://github.com/rscada/libmbus/blob/master/hardware/MBus_USB.pdf)
- Toolchain: [pioarduino](https://github.com/pioarduino/platform-espressif32)
- Wi-Fi provisioning: [Improv Wi-Fi](https://www.improv-wifi.com/)
