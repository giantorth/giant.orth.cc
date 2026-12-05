---
layout: guide.njk
title: HMA150 Motion Platform
description: Add MOZA's HMA150 platform to SimHub Motion as a 6DOFs Bypass platform, then set up ports, stroke, effects and lighting from the controller's AZOM panel.
tags: guide
category: motion
order: 1
---

The HMA150 platform is four HMA150 actuators driven by a separate USB box, the **MOZA
Motion Controller**. AZOM doesn't give it a tab of its own. Instead it adds a **MOZA
HMA150** platform to SimHub's **Motion** plugin, so SimHub's motion profiles, Manual
control, Hop in and VR motion compensation all work with it. Port setup, self-tests,
stroke, motion effects and lighting live in that controller's settings, in place of MOZA
Motion Manager.

The Motion Controller does its own kinematics: it takes a finished pose (pitch, roll and
heave) and works out each actuator's position itself. In SimHub that kind of platform is a
**6DOFs Bypass**. You set the platform type to 6DOFs Bypass first, then pick the MOZA
HMA150 as its controller. Don't set it up as *3 DOFs / 4 corners*, even though the rig has
four corners.

## HMA150 limits

| Spec | Limit |
|------|-------|
| Degrees of freedom | 3DOF: heave, pitch and roll |
| Heave travel | ±75 mm (150 mm total stroke) |
| Pitch angle | ±8.53° |
| Roll angle | ±14.04° |
| Off-centre load limit | ±360 mm |
| Centre of gravity limit | X = ±300 mm, Y = ±150 mm, Z ≤ 500 mm |

Keep the seat, the rest of the rig and the driver within the load and centre-of-gravity
limits when you mount everything on the platform. The pitch, roll and heave limits go into
SimHub in step 4.

## Before you start

- **A SimHub Motion licence.** Motion is a paid SimHub add-on. SimHub offers a
  time-limited test mode if you want to try it first.
- **SimHub 9.12 or newer** with AZOM installed.
- **The Motion plugin enabled.** Turn it on under **Settings › Plugins**. **Motion** then
  appears in SimHub's left menu.
- **MOZA Motion Manager closed.** Motion Manager and AZOM both talk to the Motion
  Controller over the same port, so quit Motion Manager before you enable motion in
  SimHub.

## 1 · Connect the controller

Power the platform and plug the Motion Controller into USB with SimHub running. Once AZOM
has seen the controller, it installs the **MOZA HMA150** preset into SimHub Motion. This
happens once, and you don't need to restart SimHub. If you don't own an HMA150, the preset
never appears.

Until the HMA150 is part of your active Motion setup, the AZOM panel shows a banner saying
what's missing:

- **SimHub Motion is not enabled:** enable the Motion plugin under **Settings › Plugins**.
- **MOZA HMA150 not added in SimHub Motion:** carry on with the next step.

![The AZOM panel with the "MOZA HMA150 not added in SimHub Motion" banner](/docs/images/HMA150-not-added.webp)

## 2 · Add a 6DOFs Bypass platform

> **6DOFs Bypass is required.** SimHub's other platform types, such as *3 DOFs / 4
> corners*, work out each actuator's position themselves and send those positions to the
> controller. The MOZA Motion Controller does that job itself, so it needs the platform's
> pose (pitch, roll and heave) instead. 6DOFs Bypass is the platform type that hands that
> pose to the controller rather than converting it into actuator positions, and it's the
> only one the MOZA HMA150 controller works with. SimHub won't offer the controller until
> you've picked it.

Open **Motion** in SimHub's left menu. Under **Platform and Controllers**, click
**Configure your platform**.

- **No platform set up yet?** SimHub goes straight to the **Pick what you need** window.
- **Already have a setup** (an old configuration, or a different rig)? The **Platform
  Configuration** window opens instead. Click **Reset and reconfigure** in its left menu
  and confirm. This replaces the platform type and controllers but keeps your motion
  effects profiles.

In **Pick what you need**, under **Primary platform type**, select **6DOFs Bypass**. Leave
the optional add-ons (surge, traction loss, belt tensioner and so on) off unless you
actually have that hardware on a separate controller. Click **Ok**.

## 3 · Pick the MOZA HMA150 controller

Next, SimHub asks for the platform's controller. In the **Presets** list, find **MOZA -
HMA150** and click **Select**.

![SimHub's Presets list with MOZA - HMA150 among the controllers](/docs/images/HMA150-controller-select.webp)

It moves to **Selected presets**. Don't add any others. Click **Finish with this
selection**.

![The Selected presets view with MOZA - HMA150 and the Finish with this selection button](/docs/images/HMA150-configure-controller.webp)

> **No MOZA - HMA150 in the list?** AZOM hasn't seen the Motion Controller yet. Check it's
> powered and plugged in, wait a few seconds, then open the list again. No restart is
> needed.

## 4 · Set the platform's capacity

SimHub now opens **Essential settings review** at **Geometry - 6DOFs Bypass**. **Capacity**
is the maximum travel of the platform on each axis, from centre. SimHub starts every
rotation at 20° and every translation at 200 mm, far beyond what the HMA150 can do. Enter
the HMA150's limits:

| Axis | Capacity |
|------|----------|
| Pitch | 8° |
| Roll | 14° |
| Yaw | 0° |
| Heave | 75 mm |
| Sway | 0 mm |
| Surge | 0 mm |

Pitch and roll are the HMA150's ±8.53° and ±14.04° rounded down, so SimHub stays inside
them. The platform has no yaw, sway or surge, so those are 0. Click **OK**.

![SimHub's Essential settings review showing the 6DOFs Bypass capacity set to the HMA150's limits](/docs/images/HMA150-6dof-setup.webp)

SimHub scales its platform-adjusted motion profile to these numbers (see step 8). To
change them later, open **Platform Configuration › Your rig** and click **Edit settings**.

## 5 · Open the HMA150 settings

**Platform Configuration** opens next. Under **Motion controllers**, click **MOZA HMA150**
to open AZOM's panel for the controller.

At the top, **Status** shows the connection (the COM port), the platform's state, the
controller mode, firmware, how many actuators are connected, and any **Problems**. Motion
won't start while the panel lists a setup problem, such as an unassigned port or a missing
actuator.

![AZOM's MOZA HMA150 panel in Platform Configuration, showing status, actuator ports and setup](/docs/images/HMA150-platform-configuration.webp)

The port, stroke and size settings in the next two steps are stored **on the controller
itself**. If you already set up the platform in Motion Manager, those values carry over and
you can skip to step 8. Buttons that write to the controller only work while the platform
is idle (state **Ready** or **Fault**), so leave motion disabled while you do this.

## 6 · Assign the actuator ports

Each connected actuator port is listed with a corner drop-down and an **Identify** button.
Ports are numbered as in Motion Manager.

1. Click **Identify** on a port. The actuator on that port signals so you can see which
   corner it's in.
2. Set the drop-down to that corner: **Front left**, **Front right**, **Rear left** or
   **Rear right**. Every corner must be used exactly once.
3. Click **Apply corners and run port self-test**. Each actuator moves in turn, taking about
   15 seconds. Until a self-test passes, **Problems** shows *Port configuration pending: run
   the port self-test*.

If the self-test fails, the message names the axis check that failed. Recheck the
assignment with **Identify** and run it again.

**Run travel self-check** runs the controller's short travel check on demand. You don't
normally need it, because the controller runs one each time motion starts.

## 7 · Set stroke and rig size

- **Max available stroke (%)** limits how far the actuators may travel. Lower it if the
  rig hits something or you want gentler motion overall. Click **Apply** to write it.
- **Actuator distance front to rear (mm)** and **left to right (mm)** describe your rig's
  footprint. The controller uses them to turn angles into actuator travel, and AZOM uses
  the front-to-rear distance for VR motion compensation. Enter both and click **Apply**.

> **Check your clearance:** once motion is enabled, with the slow manual mode on (the
> default, see Motion source below), use SimHub's **Manual control** and push
> the pitch, roll and heave sliders to their ends. That reaches as far as the platform goes
> in a game, so it shows the room your rig needs.

## 8 · Pick a starting profile

Click **Ok** to close **Platform Configuration**. If you don't have a profile adjusted to
the platform yet, SimHub offers one under **Recommended profiles**:

- **SimHub defaults, adjusted to the platform** scales SimHub's default effects to the
  capacity you entered in step 4.
- **Limit platform usage** scales them down further, to a share of that capacity (70% by
  default). Turn it on for a gentler start.

Click **Use this profile** to create it, or **Not now** to skip. SimHub also offers it when
you create a new motion profile later.

![SimHub's Recommended profiles dialog offering SimHub defaults adjusted to the platform](/docs/images/HMA150-starting-profile.webp)

The platform is now set up. The rest of this page covers the HMA150 panel's other settings,
running motion, and troubleshooting.

## Motion source

**Motion source** sets what the platform follows:

- **SimHub Motion profile** (default): SimHub's motion effects profile drives the platform.
  The controller follows SimHub's pitch, roll and heave as positions, so a held heave stays
  held, with tilt, travel and speed kept within what Motion Manager's game mode would do.
  Tune the feel in SimHub's **Motion effects**, as with any other platform. Use this source
  for flight sims too.
- **Game telemetry:** streams the game's raw physics as Motion Manager does, and the
  controller does its own cueing. The **Motion effects** rows set the strength, and
  SimHub's effects profile doesn't shape the motion.

These options only apply with **SimHub Motion profile**:

- **Include SimHub corner haptics** (on by default): folds SimHub's corner effects (ABS,
  suspension, kerbs) into the platform's pitch, roll and heave.
- **Max performance** (off by default): follows the profile's full angles with no speed
  limit. With SimHub's settings at or near maximum the rig is likely to hop or shift. Use it
  at your own risk.
- **Crest strength:** drops the platform as the car goes light over a crest. 0 turns it off.
- **Engine vibration pitch (50 = normal):** raises or lowers the pitch of the controller's
  engine vibration.
- **Engine tick-over strength (0 = off):** adds a low-rev heave pulse that hands over to the
  controller's engine vibration as revs rise. When you use it, turn off the engine vibration
  effect in your SimHub Motion profile so the two don't clash.

**Use the controller's slow manual mode for SimHub's Manual control and Hop-in position**
(on by default) moves the platform slowly when you use SimHub's **Manual control** or
**Hop in**, so heave holds and nothing lunges.

SimHub saves these settings when you close **Platform Configuration**.

## Motion effects

The **Motion effects** section has an **Intensity (%)** and **Smoothness (%)** for **Pitch**,
**Roll**, **Heave**, **Acceleration pitch**, **Acceleration roll** and **Road detail**, plus an
intensity for **Engine vibration** and **Tactile feedback**. These are the same as Motion
Manager's sliders.

![The lower half of the HMA150 panel: VR motion compensation, motion effects and lighting](/docs/images/HMA150-platform-configuration-2.webp)

- They shape the controller's own cueing, so they matter most with the **Game telemetry**
  source. **Engine vibration** and **Tactile feedback** set the controller's engine
  vibration with either source.
- Click **Apply** to send them. You can change them while motion is running.
- They're saved **per game** in the active AZOM profile, like the rest of AZOM's settings.

Have a Motion Manager preset you like? Load it from AZOM's **Import** tab, the same way as
a Pit House preset. See [Import a Profile](/guides/import-a-profile/).

## VR motion compensation

SimHub's VR motion compensation needs to know where the rig pivots. A 6DOFs Bypass
platform gives SimHub no rig measurements, so AZOM supplies them:

1. Make sure the actuator distances from step 7 are set.
2. Enter **Front actuators to seat centre (mm)**: the distance from the line of the front
   actuators back to the centre of the seat.
3. Enter **Seat bottom above floor, platform parked (mm)**: the seat's height with the
   actuators fully retracted.
4. Click **Apply**. The panel shows the resulting pivot, measured from the seat.

**Compensate the angles the platform is driven to** (on by default, **SimHub Motion
profile** source only) gives SimHub's compensation the pitch, roll and heave the platform
is actually sent, after AZOM's limits, rather than the profile's raw pose.

Turn compensation itself on in SimHub under **Motion › VR Motion compensation**.

## Lighting

Set the platform's **Brightness (%)** and click **Apply**. Below it, change the colour of
each lighting zone with **Change**. Lighting is written to the controller.

## Running motion

Click **Enable motion** (top left of **Platform Configuration**). SimHub shows the platform
as *Starting* while the controller runs its travel self-check and enters its running mode.
The panel's **State** then reads **Running**.

- **It won't lift when SimHub opens.** SimHub's default is to restore motion if it was on
  when SimHub closed. AZOM switches the HMA150 setup to **Always start with platform
  disabled** once, so the platform waits for you to enable it. To change that back, use
  **Platform auto-activation on SimHub startup** under **Platform and Controllers**.
- **Switching games doesn't drop the platform.** It stays up while SimHub changes game.
- **Disabling motion** parks the platform and puts the controller in standby. Once motion
  is off and the HMA150 settings are closed, AZOM releases the controller's port, so Motion
  Manager can use it again.

## Troubleshooting

- **Can't pick the MOZA HMA150 controller?** Set the platform type to **6DOFs Bypass**
  first (step 2). SimHub only offers the controller after that.
- **No MOZA - HMA150 in the Presets list?** AZOM hasn't detected the Motion Controller.
  Check power and USB, then check that it's listed in the diagnostic report on the
  [Help tab](/guides/diagnostics-and-bug-reports/).
- **AZOM still says the HMA150 isn't added?** SimHub runs one Motion setup at a time. Make
  sure the active one is the 6DOFs Bypass setup with the MOZA HMA150 controller, and that
  the controller is enabled in its list.
- **Problems in the panel:**
  - *Actuator port N has no corner assigned* or *uses corner X, which is already
    assigned*: fix the corner drop-downs and run the port self-test.
  - *N of M actuators connected*: check the actuator cables and the platform's power.
- **State shows Fault?** The controller reported a fault, and the reason follows it. SimHub
  shows the same reason as *Motion controller fault*.
- **SimHub says "Output connection failure"?** Click the message to reconnect. If it keeps
  happening, file a report from the [Help tab](/guides/diagnostics-and-bug-reports/).
