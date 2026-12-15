# Changelog

## 1.4.0 (2026-12)
- Bigger buttons, easier to tap: every button, preset and switch on the screen is now at least 48 pixels each way (the size Akai recommends), and a switch now flips wherever you touch its box, its name included.
- Control names under knobs and switches are bigger (22 px) and easier to read from arm's length.
- Built and checked with Akai's MPC Plugin SDK 1.2.
- The sound, the Q-Links, your USER slots and saved projects are unchanged.
- MPC Sample: works as a Knob FX (firmware 1.4.0 or later, Custom Plug-In Support on). Knobs: Effect, Mix, Output. With SHIFT: Cutoff (FILTER), Bits (CRUSH), Dust (DUST noise).

## 1.3.0 (2026-11)
- New **Hi-Fi** look (the fifth on the LOOK selector, from PotentialBox): walnut cheeks, a brushed charcoal faceplate, raised panels, domed knobs lit in the plugin's colour, moulded cream keys and green glass displays.
- The LOOK selector now has five looks: Print Plate, Night Rack, Colour Block, Vintage and Hi-Fi.

## 1.2.0 (2026-11-15)

- A fourth look, **Vintage** (Potential1200's late-80s drum-machine look), on the LOOK keys.

## 1.1.2 (2026-11-14)
- **Fixed: SAVE, then a USER slot, saved nothing.** One touch on the SAVE button reaches the plugin as two quick flips (on, then straight back off), so SAVE switched itself off before you tapped a slot. The second flip is now ignored: SAVE stays lit ("NOW TAP A SLOT") until you tap a slot, empty or full. Tap SAVE again to cancel.
- Sound, controls, saved projects and your USER slots are unchanged.

## 1.1.1 (2026-11)
- **Lighter on the CPU, without the spikes.** 1.1.0 measured 10.9 % of an audio block (99th percentile) and 28 % at worst on an MPC One. Almost all of that came from one thing: switching to ECHO cleared its 3-second (1 MB) echo memory in a single audio block. Grit now marks the old echo as silent instead of clearing it, so switching effects costs next to nothing. Re-run TEST in MPC TOOLS to see the new figure.
- KILL does a quarter less work (its two crossovers share their first filter stage), RING turns its tone with a rotating phasor instead of a sine every sample, and CHOP keeps its own position instead of recalculating it every sample.
- **The sound is the same.** DUST, CRUSH, FILTER, KILL and ECHO give bit-for-bit the same output as 1.1.0 (checked sample by sample, including switching between effects); RING and CHOP differ by rounding only, far below hearing. Controls, presets and saved projects are unchanged.

## 1.1.0 (2026-11)
- **USER presets.** A new USER page with 8 slots: tap **SAVE**, then a slot, to keep the sound you have now; tap a slot to bring it back. Filled slots read USER 1 to USER 8, empty ones EMPTY, and the slot you loaded last is lit. No typing.
- The slots are kept in a file beside your VST2 Plugins folder (`PotentialSuite Presets/PotentialGrit.txt`), so every project and every copy of the plugin sees the same slots, and updating the plugin keeps them.
- Use the same slot number in PotentialPatina, PotentialPunch, PotentialHeat and PotentialBleed to keep a chain of your own.
- **MANUAL page.** The plugin's manual is now on the MPC's screen: tap **MANUAL**, then the page buttons along the top (what it does, the controls, presets, the FX chains and their insert order, USER presets). The full PotentialSuite manual is on the [PotentialSuite page](https://github.com/PotentialBreakfast/potential-plugins).
- Ten parameters were added at the end of the list (Save User Preset, User 1 to User 8, Manual Page); saved projects open as before.

## 1.0.1 (2026-11)
- Much lighter on the MPC's CPU: DUST's compressor and wobble, FILTER and RING now do their heavy maths every few samples instead of every sample, and the saturation uses a fast curve. Version 1.0.0 measured 13% on an MPC One; this should be a fraction of that. Re-run TEST in MPC TOOLS to see.

## 1.0.0

First release: seven lo-fi effects on pads (DUST, CRUSH, FILTER, KILL, ECHO, CHOP, RING), each with its own settings, crossfaded switching, MIX and OUTPUT, ROLL (MILD / MEDIUM / WILD), presets, the four FX chain presets, and the Print Plate, Night Rack and Colour Block looks.
