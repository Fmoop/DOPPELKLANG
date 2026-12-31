# DOPPELKLANG

Two voices. New harmonies. More character.

DOPPELKLANG is a free dual pitch effect for standalone MPC and Force. Add harmonies,
shift a sound up or down by octaves, or use small detune offsets for a fuller sound.
Ring and Phase crossmodulation take the two voices into more unusual textures.

![DOPPELKLANG interface](docs/screenshots/doppelklang.png)

- Two pitch voices with independent pitch and level controls.
- Up to three octaves up or down, plus fine detune.
- Blend the original signal with both voices.
- Ring and Phase crossmodulation for sound design.
- 14 included presets, a pedal-style touchscreen page and Q-Link control.
- Stereo processing and an on-screen effect footswitch.

## Tested on hardware

FMooP reports testing version 0.1.1007 on Akai Force and MPC One Gen 2 with
firmware 3.11.0 on 31 December 2026. Other device and firmware combinations
have not been confirmed for this release. These reports are recorded in `tested.json`.

## Install

Download `DOPPELKLANG-0.1.1007-mpc-sdk.zip` from this repository's release.
Unzip it and copy the complete `FMooP - VST - DOPPELKLANG` folder into
`VST2 Plugins` at the root of your SD card, USB drive or internal drive.
Back up an existing DOPPELKLANG folder before replacing it.
Enable External Plugin Support under Preferences > Enhancements, then load
DOPPELKLANG as an insert effect. Restart the device if it is not listed.
The package contains both Gen1/Force and Gen2 builds. Manual folder installation
requires MPC OS 3.10.1 or later. Hardware testing was on 3.11.0.

## Play

Drag the knobs or use Q-Links. Tap a displayed value to edit it. Select a preset
in the host, or adjust the levels and pitch of each voice. RING/PHASE changes
the modulation character. The footswitch turns the effect on or off.
PRESET indicates an included preset, and LIVE indicates an edited sound.
Fine detune and glide settings are available through the host's parameter controls.

For live inputs, allow for the processing delay of about 43 ms at 48 kHz.

## Licence and support

DOPPELKLANG is closed-source freeware by FMooP. See `LICENSE` for permission
to use it and for Open MPC to convert and distribute catalog packages.
The MPC Plugin SDK is used under the MIT licence. Its notice and the notices
for fonts used in the rendered interface are included in the download.
No third-party ROMs, firmware, audio samples or recorded music are bundled.

Report problems through this repository's Issues tab. Include the DOPPELKLANG
version, device, firmware, preset and a short description of what happened.

