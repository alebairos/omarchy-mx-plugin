# MX Quick Control

[![CI](https://github.com/alebairos/omarchy-mx-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/alebairos/omarchy-mx-plugin/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/alebairos/omarchy-mx-plugin)](https://github.com/alebairos/omarchy-mx-plugin/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An [Omarchy](https://omarchy.org/) bar widget for Logitech MX peripherals:
battery status at a glance, and your keyboard's backlight controlled from
the bar instead of from [Solaar](https://pwr-Solaar.github.io/Solaar/)'s
window.

> **Status: 1.2.0.** Used daily on the author's machine. See
> [Supported devices](#supported-devices) for exactly what has been tested
> versus what is expected to work — only two devices have ever been tried —
> and [Known limitations](#known-limitations) for what it does not do.

## What it does

- Shows battery percentage for every Logitech device `solaar` reports —
  keyboard, mouse, or anything else it recognises.
- **Click the bar icon** to open a panel with a backlight on/off toggle, a
  brightness slider, and a lighting-effect selector. The panel stays open,
  like Omarchy's own Network, Bluetooth and Power panels.
- **Switch lighting effects** — Static, Breathing, Contrast, Reaction,
  Random and Wave — from the panel. Solaar's CLI cannot do this; the plugin
  reaches it through Solaar's own library, and the effect list comes from
  what your device actually reports rather than a hardcoded table.
- **Middle-click the bar icon** to launch Solaar, for the many settings this
  widget deliberately does not expose.
- **Fully keyboard operable** — see [Keyboard control](#keyboard-control).


## Keyboard control

The panel takes part in Omarchy's normal panel hotkeys, exactly like the
built-in ones — nothing extra to configure.

| Key | Action |
|---|---|
| <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>1</kbd>…<kbd>9</kbd> | Open the *n*th panel in the bar's right section |
| <kbd>↑</kbd> <kbd>↓</kbd> | Move between the toggle, the brightness slider and the effect row |
| <kbd>←</kbd> <kbd>→</kbd> | Adjust brightness, or change effect, depending on the row |
| <kbd>Enter</kbd> | Toggle the backlight, or cycle the effect when the cursor is on that row |
| <kbd>Esc</kbd> | Close the panel |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | Move to the next/previous panel |

Your keyboard's own backlight keys (**F4** and **F5** on the MX Mechanical
Mini, pressed without Fn, and the effect key on Fn+lamp) keep working exactly
as they always did — they are handled by the keyboard's firmware, not by this
widget. Out of the box the widget is not told about those presses as they
happen, so it picks the new value up the next time you open the panel, and no
on-screen display appears for them. With the optional Solaar rule installed
(see *Known limitations*), both keys show the same on-screen display as the
panel, in under 100ms, with no device read.

**The summon number is positional, not fixed to this plugin.** It counts
visible panels in the bar's right section from the left, skipping widgets
that have no panel of their own. Rearranging your bar changes the number.
To find the current one:

```bash
omarchy-shell shell togglePanelAt right 1   # prints the id it acted on
```

On the author's bar this widget is panel 1, so
<kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>1</kbd> opens it.

## Requirements

- **Solaar**, installed and working — `solaar show` should list your
  device(s). On Arch/Omarchy:

  ```bash
  sudo pacman -S solaar
  ```

  The same package provides both the CLI this plugin uses and the GUI that
  middle-click opens; there is no separate `solaar-gui` package.

- A Logitech device paired via a **Logi Bolt or Unifying receiver**.

## Install

```bash
omarchy plugin add https://github.com/alebairos/omarchy-mx-plugin.git --enable
```

That clones, validates, installs and enables the plugin, and offers to place
it in the bar (it asks for a section; the manifest suggests `right`).

To place or move it afterwards:

```bash
omarchy bar put alebairos.mx-quick-control --section right   # add it
omarchy bar move alebairos.mx-quick-control --section left   # move it
```

`put` adds a widget that is not on the bar yet; `move` only repositions one
that already is, and fails with "could not find widget" otherwise.

### Updating

```bash
omarchy plugin update alebairos.mx-quick-control
```

### Removing

```bash
omarchy plugin remove alebairos.mx-quick-control
```

**Note:** removing the plugin also drops its entry from your bar layout. If
you later reinstall it, it will not reappear on the bar until you enable it
again:

```bash
omarchy plugin enable alebairos.mx-quick-control --section right
```

## Supported devices

The plugin is capability-driven, not model-locked: any device `solaar`
reports with a `BACKLIGHT2` feature gets backlight controls, and any device
reporting a battery gets a battery readout. No model allow-list.

**Verified on real hardware:**

| Device | Connection | What was tested |
|---|---|---|
| MX Mechanical Mini | Logi Bolt receiver | battery, backlight on/off, brightness levels 0–7 |
| Signature M650 mouse | Logi Bolt receiver | battery readout |

**Expected to work but not tested** — because the author does not own the
hardware. Reports welcome:

- Other backlit Logitech keyboards (MX Mechanical full-size, MX Keys, …).
  Backlight control should work; the brightness maximum is read from the
  device rather than assumed, so a keyboard with a different number of
  levels should show the right range.
- **Bluetooth-paired** Logitech devices. `solaar show` output has only been
  parsed against Bolt-receiver output; a Bluetooth device may format its
  block differently.
- Setups with **more than one backlit keyboard**. Only the first
  backlight-capable device is controlled; the rest show battery only.

## Settings

Optional, and set the same way as any other Omarchy widget — add keys to
this widget's entry in `~/.config/omarchy/shell.json`:

```json
{ "id": "alebairos.mx-quick-control",
  "defaultOnLevel": 4,
  "refreshMinutes": 5,
  "showBattery": true }
```

| key | default | what it does |
|---|---|---|
| `defaultOnLevel` | `4` | Brightness used when switching on from fully off, before any level has been remembered. Clamped to 1–7. |
| `refreshMinutes` | `5` | How often to re-read devices in the background. Needed only to notice a device appearing, disappearing, or changing outside the panel, so the minimum is 1. |
| `showBattery` | `true` | Set to `false` to hide battery percentages entirely. |

All three are optional; omit them and the defaults apply.

## Known limitations

- **Roughly two seconds per action.** The plugin runs a short-lived process
  per action rather than holding a connection open, so a toggle or a
  brightness change takes about that long to reach the keyboard. The panel
  updates immediately; the keyboard follows. The one exception is the
  keyboard's own effect key with the Solaar rule installed, which needs no
  process at all — see the next bullet.

  Most of that is not the plugin: reaching a sleeping wireless device costs
  most of the two seconds, and it varies with how recently the device was
  used. Opening the panel used to cost 6.6s and enumerating devices 10.5s;
  both are now that single call. Going below it would mean holding a
  persistent connection, which this plugin deliberately does not do.
- **The panel does not follow the keyboard's own keys, unless you opt in.**
  It re-reads the device when you open it, so what you see on opening is
  always current. But changing brightness with F4/F5, or the effect with the
  lamp key, will not move the panel while it is already open.

  The device *does* announce those changes over HID++; hearing them needs a
  process listening continuously, which this plugin deliberately is not. If
  you already run Solaar, [`solaar-rule.yaml`](solaar-rule.yaml) delegates
  the listening to it: append it to `~/.config/solaar/rules.yaml`, restart
  Solaar, and the panel follows the hardware keys and shows an on-screen
  display for them. Nothing breaks without it.

  With that rule installed, **the hardware keys are the actions that cost no
  device read**: both the level and the effect travel inside the
  notification, so the OSD appears in under 100ms rather than the ~2s above,
  and the device is not contacted at all. The file is 128 rules — one per
  (level, effect) pair — because Solaar fires exactly one rule per
  notification and cannot substitute values into a command, so each pair has
  to be its own rule. It is generated (`npm run rules`) and asserted by the
  test suite, not hand-maintained.

  If the keys stop raising the OSD after heavy use of `solaar show` or the
  plugin's own transport, restart Solaar before suspecting the rules:
  contention can make its feature-table read for the keyboard fail, and with
  no feature table `Feature: BACKLIGHT2` silently never matches.
- **The widget can vanish from the bar when `shell.json` is rewritten.**
  The bar layout and the enabled-plugin state both live in
  `~/.config/omarchy/shell.json`, not in the plugin folder. Anything that
  regenerates that file — `omarchy refresh shell`, or (as seen once, the day
  after the 4.0 update) something that left no backup — can drop a
  third-party widget while leaving its files installed. `omarchy plugin list`
  then shows it as `disabled`. Nothing needs reinstalling:

  ```bash
  omarchy plugin enable alebairos.mx-quick-control --section right
  ```

  If the backlight also looks dead at that point, check the level before
  suspecting the device: F4 still dims the keyboard in firmware while the
  widget is missing, so it is easy to arrive at level 0 without noticing.
  F5, or the panel's slider, brings it back.
- **Effects are only exposed for keyboards that report them.** The list
  comes from the device's own capability bitmap, so a keyboard that
  advertises no effects simply gets no effect row.
- **Effect switching could leave the previous effect's last frame.** Changing
  effect does not re-initialise the per-key LEDs on the reference keyboard,
  so switching from an animated effect can leave its final frame lit instead
  of the new one — Wave to Static leaving a frozen wave. The plugin blanks
  the backlight between effects to clear this.

  That blank's result used to be discarded, so a write that lost a race
  failed silently and the new effect was written over LEDs that had never
  been cleared. It is now checked and retried, and a blank that never lands
  is reported rather than ignored. That was one real mechanism, live on every
  effect change, and it is gone. Because the fault was never reproducible on
  demand, it is not claimed that every past instance had this cause.

## How it works

The plugin never opens `/dev/hidraw` or implements HID++. Every interaction
goes through `mx-device`, a small bundled transport built on
`logitech_receiver` — Solaar's own library, from the same package this
plugin already requires. One invocation returns everything about every
paired device; one invocation performs a write. It speaks JSON, so a
truncated or contended answer is a parse failure rather than a plausible
wrong value.

Before 1.1 this went through the `solaar` CLI three different ways, which
cost six invocations to open the panel. The rewrite, and the measurements
behind it, are recorded in the internal specs repository (see *Development*).

Two device behaviours are worth knowing if you read the code, because they
look like bugs and are not:

- A backlight level write only takes effect while the mode is `Manual`.
- Solaar ignores a level write whose value equals the one it has stored, and
  switching mode to `Manual` resets the device's *live* level to 0 while the
  stored value persists. "Off" is therefore level 0 rather than mode
  `Disabled`, so every toggle is a write that genuinely changes something.

## Development

```bash
npm test                 # 61 unit + functional tests, nothing to install
npm run test:shell       # the real widget in a throwaway quickshell
npm run test:acceptance  # a live session and the real keyboard
```

`npm test` is what CI runs. The other two skip themselves, saying why,
wherever they cannot run.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to test a change against
real hardware.

[`CONSTITUTION.md`](CONSTITUTION.md) governs what this plugin may become.
It holds the scope to what has been validated by hand, requires the widget
to go quiet rather than take your shell down when Solaar is missing, and
keeps it from growing a background service. Read it before proposing a
change: some things are ruled out, and others are deferred until there is
evidence they are needed.

The specs behind individual features are kept in a separate internal
repository, `omarchy-mx-plugin-host`, rather than here. Installing this
plugin clones this repository onto your machine in full, so it holds the
plugin, its tests, and the docs you are reading, and nothing else.

## More

[`preview.png`](preview.png) is the listing image for
[plugins.omarchy.org](https://plugins.omarchy.org), captured from this
widget running on a real keyboard. The procedure that produces it is kept
with the specs, in the internal repository.

Notes from building this, and from running Omarchy generally, are at
[omarchy.alebairos.xyz](https://omarchy.alebairos.xyz/) — including the
write-ups of the bugs behind several of the odder-looking decisions in this
code.

## License

MIT — see [LICENSE](LICENSE).
