# SKY130A VCO ΔΣ ADC

**B22 · 1.8 V second-order VCO ΔΣ ADC with on-chip Sinc³ CIC**  
OpenIC · ARXIV-2026-2612.18739 · 0.2-draft · Godblessr

[中文复现报告](./report.md) · [中文技术报告 PDF · 13 页](./docs/B22-VCO-ADC-Technical-Report-ZH.pdf)  
[English report](./report-en.md) · [Design report PDF · 11 pages](./docs/B22-VCO-ADC-Design-Report.pdf)

B22 reproduces the [published converter](https://arxiv.org/abs/2612.18739v1) with revised capture timing, phase isolation and overload control. At 20 MS/s, the extracted core with a bit-exact CIC model exceeds both reference SNDR values over 50 kHz. The full-chip simulations separately check the PCM and bypass outputs for 20 µs each.

| Input | Paper CIC SNDR | B22 CIC SNDR | Difference |
| --- | ---: | ---: | ---: |
| 14.6484375 kHz | 77.2 dB | 82.927 dB | +5.727 dB |
| 9.765625 kHz | 79.5 dB | 81.266 dB | +1.766 dB |

![CIC SNDR for the unloaded schematic, estimated capacitive loads and extracted core at both input tones](./assets/fig-10.png)

## What the measurements show

- **Sampling load.** The unloaded schematic can advance more than half a ring cycle per sample. The extracted load avoids this fold in the scored data. Lumped shunts overestimate the lower-tone SNDR by 3.736 dB.
- **Recovery.** The peak under low-voltage overload fell from 15.541 MHz in B21 to 14.084 MHz in B22 with transistor feedback. Both sides recovered in all four stress cases with each feedback model.
- **Physical checks.** Magic reported zero DRC errors at the top level and in the digital macro. Netgen matched all 53 pins uniquely. The original fast-corner window exercised 13 of 14 capture paths. A separate 2.4 µs run exercised all 14.
- **Open issues.** High-tone raw SNDR is 1.030 dB below the paper. Low-tone CIC HD2 is 6.269 dB higher. Full-chip PCM and bypass power exceed the estimates by 16.04% and 1.19%.

## 验证范围

26 组主测试全部完成，跳过 0 组。中英文报告分别对照 36 项指标。八角频谱采用混合反馈，双频核心后仿采用晶体管反馈与定点 CIC 重建。全片 PCM 和旁路各核对 370 拍。另有 4 组仅在采样端补容的可选长测未运行。

**FF 原窗的覆盖缺口仍保留。** 800 ns 内只观察到 13/14 路翻转。延至 2.4 µs 的补测覆盖 14/14 路，不能替代原窗的结果。L3 为挑战目标。全部数据来自仿真及本地物理检查，未做硅片实测或独立签核。

## Sources and scope

The reports cite the [OpenIC specification](https://github.com/OpenIC-Lab/openic-challenges/blob/main/analog-mixed-signal/ARXIV-2026-2612.18739/0.2-draft/spec.yaml), the [upstream V3 project](https://github.com/Arcadia-1/tt-vco-adc/tree/4786d7e11f042bab5390662965914129fd9d8403) and the [reset-equipped reference](https://github.com/Arcadia-1/tt-vco-adc/tree/b3f02de6c7a6575a045ffb84ed7c7efb1c99e21e). This repository contains the reports and original figures only. Design files, raw simulation records, process models and third-party software are excluded.
