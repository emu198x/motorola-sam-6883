# motorola-sam-6883

The Motorola MC6883 synchronous address multiplexer, as a Rust crate you can
use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-motorola-sam-6883`](https://github.com/emu198x/motorola-sam-6883/tree/main/crates/emu198x-motorola-sam-6883) | [crates.io](https://crates.io/crates/emu198x-motorola-sam-6883) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Dragon 32 and 64 use it.

## What it models

The crate models the SAM's write-only set and reset addresses at
`$FFC0`-`$FFDF`. Even addresses clear the selected latch and odd addresses set
it. It keeps these latches:

- **Video mode:** the VDG mode bits V0 to V2.
- **Display offset:** the bits F0 to F6, which the crate also reports as the
  byte address where the VDG starts reading display memory.
- **Page select:** P1.
- **CPU rate:** R0 and R1.
- **Memory size:** M0 and M1.
- **Type select:** TY.

The crate holds and reports the latches. The machine reads them and acts on
them. The chip owns no bus and makes no callbacks.

The source describes one MC6883 and does not distinguish silicon revisions. I
have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_motorola_sam_6883::Sam6883;

let mut sam = Sam6883::new();
sam.write(0xFFC9); // set display offset bit F1
assert_eq!(sam.display_base(), 0x0400);
```

The [API documentation](https://docs.rs/emu198x-motorola-sam-6883) is on
docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/motorola-sam-6883/blob/main/crates/emu198x-motorola-sam-6883/src/lib.rs).
They cover the reset state, setting and clearing latches from even and odd
addresses, decoding the mode, page, rate and memory-size latches, restoring
state from a snapshot, and ignoring writes outside the SAM range.

| Area | Checked against |
|---|---|
| Whole crate | No test or source comment names a data sheet, a reference emulator or a recording. |

The `display_base()` doc comment gives one expected value: F1 set and the other
F bits clear selects `$0400`, the Dragon BASIC text screen after reset. No
test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amotorola-sam-6883),
where this chip's issues carry the `chip:motorola-sam-6883` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

The source says the crate "starts with the latches needed for Dragon ROM
bring-up", and lists the ones above. Nothing more specific is recorded as
deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the chip's revision if you know it, include the program or register
sequence, and say what real hardware does and how you know: a data sheet page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/motorola-sam-6883/blob/main/crates/emu198x-motorola-sam-6883/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
