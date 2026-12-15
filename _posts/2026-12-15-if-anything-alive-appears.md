---
layout: post
title:  "If Anything Alive Appears, It Built Itself From the Rules"
date:   2026-12-15 00:15:00 -0000
categories: rust simulation chemistry
---

khem is a personal project I build for fun, and the rule I gave it at the
start is the whole point: the runtime has no concept of a cell, a
genome, or reproduction. It knows atoms, bonds, and thermodynamics. If
anything alive ever appears in one of its worlds, it built itself from
the rules, and I will have had nothing to do with it.

## What it actually is

A khem world is space filled with atoms: ten real elements (H, C, N, O,
P, S, Si, Fe, Na, Cl) carrying their real valences, masses, and
electronegativities. Bonds form and break by Boltzmann probabilities
against tables of real bond energies, steered by VSEPR geometry.
Temperature, pressure, and UV fields evolve; vents heat the seafloor,
sunlight the surface. It runs today -- one command streams a live
primordial pond to stdout, one JSON event per line.

You seed a world with anything buildable from atoms and bonds: a beaker
of molecules with no life in it, an RNA strand inside a lipid vesicle,
a whole cell. Then you let it run. Nobody knows whether evolution will
take hold in a thing like this. That is the experiment, and it is a
genuinely open one.

## The fidelity trick

It is tempting to build a "real" physics engine here, and that way lies
never shipping. khem's philosophy is the opposite: mimic the real world
as closely and as cheaply as possible. From the outside the simulation
should act like a high-end physics simulator; under the hood it is
cheap calculations and shortcuts, tuned until the systems behave, in
essence, like the real ones. The payoff is speed: billion-tick
experiments run on a laptop.

## Discipline, because fun without discipline is a toy

- **Pure Rust, zero dependencies.** Two crates, MIT license.
- **Deterministic by construction.** Same seed, byte-identical run.
  When something interesting happens, it happened for a reason I can
  replay.
- **One JSON event per line is the whole output contract.** Stream it,
  grep it, chart it, build a viewer on it. The engine never grows a GUI.
- **A language for matter.** `.kem` is a Verilog-style hardware
  description language where "hardware" means molecules: worlds compose
  bottom-up from element to molecule to strand to cell, and the
  standard library ships water, nucleotides, lipids, a vesicle, and a
  cell.
- **A measured gate ladder.** Nothing gets claimed on top of the
  substrate until the substrate passes gates: K1 stability, K2
  self-assembly, K3 replication, K4 variation, K5 selection. The K1
  gates closed in 2D -- the pond's thousand waters hold intact under
  bombardment, the free-atom beaker settles to a stationary
  molecule-size distribution -- and the 3D port is now re-climbing the
  same ladder, one gate per commit.

## Why do this for fun

Because the question is real and nobody has answered it. Whether the
step from chemistry to biology needs anything more than chemistry --
that is one of the best open questions there is, and you can hold a
small piece of it in a terminal window. I get to poke at it on evenings
and weekends, with full determinism and honest gates, and when the
answer is "nothing happens," the runtime tells me so one JSON line at a
time.

Code: [github.com/funkybooboo/khem](https://github.com/funkybooboo/khem)
