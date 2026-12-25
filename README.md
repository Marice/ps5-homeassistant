[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H5L629ZHNX)

# ps5-homeassistant

Your jailbroken PS5 as a device in [Home Assistant](https://www.home-assistant.io/), from inside the console.

A payload that runs next to [ps5-exporter](https://github.com/Marice/ps5-exporter) and
[ps5-signal](https://github.com/Marice/ps5-signal). It publishes the console's values over MQTT, with Home
Assistant's discovery, so a "PS5" device appears by itself. Home Assistant can send a notification to the TV,
beep, blink the light or change its colour, and, when you switch it on, put the console in rest mode or turn it
off.

Other integrations (such as ps5-mqtt) run on a PC and talk to the console over PSN. They know whether it is on and
what it plays. This one runs on the console: it also reports temperatures, power, the frame rate and the fan, and
it can show a notification on the screen.

## What Home Assistant gets

| Entity | Type | From |
| --- | --- | --- |
| Temperature (hottest sensor), Power (SoC and memory), GPU power, Fan, CPU load, GPU clock, Frame rate | sensor | ps5-exporter 0.3.0 or later |
| Game (its name from ShadowMountPlus, else the title ID), Game title ID, Game running | sensor, binary_sensor | ps5-exporter |
| Uptime, Free space (internal storage) | sensor | ps5-exporter |
| Free space (extended storage, `/mnt/ext1`), Free space (USB, `/mnt/usb0`); Unknown when the drive is not there | sensor | ps5-exporter |
| One per payload in the boot chain: whether it runs (diagnostic) | binary_sensor | the console's process table |
| Start <payload> (not for etaHEN, kstuff or ps5-homeassistant itself) | button | the boot chain, the ELF loader |
| Game to start (every title ShadowMountPlus lists), Start game | select, button | ShadowMountPlus, the console |
| IP address (diagnostic; keeps its last value while the console sleeps) | sensor | ps5-exporter 0.3.0 or later |
| ps5-exporter, ps5-signal | binary_sensor (diagnostic) | whether each answers |
| Notification | notify | the console |
| Beep, Blink the light | button | ps5-signal |
| Light colour (System, Blue, White, Orange, Purple, Pink, Off) | select | ps5-signal |
| Rest mode, Power off (only when power actions are on) | button | the console |
| Trophy, Download, Game started or stopped, Storage job | event | the console, ps5-exporter, ShadowMountPlus (see [Live events](#live-events)) |

A value the console does not report shows as *Unknown*, never as 0. Without ps5-signal the light and beep entities
show as unavailable. When the console sleeps (rest mode) or the payload stops, the whole device shows as
unavailable, and it comes back after waking.

## A notification on the TV

A notification starts with a beep (when ps5-signal runs), then shows the title "Home Assistant", the message and
Home Assistant's icon. Emoji work.

```yaml
action: notify.send_message
target:
  entity_id: notify.ps5_notification
data:
  message: "🔔 Someone is at the door"
```

Messages are limited to 256 bytes, and to one every 2 seconds. A tab shows as a space and a carriage return is
removed. In a test, the popup showed only the start of a two-line message.

`notify.send_message` cannot pass a title to an MQTT notify entity. For a title of your own, publish to the
[notify topic](#topics):

```yaml
action: mqtt.publish
data:
  topic: ps5/<id>/command/notify
  payload: '{"title": "Front door", "message": "🔔 Someone is at the door"}'
```

A title over 64 bytes drops the whole notification. If a template builds the JSON, use `to_json`: the console
refuses `\u` escapes, which `tojson` writes for emoji and apostrophes, and Python's `json.dumps` writes for
non-ASCII text by default.

The topic takes plain text or JSON. Published there directly, text that starts with `{` is read as JSON, and plain
text cannot contain tabs or carriage returns. `notify.send_message` delivers a leading `{` as written.

The icon is fetched once from your own Home Assistant (`http://<broker host>:8123/static/icons/favicon-192x192.png`),
so it is not shipped with the payload. When that fails, the notification shows without it.

## Rest mode and power off

Off by default. Switch them on with `"power_actions": true` in the config (Signal Companion, or the local API).
Two buttons then appear on the device:

- **Rest mode** puts the console in rest mode, as its power menu does. The payloads keep running; Home Assistant
  shows the device as unavailable until the console wakes.
- **Power off** turns the console off. **This ends the jailbreak:** nothing of the homebrew runs until you start the
  exploit again.

The console beeps (when ps5-signal runs) and shows a notification first ("Rest mode", "Turning off"). One power action per 10 seconds. Both use the
system's own services (`sceSystemStateMgrEnterStandby`, `sceSystemStateMgrTurnOff`), not a raw reboot call.

## Live events

Four event entities fire when something happens on the console. Use them as automation triggers.

| Entity | `event_type` | Other attributes | From |
| --- | --- | --- | --- |
| Trophy | `bronze`, `silver`, `gold`, `platinum` | `trophy`, `trophy_id`, `trophy_set`, and `title_id` and `game` of the game that runs | the system's notifications, ps5-exporter |
| Download | `installed`, `ready`, `addon_ready`, `update_added`, `other` | `title_id`, `message` | the system's notifications |
| Game started or stopped | `started`, `stopped` | `title_id`, `game` | ps5-exporter, every reading interval |
| Storage job | `completed`, `failed`, `cancelled` | `operation`, `title_id`, `destination`, `error` | ShadowMountPlus' copy, move, unpack and delete jobs |

How they work:

- Trophies and downloads come from the console's own notification list
  (`/system_data/priv/mms/notification2.db`). The payload never opens that file in place: when it changed, it reads
  a copy into memory and looks for new rows. It checks every 2 seconds. Notifications from homebrew (this payload's
  own included) are not events.
- Nothing fires for what happened before the payload started. After the connection to the broker was lost, an
  event older than 10 minutes is not sent.
- Nothing fires while the console sleeps.
- The trophy fields are based on one trophy notification seen on a PS5 Pro (13.60). The other grades are expected in
  the same form.

An automation that flashes the lights for a gold or platinum trophy and blinks the console's light:

```yaml
automation:
  - alias: PS5 trophy
    triggers:
      - trigger: state
        entity_id: event.ps5_trophy
    conditions:
      - condition: template
        value_template: "{{ trigger.to_state.attributes.event_type in ['gold', 'platinum'] }}"
    actions:
      - action: light.turn_on
        target:
          entity_id: light.living_room
        data:
          flash: short
      - action: button.press
        target:
          entity_id: button.ps5_blink_the_light
      - action: notify.send_message
        target:
          entity_id: notify.ps5_notification
        data:
          message: "{{ trigger.to_state.attributes.trophy }}"
```

Home Assistant names the entities after the device and its area, so `event.ps5_trophy` can be
`event.living_room_ps5_trophy` on your system. Check the entity ID in Settings > Devices.

## Payloads and starting a game

**Payloads.** ps5-homeassistant reads the boot chain of ps5-autoloader (`autoload.txt` on a USB drive's
`ps5_autoloader` folder, else `/data/ps5_autoloader`) and shows for each payload whether it runs. It reads the
console's process table itself, so this also works when ps5-exporter is the payload that stopped. File and process
names differ (`shadowmountplus_1.7beta5.elf` runs as `shadowmountplus.elf`), so the file name is cut at the first `_`
or at a `-` before a version number and compared with the start of the process names. When it cannot tell, the sensor
shows Unknown, not off.

**Start <payload>** sends the payload's ELF to the ELF loader on port 9021, only when it does not run (it does not stop
and restart a running one), at most once per 10 seconds. etaHEN and kstuff work on the kernel; sending them again can
hang the console, so they get no button. A notification on the TV says what happened.

**Starting a game.** Choose a title in **Game to start** and press **Start game**. When a game runs, nothing starts
and the TV says so: close the game first, so no unsaved progress is lost. The list is ShadowMountPlus' titles,
homebrew included, read every 5 minutes and after a copy, move or delete. Starting uses the system's
`sceSystemServiceLaunchApp`, in the order websrv (ps5-payload-dev) uses it. Tested with Minecraft on a PS5 Pro
(13.60); a homebrew title may not start.

## Waking the console

Not possible from Home Assistant on a jailbroken console. The payload sleeps in rest mode too, and Sony's network
wake needs a Remote Play pairing, which needs the console online with a PSN account. Tested on 13.60: a wake message
without a pairing did not wake the console, also with Remote Play switched on in the registry. Wake it with the
controller, or with your TV over HDMI-CEC.

## Installing

1. In Home Assistant, install the **Mosquitto broker** add-on (Settings, Add-ons), and create a user for the console
   (Settings, People, Users), for example `ps5`.
2. Load `ps5-homeassistant.elf` with your ELF loader, or put it in ps5-autoloader's list between ps5-exporter and
   ps5-signal. [Signal Companion](https://github.com/Marice/ps5-signal-companion) 00.003.000 does both on its
   Payloads screen.
3. Set the broker on Signal Companion's Payloads screen, or from a program on the console:

   ```sh
   curl -X PUT http://127.0.0.1:9160/config \
     -d '{"host":"192.168.1.10","username":"ps5","password":"..."}'
   ```

The device appears in Home Assistant under Settings, Devices and services, MQTT, as "PS5".

Or write the config yourself: create `/data/ps5-homeassistant/config.json` on the console with the broker's details:

```json
{ "host": "192.168.1.10", "username": "ps5", "password": "..." }
```

`port` (default 1883), `interval` (5 to 300 seconds, default 10) and `power_actions` (default false) are optional.
The local API only listens on the console (`127.0.0.1`), so the network cannot reach it.

## Security

- **No TLS.** MQTT to the broker is plain, as is usual inside a home network. Keep the broker off the internet.
- **The password** is stored in `/data/ps5-homeassistant/config.json`, readable by its owner only (0600). The API
  never returns it.
- **The local API** (`127.0.0.1:9160`) answers on the console only.
- **Commands** come from anyone who may publish on the broker: give the console's user its own password. Messages
  are checked (length, UTF-8, known colours), and ps5-signal limits beeps and light changes.
- **Power actions** are off unless you switch them on, take only `PRESS`, and run at most once per 10 seconds.
- **Live events** send the names of trophies and installed games to your broker. The notification database is only
  read, from a copy; the payload never writes or locks it.

## Topics

For a console with id `<id>` (its MAC address without colons):

| Topic | |
| --- | --- |
| `ps5/<id>/availability` | `online` / `offline`, retained; `offline` is also the last will |
| `ps5/<id>/signal` | `online` / `offline`: whether ps5-signal answers |
| `ps5/<id>/state` | one JSON object with every value, every 10 seconds (5-300, `interval` in the config) |
| `ps5/<id>/command/notify` | `{"title": ..., "message": ...}` or plain text |
| `ps5/<id>/command/beep`, `/blink` | any payload |
| `ps5/<id>/command/colour` | a colour name from the list above |
| `ps5/<id>/command/rest`, `/power_off` | `PRESS`; only while power actions are on |
| `ps5/<id>/event/trophy`, `/download`, `/game`, `/storage` | `{"event_type": ..., ...}`, not retained |
| `ps5/<id>/payloads` | `{"payload_<name>": true/false/null, ...}`, retained, every reading |
| `ps5/<id>/command/start/payload_<name>`, `/start_game` | `PRESS` |
| `ps5/<id>/command/game_select` | an option of the select, `Name (TITLEID)` |
| `homeassistant/<component>/ps5_<id>/<object>/config` | discovery, retained; sent again when Home Assistant restarts |

[docs/API.md](docs/API.md) describes the local API.

## Tested

On one console: PS5 Pro (CFI-7121), firmware 13.60, with Home Assistant's Mosquitto add-on. Other firmware: likely,
not verified. Rest mode (with the device back online after waking) and power off were tested on that console.

## Building

```sh
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
make           # ps5-homeassistant.elf
make dev       # ps5-homeassistant-dev.elf: the API also on the network, for testing from a PC; never release it
make test      # host tests with AddressSanitizer and UBSan (gcc, no SDK)
```

## Thanks

- The rich notification follows the payload SDK's `notify` sample by LightningMods, and
  [phantomptr/ps5upload](https://github.com/phantomptr/ps5upload) for showing it in use.
- The values come from [ps5-exporter](https://github.com/Marice/ps5-exporter); the light and beeper from
  [ps5-signal](https://github.com/Marice/ps5-signal).
- MQTT 3.1.1 is written from the OASIS specification.

## Licence

GPL-3.0-or-later. See `LICENSE`.
