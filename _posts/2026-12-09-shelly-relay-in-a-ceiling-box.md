---
layout: post
title: "A smart relay in the ceiling box for a room with no wall switch"
description: "Wiring a Shelly 1 Mini Gen4 directly in a ceiling box to control a chandelier in a room with no wall switch."
---

## Summary

With a Shelly smart relay, I was able to control an old light that doesn't have a wall switch.

## The diagram for the wiring

<p><img src="/assets/img/shelly-ceiling/wiring.svg" width="600" alt="Wiring diagram: line hot splices to Shelly L and I, Shelly O to the lamp, neutral spliced to Shelly N and the lamp; SW empty; wireless button paired to the Shelly"><br>
<small>Terminals in the order they appear on the device: SW, O, I, L, N.</small></p>

## My reasons for doing this

Our condo is in an old triple-decker. In the dining room, we found a working ceiling box ready for a light to be installed, but no wall switch for it.

My guess is that there used to be an old pull string chandelier a long time ago, but one of the later owners didn't want to deal with it anymore and switched to the wall lights. Those are nice but not bright enough for dining in the evening.

We really wanted to hang a nice chandelier off the ceiling.

## The process

First, we took down the medallion. We'd assumed it was elegant old sculpted plaster. Here's Katie laughing her ass off about it upon touching it and realizing it's a plastic piece of crap.

<p><img src="/assets/img/shelly-ceiling/katie-collage.jpg" alt="Five photos in a row: Katie pointing at the ceiling medallion, looking up at it laughing, reaching up to take it down, laughing, and doubled over laughing"></p>

Here's what was hiding behind it:

<p><img src="/assets/img/shelly-ceiling/box-open.jpg" width="300" alt="The open ceiling box under the medallion: crossbar with threaded stem, paint-covered braided wires, a crimped splice and a yellow wire nut"></p>

The wiring isn't ancient knob-and-tube. I had an electrician come over to evaluate it, and he said it's modern enough, grounded, and fine for a light.

The electrician helped look for a wall switch with a tone tracer and we found none. Maybe the past owner reused it for the wall lights.

Changing anything about the wiring would be a pain in the ass, since our walls are lath and plaster.

Simple solutions we declined that might work for others:

1. Any light that takes a single standard bulb: use a smart bulb
2. Remote-controlled lights (there are some on Amazon)
3. Pull string lights

We installed this beautiful chandelier in the end, and for us it was worth the smart relay installation effort.

<p><img src="/assets/img/shelly-ceiling/chandelier.jpg" width="400" alt="The finished chandelier: gold branches hung with crystal leaves, mounted on the ceiling medallion, lit up in the green dining room"></p>

## Parts

| Part | Why |
| --- | --- |
| Shelly 1 Mini Gen4 | Small relay that fits in a ceiling box, with Wi-Fi, Bluetooth and Zigbee |
| Shelly BLU RC Button 4 ZB | Wireless wall button, no wiring |
| WAGO 221 lever connectors | Splice more wires, more compactly, than wire nuts |
| Porcelain keyless lamp socket + cord | For the bench test |
| Crimp connectors + crimping tool | Crimp wires together for a secure connection |

## Bench test first

I built a test circuit with a keyless socket. I paired the button and checked that the light switched, that the app saw the relay, and that the button worked.

<p><img src="/assets/img/shelly-ceiling/bench-angle.jpg" width="300" alt="Bench test at an angle, showing the jumpers from the hot WAGO into the Shelly"></p>

## The real box

**Safety warning**: Turn off the breaker, confirm the wires are dead with a tester.

The ceiling was less tidy than the bench. I had to switch to bigger WAGOs.

<p><img src="/assets/img/shelly-ceiling/ceiling-box.jpg" width="300" alt="Shelly 1 Mini Gen4 hanging from an old metal ceiling box, with WAGO connectors and a capped old wire"><br>
<small>Ignore the wire with the orange cap, that's a dead one from the old owner.</small></p>

## How it's held up

Both the BLU button and the Wi-Fi connect to the Shelly no problem despite the metal box.

<p><img src="/assets/img/shelly-ceiling/wall-button.jpg" width="250" alt="The Shelly BLU RC Button 4 ZB mounted on the wall where a light switch would be"><br>
<small>The wireless button on the wall, where a switch would normally go.</small></p>

<!-- TODO(Anton): add the Reddit thread URL below and remove the comment markers to show this line.
<hr>
<p>Questions or comments? Let's discuss it <a href="REDDIT_URL">on Reddit</a>.</p>
-->
