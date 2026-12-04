---
layout: guide.njk
title: Multi-Function Stalks
description: Run MOZA's stalks as a plain button box, or let AZOM turn them into keyboard keys for any game, with true wiper and light stage sync and a setup saved per game.
tags: guide
category: shifters-and-stalks
order: 3
---

MOZA's multi-function stalks work in two modes in AZOM. As a **button box** they're
ordinary SimHub inputs. Map them like any other buttons. In **Keyboard** mode the plugin
translates stalk positions into keyboard input for the game you're running, tracking wiper
and light stages so the stalk's physical position always matches what's happening in the
cab. Defaults for *Euro Truck Simulator 2* and *American Truck Simulator* are one click
away. Keys are only sent while the game is running and its window is in the foreground, so
the stalks never type into anything else.

![The AZOM Stalks tab showing stalk mode, wiper and light stages and the button mapping list](/docs/images/Stalks.png)

## Stalk mode

**Button box** exposes every stalk position as a plain controller button and leaves the
rest of this tab dormant. **Keyboard** enables the keyboard translation below.

**Button debounce** ignores contact chatter, so one stalk movement is one key press.

> **On Linux?** Keyboard mode can only send keys to other games when SimHub runs on the
> Wine build that comes with
> [linux-simracing-utils](https://github.com/srounce/linux-simracing-utils). See
> [Linux Setup](/guides/linux-setup/) to install SimHub with it.

## Per-game setup

The stalk mode and the rest of this tab (game keys, stages, timing and the button mapping)
are saved in your per-game profile. ETS2 can run in Keyboard mode with its own key map
while a racing title keeps the stalks as a button box, and switching games switches the
stalks with it.

Until you change a stalk setting in a profile, it uses the shared setup (Keyboard mode with
the ETS2/ATS bindings on a new install). Your first change gives that profile its own copy.

Moving to a different game releases any held keys and starts the wiper and light tracking
from off.

## Wipers &amp; lights

Many games, ETS2 and ATS included, step wipers and lights with a single cycle key, so the
plugin keeps count: when you move the stalk two positions, it sends the right number of key
presses to land the game on the same stage.

- **Wiper stages / Light stages**: how many positions your game setup cycles through,
  so the counting matches.
- **Wiper key wraps around**: set this if your game binding cycles past the last stage
  back to off rather than stopping.
- **Re-sync wipers &amp; lights**: if the game and stalk drift apart (say, after a menu
  or a mission cutscene), this drives the game's wipers back to off and resets the light
  tracking to off. The light key only cycles forward, so switch the lights off in game
  first.

## Game keys &amp; indicators

**Game keys** are your game's bindings for wipers forward and back, the light cycle and
the left and right indicators. **Minimum blinker time** keeps a quick flick of the
indicator stalk signalling for at least that long.

## Button mapping

The **Button Mapping** list assigns an action to each stalk control. Press one and its
button number lights up so you know which row you're editing. Each of **Btn 1–28** can
be:

- **Light stage *N*** / **Wiper stage *N***: the tracked cycle positions above.
- **Wiper: single swipe**: wipers on for a spring-loaded swipe position; springing back
  to the off position turns them off again.
- **Indicator: left / right / cancel**: turn-signal keys.
- **Key tap**: press and release a key.
- **Held key**: hold a key down for as long as the control is held.
- **Latch key**: hold a key down until a **Release held keys** control is pressed, such as
  the stalk's neutral position.
- **Release held keys**: let go of anything latched.
- **(none)**: ignore the control.

**Load ETS2/ATS defaults** fills the standard bindings in one click. Start there and
adjust only what your in-game key map changes. For another game, set the **Game keys** to
its bindings and remap the buttons to suit.

> **Racing titles?** Leave the stalks in Button box mode and map them like any other
> buttons in [Controls &amp; Actions](/guides/controls-and-actions/). The mode is saved per
> game, so your truck profile stays in Keyboard mode.
