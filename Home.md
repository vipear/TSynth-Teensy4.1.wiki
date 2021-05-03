# Exponential Envelope Development
As of V2.15 the envelope generators on the TSynth utilize linear ramps for each state.
This limits the 

The goals of this development are: 
1. Retain backward compatibility with previous linear envelope generator.
2. Provide means to switch control between the original ramp and new exponential generators for filter and amplitude.
3. Control of attack shape (positive and  negative curvature.

# Original Envelope
The TSynth currently can only generate linear envelopes for both the amplitude and filter control.
The following oscilloscope picture shows an example of the linear ramp envelope generator.





 <a href="url"><img style="vertical-align:middle" src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_linear.jpeg" align="bottom" height="300" width="500" ></a>

At the least I did not like the sound of the release. It was not natural as the volume dropped off too quickly.
The envelope generator under development is shown in the following figure.

<a href="url"><img style="vertical-align:middle" src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/exponential_envelope_curves.png" align="bottom" height="300" width="500" ></a>

The oscilloscope pictures below show the TSynth output with exponential envelope set to various attack settings.
| Linear Attack |
|:---:|
<| a href="url"><img src="https://github.com/vipear/TSynth-Teensy4.1/blob/6a533ff58136686a4bbabce70d4736c5268fb616/pics/env_exp_0.jpeg" align="bottom" height="300" width="500" ></a> |
Cure Parameter=0 |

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

