---
layout: post
title: "A smart relay in the ceiling box, no wall switch required"
description: "Wiring a Shelly 1 Mini Gen4 directly in a ceiling junction box, for old lights whose wall switches are long gone."
---

My condo is in an old triple-decker. Somewhere along the way, a previous owner removed the wall switches for a couple of ceiling lights. The wiring is still live up in the ceiling boxes, but there is nothing on the wall to turn the lights on or off.

The obvious fixes didn't appeal to me. Smart bulbs lock you into a bulb and an app. Running a new switch leg through plaster walls is a big job. What I wanted was a switch that lives in the ceiling box itself.

Smart relays like the Shelly do exactly that, but every guide and video I found puts them behind a wall switch. I couldn't find a single write-up for the case where there is no switch at all. So here's mine.

## The idea

A relay doesn't care where it's mounted. It needs line (hot), neutral and a load to switch. The switch input is optional. So the relay can sit in the ceiling box, with power going in and the light hanging off its output. For control, there's a battery-powered wireless button stuck to the wall where a switch would normally be.

**Parts**

| Part | Why |
| --- | --- |
| Shelly 1 Mini Gen4 | Small relay that fits in a ceiling box, with Wi-Fi, Bluetooth and Zigbee |
| Shelly BLU RC Button 4 ZB | Wireless wall button, no wiring |
| WAGO 221 lever connectors | Easy to redo splices in a crowded box |
| Porcelain keyless lamp socket + cord | For the bench test |

## The one non-obvious bit: L *and* I

The Shelly 1 Mini's relay is a **dry contact**. The relay closes a circuit between `I` (in) and `O` (out), and `L` only powers the Shelly's own electronics. Unlike some relays, the module doesn't feed `L` to the output internally.

So hot has to go to **both** `L` and `I`. I used a 3-port WAGO with the incoming hot and two short jumpers. `O` goes to the light's hot, and the neutrals are spliced together with a jumper to `N`. `SW` stays empty.

<figure class="diagram">
  <img src="/assets/img/shelly-ceiling/wiring.svg" alt="Wiring diagram: line hot splices to Shelly L and I, Shelly O to the lamp, neutral spliced to Shelly N and the lamp; SW empty; wireless button paired to the Shelly">
  <figcaption>Terminals in the order they appear on the device: SW, O, I, L, N.</figcaption>
</figure>

## Bench test first

Before getting on a ladder, I built the whole circuit on a table: a cord, a porcelain keyless socket, two WAGOs and the Shelly. I paired the button and checked that the light switched, that the app saw the relay, and that the button worked. It's much easier to sort out pairing or a wiring mistake at a table than with your arms over your head.

<div class="photos">
  <figure><img src="/assets/img/shelly-ceiling/bench-top.jpg" alt="Bench test from above: cord, two WAGO connectors, Shelly 1 Mini Gen4 and a porcelain lamp socket"></figure>
  <figure><img src="/assets/img/shelly-ceiling/bench-angle.jpg" alt="Bench test at an angle, showing the jumpers from the hot WAGO into the Shelly"></figure>
</div>

The white wire with black tape is the cord's hot, re-marked so it's never mistaken for a neutral.

## The real box

The ceiling was less tidy than the bench. The old metal box had more cables than I expected: the feed, a cable continuing on to another part of the circuit, and an old pair left over from the removed switch, which had already been capped off. Before anything got connected, my electrician and I worked out which conductors were which, using continuity checks and live voltage readings. Be careful with readings on a disconnected wire: a "floating" conductor can show a ghost voltage of a few volts that means nothing.

Once the feed hot and neutral were identified, the install matched the bench test, with bigger WAGOs to take the extra conductors.

<figure>
  <img src="/assets/img/shelly-ceiling/ceiling-box.jpg" alt="Shelly 1 Mini Gen4 hanging from an old metal ceiling box with cloth-insulated wiring, WAGO connectors and a capped old wire">
  <figcaption>The old cloth-insulated wiring, the capped leftover from the switch loop, and the Shelly before it's tucked in.</figcaption>
</figure>

## Things to check in your own box

- **Neutral.** Ceiling boxes almost always have one, but confirm it. Without a neutral you need a no-neutral relay instead, like the Shelly 1L.
- **Room.** Ceiling boxes are often shallow. The Mini variants exist for this reason, and an extension ring can buy you depth.
- **Old wiring.** Cloth insulation gets brittle. Bend it as little as you can and look closely before reusing it.
- **Metal box, wireless device.** A steel box can weaken Wi-Fi. Keep the Shelly near the open side of the box if you can.
- **Ratings.** The Shelly 1 Mini Gen4 is rated 8 A. That's plenty for lighting, but check it against your load.

<!-- TODO(Anton): add a short "How it's held up" section — Wi-Fi reliability from inside the metal box, how the BLU button has been, anything you'd do differently. -->

> **Safety:** this is mains voltage. Turn off the breaker, confirm the wires are dead with a tester, and if you aren't sure which conductor is which, stop and get an electrician. I'm a software engineer, not an electrician, and I had one helping on the real install.
