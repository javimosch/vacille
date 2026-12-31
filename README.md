# vacille

Active ragdolls for Godot 4: humanoid characters that keep their balance, step to catch themselves,
protect themselves as they fall and get up again. A C++ extension that drives your own rigged character.

From 0.3.0, dismemberment is there as an opt-in, off by default: arms, legs and the head, with bleeding and a tourniquet.

**Free for noncommercial use. Commercial use needs a licence: javi@intrane.fr**

Part of [Machin Technologies](https://machin-technologies.intrane.fr).

## Download

[Latest release](https://github.com/javimosch/vacille/releases/latest): Godot 4.5 or newer (tried on 4.7.2), Linux x86_64,
glibc 2.34 or newer. No Windows or macOS build yet.

Unzip it into your project so you get `addons/vacille/`, then follow `addons/vacille/README.md` for the
physics settings it needs (Jolt at 120 Hz).

## The C++ core, without Godot

Each release from 0.2.0 also has `vacille-VERSION-core.zip`: the character as plain C++17 headers, for your own
engine or physics. It has slopes, climbing with the hands, holding the straps of a load, and the step planning and
limb IK as plain functions. Those are not in the Godot node yet. Its `README.md` says how to use it.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): personal, hobby, study and other noncommercial use is free.
This is not open source. The core headers come with each release under the same licence; the source of the Godot extension is not published.

**Commercial use needs a licence.** That includes using vacille in a commercial project. You may evaluate
it commercially for 30 days without one. To buy, pay 99 EUR once for a business of up to 10 people, covering all the Machin Technologies commercial tools: [price and licence terms](https://machin-technologies.intrane.fr/#terms). Larger companies: **javi@intrane.fr**.
