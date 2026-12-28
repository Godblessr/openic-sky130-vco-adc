# VCO-ΔΣ ADC

[Design report PDF](./docs/B22-VCO-ADC-Design-Report.pdf) · [中文报告](./report.md) · [中文 PDF](./docs/B22-VCO-ADC-Technical-Report-ZH.pdf)

Design report for a 1.8 V second-order VCO ADC with on-chip sinc³ CIC

SKY130A · B22 · Post-layout simulation · 2026-12-28 · Godblessr

The B22 converter covers a 50 kHz band and delivers 15-bit PCM at 312.5 kS/s. With the extracted core, the decimated output reaches 82.927 dB SNDR at 14.6484 kHz and 81.266 dB at 9.7656 kHz. Increasing the ring load from B21 reduced the low-voltage overload peak from 15.541 to 14.084 MHz at a cost of less than 0.9 dB at either tone. In the fast corner, 13 of 14 capture paths switched during the original 800 ns test.

**Table 1**  Conversion at 1.80 V, 27 °C, TT with a 0.30 V peak differential input

| Quantity | 14.6484375 kHz | 9.765625 kHz |
| --- | ---: | ---: |
| Published CIC SNDR | 77.2 dB | 79.5 dB |
| B22 raw SNDR, rectangular window | 75.670 dB | 77.213 dB |
| B22 CIC SNDR | 82.927 dB | 81.266 dB |
| CIC SNDR relative to paper | +5.727 dB | +1.766 dB |
| CIC HD2 / HD3 | -100.846 / -84.247 dBc | -87.631 / -84.120 dBc |
| SNDR including estimated input noise | 77.500 dB | 76.956 dB |

**Table 2**  Power and signal levels at 1.80 V, 27 °C, TT

| Quantity | B22 | Measurement |
| --- | ---: | --- |
| Modulator power | 289.924 µW | Output drivers excluded |
| Full chip, PCM | 561.882 µW | 16 outputs at 1 pF each |
| Full chip, bypass | 588.316 µW | Same load, CIC clock stopped |
| Differential input noise | 23.893 µV RMS | Integrated from 100 Hz to 50 kHz |
| Noise-limited SNR | 78.967 dB | Differential sine, 0.30 V peak |
| Dynamic range | 85.045 dB | Differential sine, 0.604 V peak |
| Input common mode | 0.90 V | 500 Ω in series with each input |

**Table 3**  Timing, operating points and layout

| Quantity | B22 | Scope |
| --- | ---: | --- |
| Clock / decimation | 20 MHz / 64 | One output every 3.2 µs |
| CIC SNDR across eight corners | 79.348 to 86.438 dB | Mixed feedback at 14.6484 kHz |
| Ring frequency | 4.981 to 5.026 MHz | Two sides, eight steady-state records |
| Peak ring frequency | 14.084 MHz | Transistor feedback, 1.62 V overload |
| Sustained recovery | 4 of 4 cases | Both rings, each feedback model |
| Minimum static hold slack | 98.164 ps | Fast timing corner |
| DRC / LVS | 0 errors / match | Top-level checks on the B22 layout |
| Top-level dimensions | 161.00 × 225.76 µm | One 1 × 2 tile |

The B22 values come from simulation and physical checks. The two CIC figures exceed the published values. Raw SNDR at the higher tone and second-harmonic rejection at the lower tone fall short. The tone tests use the extracted core and a bit-exact digital filter. Separate 20 µs full-chip runs verify the pins and supply current. B22 has not been fabricated or independently reviewed.

## 1  Circuit

### Analog signal path

Each half of the differential loop integrates the signal twice. The OTA integrates the error between input and feedback. A linear voltage-to-current stage sets the ring frequency, which the oscillator integrates into phase. An active clamp limits the peak frequency during overload. The phase samples serve both feedback and digital conversion.

![Figure 1  Sampled phase readout. The count folds after a half turn. The 15 MHz stress criterion is evaluated separately.](./assets/fig-09.png)

*Figure 1  Sampled phase readout. The count folds after a half turn. The 15 MHz stress criterion is evaluated separately.*

### Phase count and feedback

The Hamming distance between consecutive seven-bit phase words measures the number of transitions per side. The converter subtracts the P count from the N count to obtain a signed value from −7 to +7. The two free-running ring monitors are excluded from the sum. The maximum count per side is seven, regardless of the number of turns between samples.

One ring cycle spans 14 states. With 20 MHz sampling, a 10 MHz ring advances seven steps per sample. Beyond this point the count folds back. This explains why the unloaded schematic is sensitive to ring speed. The 15 MHz clamp limit applies during overload.

### Capture and decimation

In the original circuit the phase difference could change near the accumulator clock edge. B05 retimed the capture path while preserving the feedback timing. B22 retains this interface. The first clock edge after reset captures the word. The next starts accumulation, delaying DRDY by 50 ns.

Three integrators precede decimation and three comb stages follow it. Bypass stops the capture and CIC clocks and routes the 14 sampled phases and two monitors to the outputs.

### Choice of ring load

B05 passed both digital mode checks. At low supply in the slow corner its ring could drift outside the 4.9 to 5.1 MHz band even without an overload. The next revisions changed the bias stack, clamp, current subtraction and integration time constant. B16 limited the peak but its P side averaged 5.196 MHz over the final 5 µs. Peak frequency alone would have missed this failure.

**Table 4**  Nominal core SNDR and overload at SS_LL, 85 °C, 1.62 V

| Revision | 14.6484 kHz | 9.7656 kHz | Peak, mixed / transistor | Both sides relocked |
| --- | ---: | ---: | ---: | --- |
| B05 | 73.130 dB | 73.410 dB | 14.922 / 15.870 MHz | No |
| B16 | 75.264 dB | 74.431 dB | 14.209 / 14.454 MHz | No |
| B21 | 83.798 dB | 81.745 dB | 15.073 / 15.541 MHz | Yes |
| B22 | 82.927 dB | 81.266 dB | 14.073 / 14.084 MHz | Yes |

Both tones use TT, 27 °C, 1.80 V. The last column uses transistor feedback. B21 isolated the ring from the sampler, but its overload peak exceeded 15 MHz in both models. B22 retained the isolation and increased the ring load. SNDR fell by 0.871 and 0.479 dB, respectively.

![Figure 2  CIC SNDR with no added capacitance, 28 shunt capacitors derived from B22 and the full core capacitance network.](./assets/fig-10.png)

*Figure 2  CIC SNDR with no added capacitance, 28 shunt capacitors derived from B22 and the full core capacitance network.*

### Why extraction improves the result

Without added capacitance the N ring advanced more than seven steps on each of the first 25 scored clocks at 14.6484 kHz and the first 310 at 9.7656 kHz. The P ring never crossed that limit. With the extracted capacitances neither side exceeded seven steps on any scored clock.

At 14.6484 kHz, adding capacitance only at the sampler left the N ring at 14.1649 MHz during 10 to 14 µs. Loading only the ring taps reduced it to 7.1264 MHz, close to the extracted 7.1396 MHz. With both sets of shunts, the two full records give 83.060 and 85.002 dB. The shunts overestimate SNDR by 0.133 dB at the higher tone and 3.736 dB at the lower tone. Grounding both ends separately loses the effect of relative motion across a coupling capacitor.

**Choice of load.** An open-loop test on B11 replaced clock coupling with equivalent shunts. The third harmonic of the ring frequency fell from 8,223.8 to 1,641.3 ppm, but 92 extra threshold crossings remained. This test motivated isolating the ring from the sampler. At the selected load, interpolation between the B20 and B21 open-loop periods predicted 4.7184 MHz. The closed-loop runs determined the actual recovery.

## 2  Layout

B22 retains the tile boundary and mirrored analog channels. The digital macro performs synchronous capture and decimation. Adding isolation first caused a spacing conflict, which was resolved before timing extraction. The checks below refer to the same physical revision as the transient results.

![Figure 3  Functional regions and verification scope. The two analog channels are shown schematically without physical detail.](./assets/fig-11.png)

*Figure 3  Functional regions and verification scope. The two analog channels are shown schematically without physical detail.*

**Table 5**  Physical verification of the same B22 GDS

| Check | Result |
| --- | --- |
| Magic full DRC | Zero errors at top level and in the CIC macro, no waivers |
| Netgen LVS | Unique match, 53 of 53 pins, zero property errors |
| Precheck | All 19 checks passed, including the original 16 |
| Core extraction | 1,936 transistors and 4,383 explicit capacitors |
| Full-chip extraction | 10,789 transistors and 34,128 explicit capacitors |
| OpenSTA | 396 checks, minimum setup 21.235 ns and hold 98.164 ps |

Two independent flat Magic extractions gave identical files for each view. A review of extraction warnings found no invalid device areas or perimeters and no nonpositive capacitances. Transistor runs include extracted capacitance. Static timing uses OpenRCX resistance and capacitance. Polygon XOR against the published layout found changes in 28 of 31 layer and purpose pairs.

**Loading at the sampling boundary.** The core and full-chip extractions agree on the endpoint loads. Loading varies between phases and between the two sides. The low-tone distortion warrants an amplitude balance check. Identifying the cause would require a controlled change followed by extraction and a new spectral measurement.

## 3  Test bench and readout

The nominal bench uses TT at 27 °C and 1.80 V. Two opposite sine waves of 0.15 V peak drive 500 Ω per side at a common mode of 0.90 V. All 16 outputs see 1 pF each. The BSIM4 core includes transistor feedback and both samplers. The on-chip filter is removed for these runs and its operation is reproduced from the 14 mapped phases. Gear integration uses a maximum step of 0.5 ns.

The 20 MHz clock gives an oversampling ratio of 200 in a 50 kHz band. Reset spans 192 clocks. Six more frames warm up the filter, so the raw scoring window starts at clock 576, counting from zero. The fixed-point model preserves register order, overflow, truncation and the reset-defined decimation phase. The model reads the phase word at (n + 0.9) / 20 MHz. The first scored CIC word uses raw indices 382 through 571. Each successive word advances by 64 clocks. Together the first four words use 194 raw intervals before the scoring window.

**Table 6**  Coherent FFT lengths at 20 MS/s and 312.5 kS/s

| Input | Raw samples | Cycles | PCM samples | Non-DC bins in band |
| --- | ---: | ---: | ---: | ---: |
| 14.6484375 kHz | 4096 | 3 | 64 | 10 |
| 9.765625 kHz | 2048 | 1 | 32 | 5 |

SNDR in dB is 10 log₁₀(Psignal / Perror). The numerator is the fundamental power. The denominator sums all other in-band bins except DC. The rectangular window includes harmonics in the error. A three-bin Hann check applies only to the higher tone. At the lower tone its main lobe would overlap DC.

![Figure 4  Full-chip PCM and DRDY with a 14.6484 kHz input. The first rising edge occurs on clock 33 after reset release.](./assets/fig-12.png)

*Figure 4  Full-chip PCM and DRDY with a 14.6484 kHz input. The first rising edge occurs on clock 33 after reset release.*

### Full-chip readout

Each mode has its own 20 µs simulation with a 0.1 ns step limit. DRDY rises on clocks 33, 97, 161, 225, 289 and 353. The six signed output words are 0, 173, 1640, 3557, 5109 and 6220. The pin data agree with both the reference and the model driven from the captured words.

**Reset history.** The 194 earlier intervals cover clocks 382 through 575. The unloaded N ring crossed the half-turn boundary in every one of them. For the high tone, replacing that history with a periodic extension of the scored data changed schematic SNDR from 29.379 to 55.467 dB with truncation disabled in both calculations. Starting with the fifth output word, both sequences agree. The scored results retain the original history and truncation.

## 4  Post-layout results

![Figure 5  Schematic and extracted-core spectra. Each panel shows non-DC bins through 50 kHz relative to its own fundamental, using a rectangular window.](./assets/fig-13.png)

*Figure 5  Schematic and extracted-core spectra. Each panel shows non-DC bins through 50 kHz relative to its own fundamental, using a rectangular window.*

**Table 7**  Nominal spectra in a 50 kHz band. Differences are B22 minus the paper in dB

| No. | Quantity | Input (kHz) | Unit | Paper | Schematic | Core PEX | Difference |
| ---: | --- | ---: | --- | ---: | ---: | ---: | ---: |
| 1 | CIC SNDR | 14.6484 | dB | 77.2 | 29.382 | 82.927 | +5.727 |
| 2 | CIC HD2 | 14.6484 | dBc | -89.6 | -38.879 | -100.846 | -11.246 |
| 3 | CIC HD3 | 14.6484 | dBc | -79.3 | -39.281 | -84.247 | -4.947 |
| 4 | Raw SNDR | 14.6484 | dB | 76.7 | 55.142 | 75.670 | -1.030 |
| 5 | Raw Hann SNDR | 14.6484 | dB | 75.2 | 70.869 | 78.987 | +3.787 |
| 6 | Combined SNDR | 14.6484 | dB | 75 | 29.382 | 77.500 | +2.500 |
| 7 | CIC SNDR | 9.7656 | dB | 79.5 | 18.165 | 81.266 | +1.766 |
| 8 | CIC HD2 | 9.7656 | dBc | -93.9 | -20.699 | -87.631 | +6.269 |
| 9 | CIC HD3 | 9.7656 | dBc | -82 | -23.351 | -84.120 | -2.120 |
| 10 | Raw SNDR | 9.7656 | dB | 69.3 | 20.391 | 77.213 | +7.913 |
| 11 | Combined SNDR | 9.7656 | dB | 76.2 | 18.165 | 76.956 | +0.756 |

**Raw output at 14.6484 kHz.** The raw rectangular-window SNDR falls 1.030 dB short. Bins outside HD2 and HD3 contain 81.22% of the error power. The largest of these, at 24.4141 kHz, accounts for 19.23%. Even removing both harmonics would yield only 76.573 dB, below the published 76.7 dB. The Hann result uses a different weighting.

**Second harmonic at 9.7656 kHz.** The CIC HD2 is 6.269 dB above the published level. Disabling truncation lowers it to -88.975 dBc. Before truncation, the second harmonics on the two sides differ in phase by 0.289°. Their differential residual is 2.699% of the sum of their amplitudes. Unequal amplitudes account for 99.13% of the residual power and phase error accounts for 0.87%. This result points to amplitude balance as the first quantity to investigate.

### Process, supply and temperature

![Figure 6  Eight mixed-feedback corners, 14.6484 kHz. The 74.3 dB floor applies to CIC SNDR. The 72.6 dB Hann value is the published minimum for the raw stream.](./assets/fig-14.png)

*Figure 6  Eight mixed-feedback corners, 14.6484 kHz. The 74.3 dB floor applies to CIC SNDR. The 72.6 dB Hann value is the published minimum for the raw stream.*

The minimum occurs at FF, -20 °C, 1.98 V. XSPICE replaces 1,392 logic transistors and retains 544, including the isolation stage. At TT this gives 82.402 dB, 0.525 dB below the transistor result. The TT difference cannot predict the error in the other seven corners.

The mixed model switches at half supply. Internal logic parasitics are removed and some boundary couplings become equivalent shunts. The maximum time step is 0.4 ns. The upper endpoint of the published range is 80 dB.

**Table 8**  Modulator efficiency, eight-corner range and nominal small-signal results

| No. | Quantity | Unit | Paper | B22 | Difference |
| ---: | --- | --- | ---: | ---: | ---: |
| 12 | Modulator power | µW | 301.1 | 289.924 | -11.176 |
| 13 | Schreier FoM | dB | 158.4 | 159.323 | +0.923 |
| 14 | Walden FoM | fJ/step | 570 | 504.131 | -65.869 |
| 15 | CIC SNDR, eight corners | dB | 74.3 to 80 | 79.348 to 86.438 | +5.048 / +6.438 |
| 16 | Raw Hann, eight corners | dB | 72.6 to 77 | 76.222 to 81.669 | +3.622 / +4.669 |
| 17 | Ring frequency | MHz | 5 | 4.981 to 5.026 | -0.019 / +0.026 |
| 18 | Auxiliary phase margin | ° | 58.5 | 57.354 | -1.146 |
| 19 | OTA phase margin | ° | 77.2 | 79.089 | +1.889 |
| 20 | Input noise | µV RMS | 23.9 | 23.893 | -0.007 |
| 21 | Noise-limited SNR | dB | 79 | 78.967 | -0.033 |
| 22 | Dynamic range | dB | 85 | 85.045 | +0.045 |

### Noise and efficiency

At FS_LL, 27 °C and 1.80 V the auxiliary and main loops reach minimum phase margins of 55.111° and 78.267°. Linearized noise from 100 Hz to 50 kHz spans 22.0161 to 26.7470 µV RMS. SNR and dynamic range use 0.30 and 0.604 V peak. Table 7 adds input noise and transient error as power ratios.

Subtracting driver power at 14.6484 kHz gives 289.924 µW. Both figures of merit use this power and 76.956 dB combined SNDR at 9.7656 kHz. Schreier FoM is SNDR + 10 log₁₀(BW / P). Walden FoM is P / (2 × BW × 2^ENOB), with BW in Hz and P in W.

### Startup and overload

In the startup test both control nodes start at the supply rail with reset inactive. The separate overload test releases reset at 2.001 µs, drives the inputs to opposite rails from 12.001 to 24.001 µs and restores common mode at 24.002 µs. Each run lasts 44 µs. The two conditions are FS_LL at 27 °C, 1.98 V and SS_LL at 85 °C, 1.62 V.

![Figure 7  Highest frequency from adjacent rising edges on either side. Both feedback models remain below 15 MHz in all four cases.](./assets/fig-15.png)

*Figure 7  Highest frequency from adjacent rising edges on either side. Both feedback models remain below 15 MHz in all four cases.*

Transistor-model peaks at high and low supply are 6.834 and 12.135 MHz at startup, then 8.547 and 14.084 MHz in the overload tests. The upper bound from the two crossing intervals is 14.166 MHz at low supply. A separate run with smaller steps near the peak gives 14.10739 MHz. The full 44 µs run determines recovery.

![Figure 8  B05 and B22 with transistor feedback at SS_LL, 85 °C, 1.62 V. Each point marks the start of a 20-cycle window relative to overload release.](./assets/fig-16.png)

*Figure 8  B05 and B22 with transistor feedback at SS_LL, 85 °C, 1.62 V. Each point marks the start of a 20-cycle window relative to overload release.*

Recovery requires all subsequent 20-cycle means to stay between 4.9 and 5.1 MHz. The first sustained windows start 0.529 µs after release on P and 0.237 µs on N. Recovery also requires each mean over the final 5 µs to be in band. Both meet that condition. B22 had two out-of-band windows per side followed by 78 consecutive passes on P and 80 on N. B05 had 80 of 87 windows out of band on P and 90 of 90 on N. Neither side sustained recovery.

The calculation advances one rising edge at a time. Using either endpoint of each saved crossing interval left the B22 low-voltage classifications unchanged. The peak limit and recovery band test different behavior. B21 recovered on both sides, yet crossed 15 MHz at the start of overload.

### Full-chip power and physical checks

Supply integration from 3.1 to 19.1 µs yields 8.99012 nJ in PCM mode and 9.41305 nJ in bypass. These full-chip values include output loads. The paper gives estimates.

**Table 9**  Recovery, output interface and full-chip power

| No. | Quantity | Unit | Paper | B22 | Difference |
| ---: | --- | --- | ---: | ---: | ---: |
| 23 | Peak ring frequency | MHz | 14.68 | 14.073 | -0.607 |
| 24 | Self-recovery | cases | 4 | 4 | +0.000 |
| 25 | PCM rate | kS/s | 312.5 | 312.499914 | -0.000086 |
| 26 | Bypass phases | bits | 14 | 14 | +0.000 |
| 27 | PCM power | µW | 484.2 | 561.882 | +77.682 |
| 28 | Bypass power | µW | 581.4 | 588.316 | +6.916 |

Entries 23 and 24 use mixed feedback. Five DRDY intervals set the PCM rate. In bypass, all 14 phases matched and both monitors reproduced every rising and falling edge.

**Table 10**  Physical comparison and timing at the limiting corners

| No. | Quantity | Unit | Paper | B22 | Difference |
| ---: | --- | --- | ---: | ---: | ---: |
| 29 | Tile width | µm | 161 | 161 | +0.000 |
| 30 | Tile height | µm | 225.76 | 225.760 | +0.000 |
| 31 | Unique LVS match | - | Yes | Yes | Same |
| 32 | Top DRC | errors | 0 | 0 | +0.000 |
| 33 | CIC macro DRC | errors | 0 | 0 | +0.000 |
| 34 | Precheck | checks | 16 | 19 | +3.000 |
| 35 | Joint setup slack | ns | 23.9 | 21.235 | -2.665 |
| 36 | Boundary crossing interval | ps | 199.9 | 183.491 | New endpoint |

The three extra checks cover Magic LEF, Special CL and lvtn/nwell. The revised capture endpoint precludes a direct comparison for entry 36.

The joint model includes the sampling interface and its loads. Setup and hold uncertainty are 250 and 100 ps.

**Table 11**  Static timing and full-chip transition coverage in the original 800 ns

| Timing corner | Macro setup / hold | Joint setup / hold | Paths | Min. crossing interval |
| --- | ---: | ---: | ---: | ---: |
| TT, 25 °C, 1.80 V | 39.370 ns / 224.735 ps | 35.418 ns / 189.512 ps | 14/14 | 308.786 ps |
| SS, 100 °C, 1.60 V | 28.795 ns / 115.558 ps | 21.235 ns / 488.034 ps | 14/14 | 617.466 ps |
| FF, -40 °C, 1.95 V | 39.500 ns / 110.068 ps | 40.878 ns / 98.164 ps | 13/14 | 183.491 ps |

The interval measures data-to-clock separation at half supply. Static hold slack also accounts for receiving-cell timing and constraints.

**Transition coverage.** Each path has 14 observation windows. A crossing must occur within 8 ns after the rising clock edge to count toward coverage. At FF the extended run agreed with the original through 799.692 ns and produced zero errors in 644 capture checks and 2,548 Q samples. One P-side path switched only in the longer window.

## 5  Application constraints

### Input and output interface

The conversion results assume a 500 Ω source on each side and a 0.90 V common mode. The source resistance contributes to the feedback ratio. A change in source impedance requires a new gain and distortion check.

**Table 12**  Conditions used for the interface tests

| Item | Setting | Consequence |
| --- | --- | --- |
| Supply | 1.80 V at TT | Corner tests cover selected points only |
| Clock | 20 MHz | 64 clocks per PCM word |
| Mode control | Fixed throughout each run | No live switching was exercised |
| PCM mode | Mode select low | Read signed 15-bit words on DRDY |
| Bypass mode | Mode select high | 14 phases and two ring monitors |
| Output load | 1 pF at each of 16 pins | Included in full-chip supply current |

There were 23 rising output crossings in PCM mode and 1,287 in bypass during the 16 µs power window. Charging each external capacitance through a full swing would draw 4.658 and 260.618 µW, respectively, from the supply. Actual driver loss and internal switching also change with mode. Subtracting the two full-chip powers cannot isolate the cost of the CIC.

### Verification coverage

**Table 13**  B22 main runs and the limits of each measurement

| Test | Runs | Observation |
| --- | ---: | --- |
| Schematic tones | 2 | Unloaded ring advances by more than half a cycle |
| Extracted core tones | 2 | Both CIC SNDR targets met |
| Driver current | 1 | Separate run for modulator power |
| Mixed feedback corners | 8 | All eight above 74.3 dB |
| Startup and overload | 8 | Four cases in each model within both limits |
| Capture transients | 3 | Two corners with all 14 paths exercised |
| Full-chip modes | 2 | 370 clocks matched in each mode |

All 26 main runs finished with zero skipped. The 16 loop analyses, eight noise analyses and diagnostic runs are counted separately. Only the extracted full-chip tests verify loaded pins. The long spectral records use the core and the bit-exact CIC.

**Initial operating point.** Floating nodes received DC stabilization. Checks covered initial voltages, supply current direction and transitions on both sides after reset. The first 100 ns of all eight mixed-feedback corner runs were replayed.

**Optional load tests.** A separate initialization list covers 17 cases. Thirteen were replayed. Four optional long runs were prepared only. For each tone, one uses phase-specific loads and one uses uniform loads at the sampler. The completed test in Figure 2 loads both the ring and the sampler.

## 6  Known limitations

1. **Fast-corner transition coverage.** The capture bench drives a DC input of ±0.20 V about common mode and uses 100 ps clock edges. From 100 to 800 ns, one P-side path never crossed half supply in the 8 ns after a rising clock edge. There were no discrepancies in 196 capture checks or 756 Q samples. Extending the record to 2.4 µs showed its first transition at 1025.601 ns and exercised all 14 paths. The original result remains 13/14.

2. **Residual spectral error.** Raw rectangular-window SNDR is 1.030 dB below the high-tone reference. Low-tone CIC HD2 is 6.269 dB higher than published. The 9.765625 kHz record contains one cycle and only four in-band error bins. Attribution to a specific layout asymmetry requires further evidence.

3. **Full-chip power.** PCM and bypass exceed the paper estimates by 16.04% and 1.19%. The 16 µs integration window covers only part of the input cycle. A coherent full-cycle measurement is needed to estimate the cycle average. Identifying the source of the PCM excess also requires separate branch measurements.

4. **Model boundaries.** The eight-corner sweep uses mixed feedback. Full transistor feedback covers both nominal tones and the four stress cases. The noise estimate omits periodic folding, mismatch and clock jitter. The transient extraction omits distributed wire resistance. There is no full-chip long-record FFT, full-chip schematic mode test, statistical mismatch sweep or silicon measurement.

5. **Numerical sensitivity.** Adding zero-volt branch probes changed total power by 0.00487 µW but changed 29 of 64 PCM words by up to two codes. The reported spectrum uses the uninstrumented run. The separate probe run supplies the modulator power.

6. **Scope of the comparison.** All 36 reference quantities have results. Differences use B22 minus the paper, with ranges compared endpoint by endpoint. Nominal loop and noise figures use separate small-signal tests. The CIC capture path differs from the original design. Pending and provisional targets are for comparison only.

### Sources and status

B22 is a modified reproduction. Its starting points were [the 1.8 V second-order VCO ADC paper](https://doi.org/10.48550/arXiv.2612.18739), [the V3 circuit, RTL and layout flow](https://github.com/Arcadia-1/tt-vco-adc/tree/4786d7e11f042bab5390662965914129fd9d8403) and [the final reset-equipped layout](https://github.com/Arcadia-1/tt-vco-adc/tree/b3f02de6c7a6575a045ffb84ed7c7efb1c99e21e). The simulations use ngspice 47 and SKY130A with [open_pdks 0536d02d](https://fossi-foundation.github.io/ciel-releases/sky130/0536d02d875c8f67dd7cca3902ac457e62f20005/manifest.json). The [OpenIC specification](https://github.com/OpenIC-Lab/openic-challenges/blob/main/analog-mixed-signal/ARXIV-2026-2612.18739/0.2-draft/spec.yaml) defines the comparison conditions.

OpenIC · challenge_id ARXIV-2026-2612.18739 · task_version 0.2-draft · challenge_level L3 (target)

The original FF coverage requirement remains open. Godblessr prepared this report and its figures. The upstream project uses Apache-2.0. Third-party tools and IP retain their respective terms. This report includes no source distribution, layout, netlist, model or raw waveform. The results have no independent signoff.
