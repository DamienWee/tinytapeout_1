# TinyBeat — Music-Reactive Pattern Generator

## How it works

TinyBeat is a small digital circuit designed using Wokwi logic gates for fabrication through Tiny Tapeout.

The circuit generates four-bit digital patterns using a linear-feedback shift register (LFSR).

It has two operating modes:

**Mode 0 — Direct Input Mode**

When input `ui[4]` is LOW, output bits 0–3 follow input bits 0–3.

This mode allows external electronics to supply patterns directly.

**Mode 1 — Pseudo-Random Pattern Mode**

When input `ui[4]` is HIGH, output bits 0–3 display the LFSR state.

The LFSR uses four D flip-flops and XOR feedback to produce a repeating sequence of pseudo-random-looking patterns.

The clock advances the sequence, while reset initializes the circuit to a nonzero state.

The circuit is intended to be used with an ESP32-S3 microcontroller, microphone, and 16×2 I²C LCD.

The ESP32 will eventually analyse music and translate the chip's output into animated LCD patterns.

## How to test

1. Open the Wokwi project: https://wokwi.com/projects/482648705778963457
2. Start the simulation.
3. Set DIP switch 5 OFF to select direct-input mode.
4. Change DIP switches 1–4 and observe the output segments.
5. Set DIP switch 5 ON to select pseudo-random mode.
6. Press RESET.
7. Advance the clock using the Step button.
8. Observe the changing output patterns.

The seven-segment display is used to visualize output bits, not decimal numbers.

## External hardware

The intended final system uses:

- ESP32-S3-DevKitC-1 microcontroller
- Digital microphone (to be selected)
- SGBotic E320803 16×2 I²C LCD
- Tiny Tapeout demonstration board
- Appropriate power supply and interface wiring

The ESP32 and LCD integration is currently a separate prototype.

## Current limitations

The chip does not directly process microphone audio.

The direct-input mode is not a frequency-based audio equalizer.

The pseudo-random generator is deterministic rather than truly random.

Physical fabrication and silicon operation have not yet been verified.
<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Explain how your project works

## How to test

Explain how to use your project

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
