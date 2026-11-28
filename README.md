# MMM-PresenceScreenControl

## Motivation and Project Origin

Let's be honest: everyone wants their MagicMirror to be smart and responsive –
but who wants to waste energy or keep fiddling with unreliable presence sensors?
That’s where the journey of this module began.

Previously, you had two choices:
- **MMM-Pir** (by bugsounet/Coernel82):
  Fancy, feature-rich, but a bit “heavy” and no longer maintained.
- **MMM-MQTTScreenOnOff** (by olexs):
  Simple, reliable, but missing those “extra” features and visual feedback.

Why not get the best of both worlds? That’s what MMM-PresenceScreenControl aims to do!

---

## Acknowledgments

**Big thanks** to the original creators/maintainers/keepers:
- [bugsounet](https://github.com/bugsounet) and [Coernel82](https://github.com/Coernel82) for MMM-Pir
- [olexs](https://github.com/olexs) for MMM-MQTTScreenOnOff

Without their work, this project wouldn’t exist.
If you like what you see here, consider checking out their original modules too!

---

## Why combine both modules? What was missing?

Each module had its strengths:
- MMM-Pir: cool timer bar, auto-dimming, advanced time windows, but pretty complex and tough to maintain.
- MMM-MQTTScreenOnOff: clean, robust, MQTT-friendly, but no visual feedback or “smart” features.

**By combining them, you get:**
- Support for both PIR sensors (for fast, local detection) and MQTT (for remote or radar sensors).
- A slick timer bar, auto-dimming, and flexible “ignore” or “always on” schedules.
- Simple configuration, easy installation, and a codebase that won’t break your brain.

---

## What was simplified and why?

We trimmed the fat:
- **No built-in camera or relay driver** (unlike MMM-Pir). A hardware relay can still be switched through your own `onCommand`/`offCommand` — see the examples below.
- **No obfuscated code or install-time magic** – everything is here, readable, and ready to tweak.
- **Screen ON/OFF is now just a command:**
  You decide how your screen turns on or off – works for X11, Wayland, Pi, or any system.
- **Cron windows are clear and reliable:**
  Want the mirror always on for breakfast? You got it.
  Want to ignore sensor triggers at night? No problem.
- **Touch/click control:**
  Click anywhere on the screen to turn on the display (if off) and reset the presence timer.

---

## Features

- **Presence detection via PIR sensor (GPIO), MQTT events, or both**
- **Auto-dimming and configurable timers for natural, intuitive behavior**
- **Flexible “ignore” and “always on” scheduling with cron-style time windows**
- **Visual timer bar lets you (and your users) see what’s happening**
- **Customizable screen ON/OFF commands – works on almost any system**
- **Touch/click control for screen on and timer reset**
- **No more bloat – just the essentials for a happy, smart MagicMirror**

---

## Screenshots

![Presence Bar triggered by sensor](images/PresenceBarSensorTriggered.png)
![Presence Bar for "always on"](images/PresenceBarAlwaysOn.png)

---


## Key Differences, Advantages, and Limitations

### **Advantages**
- All the important features from both modules – and none of the old headaches.
- Works with fast PIRs and “slow” (radar, mmwave, etc.) sensors via MQTT.
- Clean, maintainable code. No more guessing or reverse engineering.
- Easy to update, easy to debug.

### **Limitations**
- Only “bar” (progress bar) visualization is available – sorry, no circle or semicircle.
- No built-in driver for cameras or relays — but a relay can be driven via `onCommand`/`offCommand` (see the command examples).
- You provide your own screen ON/OFF commands for your system (see below for many examples!).
- If you enable both PIR and MQTT, presence is triggered by either (logical “OR”).

---

## Installation

Navigate to your MagicMirror's modules directory and clone the repository:


```bash

cd ~/MagicMirror/modules

git clone https://github.com/rkorell/MMM-PresenceScreenControl.git

```

Install the required dependencies by navigating into the module's directory and running:


```bash

cd MMM-PresenceScreenControl

npm install

```

### Updating

```bash
cd ~/MagicMirror/modules/MMM-PresenceScreenControl
rm -rf node_modules package-lock.json
git pull
npm install
```

**Important:**
MMM-PresenceScreenControl no longer requires `electron-rebuild`.
PIR GPIO events are read via the `gpiod` CLI tool `gpiomon` (no native Node.js GPIO module).

If `gpiomon` is missing, install it with:

```bash
sudo apt install gpiod
```

If `gpiomon` is unavailable on your system, the module falls back automatically to Python/gpiozero (`MotionSensor.py`).

The GPIO line is monitored with an internal **pull-down** bias, so active-high PIR sensors whose output is high-impedance at rest (e.g. Panasonic PaPIR) read a defined LOW when there is no motion. This means no external pull-down resistor is required. (Applies to the `gpiomon` path on libgpiod 2.x.)

---

## Configuration

Plug MMM-PresenceScreenControl into your MagicMirror `config.js` like any other module.
All configuration is done via module parameters.


```js
{
  module: "MMM-PresenceScreenControl",
  position: "bottom_bar",
  config: {
    mode: "PIR_MQTT",
    pirGPIO: 4,
    mqttServer: "mqtt://localhost:1883",
    mqttTopic: "sensor/presence",
    mqttPayloadOccupancyField: "presence",
    mqttUser: "",
    mqttPassword: "",
    onCommand: "DISPLAY=:0 xrandr --output HDMI-1 --mode 1920x1200 --rotate left",
    offCommand: "DISPLAY=:0 xrandr --output HDMI-1 --off",
    counterTimeout: 120,
    startupGracePeriod: 0,
    autoDimmer: true,
    autoDimmerTimeout: 60,
    autoDimmerOpacity: 0.2,
    cronIgnoreWindows: [
      { from: "23:00", to: "05:00", days: [1,2,3,4,5] },
      { from: "01:00", to: "05:00", days: [0,6] }
    ],
    cronAlwaysOnWindows: [
      { from: "07:00", to: "08:30", days: [1,2,3,4,5] },
      { from: "07:00", to: "09:00", days: [0,6] }
    ],
    style: 2,
    colorFrom: "red",
    colorTo: "lime",
    colorCronActivation: "cornflowerblue",
    showPresenceStatus: true,
    debug: "off",
    logFileName: "",
    resetCountdownWidth: false,
    homeAssistant: {
      enabled: false,
      discovery: true,
      discoveryPrefix: "homeassistant",
      objectId: "magicmirror_screen",
      name: "MagicMirror Screen",
      exposePresence: "off"
    }
  }
},

```

---

### **Parameter overview – what do all these settings do?**

Here’s a breakdown of all the available options, with tips and friendly advice.

- **mode**
  `"PIR"`, `"MQTT"`, or `"PIR_MQTT"` (the default).
  - *“PIR”*: Only use the local PIR sensor.
  - *“MQTT”*: Only use remote/MQTT presence.
  - *“PIR_MQTT”*: Use both – whichever sensor triggers, presence is active.

- **pirGPIO**
  BCM pin number for your PIR sensor (if used).
  Example: `4` is typical for Pi users.

- **mqttServer**
  URL for your MQTT broker, e.g. `mqtt://localhost:1883`

- **mqttTopic**
  MQTT topic to listen for presence messages.

- **mqttPayloadOccupancyField**
  Which field in the MQTT JSON payload contains the occupancy value.
  Default: `"presence"`. The module expects the payload to be a JSON object
  and reads the named field.

  **Accepted truthy values** (case-insensitive after trim):
  - Boolean `true`
  - Number ≠ 0
  - Strings `"true"`, `"1"`, `"on"`, `"yes"`

  Everything else (including `null`, other strings, missing field) is
  treated as no presence.

  *Ignored when `mqttPayloadOn` is set (see below).*

- **mqttPayloadOn**
  Alternative to `mqttPayloadOccupancyField`. When set (non-empty), the
  module switches to **bare-string mode**: the raw MQTT message is compared
  exactly to this string (case-sensitive). Match → presence detected.
  Anything else → no presence.

  Useful for HomeAssistant default MQTT binary sensors, which publish bare
  values like `"ON"` / `"OFF"` directly without wrapping them in a JSON
  object.

  Default: empty (= field mode active).

- **mqttUser**
  Username for MQTT broker authentication. Leave empty (`""`) for brokers without authentication.

- **mqttPassword**
  Password for MQTT broker authentication. Leave empty (`""`) for brokers without authentication.

- **onCommand / offCommand**
  The command to turn your screen ON or OFF.
  *This is where the magic happens!*
  You can use just about anything that works on your system.
  Here are some great examples:

```text

      # For Raspberry Pi (vcgencmd, HDMI on/off) (NOT suitable for bookworm or later):
      onCommand: "vcgencmd display_power 1"
      offCommand: "vcgencmd display_power 0"

      # For Raspberry Pi, HDMI-CEC (for TVs with CEC support):
      onCommand: "echo 'on 0' | cec-client -s -d 1"
      offCommand: "echo 'standby 0' | cec-client -s -d 1"

      # For X11 (PC/Notebook/most Linux):
      onCommand: "xset dpms force on"
      offCommand: "xset dpms force off"

      # For Xrandr on pi (X11 with named output):
      onCommand: "xrandr --output HDMI-1 --auto"
      offCommand: "xrandr --output HDMI-1 --off"
      often you have to mention the correct DISPLAY for proper function, e.g.:
      offCommand: "DISPLAY=:0.0 xrandr --output HDMI-1 --off"
      and sometimes the "--auto" part in the onCommand references to wrong configuration. In this case you can specify the desired config within the command e.g.:
      onCommand: "DISPLAY=:0.0 xrandr --output HDMI-1 --primary --mode 2560x1440 --rate 59.951 --pos 0x0 --rotate left"

      # For systems with systemd-backlight (rare):
      onCommand: "sudo systemctl start backlight@backlight:acpi_video0"
      offCommand: "sudo systemctl stop backlight@backlight:acpi_video0"

      # For some HDMI-hat drivers (Pi hats):
      onCommand: "sudo sh -c 'echo 0 > /sys/class/backlight/rpi_backlight/bl_power'"
      offCommand: "sudo sh -c 'echo 1 > /sys/class/backlight/rpi_backlight/bl_power'"

      # For Wayland with wlr-randr (Bookworm and later):
      # Important: Use WAYLAND_DISPLAY (not DISPLAY) — wlr-randr is a Wayland tool.
      # Find your socket name: ls /run/user/1000/wayland-*
      onCommand: "WAYLAND_DISPLAY=wayland-0 wlr-randr --output HDMI-A-1 --on"
      offCommand: "WAYLAND_DISPLAY=wayland-0 wlr-randr --output HDMI-A-1 --off"
      # You can add --mode and --transform to the onCommand if needed, e.g.:
      # onCommand: "WAYLAND_DISPLAY=wayland-0 wlr-randr --output HDMI-A-1 --on --mode 1920x1080 --transform 270"

      # For Wayland with wlopm (recommended for Trixie and later):
      # wlopm uses DPMS-level power management — more robust than wlr-randr --off.
      # Install: sudo apt install wlopm
      onCommand: "wlopm --on HDMI-A-1"
      offCommand: "wlopm --off HDMI-A-1"

      # For monitors that show a "no signal" splash when the video output is cut
      # (which "breaks immersion"): use ddcutil to send the DDC/CI power command
      # — equivalent to pressing the monitor's hardware power button.
      # --skip-ddc-checks is needed because some monitors stop responding to DDC
      # queries when powered off, but still process incoming power-on commands.
      # Install: sudo apt install ddcutil
      onCommand: "ddcutil setvcp D6 1 --skip-ddc-checks"
      offCommand: "ddcutil setvcp D6 5 --skip-ddc-checks"

      # For a physical relay on a GPIO pin (cuts the monitor's backlight power).
      # Useful when migrating from modules like MMM-Pir that switched a relay
      # instead of using software commands. No external shell/Python script needed.
      # The two commands drive the pin high/low; onCommand holds it until offCommand
      # flips it back. Swap the values if your relay board is Active High/Low.
      #
      # Recommended on Raspberry Pi OS (Bookworm/Trixie): pinctrl.
      # It writes the pad state directly, so the level persists after the command
      # exits, and you don't need to know the gpiochip index.
      onCommand: "sudo pinctrl 20 op dh"   # drive HIGH
      offCommand: "sudo pinctrl 20 op dl"  # drive LOW
      #
      # Note on gpioset (libgpiod): a one-shot gpioset releases the line the moment
      # the process exits, so as a fire-and-forget command it only pulses the pin
      # rather than holding the state. Use pinctrl above, or run gpioset daemonized (-z).
      # Thanks to @papinist for this recipe (issue #9).

```

- **counterTimeout**
  How long (in seconds) the display stays ON after the last presence event (from either sensor).

- **startupGracePeriod**
  How long (in seconds) the screen stays on after module startup, regardless of sensor state.

  **What it is for:** checking that the mirror actually came back after a restart — typically
  after a config change, from a remote session, with **nobody standing in front of the mirror**.
  The grace stands in for presence *while there is none*: it holds the screen on precisely
  because no sensor is holding it on.

  **When you do not need it:** if somebody is in front of the mirror while it starts, the sensor
  reports presence by itself and the regular `counterTimeout` takes over — the grace contributes
  nothing and only masks the sensor for its duration. For that situation leave it at `0`.
  A small value (1–2 s) can still help with short-hold sensors, to bridge the gap between two
  motion pulses while the module is coming up.

    - `0` (default) – screen turns off after ~1 second if nobody is detected
    - `30` – screen stays on and fully visible for 30 seconds after startup, then turns off
      unless a sensor reports presence in the meantime
  Implemented as a synthetic always-on window: during the grace the screen is forced ON, no
  dimming occurs, and the presence bar shows the grace countdown in `colorCronActivation`
  (same visual as `cronAlwaysOnWindows`). May exceed `counterTimeout`. **If no presence was
  detected during the grace, the screen turns off at the end of the grace** (the grace replaces
  the regular `counterTimeout` for the startup phase). If a PIR / MQTT sensor reports presence
  at any time during the grace, the regular `counterTimeout` countdown starts at grace end.
  This also covers short-hold sensors (e.g. Panasonic PaPIR, ~2 s output hold) whose output has
  already dropped back to LOW by the time the grace ends.

- **autoDimmer**
  Set to `true` to dim the screen after `autoDimmerTimeout` seconds
  (instead of turning it off right away).

- **autoDimmerTimeout**
  How long (in seconds) before the auto-dimmer kicks in.
  Must be less than `counterTimeout` — if set too high, it is automatically clamped.

- **autoDimmerOpacity**
  Target opacity during auto-dim. Range `0.0` (fully transparent) to `1.0` (no dim).
  Default `0.2`. Out-of-range values are clamped and logged.

- **cronIgnoreWindows**
  An object-array of time-windows: {from: "HH:MM", to: "HH:MM", days: [weekday_numbers]}
  "from": start time (24h format)
  "to": end time (24h format)
  "days": which weekdays to apply (0=Sunday, 1=Monday, ..., 6=Saturday)
  During these times, all presence sensors are ignored and the screen will not turn on.
  Great for nighttime or “do not disturb” periods.

- **cronAlwaysOnWindows**
  An object-array of time-windows: {from: "HH:MM", to: "HH:MM", days: [weekday_numbers]}
  "from": start time (24h format)
  "to": end time (24h format)
  "days": which weekdays to apply (0=Sunday, 1=Monday, ..., 6=Saturday)
  During these times, the screen is forced ON, no matter what the sensors say.
  Perfect for breakfast, parties, or any time you want the mirror always awake.

- **colorFrom / colorTo / colorCronActivation**
  Customize the progress bar colors:
    - `colorTo`: Bar color when the timer is **full** (presence just detected → usually green/lime)
    - `colorFrom`: Bar color when the timer is **empty** (about to turn off → usually red)
    - `colorCronActivation`: Bar color during always-on window (typically blue)
  With the defaults (`colorFrom: "red"`, `colorTo: "lime"`), the bar starts green and gradually
  turns red as time runs out — like a traffic light.

- **showPresenceStatus**
  Set to `true` to show a “Presence: YES/NO” indicator above the bar.

- **debug**
  Log threshold of this module. Each level shows its own messages **and all more severe ones**:

  | Value | Shows | Use it for |
  |---|---|---|
  | `"off"` (default) | nothing at all | normal operation |
  | `"error"` | errors | unattended mirrors: only lines that mean something is broken |
  | `"warn"` | errors, warnings | additionally degraded or suspicious states |
  | `"info"` | errors, warnings, info | what the module does: screen on/off with reason, startup line, hourly status |
  | `"debug"` | everything | internals: every sensor edge, every MQTT message, every presence evaluation |

  What each level means:
    - **error** – a core function failed: presence is no longer detected or the screen can no
      longer be switched (e.g. gpiomon ended, the PIR pin goes HIGH without motion events,
      the screen command failed, MQTT presence lost).
    - **warn** – degraded or suspicious, but still working (e.g. sensor process restarted,
      a cron window was ignored as invalid, under-voltage, a chattering sensor).
    - **info** – normal operation.
    - **debug** – internals.

  The setting is independent of MagicMirror's global `logLevel`: you can switch MagicMirror's own
  output off and still get this module's lines. Lines go to the console (`pm2 logs`) with
  MagicMirror's timestamp and the module name, prefixed with an area tag:
  `[PIR] [GPIOMON] [WATCH] [MQTT] [HA] [SCREEN] [PRESENCE] [CRON] [INPUT] [CONFIG] [STATUS]`.
  Repeating faults are reported when they start and when they end; repeatable single errors
  (e.g. malformed MQTT payloads) at most once per hour, with the number of suppressed repeats.
  The MQTT password is always masked.

  The old values still work: `"simple"` is treated as `"info"`, `"complex"` as `"debug"` (with a
  warning). Unknown values are treated as `"off"`.

  **Diagnosis on a Raspberry Pi:** from `"error"` upwards the module cross-checks the PIR pin
  once per second with `pinctrl get` (read-only) against the events it receives. It reports an
  error if the pin goes HIGH three times within 5 minutes without a motion event, if the pin is LOW
  while presence is still reported, or if the pin's function/bias changes. It also reports
  under-voltage/throttling (`vcgencmd get_throttled`). Without `pinctrl` these checks are skipped
  (one warning). The check samples once per second, so HIGH pulses shorter than about one second
  can be missed by it.

- **logFileName**
  Controls where the log lines go (only when `debug` is not `"off"`):
    - `""` (empty string, default) – console, visible in `pm2 logs`
    - `"myfile.log"` – writes to that file in the module directory instead, with timestamp and level

- **resetCountdownWidth**
  If `true`, the always-on bar jumps to 100% width at the start of the final countdown.
  If `false`, the bar continues smoothly from wherever it is – no sudden jumps.

- **style**
  Visualization style for the presence timer bar.
    - `2` (default) – progress bar
    - `0` – no graphics (screen control only, no bar)

- **treatExternalWakeupAsPresence**
  Default `false`. When `true`, the module listens on a local Unix socket and treats an
  incoming ping as a presence event. Useful when a system service powers the display on
  behind the module's back. See "External Wakeup Hook" below for details.

- **ecoMode**
  Set to `true` to additionally hide all other modules (DOM-level) while the screen is off,
  and show them again when the screen turns on. Default: `false` (opt-in).

  **Why:** Even with the display physically off, Electron keeps rendering hidden DOM
  (e.g. Newsfeed cross-fades every 20s, animated weather icons). On low-end hosts (Pi 3,
  X11) those repaints cause measurable CPU spikes. `ecoMode` adds the standard MagicMirror
  `.hidden` class to every other module via `module.hide()` — the browser then skips
  layout, paint and composite for those subtrees.

  **What it does NOT do:** It does not stop background work in other modules. Internal
  `setInterval`/`setTimeout` and network connections (MQTT, WebSockets, polling) keep
  running, so live data is up to date the moment the screen comes back on. Only render
  load is reduced.

  Module-initiated hides from other components (e.g. MMM-Remote-Control) are respected:
  `ecoMode` uses its own private lockString and never overrides foreign hides.

- **ecoModeIgnore**
  Array of module names that should remain visible while the screen is off, even with
  `ecoMode: true`. Useful for modules that should be visible the moment the screen
  wakes up by some external event (e.g. an incoming call lighting up the mirror).

  Example:
  ```
  ecoMode: true,
  ecoModeIgnore: ["MMM-FRITZ-Box-Callmonitor-py3", "clock"]
  ```

  Note: match against `module.name` (the npm/folder name), not the position alias.

- **homeAssistant**
  Optional block that exposes the mirror screen as a native **Home Assistant MQTT switch**
  via MQTT Discovery — no extra module, no shell scripts. Backend-only; it reuses the same
  `mqttServer` / `mqttUser` / `mqttPassword` you already configured above, and works in
  every `mode` (including pure `PIR`) via its own dedicated MQTT connection. Disabled by
  default (`enabled: false`), so existing setups are unaffected.

  | Sub-option | Default | Meaning |
  |------------|---------|---------|
  | `enabled` | `false` | Master switch for the whole HA integration |
  | `discovery` | `true` | Publish the HA discovery config so the switch entity is auto-created |
  | `discoveryPrefix` | `"homeassistant"` | Must match your Home Assistant `mqtt` discovery prefix |
  | `objectId` | `"magicmirror_screen"` | Technical id used for the topic paths and the entity `unique_id`. Make it unique per mirror if several share one broker. |
  | `name` | `"MagicMirror Screen"` | Device name shown in Home Assistant (the switch and any sensors are grouped under it) |
  | `exposePresence` | `"off"` | Also expose presence to HA as a `binary_sensor`: `"off"`, `"occupancy"` (the module's combined presence), `"motion"` (the raw PIR — needs a PIR mode), or `"both"` |

  See the dedicated **Home Assistant integration** section below for topics and behaviour.



---

## Usage Examples

```js
// Minimal config for PIR only:
{
  module: "MMM-PresenceScreenControl",
  position: "bottom_bar",
  config: {
    mode: "PIR",
    pirGPIO: 4,
    onCommand: "wlopm --on HDMI-A-1",
    offCommand: "wlopm --off HDMI-A-1"
  }
}

// Minimal config for MQTT only (JSON object payload like {"presence": true}):
{
  module: "MMM-PresenceScreenControl",
  position: "bottom_bar",
  config: {
    mode: "MQTT",
    mqttServer: "mqtt://localhost:1883",
    mqttTopic: "sensor/presence",
    mqttPayloadOccupancyField: "presence",
    onCommand: "xset dpms force on",
    offCommand: "xset dpms force off"
  }
}

// HomeAssistant default MQTT binary_sensor (bare "ON" / "OFF"):
{
  module: "MMM-PresenceScreenControl",
  position: "bottom_bar",
  config: {
    mode: "MQTT",
    mqttServer: "mqtt://homeassistant.local:1883",
    mqttTopic: "binary_sensor/presence/state",
    mqttPayloadOn: "ON",
    onCommand: "wlopm --on HDMI-A-1",
    offCommand: "wlopm --off HDMI-A-1"
  }
}

// MQTT with broker authentication:
{
  module: "MMM-PresenceScreenControl",
  position: "bottom_bar",
  config: {
    mode: "MQTT",
    mqttServer: "mqtt://your-broker:1883",
    mqttTopic: "sensor/presence",
    mqttPayloadOccupancyField: "presence",
    mqttUser: "myuser",
    mqttPassword: "mypassword",
    onCommand: "xset dpms force on",
    offCommand: "xset dpms force off"
  }
}

// Config with ignore and always-on windows:
{
  module: "MMM-PresenceScreenControl",
  position: "bottom_bar",
  config: {
    mode: "PIR_MQTT",
    pirGPIO: 4,
    mqttServer: "mqtt://localhost:1883",
    mqttTopic: "sensor/presence",
    cronIgnoreWindows: [
      { from: "23:00", to: "05:00", days: [1,2,3,4,5] },
      { from: "01:00", to: "05:00", days: [0,6] }
    ],
    cronAlwaysOnWindows: [
      { from: "07:00", to: "08:30", days: [1,2,3,4,5] },
      { from: "07:00", to: "09:00", days: [0,6] }
    ],
    onCommand: "xrandr --output HDMI-1 --auto",
    offCommand: "xrandr --output HDMI-1 --off"
  }
}
```

---

## Touch Control

MMM-PresenceScreenControl includes built-in touch/click support that works both locally and via VNC remote access.

Touch handling is **always active** — no configuration needed. A click or touch anywhere on the screen:
- **Turns on the display** if it is currently off (executes `onCommand`)
- **Resets the presence timer** to `counterTimeout`

On Wayland with wayvnc, connecting via VNC already turns on the screen automatically (see below),
so the click effectively only resets the timer. On X11, however, VNC does not control screen power,
so the click-to-wake feature is essential for remote access.

---

## Wayland/labwc Compatibility

### VNC and Screen Power Management

On **Wayland with labwc** compositor and **wayvnc**, screen power management works natively through the `wlr-output-power-management` protocol:

- When a VNC client connects, wayvnc acquires a power-on hold (`output_acquire_power_on`), ensuring the screen stays on
- When the last VNC client disconnects, wayvnc releases the hold (`output_release_power_on`), and the screen returns to its previous state

This means: if the screen was off (PIR timeout) and you connect via VNC, the screen turns on automatically. When you close VNC, the screen goes back to off. No manual VNC disconnect commands are needed.

**Known issue:** On some occasions, disconnecting from VNC does not reliably trigger the screen-off
transition. The screen may stay on until the next PIR timeout cycle turns it off. This issue is
intermittent and not yet reproducible. If you experience this, simply wait for the normal presence
timeout to turn off the screen.

### External Wakeup Hook (optional)

In some setups, a system service may force the display on at boot — for example, a Wayland
compositor mode toggle to work around a firmware bug. When this happens behind the module's back,
the screen is on but the module's internal state still says "off, no presence" — the timer bar
stays red and does not count down until the next real presence event.

To resync state in such cases, the module can listen on a local Unix socket and treat any
incoming ping as a presence event (same effect as a touch/click).

**Enable in your config:**

```js
treatExternalWakeupAsPresence: true
```

**Trigger from your script (e.g. a systemd `ExecStart`) by calling the bundled helper:**

```bash
~/MagicMirror/modules/MMM-PresenceScreenControl/wakeup.sh
```

The helper finds the socket itself; you do not configure path names. The socket lives in
`$XDG_RUNTIME_DIR` (typically `/run/user/<uid>/`), with a fallback to `/tmp`. The default value
of `treatExternalWakeupAsPresence` is `false`, so existing installations are not affected.

### Cross-Platform Design

This module supports both X11 and Wayland through configurable commands:
- `onCommand` / `offCommand`: Adapt to your display server

Simply change these config parameters — no code changes needed.

---

## Notification API

MMM-PresenceScreenControl integrates with other MagicMirror² modules via standard
notifications, so you can wire it into broader automations (room sensors, voice
assistants, smart-home bridges, …) without writing custom IPC.

### Outgoing — emitted by this module

| Notification | Payload | Fired when |
|--------------|---------|------------|
| `MMM_PSC-USER_PRESENCE` | `true` / `false` | The combined presence state changes (any sensor or touch) |
| `MMM_PSC-SCREEN_POWERSTATUS` | `true` / `false` | The physical screen turns on or off |

Both notifications are emitted exactly on state transitions — no spam on every poll.

### Incoming — consumed by this module

| Notification | Effect |
|--------------|--------|
| `MMM_PSC-WAKEUP` | Same as a touch: turns the screen on and resets the presence timer |
| `MMM_PSC-END` | Forces the screen off immediately (counter and dim state are cleared) |
| `MMM_PSC-LOCK` | Freezes presence handling — sensor events are tracked internally but no longer change screen state |
| `MMM_PSC-UNLOCK` | Resumes normal presence handling and re-evaluates the current sensor state |

Example: another module can wake the mirror when a doorbell event arrives:

```js
this.sendNotification("MMM_PSC-WAKEUP");
```

`LOCK` / `UNLOCK` are useful when an external system temporarily owns the display
(e.g. a video stream during a call). `END` is the clean way to force-off the screen
from outside without touching `offCommand` directly — the module's internal state
stays consistent.

---

## Home Assistant integration

The optional `homeAssistant` config block turns the mirror screen into a native
**Home Assistant MQTT switch** via MQTT Discovery — Home Assistant auto-creates the switch
entity, with no extra module and no shell scripts required. It is backend-only and reuses
the module's existing `mqttServer` / `mqttUser` / `mqttPassword`. It runs in every `mode`
(including pure `PIR`), because it uses its own dedicated MQTT connection.

> This integration was kindly suggested and collaboratively shaped by
> [@papinist](https://github.com/papinist) in
> [issue #10](https://github.com/rkorell/MMM-PresenceScreenControl/issues/10) — many thanks
> for the friendly, well-argued suggestion and the design discussion.

Enable it like this:

```js
homeAssistant: {
  enabled: true,
  discovery: true,
  discoveryPrefix: "homeassistant",
  objectId: "magicmirror_screen",
  name: "MagicMirror Screen",
  exposePresence: "off"   // "off" | "occupancy" | "motion" | "both"
}
```

Everything is grouped under a single Home Assistant **device** (named after `name`). The
switch is that device's main entity, so its entity id is simply `switch.<objectId>` (e.g.
`switch.magicmirror_screen`). Any presence sensors you enable (see below) appear as
additional entities on the same device.

### Topics

Derived from `objectId`, in a namespace kept separate from your presence sensor topic:

| Purpose | Topic | Direction |
|---------|-------|-----------|
| Discovery config (retained) | `<discoveryPrefix>/switch/<objectId>/config` | module → HA |
| Command | `magicmirror/<objectId>/set` | HA → module (`ON` / `OFF`) |
| State (retained) | `magicmirror/<objectId>/state` | module → HA (`ON` / `OFF`) |
| Availability (retained, LWT) | `magicmirror/<objectId>/availability` | module → HA (`online` / `offline`) |
| Presence sensor (retained, optional) | `magicmirror/<objectId>/presence` | module → HA (`ON` / `OFF`) |
| Motion sensor (retained, optional) | `magicmirror/<objectId>/motion` | module → HA (`ON` / `OFF`) |

### Behaviour

Home Assistant is treated as **just another presence source** — it never overrides the
module's own logic (cron windows, timer, dimming):

- **`ON`** acts like a held presence signal: the screen turns on and stays on **as long as
  the switch is on**.
- **`OFF`** releases that presence signal; the screen then returns to standby after the
  normal `counterTimeout`. There is deliberately no separate instant-off command — set a
  low `counterTimeout` if you want a quick off (note this is global to all presence
  sources).
- The **state topic always mirrors the real screen** (`screenOn`), no matter what caused
  the change — PIR, MQTT sensor, touch, schedule or Home Assistant. If a command is
  rejected or overridden by a cron window (e.g. `ON` during a `cronIgnoreWindows`, or `OFF`
  during a `cronAlwaysOnWindows`), the switch snaps back to the real state — it is never
  left inconsistent with the screen.
- Because the state reflects all sources, the switch in Home Assistant will also follow
  autonomous changes (a PIR-triggered wake shows up as the switch turning on).

### Presence as a binary_sensor (`exposePresence`)

Since the module already reads the presence sensor, it can optionally publish that state to
Home Assistant as a `binary_sensor` — so the mirror doubles as a room presence/motion sensor
for your automations, no extra hardware needed. It is opt-in via `exposePresence`:

- `"off"` (default) — only the screen switch is exposed.
- `"occupancy"` — publishes the module's **combined** presence (the same signal as the
  `MMM_PSC-USER_PRESENCE` notification) as a `binary_sensor` with `device_class: occupancy`.
  Works in every `mode`. Note it is *held* — it stays `on` during the `counterTimeout`
  wind-down, mirroring the module's presence state rather than raw motion.
- `"motion"` — publishes the **raw PIR** signal as a `binary_sensor` with
  `device_class: motion` — snappy, unfiltered edges, ideal for triggering lights. Requires a
  PIR mode (`"PIR"` or `"PIR_MQTT"`); it is skipped with a log note in `"MQTT"`-only mode.
- `"both"` — exposes both sensors.

Each enabled sensor becomes an entity on the same device, e.g. `binary_sensor.<objectId>_presence`
and `binary_sensor.<objectId>_motion`. Like the switch, their state is published retained and
re-published on reconnect, and they share the switch's availability (LWT).

### Notes

- **Multiple mirrors on one broker:** give each a unique `objectId`, otherwise they share
  the same Home Assistant device and topics.
- **Upgrading from v1.6.0:** the switch is now the device's *main* entity, so its entity id
  is a clean `switch.<objectId>` instead of the doubled id v1.6.0 produced. Home Assistant
  keeps the old entity id once created, so to pick up the new one, delete the entity in HA
  and clear the retained `<discoveryPrefix>/switch/<objectId>/config`; it recreates cleanly.
- **Removing the integration:** the discovery configs are published *retained*, so they
  survive after you set `enabled: false`. Home Assistant then shows the entities as
  *unavailable* (via the availability topic). To remove them completely, delete the retained
  messages on `<discoveryPrefix>/switch/<objectId>/config` and, if you enabled sensors,
  `<discoveryPrefix>/binary_sensor/<objectId>_occupancy/config` /
  `<discoveryPrefix>/binary_sensor/<objectId>_motion/config` (e.g. with MQTT Explorer).
- The Home Assistant topics must not equal your `mqttTopic`; the module refuses to start
  the integration on such a collision, to avoid a state→presence feedback loop.

---

## GPIO on Modern Systems (Raspberry Pi 5, Debian Trixie)

MMM-PresenceScreenControl uses `gpiomon` from `gpiod` for PIR edge detection.

**Benefits:**
- No native Node.js GPIO dependency
- No `electron-rebuild` required
- Works with modern libgpiod setups (including libgpiod 2.x)

The module auto-selects the GPIO chip:
- Raspberry Pi 5: `gpiochip4`
- Other systems: `gpiochip0` (or first available `/dev/gpiochip*`)

The PIR line is monitored with the internal pull-down enabled (libgpiod 2.x and 1.5+). With
libgpiod older than 1.5 no bias can be set; the module warns, and a sensor with a high-impedance
output should then be used with the Python/gpiozero fallback, which sets the pull-down.

If the sensor process (`gpiomon` or the Python fallback) ends unexpectedly, the module restarts it
(after 1 s, 5 s, 30 s, then every 60 s) and reads the pin level again, so presence is correct after
the restart. Each end is logged as an error.

### Automatic fallback to Python/gpiozero

If `gpiomon` is not installed, no GPIO chip is available or `gpiomon` exits with an error code, the module falls back to Python/gpiozero (`MotionSensor.py`).

**Fallback requirements:**
- Python 3 with gpiozero (`python3-gpiozero`)
- lgpio backend (`python3-lgpio`)

---

## Troubleshooting and Known Issues

- For PIR mode, install `gpiod` so `gpiomon` is available (`sudo apt install gpiod`).

- If the bar does not appear, check that `style` is set to `2` (bar), or use `0` for no graphics.

- For custom hardware or unusual OS setups, make sure `onCommand` and `offCommand` are correct.

- If you use both PIR and MQTT, presence is triggered by either ("OR" logic, not "AND").

- For advanced cron time windows, check the syntax carefully.

- **GPIO errors on Debian Trixie:** Ensure `gpiomon` is installed (`gpiod` package). If unavailable, check fallback dependencies `python3-gpiozero` and `python3-lgpio`.

- **The mirror sometimes does not wake up:** set `debug: "error"` (or `"info"` for context) and
  check `pm2 logs` after the next occurrence. The startup line names the platform (PSC, MagicMirror,
  Node, kernel, Pi model, libgpiod); `[GPIOMON]`, `[PIR]` and `[WATCH]` errors show whether the
  sensor process ended, whether the pin moved without events, or whether the screen command failed.

- **Screen command fails or hangs:** the command is retried (5 s, 30 s, then every 60 s) until it
  succeeds; a command still running after 30 s is terminated. The reported screen state only
  changes after the command succeeded.

---

## Credits & License

Created by Dr. Ralf Korell, 2025,
with gratitude and credit to
- bugsounet/Coernel82 (MMM-Pir)
- olexs (MMM-MQTTScreenOnOff)
- [KristjanESPERANTO](https://github.com/KristjanESPERANTO) for the gpiomon refactor ([PR #2](https://github.com/rkorell/MMM-PresenceScreenControl/pull/2))

MIT License.

---

## Changelog

### v1.8.1 (28.11.2026)

**Update:** `git pull` (no new dependencies).

**Fixes**

- `gpiomon` was reported as missing although it was installed when the system had no `which`
  command, as on some Debian 13 based MagicMirror OS images. The module then used the
  Python/gpiozero fallback, or no PIR sensor at all. Command detection (`gpiomon`, `stdbuf`,
  `pinctrl`, `vcgencmd`) now uses the POSIX shell builtin `command -v`, which every `/bin/sh`
  provides. Reported by [@scottshaffer](https://github.com/scottshaffer) in
  [issue #13](https://github.com/rkorell/MMM-PresenceScreenControl/issues/13) — thanks!

### v1.8.0 (16.11.2026)

**Update:** `git pull` (no new dependencies).

**Breaking: logging**

- `debug` is now a threshold: `"off"`, `"error"`, `"warn"`, `"info"`, `"debug"` — each level
  includes all more severe ones (see `debug` above). `"off"` is now really silent: previously
  several sensor messages were printed regardless of the setting. `"simple"` and `"complex"` keep
  working as `"info"` and `"debug"` and print a deprecation warning.
- Every existing log line was re-assigned by severity (core function failed = error, degraded =
  warn, normal operation = info, internals = debug) and carries an area tag.

**New diagnostics**

Motivated by [issue #12](https://github.com/rkorell/MMM-PresenceScreenControl/issues/12) — thanks to
[@jhw2850](https://github.com/jhw2850): sporadic failures on unusual hardware could not be
analysed from the logs. New log points include:

- end of `gpiomon`/Python with code, signal and runtime; stdout of `gpiomon` closing
- PIR pin cross-check via `pinctrl` (Raspberry Pi): pin HIGH without motion events, pin LOW while
  presence is still reported, pin function/bias changed, sensor process gone
- `gpiomon` lines that are neither rising nor falling; two edges in the same direction (lost edge)
- MQTT: connection lost/back, field missing in the JSON payload (previously silently "no presence")
- screen command: exit code, duration, stderr; slow (> 2 s) and hanging commands
- screen on although nothing will turn it off; auto-dimmer on/off; every screen on/off with its reason
- configuration: invalid `mode`, empty `onCommand`/`offCommand`, invalid cron windows,
  overlapping alwaysOn/ignore windows, repeated CONFIG (browser reload)
- under-voltage/throttling, chattering sensor, PIR presence for more than 30 min, system clock
  jumps, stalled event loop
- startup line with versions and platform; hourly status line

**Fixes**

- Sensor process ending with code 0 or by a signal was not restarted — motion detection stopped
  silently until MagicMirror was restarted. It is now restarted with backoff.
- Python fallback: output on stderr marked the sensor as stopped although it kept running, and a
  later stop left the Python process behind. stderr is now only logged; stopping always ends the process.
- Screen command: the screen state was taken as switched before the command ran, so a failed
  command was never repeated. The state now changes on success only, failed commands are retried,
  commands run one at a time and are terminated after 30 s.
- libgpiod 1.x: `gpiomon` output was block-buffered when read through a pipe, so events could
  arrive late; it is now line-buffered (`-b` from 1.3, `stdbuf` below). The pull-down bias is now
  also set on 1.x (from 1.5, `-B pull-down`).
- A failed initial `gpioget` was reported as LOW; it is now reported as unknown with the reason.
- A malformed cron window (missing `from`/`to`, `days` not an array) raised an exception every
  second and stopped the window evaluation. Invalid windows are now ignored with a warning.
- A repeated CONFIG (browser reload) left the previous wakeup socket server open.
- The MQTT password (also inside `mqttServer`) is masked in logged configuration.

### v1.7.1 (20.09.2026)

**Fixes**

- `startupGracePeriod` now remembers presence that was detected **during** the grace window.
  Previously only the sensor level at the exact moment the grace expired decided whether the
  screen stayed on, so motion seen a few seconds earlier was discarded. This never showed with
  long-hold PIR sensors, whose output stays HIGH for minutes after motion and therefore still
  reads HIGH at the grace boundary. Sensors with a short, fixed output hold — for example the
  Panasonic PaPIR EKMB (~2 s, with no hold-time adjustment) — are already LOW again by then, so
  the screen went black at the end of the grace even with somebody standing right in front of
  it. Now, if any sensor reports presence at any time during the grace, the regular
  `counterTimeout` countdown starts when the grace ends.
  If no presence was detected during the grace, the counter stays untouched and the screen still
  turns off cleanly at grace end — the phantom-countdown behaviour fixed in
  [#6](https://github.com/rkorell/MMM-PresenceScreenControl/issues/6) is unchanged. Deliberately
  limited to the startup grace: `cronAlwaysOnWindows` keep their previous behaviour, because the
  counter is frozen while a window is active and a long window would otherwise credit motion
  from many minutes earlier.
  Reported by [@jhw2850](https://github.com/jhw2850) in
  [issue #11](https://github.com/rkorell/MMM-PresenceScreenControl/issues/11) — thanks for
  spotting this, and for pinpointing the exact code path.

**Documentation**

- `startupGracePeriod` now states what it is actually for: confirming that the mirror came back
  after a restart when **nobody** is in front of it (typically a remote config change). If
  somebody *is* present at startup, the sensor covers it on its own and the grace is not needed
  — `0` is the right setting for that case.

**Internal**

- `updatePresence()` now shares the mode evaluation with the new `getSensorPresence()` helper
  instead of carrying a second inline copy of it. No behaviour change.

### v1.7.0 (20.08.2026)

**New features**

- **`exposePresence`**: optionally publish the mirror's presence to Home Assistant as a
  `binary_sensor` via MQTT Discovery, so the mirror doubles as a room presence/motion sensor
  for HA automations. `"occupancy"` exposes the module's combined presence
  (`device_class: occupancy`, all modes), `"motion"` exposes the raw PIR
  (`device_class: motion`, requires a PIR mode), `"both"` exposes both; default `"off"`.
  The switch and sensors are grouped under one Home Assistant device, share availability
  (LWT), and are published retained + re-published on reconnect. Suggested by papinist in
  [issue #10](https://github.com/rkorell/MMM-PresenceScreenControl/issues/10).

**Fixes**

- HA switch is now the device's **main entity**, giving a clean `switch.<objectId>` entity id
  instead of the doubled id v1.6.0 produced (`name` on both the device and the entity). See
  the upgrade note in the Home Assistant integration section.

### v1.6.0 (18.08.2026)

**New features**

- **Home Assistant integration** (`homeAssistant` config block): expose the mirror screen
  as a native Home Assistant MQTT switch via MQTT Discovery — Home Assistant auto-creates
  the entity, with no extra module and no shell scripts. Backend-only, reuses the existing
  `mqtt*` settings, and works in every `mode` via a dedicated MQTT connection. Home
  Assistant acts as an additional presence source (`ON` holds the screen on, `OFF` releases
  it to the normal `counterTimeout`) and never overrides the module's cron windows or
  timer. A retained state topic keeps the entity in sync with the real screen state at all
  times, alongside availability (LWT) and auto-discovery. Disabled by default
  (`enabled: false`); existing setups are unaffected.
  Requested in [issue #10](https://github.com/rkorell/MMM-PresenceScreenControl/issues/10).

### v1.5.1 (18.07.2026)

**New features**

- `ecoMode` / `ecoModeIgnore`: optionally hide all other modules (DOM-level) while the screen is
  off to cut render load on low-end hosts, and show them again when it turns back on. Opt-in,
  respects foreign hides from other modules.
- Notification API for cross-module integration. Outgoing: `MMM_PSC-USER_PRESENCE`,
  `MMM_PSC-SCREEN_POWERSTATUS`. Incoming: `MMM_PSC-WAKEUP`, `MMM_PSC-END`, `MMM_PSC-LOCK`,
  `MMM_PSC-UNLOCK`.
- `treatExternalWakeupAsPresence` + bundled `wakeup.sh`: listen on a local Unix socket and treat
  an external screen-on signal as a presence event, to resync state when a system service powers
  the display on behind the module's back.
- `mqttPayloadOn`: bare-string MQTT mode for HomeAssistant-style `"ON"`/`"OFF"` binary sensors;
  field mode now coerces payload values more forgivingly (case-insensitive `true`/`1`/`on`/`yes`).
- `autoDimmerOpacity`: configurable target opacity during auto-dim (default `0.2`, out-of-range
  values are clamped).

**Fixes**

- The `gpiomon` path (libgpiod 2.x) now enables the GPIO's internal **pull-down** bias
  when monitoring the PIR line (and when reading its initial state). Active-high PIR sensors whose
  output is high-impedance at rest (e.g. Panasonic PaPIR EKMB) previously let the line float HIGH,
  which was reported as permanent presence (screen stuck on). The pull-down gives a defined LOW at
  rest, matching the gpiozero fallback path (which already set it). No external pull-down resistor
  is required, and push-pull sensors are unaffected.
  Reported by [@jhw2850](https://github.com/jhw2850) (#8).
- Counter is no longer overwritten during always-on windows (refs #6).
- Read the initial GPIO state via `gpioget` at startup and fire presence immediately if the pin
  is already HIGH, instead of waiting for the first edge.

---

### v1.5.0 (09.03.2026)

**Logging, efficiency, and startup improvements**

- New parameter `logFileName` (default: `""`): Controls where debug output goes.
  Empty string (default) writes to `console.log` (visible in `pm2 logs`).
  Set to a filename (e.g. `"debug.log"`) to write to a dedicated file in the module directory.
  **Breaking change:** In v1.4.0, debug output always went to a local file and was not visible
  in `pm2 logs`. Now it defaults to `console.log`. Set `logFileName` to restore the old behavior.
- Improved cron monitor efficiency: No longer sends presence updates to the frontend every second
  when nothing has changed. Updates are now only sent on state transitions (entering/leaving
  cron windows) and during always-on countdown display. This eliminates unnecessary DOM rebuilds
  when the screen is off.
- New parameter `startupGracePeriod` (default: `0`): Seconds to keep the screen on after module
  startup before presence logic kicks in. Set to `0` for immediate behavior (screen off after ~1s
  if nobody present). Useful for verifying that a restart completed successfully.
  Suggested by [@htilburgs](https://github.com/htilburgs).
- Updated Wayland screen command examples: Added `wlopm` (recommended for Trixie+) and corrected
  `wlr-randr` examples to use `WAYLAND_DISPLAY` instead of `DISPLAY`.
- Fixed: Screen on/off commands were executed every second during always-on and ignore windows
  instead of only on state transitions. Added screen state tracking to prevent redundant command
  execution.
- Fixed: `autoDimmerTimeout` is now automatically clamped to `counterTimeout - 1` if set too high.
- Removed dead code: unused variables from earlier versions, unused CSS class `.psc-overlay`.

---

### v1.4.0 (08.03.2026)

**GPIO refactor & dependency cleanup**

- Replaced native `node-libgpiod` access with `gpiomon` (`gpiod` CLI tools); compatible with libgpiod 1.x and 2.x.
  Contributed by [@KristjanESPERANTO](https://github.com/KristjanESPERANTO) in [PR #2](https://github.com/rkorell/MMM-PresenceScreenControl/pull/2).
- Removed the `postinstall` electron rebuild flow entirely.
- PIR mode now works without native Node.js rebuilds.
- Kept automatic fallback to Python/gpiozero when `gpiomon` is unavailable.
- Fixed log spam: routed the node_helper's runtime `console.log` calls through the debug system (`simple`/`complex` levels). The PIR library kept printing regardless of the setting until v1.8.0.
- Renamed log prefix from `[MMM-Pir]` to `[PresenceScreenControl]`.
- Fixed startup behavior: screen now turns off after ~1 second if no presence is detected at startup.
  Previously, the screen stayed on indefinitely until the first sensor event.
  Reported by [@htilburgs](https://github.com/htilburgs).
- Removed `package-lock.json` from repository tracking (added to `.gitignore`).
  Prevents `git pull` conflicts after `npm install`.
  Reported by [@htilburgs](https://github.com/htilburgs).

---

### v1.3.1 (06.03.2026)

**Dependency cleanup: zero vulnerabilities**

- Removed `@electron/rebuild` from `optionalDependencies`. It is now installed on-demand
  by the postinstall script only when `node-libgpiod` is present (Bookworm with libgpiod 1.x).
  This eliminates all npm deprecation warnings and 7 of 8 audit vulnerabilities that were caused
  by transitive build-time dependencies (tar, glob, rimraf, minimatch, etc.).
- Upgraded `mqtt` dependency from v4 to v5. The MQTT client API is fully backwards-compatible;
  no configuration changes required. mqtt v5 eliminates the remaining minimatch vulnerability
  via updated `help-me` dependency.
- Result: `npm install` now reports **0 vulnerabilities** and **0 deprecation warnings**,
  down from 8 vulnerabilities and 6 warnings. Package count reduced from 181 to 47.

---

### v1.3.0 (03.03.2026)

**New: MQTT broker authentication**

Added support for MQTT brokers that require username/password authentication.
Two new optional config parameters: `mqttUser` and `mqttPassword`.
Credentials are passed to the MQTT client only when configured (non-empty).
Fully backwards-compatible — existing configurations without these parameters continue to work unchanged.

Closes [#1](https://github.com/rkorell/MMM-PresenceScreenControl/issues/1).

---

### v1.2.0 (21.02.2026)

**Removed: VNC Disconnect & Double-Click**

The `vncDisconnectCommand` parameter and double-click screen shutdown have been removed.

**Why?** wayvnc (0.9.1+) natively manages screen power via the `wlr-output-power-management` Wayland protocol:
- VNC client connects → wayvnc acquires power-on hold → screen turns on
- Last VNC client disconnects → wayvnc releases hold → screen returns to previous state

The manual VNC disconnect workaround (double-click → disconnect VNC → screen off) is no longer needed. Touch/click now only wakes up the screen and resets the timer.

#### Migration from v1.1.x

1. **Remove `vncDisconnectCommand` from your config** (or leave it - it's ignored)
2. Touch behavior is now single-click only (wakeup/timer reset)

---

### v1.1.0 (13.02.2026)

**Major Changes: Touch Simplification & GPIO Fallback**

1. **Removed: `touchMode` parameter (0-3)**
   - Touch handling is now always active with fixed behavior (click = wakeup)

2. **New: Automatic GPIO fallback for Debian Trixie**
   - `pirLib.js` now auto-detects if `node-libgpiod` is unavailable
   - Falls back to Python/gpiozero transparently
   - Supports both Debian 12 (Bookworm) and Debian 13 (Trixie)

3. **New: `touchPresence` mechanism in node_helper**
   - Separate presence flag for click events (vs. PIR/MQTT)
   - Auto-timeout after 100ms allows countdown to proceed

---

### v1.0.0 (Initial Release)

- Combined features from MMM-Pir and MMM-MQTTScreenOnOff
- PIR sensor support (GPIO via node-libgpiod)
- MQTT presence detection
- Auto-dimming with configurable timeout
- Cron-based ignore and always-on windows
- Visual timer bar with color gradient
- Touch override modes (0-3)
- Configurable screen ON/OFF commands
