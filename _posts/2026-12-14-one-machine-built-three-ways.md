---
layout: post
title:  "One Machine, Built Three Ways Before I Touch a Breadboard"
date:   2026-12-14 20:00:00 -0000
categories: electronics digital-logic simulation
---

Ben Eater's 8-bit breadboard computer is one of the best things on the
internet: a complete CPU built from 53 TTL chips and a few hundred jumper
wires, with every bus line blinking in plain view. It is also famously
fragile. One loose jumper and you are debugging the whole machine by hand,
chip by chip.

So I made myself a deal before ordering the breadboards: build the entire
machine three other ways first. If the design is wrong, I want to find out
in a simulator, not with a multimeter at 2am.

## The three builds

- **Wiring, in [Digital](https://github.com/hneemann/Digital).** The
  complete machine drawn pin-exact in a logic simulator, checked against
  Ben's own KiCad project. Every wire in the repo exists because it is in
  his schematics.
- **The machine, in a browser.** A from-scratch emulator: every module,
  lamp, and switch laid out like the Digital build. No build step, no
  backend, just HTML, CSS, and JavaScript. It powers on the way the real
  one does -- empty RAM, clock ticking.
- **The breadboards, rehearsed in
  [Crumb](https://crumb.breadboard.cc/).** Same machine, module by
  module, in the breadboard simulator. The clock module is done; the rest
  is queued behind the wiring.

## One contract, three builds

The part I am most happy with is that no build gets to be special. All
three run the same control-ROM images, generated from one script, and the
same program gallery. Every program's expected output is frozen in a
verify script, and every build has to pass the same checks before I call
it working. When the emulator and the simulated wiring disagree, one of
them is lying, and the contract tells me right away.

There is also exactly one way to load a program: the front panel. The
dipswitches, RESET, and then the display counts. No magic backdoor into
RAM, because the real machine won't have one either.

## Small machine, real engineering

The fun part of an 8-bit machine is that you can hold the whole design in
your head, which means you can change it on purpose. Ben's control unit
gives every instruction six cycles, three of them work steps. Mine resets
the microstep counter two steps later, so instructions run eight cycles
with five work steps -- room for longer instructions, and on hardware it
costs one wire.

His instruction set also leaves five opcode slots undefined, which a
machine running his ROM images executes as NOPs. Mine fills all five.

## Status

The wiring is verified, the emulator runs the gallery, and the Crumb
build is climbing module by module. Real breadboards when the simulator
runs out of ways to say no.

Code: [github.com/funkybooboo/8bit-computer](https://github.com/funkybooboo/8bit-computer)
Original design and the best tutorial series on the internet:
[eater.net/8bit](https://eater.net/8bit)
