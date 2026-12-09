# Stoner Control RV Controller Bridge

Bridges a compatible BMPro control node to Home Assistant via MQTT
discovery. Exposes lights (including dimmable lights), climate/HVAC zones,
slide/awning motors, water tanks, voltage sources, temperature sensors, water
pump, line heaters, generator status, inverter energy, shore power load
shedding, vehicle configuration, and diagnostic entities as native Home
Assistant entities. Optional Firebase cloud mirroring keeps the BMPro mobile
app in sync while the local BLE bridge is active.

## Requirements

- Home Assistant OS, Supervised, or any installation that can run apps.
- A working **Mosquitto** (or other) MQTT broker app, configured and running.
- A Bluetooth adapter on the Home Assistant host with BLE support. Any adapter
  name works (`hci0`, `hci1`, …). If the host has more than one adapter, the
  app uses one of them, and it is not necessarily `hci0`. Once the app has
  found the node, it logs `using Bluetooth adapter /org/bluez/hciN` to say
  which adapter it is connecting through, even if that connect then fails.
  There is no option yet to choose a different adapter.
- The BMPro node powered on and within Bluetooth range.

## First-time pairing

The BMPro node only accepts new BLE bonds while it is in **pairing mode**.

1. On the BMPro wall display: *Settings → Bluetooth → Pair new device*
   (the exact menu varies by coach builder; consult your owner's manual).
2. Within ~60 seconds, start this app. It will scan for a compatible BMPro
   BLE advertisement, perform a BlueZ "Just Works" pairing, and authenticate.
3. Subsequent restarts re-use the bond and reconnect silently. The app
   automatically caches the last-connected BLE device ID so subsequent
   startups connect instantly without re-scanning.

If pairing fails, the app log will explain why. The most common cause is
that the node was not in pairing mode when the app tried to connect.

## Configuration

| Option                     | Default            | Description |
| -------------------------- | ------------------ | ----------- |
| `device_identifier`        | `1`                | Device identifier byte sent during the BMPro auth handshake. Leave at `1` unless you know you need a different value. |
| `ble_device_id`            | *(empty)*          | Optional Bluetooth address of your BMPro node, such as `AA:BB:CC:DD:EE:FF`. An Android Bluetooth scanner app shows it (iPhones hide addresses and show a different ID that won't work here). Put the node in pairing mode first: only then does it show its name, such as `RVMN101C`. The app connects to that device only: if it isn't found, the app keeps retrying rather than use another node. Leave this empty on a first install, and the app pairs with the node in pairing mode and remembers its ID, which then works the same way. After replacing a node, set this to the new node's ID. |
| `mqtt_discovery_prefix`    | `homeassistant`    | Override the MQTT discovery prefix if your HA install uses a non-default value. |
| `mqtt_base_topic`          | `stoner-control`   | Base topic used for state and command messages (e.g. `stoner-control/light/awning/state`). |
| `mqtt_host`                | *(auto-detected)*  | Optional explicit MQTT broker host. When omitted the app uses the broker advertised by the Supervisor service-discovery API. |
| `mqtt_port`                | *(auto-detected)*  | Optional explicit MQTT broker port (1–65535). Defaults to the broker's advertised port, typically `1883`. With `mqtt_host` and `mqtt_ssl` set, defaults to `8883`. |
| `mqtt_username`            | *(auto-detected)*  | Optional explicit MQTT username override. |
| `mqtt_password`            | *(auto-detected)*  | Optional explicit MQTT password override. |
| `mqtt_ssl`                 | `false`            | For an external broker set with `mqtt_host`: when `true` the app connects to it over TLS, on port `8883` unless `mqtt_port` is set. The broker's certificate must be trusted and must match `mqtt_host`. Without `mqtt_host` the app uses the Mosquitto app's internal broker, which it reaches without TLS, so `mqtt_ssl` is ignored and the log says so. |
| `cloud_email`              | *(empty)*          | Optional BMPro account e-mail, the one you use in BMPRO Connect. When set together with `cloud_password`, the app mirrors live BLE state into BMPro's cloud and relays commands from it to the RV over Bluetooth, on the cloud `cloud_backend` chooses. The same account works for both of BMPro's clouds. Both options are needed: with only one filled in, the cloud stays off and the log says which one is empty. |
| `cloud_password`           | *(empty)*          | Password for that BMPro account. Needed together with `cloud_email`. |
| `firebase_username`        | *(empty)*          | Deprecated: `cloud_email`'s old name. Still read while `cloud_email` is blank, and the log says so at start-up. Move the e-mail to `cloud_email` and clear this one. |
| `firebase_password`        | *(empty)*          | Deprecated: `cloud_password`'s old name, read while `cloud_password` is blank. Move the password to `cloud_password` and clear this one. |
| `cloud_backend`            | `appwrite`         | Which of BMPro's clouds the app is your RV's gateway on: `appwrite`, `firebase` or `both`, or `none` to turn the cloud off even with the account set. See [Choosing BMPro's cloud](#choosing-bmpros-cloud). |
| `firebase_project_id`      | `setec-bmpro-prod` | Firebase project ID for the BMPro cloud environment. Override only if BMPro changes environments. |
| `firebase_api_key`         | *(set by default)*  | Firebase web API key used for email/password sign-in. |
| `firebase_app_cloud_id`    | `rvm_bmpro_connect` | Firestore app partition used under `apps/{appCloudId}/users/{uid}`. |
| `log_level`                | `info`             | One of `trace`, `debug`, `info`, `warn`, `error`. |
| `node_reset_recovery`      | `true`             | Set to `false` to stop the app putting your RV back after its control node resets (see [Connection recovery](#connection-recovery)). The app still notices the reset and says so in its log. Left unset, it stays on. |

Only `device_identifier`, `mqtt_discovery_prefix`, `mqtt_base_topic`,
`cloud_backend` and `log_level` appear on the app's **Configuration** tab by
default. To set any
other option, turn on **Show unused optional configuration options**. An
option left unset uses the default shown in the table.

MQTT broker credentials are obtained automatically from the Supervisor when
the official Mosquitto app is installed; no manual broker config is needed
in the typical case.

If your BMPro account is configured, the app signs in to the BMPro cloud that
`cloud_backend` chooses (Appwrite by default) and behaves as your RV's gateway
there. While the RV is connected over Bluetooth it publishes the live BLE
state to that cloud and relays fresh supported commands from it to the RV over
BLE. On Appwrite, a command up to 60 seconds old still runs, so one sent while
the app was starting or briefly lost the cloud's live connection runs once the
connection is back: each time it connects, the app looks for commands it
missed. Only the newest command for each thing runs: if you switched a light
on and then off meanwhile, it just switches it off. The app remembers which
commands it ran for two minutes, through reconnects and restarts (in
`/data/appwrite_commands.json`), so it never runs one twice. On Firebase, commands
more than 10 seconds old are discarded, as the BMPro gateway does.
Their age, and on Firebase the `serverTimestamp` the app writes with the state,
come from the cloud's clock, so the Home Assistant host's clock doesn't need to
be right. The cloud is never used as the source of truth for current state.

If `cloud_backend` turns a cloud on but only one of `cloud_email` and
`cloud_password` is filled in (counting the deprecated names), the app doesn't
sign in. It logs a warning at start-up naming the empty option, such as "The
Appwrite gateway is off because cloud_email is empty.", and never logs what
you typed in the other. Fill in both and restart the app. With neither filled
in there's no such warning, and the cloud is simply off. With `cloud_backend:
none` there's no such warning either: the log just says the cloud is off.

If the BMPro cloud refuses the e-mail address or password, the app logs an
error saying why and turns cloud mirroring off until it restarts, rather than
trying again, which could get the account locked. Correct `cloud_email`
or `cloud_password`, save the options, and restart the app when Home
Assistant offers to. Bluetooth control and Home Assistant carry on either way.

If the BMPro cloud is limiting sign-ins instead (after too many attempts, or
when a quota runs out), the app logs a warning and makes no further sign-in
attempt for 5 minutes, since each one could extend the lockout. The wait
doubles each time the cloud refuses again, up to 30 minutes, or longer if the
cloud asks for it, and it starts again from 5 minutes after a sign-in
succeeds. Cloud mirroring and remote commands resume on their own afterwards;
nothing needs changing.

If the cloud turns a state update away because it's busy (HTTP 429 or 503),
the app logs a warning and waits 2 seconds before its next update. The wait
doubles each time the cloud refuses again, up to 10 seconds, and the app goes
back to its usual pace once an update gets through. Each update carries the
whole current state, so nothing is lost while it waits, and the wait doesn't
pause the relay of remote commands. Any other failed update, such as a network
error or a timeout, is tried again about a second later. If the cloud refuses
five updates in a row for the app's session (HTTP 401, 403 or 404), the app
signs in again after a short wait, and relays no remote commands until it has.

### Choosing BMPro's cloud

BMPro is moving its cloud from Firebase to a newer one, Appwrite. BMPro copies
accounts across on its own servers: an account checked in November 2026 had
been copied that September, with the same e-mail address and password. An
account made later may not be there yet. Once your account is on Appwrite,
BMPRO Connect and the Stoner Control apps look for your RV on Appwrite, so the
app has to be its gateway there. `cloud_backend` chooses:

- `appwrite` (the default): the app is your RV's gateway on Appwrite only,
  where BMPRO Connect looks. The first time, it signs in to your account there
  the way BMPRO Connect does, with the same e-mail address and password, and
  keeps the Appwrite session in the app's `/data` folder, so a restart reuses
  it. The log says how the move went, for example
  `Appwrite account ready (Exchanged); connecting the gateway.`
  Appwrite keeps at most ten sessions for your account, shared by your phones,
  the wall unit and this app, and a new one past ten signs out the oldest. So
  the app signs in only when it has no session Appwrite still accepts, keeps
  its session when it stops or you change the password in its options, and
  deletes it on Appwrite when you change `cloud_email` to another account. If
  the log warns `This BMPro account has 8 of Appwrite's 10 sessions`, sign out
  of BMPRO Connect or Stoner Control on devices you no longer use.
- `firebase`: the app is your RV's gateway on Firebase only, as before
  Appwrite.
- `both`: the app is your RV's gateway on both clouds at once, for anything
  still on Firebase (such as the Stoner Control web app) while your phone uses
  Appwrite. This doubles the writes the app makes to BMPro's clouds, so use it
  only while you need it.
- `none`: no cloud at all, even with your BMPro account set. The app signs in
  to neither cloud, publishes nothing to them and relays no commands from
  BMPRO Connect; Bluetooth control and Home Assistant work as normal. The
  log says `BMPro's cloud is off (cloud_backend: none)` when the app starts.
  The "Last Firebase Publish" and "Last Successful Firebase Publish" sensors
  are removed when the RV next connects, and come back when you choose a cloud
  again. A saved Appwrite session stays in the app's `/data` folder, unused,
  and is reused if you choose `appwrite` or `both` again while Appwrite still
  accepts it.
  Leaving the e-mail address and password empty also keeps the cloud off, but
  keeps those two sensors.

With the default, `appwrite`, the Stoner Control web app no longer sees your
RV, because it reads Firebase only. Choose `both` if you use it. A value you
have saved for `cloud_backend` is kept across updates.

Each time the RV connects, the log says which of the two gateways are on and
what `cloud_backend` is set to, for example
`Cloud gateways for this connection: Firebase off, Appwrite on (cloud_backend: appwrite).`
A gateway is on when `cloud_backend` chooses it and both `cloud_email` and
`cloud_password` are filled in (counting the deprecated names). One that is on but can't run for that
connection, because the cloud refused the account or there's no app.json for
the RV, says why in a warning of its own.

If BMPro hasn't moved your account yet, the Appwrite gateway can't start: the
log says `The Appwrite gateway isn't running yet (NotMigratedYet)`, and the app
asks again every 30 minutes. With `appwrite` alone your RV is then on no cloud
at all, so choose `firebase` or `both` until BMPro has moved your account. If
BMPro is unavailable, the app tries again after 5 minutes, doubling to 30. If
Firebase and Appwrite both refuse the e-mail address or password, the app logs
an error and turns the Appwrite gateway off until it restarts, as for Firebase.
If only Appwrite refuses a password Firebase accepts, the account may still
need moving or a password reset, so the app logs a warning and asks again every
30 minutes. In every
case Bluetooth control and Home Assistant carry on.

On Appwrite, the app keeps BMPro's quiet spells when nobody is watching: after
90 seconds without a command from any app or a change on the RV, it writes only
what changed, every 20 seconds, rather than every second. Opening an app wakes it
at once, and so does a change someone makes on the RV, from the panel, Home
Assistant or a phone on Bluetooth: switching a light, a climate zone's mode, fan
or setpoint, or starting the generator. Readings that move on their own, such as
voltages, temperatures and tanks, don't wake it. When the
app stops cleanly, it tells the apps the RV's gateway is offline.

When a phone or the web app dims a light through Appwrite, and the light is on,
the app fades it to the new level over about a quarter of a second rather than
jumping, so dragging a dimmer in an app looks smooth on the RV. A light that is
off goes straight to the level. This is the same through the Firebase gateway.
Brightness set from Home Assistant isn't faded. Any other write for a light
that is fading ends its fade, and the newest action wins: Home Assistant's
brightness or on/off, All Lights, a restore after a node reset, or switching the
light on or off from an app. With `log_level: debug` each fade is logged, as in
`Fading output 9 from 20% to 50%.`

To see that it's working, look in the log. About once a minute the app writes a
line like `Appwrite publish loop alive: last write 3s ago, 14 write(s) and 0
failed publish(es) in the last 60s, dormant, 0 command(s) and 0 pulse(s)
handled, 0 change(s) seen on the RV`, with `active` while an app is watching or
someone is using the RV. Pulses are the apps saying they're watching; commands are
what they ask the RV to do; changes are what someone changed on the RV itself. Commands that switch lights,
line heaters or the auto generator on or off are logged one by one too, starting
with the cloud they came from, as in `Appwrite OnOffCommand relayed: output 23 ->
ON`; climate zone commands are logged only with `log_level: debug`. The `publish
loop alive` line starts only once the app is connected to Appwrite. Until then, while it waits to move your account or
for BMPro to be available, it logs what it's waiting for and how long, at info
(from 5 minutes up to 30, or longer if Appwrite asks). Once connected, while
Appwrite is failing and the app is backing off, the line comes less often, only
when each wait ends. After a failed write that's 5 minutes at most, but when
Appwrite limits the app's writes it waits as long as Appwrite asks, and a
throttled sign-in waits out its cool-down of 5 to 30 minutes or longer, so the
line can be absent for longer. Each of those waits starts with a warning in the
log that says how long it is. With `log_level: debug` it also logs every request it makes
to Appwrite, as in `Appwrite PATCH databases/bmpro/collections/vehicle_power/documents/…: 200 in 84 ms`,
and every Realtime event it receives. When Appwrite limits a kind of request, its line
also says how many are left and, when Appwrite says, when the limit resets, as in
`…: 200 in 84 ms, rate limit 118 of 120 left, resets in 42 s`. No password, session or
document contents appear in any of them.

Also with `log_level: debug`, the app logs each time it reads, saves, replaces or
deletes the Appwrite session it keeps in `/data/appwrite_session`, and the file
beside it that records which account the session is for,
`/data/appwrite_session_account`: for example
`Found a saved Appwrite session in /data/appwrite_session.`,
`Saved the Appwrite session to /data/appwrite_session.` or
`Deleted the saved Appwrite session file /data/appwrite_session.`
These lines give only the file and what happened, never the session, your e-mail
address or your password. When the file is deleted because Appwrite refused the
session, the reason comes in an info line just before it that starts
`BMPro's new cloud refused the saved session`, such as
`BMPro's new cloud refused the saved session; it is forgotten.` As the app starts it also logs
`The Firebase ID token source for BMPro's token exchange is ready.`, which names no
key or account.

How the app talks to Appwrite, and why its quiet spells differ from BMPro's
own gateway, is described in
[Stoner Control's Appwrite protocol](https://github.com/AshleyGrant/stoner-control/blob/main/documentation/bmpro-appwrite-protocol.md).

## What gets exposed

### Lighting

| BMPro concept                    | HA entity                    |
| -------------------------------- | ---------------------------- |
| On/off lights                    | `light` (no brightness)      |
| Dimmable lights                  | `light` (with `brightness`)  |
| All-lights special command       | `switch` (`All Lights`)      |

*All Lights* reads On only while every light is on, whether they were turned on
from Home Assistant, a wall switch or the apps. With some lights on it reads Off,
and a tap turns the rest on; with all of them on, a tap turns them all off.

### Climate

| BMPro concept                    | HA entity                                              |
| -------------------------------- | ------------------------------------------------------ |
| Climate zones (no compressor)    | `climate` (off, fan_only, heat)                        |
| Climate zones (with compressor)  | `climate` (off, fan_only, cool, heat, auto)            |
| Zone temperature setpoint        | `climate` temperature control (50–90 °F)               |
| Zone current temperature         | `climate` current temperature sensor                   |
| Zone fan speed                   | `climate` fan mode (low, high)                         |
| Zone heat source (heat pump and furnace) | `select` (Furnace, Heat Pump, Both)          |

A zone with both a heat pump and a furnace gets a **Heat Source** select, named
after the zone (for example "Main Heat Source"), that chooses what Heat mode
runs. Home Assistant's climate entity has no heat-source setting, so it is a
separate entity. As in the BMPro app, a choice only takes effect while the zone
is in Heat mode; in any other mode the add-on logs and ignores it. A zone with
only one heat source gets no select.

High is the default fan speed. Zones report their fan speed as low or high. If a
zone ever reports no valid fan speed, it shows as `high`, and the add-on sends it
High automatically, in any mode. It sends once each time a zone starts reporting
no valid speed, retries after 30 seconds if the command fails, and logs each
correction in the add-on log.

### Motors

| BMPro concept                    | HA entity                    |
| -------------------------------- | ---------------------------- |
| Slides / awnings (motors)        | `cover` (open/close/stop)    |

### Water & sensors

| BMPro concept                    | HA entity                    |
| -------------------------------- | ---------------------------- |
| Water tanks                      | `sensor` (percentage, %)     |
| Voltage sources (battery banks)  | `sensor` (voltage, V)        |
| Temperature sensors              | `sensor` (temperature, °C)   |
| Water pump                       | `switch`                     |
| Line water heaters               | `switch`                     |

### Energy (dynamic discovery — entities appear on first notification)

| BMPro concept                    | HA entity                    |
| -------------------------------- | ---------------------------- |
| Generator running status         | `binary_sensor`              |
| Generator hours                  | `sensor` (hours, h)          |
| Generator state                  | `sensor`                     |
| Generator start output fault     | `binary_sensor` (problem)    |
| Generator stop output fault      | `binary_sensor` (problem)    |
| Inverter AC voltage              | `sensor` (voltage, V)        |
| Inverter AC current              | `sensor` (current, A)        |
| Inverter power                   | `sensor` (power, W)          |
| Shore power line 1 connected     | `binary_sensor` (plug)       |
| Shore power line 2 connected     | `binary_sensor` (plug)       |
| 50A shore power detected         | `binary_sensor` (plug)       |
| Shore line 1 current             | `sensor` (current, A)        |
| Shore line 2 current             | `sensor` (current, A)        |

Generator state is Running or Stopped, or Starting or Stopping while the
auto-gen smart start is starting or stopping the generator. The start and stop
output fault sensors exist only for a gas generator; they report a fault on the
line that drives the generator's start or stop input.

### System status

| BMPro concept                    | HA entity                    |
| -------------------------------- | ---------------------------- |
| System overvoltage               | `binary_sensor` (problem)    |
| Motor controls disabled          | `binary_sensor` (problem)    |
| Slideout lockout                 | `binary_sensor` (on/off)     |

*Slideout Lockout* is on while the node locks out the slide-outs, which on a
trailer is while it's hitched for towing. It has no device class, so Home
Assistant shows it as On or Off.

### Vehicle configuration

| Concept                          | HA entity                    |
| -------------------------------- | ---------------------------- |
| Vehicle config availability      | `sensor` (available/unavailable) |
| Refresh vehicle config           | `button`                     |
| Raw config JSON                  | Retained MQTT topic `{base}/rvmconfig` |

### Diagnostics & control

| Concept                          | HA entity                    |
| -------------------------------- | ---------------------------- |
| BLE connection status            | `binary_sensor` (connectivity) |
| Controller firmware              | `sensor` (diagnostic)        |
| Companion firmware               | `sensor` (diagnostic)        |
| Panel (RVMC) version             | `sensor` (diagnostic)        |
| BLE protocol version             | `sensor` (diagnostic)        |
| Last Firebase publish attempt    | `sensor` (timestamp)         |
| Last successful Firebase publish | `sensor` (timestamp)         |
| Force BLE reconnect              | `button`                     |
| Force status refresh             | `button`                     |
| Reset node                       | `button` (configuration)     |

The four version sensors split the control node's software revision, which
the RV device in Home Assistant shows whole as its firmware, such as
`1.1.0E3.0C2.1P4.5.0`: the node's controller (`1.1.0`), its companion chip
(`3.0`), the wall panel, or RVMC (`2.1`), and the node's Bluetooth protocol
(`4.5.0`). A version the node doesn't report, such as the Bluetooth protocol
on older firmware, shows as unknown. They update when the add-on next
connects to the RV, for example after a firmware update. The RV device also
shows the node's serial number and hardware version.

With `cloud_backend: none` the two Firebase publish sensors are removed when
the RV next connects, and they come back when you choose a cloud again.

**Reset Node** restarts the RV's control node over Bluetooth, as BMPRO
Connect's Reset Node does. The node turns every light and switched output off
as it restarts and drops the Bluetooth link for a moment; the app reconnects
and puts your RV back as it was (see [Connection recovery](#connection-recovery)),
unless `node_reset_recovery` is `false`. If the node refuses the reset or
doesn't answer, the app logs a warning. It's a configuration entity, so Home
Assistant leaves it off the dashboards it makes for you and doesn't expose it
to Assist unless you choose to.

Everything is auto-discovered: as soon as the app connects and downloads
the vehicle's `app.json`, HA will populate the entities.

### Hardware your RV wasn't built with

A model's `app.json` lists everything that model can have, options included,
such as a second awning, a third air conditioner, a heat pump or a generator.
The control node also records which options your RV was built with, and the app
reads them each time it connects, before it tells Home Assistant about any
entity. Anything your RV wasn't built with gets no entity, as in BMPRO's own
apps and in BMPRO Connect, and *All Lights* follows only the lights your RV has.
A zone whose heat pump isn't fitted offers no heat-source choice.

If an earlier version of the app created an entity for something your RV wasn't
built with, Home Assistant deletes it the next time the app connects. Every
other entity keeps its entity ID and history.

Until the app has read the options once, it shows everything `app.json` lists,
except a climate zone that `app.json` gives no heat pump, furnace or air
conditioner: like BMPRO's apps, it shows such a zone only once the options give
it one of them. It keeps the options it last read in its `/data` folder, so a
connection whose read fails, even after a restart, still shows your RV as built,
in Home Assistant and in BMPRO Connect alike.

While connected, the app re-reads every status from the node every 10
seconds, as well as reporting changes the node sends. A missed update
corrects itself within 10 seconds, in Home Assistant and in the cloud.
*Force status refresh* asks for the same read at once; within a few seconds of the last one, it resends what that read found instead of reading again.

### Availability

Home Assistant shows an entity as unavailable, rather than its last value,
when the app can't reach what it reports on:

- **The vehicle's entities** (every table above except *Vehicle
  configuration* and *Diagnostics & control*, plus **Reset Node**) are unavailable while the app is stopped or has lost
  the MQTT broker, and while the Bluetooth link to the RV is down or
  reconnecting. After a reconnect they come back once the app has read the
  node again and can send it commands, a few seconds after *BLE Connected*
  turns on.
- **The vehicle configuration and diagnostics entities**, other than
  **Reset Node**, are unavailable only
  while the app is stopped or has lost the broker. They work without the
  Bluetooth link, so *BLE Connected* shows off and **Force BLE Reconnect**
  can still be pressed while the RV is out of reach.

The app publishes `online` or `offline`, retained, to two topics:
`<base topic>/availability` for itself (the broker publishes `offline` there
if the app dies without disconnecting), and `<base topic>/ble/availability`
for the vehicle, which is `online` once the Bluetooth link is up and the app
is ready to send commands over it.

## Connection recovery

The bridge keeps itself connected without an add-on restart:

- **Starting without the vehicle.** If the node is out of range or powered
  off when the add-on starts, the add-on keeps trying to connect, and creates
  no Home Assistant entities until it has connected and read the node's serial
  number. Earlier versions created a placeholder device named "Disconnected"
  instead, which duplicated every entity once the real device appeared. The
  add-on deletes that placeholder device and its entities the first time it
  connects. Earlier versions could also create a second device named after
  the vehicle when they failed to read its serial number. That one worked, and
  automations may use its entities, so the add-on leaves it alone. If you have
  two devices named after the vehicle and want only one, delete the one you
  don't use from its device page in Home Assistant.
- **Vehicle link.** When the Bluetooth link drops, or you press **Force BLE
  Reconnect**, the add-on reconnects to the node, and the existing HA entities
  start updating again once it is back. Until then the vehicle's entities are
  unavailable, and the *BLE Connected* sensor shows the gap.
- **The node resets.** A node that resets drops the Bluetooth link and comes back
  with every light and switched output off and every climate zone off with its
  fan on Low. When the add-on reconnects and finds the node like that, less
  than 30 minutes after it last heard from it, it puts back the lights and
  the dim levels of the dimmable ones, the climate zones (mode, fan,
  setpoint, and the heat source in Heat; a zone that was off gets only its
  fan speed, so it stays off), the water pump, the line water
  heaters and the generator's auto-start as they were before the drop, and logs one warning with how many
  it put back. It decides within about 45 seconds of the reconnect, usually
  within seconds, reading the status up to three times and waiting up to 15
  seconds for each; if it still can't read all of it, or you send
  a command from Home Assistant or the Cloud before then, it puts nothing back.
  A command you send while it puts things back stops it there, so your command
  stands. Only the RV's Cloud gateway does this, so the add-on does it only while one
  of its Cloud gateways runs: `cloud_backend` turns it on, and the Cloud
  hasn't refused `cloud_email` and `cloud_password`. It never moves a slide-out,
  awning or jacks, and never starts or stops the generator. It doesn't after
  **Force BLE Reconnect** or a restart of the add-on, which forget what it saw.
  Home Assistant may show everything off for a few seconds before the restore.
  A reset you ask for, with **Reset Node** or from BMPRO Connect or the phone
  app, is put back the same way. To turn all of this off, set
  `node_reset_recovery` to `false`: the add-on then only logs that the node
  reset.
- **MQTT broker.** The add-on connects to the broker before the vehicle, so
  once Home Assistant has the add-on's entities (after its first connection
  to the RV), *BLE Connected* shows off while it waits for the RV. If it can't find a broker yet (for example while the Mosquitto app is
  still starting), it logs why and keeps looking instead of stopping. If the
  broker goes away (for example while the Mosquitto add-on updates), the bridge
  retries every few seconds, backing off to once a minute. When the broker returns, the bridge restores its subscriptions,
  finishes any entity discovery that was cut off, and re-reads the vehicle's
  state so Home Assistant catches up on anything that changed in the meantime.
- **Shutdown.** When the add-on stops it publishes `offline` to
  `<base topic>/availability`, so all of its entities show as unavailable.
- **A failure it can't recover from.** If part of the add-on fails in a way
  it can't recover from, it logs why and stops with exit code 1, so Home
  Assistant shows it as failed rather than stopped. If the app's **Watchdog**
  switch is on, Home Assistant then starts it again.

## The app's image

Home Assistant downloads the app as a prebuilt image from the GitHub Container
Registry, `ghcr.io/ashleygrant/stoner-control/ha-stoner-control-amd64` or
`ha-stoner-control-aarch64`, tagged with the app version. The images are
public, so no registry login is needed.

To build the image yourself, use a clone of the whole repository. The
Dockerfile copies the .NET projects from `src/`, so its build context must be
the repository root, and it needs BuildKit, which is Docker's default builder:

```sh
docker build -f home-assistant-addon/stoner-control/Dockerfile -t stoner-control-bridge .
```

Home Assistant can't build this app on the device itself. Its local build uses
the app's own folder as the build context, which doesn't contain the source.
