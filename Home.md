

# Exponential Envelope Development
## Introduction
As of V2.15 the envelope generators on the TSynth utilize linear ramps for each state. The development of an exponential envelope generator was undertaken to provide at least an experimental platform to use and evaluate a wider range of envelopes.

The goals of this development are: 

1. Retain backward compatibility with previous linear envelope generator.
1. Retain delay and hold functionality
1. Provide isSustain() function using same delay parameter although transition from decay to sustain is arbitrary.
1. Provide means to switch control between the original ramp and new exponential generators for filter and amplitude.
1. Control of attack shape (positive and  negative curvature).
## Implementation
The envelope object is a modification of PJRC's effect_envelope.cpp source code. The AudioEffectEnvelope class is redefined as AudioEffectEnvelopeTS as the AudioSynthWaveform and AudioSynthWaveformModulated classes are redefined.
The addition of the public function setEnvTyp(int8_t) has been added to allow control of the attack curve.
This signed integer is a direct multiplier in the exponential term. The curve is constrained to have the attack endpoints start at 0 and end at 1.0 (normalized) in the specified attack time.
The curve values are restricted from -8 through +8. Any other value (-128 default)  sets operation to the original linear envelope.
The amplitude and filter envelopes have separate settings and are accessed through the Settings menu.

The curves are generated using 32 bit integer math (32x32 -> 64 shifted to 32) with impulse invariant derived difference equations of the form y(n+1)=k1*y(n)+k2. The constant terms k1 and k2 are calculated with double float calls only when the controls are change and are outside of the audio loop.

TODO:
1. Consolidate linear and exponential class variables with unions to save some RAM.
1. Evaluate range of useable curve parameters and reduce if possible.
1. Evaluate how so store settings. Currenty stored in EEPROM settings. Should it be a patch setting?
1. Determine mapping of linear time settings to exponential time constants . Exponential time constants are set to 1/2 of the linear time settings as a 1 to 1 mapping seemed too long (one time constant => 63.2% of reaching target, currently 2 time constants reaching 86.5% of target in set time interval)
1. Possibly put the macros supporting #define FOR_EACH_OSC(CMD) into a separate include file since they are now used in settings.h along with the main file. Currently they are duplicated. Perhaps there is an alternative for setting the parameters. 

## Original Envelope
The TSynth currently can only generate linear envelopes for both the amplitude and filter control.
The following oscilloscope picture shows an example of the linear ramp envelope generator.

<a href="url"><img style="margin: auto" src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_linear.jpeg"  height="300" width="500" ></a>

At the least I did not like the sound of the release. It was not natural as the volume dropped off too quickly.
## Exponential Envelope
The envelope generator under development generates the following curves:

<a href="url"><img style="vertical-align:middle" src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/exponential_envelope_curves.png" height="300" width="500" ></a>

The oscilloscope pictures below show the TSynth output with exponential envelope set to various attack curve settings. All other parameters are the same in each picture.
| Linear Attack |
|:---:|
| <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_0.jpeg"  height="300" width="500" ></a> |
Curve Parameter=0 |

| Negative Curvature Attack | Positive Curvature Attack |
|:---:|:---:|
| <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_n1.jpeg"  height="300" width="500" ></a> | <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_p1.jpeg"  height="300" width="500" ></a> |
Curve Parameter = -1 | Curve Parameter=+1 |
<a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_n2.jpeg"  height="300" width="500" ></a> | <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_p2.jpeg" height="300" width="500" ></a> |
Curve Parameter = -2 | Curve Parameter=+2 |
<a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_n2.jpeg"  height="300" width="500" title="hoo"></a> | <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_p2.jpeg"  height="300" width="500" ></a> |
Curve Parameter = -4 | Curve Parameter=+4 |
<a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_n4.jpeg"  height="300" width="500" ></a> | <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_p4.jpeg" align="bottom" height="300" width="500" ></a> |
Curve Parameter = -6 | Curve Parameter=+6 |
<a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_n6.jpeg"  height="300" width="500" ></a> | <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_p6.jpeg"  height="300" width="500" ></a> | 
Curve Parameter = -8 | Curve Parameter=+8 |
<a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_n8.jpeg"  height="300" width="500" ></a> | <a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_p8.jpeg"  height="300" width="500" ></a> |

