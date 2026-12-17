---
title: "GIRNet: Directed-Graph Learning for Interpretable Microphone Bleed Reduction"
date: 2026-11-13
lastmod: 2026-12-16
tags: ["graph neural networks", "interpretable audio", "microphone bleed", "music source separation"]
author: ["Rajesh Rameshbabu", "Santhosh Reddy", "Padmanabhan Rajan", "Ryan M. Corey"]
description: "A waveform separator that removes microphone bleed while estimating a directed bleed graph, and uses that graph to route information between channels."
summary: "GIRNet removes bleed from every close-microphone channel while estimating a directed source-to-microphone bleed graph, and uses the same edges to weight the exchange between channels. It ranks bleed paths well, the separator depends on the graph's direction, and it separates on par with an equal-size attention model."
cover:
    image: "fig1_overview.png"
    alt: "GIRNet signal model and architecture"
    relative: true
editPost:
    URL: "https://github.com/its-rajesh/GIRNet"
    Text: "Code"
---

<p style="text-align:center">
  <a href="https://listeningtech.github.io/girnet/">Interactive project page (audio, spectrograms, bleed matrix)</a> ·
  <a href="https://github.com/its-rajesh/GIRNet">Code</a>
</p>

---

## Abstract

In live multitrack recordings, each close microphone also captures the other performers, and the strength of this bleed differs for every source–microphone pair. Neural interference-reduction models can suppress bleed, but they do not reveal which source leaks into which microphone. We propose GIRNet, a waveform separator that removes bleed from every channel while estimating a directed bleed graph, with one edge per source–microphone path, and uses the same edges to weight the exchange of information between channels. Trained and tested with an independently drawn level for every path, the graph preserves the ordering of path strengths, and the separator depends on its direction: reversing the edges degrades separation far more than equalizing them. GIRNet does not exceed the strongest black-box separator, but it separates comparably to an equal-size attention exchange while providing an explicit estimate of directed bleed that transfers to another dataset and, after fine-tuning, to another musical genre, and can be applied to real concerts without references.

![GIRNet signal model and architecture](fig1_overview.png)

**Fig. 1.** (a) Each source <i>s<sub>j</sub></i> reaches every microphone <i>x<sub>i</sub></i> through a path <i>h<sub>ij</sub></i>, so the directed bleed matrix <i>A</i>* is unequal and asymmetric. (b) An edge network estimates <i>Â</i> from the bottleneck features, and the same <i>Â</i> weights the messages exchanged between channels. The decoder predicts the bleed <i>r̂<sub>i</sub></i>, which is subtracted from <i>x<sub>i</sub></i>.

---

## Benchmark

Each test mixture is four close-microphone signals rendered from MUSDB18-HQ stems through simulated rooms (anechoic to <i>T</i><sub>60</sub> = 0.8 s). The level of each of the 12 directed source-to-microphone paths is drawn independently from −40 to 0 dB, so a correct graph must rank the paths within each mixture. The test set has 50 songs, 4,500 mixtures, and 54,000 directed edges.

## Separation

dB; learned systems are trained on the same random-level MUSDB data; SDXDB23 is zero-shot.

| Method | Outputs <i>Â</i> | MUSDB SI-SDRi | SIRi | SAR | SDXDB23 SI-SDRi | SIRi | SAR |
|---|:-:|--:|--:|--:|--:|--:|--:|
| **GIRNet** | ✓ | 6.32 | 12.35 | 17.24 | 5.01 | 10.82 | 15.23 |
| KAMIR | ✓ | −1.23 | 4.04 | 13.57 | 0.15 | 3.42 | 13.06 |
| HTDemucs | – | **7.13** | **15.03** | **17.94** | **7.95** | **16.45** | **17.18** |
| Attention | – | 6.38 | 12.65 | 17.00 | 4.84 | 10.08 | 15.40 |
| cGANIR | – | −2.43 | 2.68 | 12.14 | −5.67 | 0.29 | 4.88 |
| CAE | – | −2.50 | 6.94 | 8.85 | −2.29 | 7.07 | 7.25 |

On MUSDB, GIRNet and the equal-size Attention exchange differ by 0.06 dB SI-SDRi, which is not statistically resolved (95% CI [−0.02, 0.14] dB). In zero-shot transfer to SDXDB23, GIRNet is ahead by 0.16 dB SI-SDRi [0.09, 0.25] and 0.74 dB SIRi. HTDemucs, with 2.7 times the parameters (41.98M vs 15.73M) and twice the runtime (101.3 vs 51.7 ms per 5-s mixture), remains the strongest separator.

## Accuracy and use of the graph

![Graph recovery, interventions, and ablations](fig2_graph.png)

**Fig. 2.** (a) Estimated versus true level of the 54,000 test edges. (b) The same on held-out Sanidha performances after fine-tuning. (c) SI-SDRi with the exchange graph replaced, weights fixed. (d) Change when a loss term is removed.

**The graph ranks paths.** It orders 80.0% of edge pairs correctly (within-mixture correlation ρ = 0.78 [0.77, 0.80]) and finds the strongest of the 12 paths in 50.8% of mixtures, against 8.3% chance. The levels are compressed (<i>Â</i><sub>dB</sub> ≈ 0.64 <i>A</i>*<sub>dB</sub> − 6.8, mean absolute error 5.4 dB), so the graph ranks paths rather than measuring their gains. It follows the paths, not source loudness: with paths fixed, source gains of up to ±6 dB lower ρ only to 0.75.

**The separator uses the graph.** With all weights fixed, only the graph supplied to the exchange is replaced:

| Graph used | SI-SDRi (dB) | Change from predicted |
|---|--:|--:|
| Oracle (true graph) | 6.42 | +0.11 [0.04, 0.17] |
| Predicted | 6.32 | — |
| Uniform (all edges at their mean) | 5.09 | −1.23 |
| Shuffled (true values, permuted edges) | 3.42 | −2.89 |
| Transposed (<i>A<sub>ij</sub></i> ← <i>A</i>*<sub><i>ji</i></sub>) | 2.69 | −3.63 [−3.89, −3.39] |
| Zero (no messages) | 0.61 | −5.71 |

Permuting or reversing the edges hurts far more than equalizing them, so separation depends on which path carries which level and in which direction.

**Graph supervision.** Without the adjacency loss, graph correlation falls from 0.78 to 0.67, edge error rises from 5.4 to 7.3 dB, and SI-SDRi drops by 0.14 dB [−0.23, −0.07]. Removing the HSIC term leaves the graph unchanged and trades SIRi (−0.18 dB) for SAR (+0.23 dB).

## When cross-channel exchange helps

![Exchange variants versus bleed level and reverberation](fig3_conditions.png)

**Fig. 3.** Exchange variants on a homogeneous benchmark (one level for all paths): SI-SDRi versus (a) the common bleed level and (b) <i>T</i><sub>60</sub>.

Average SI-SDRi is 3.84, 3.67, 2.81, and 1.15 dB for GIRNet, Attention, TAC, and Local (no exchange). The gain of GIRNet over Local stays near 1.8 dB from −40 to −25 dB, rises to 4.7 dB at −5 dB, and falls to 3.2 dB at 0 dB. Under reverberation, GIRNet loses only 0.49 dB up to <i>T</i><sub>60</sub> = 0.8 s.

## Carnatic music

On Sanidha (vocals, violin, mridangam, ghatam), the MUSDB-trained model gives 2.27 dB SI-SDRi, and fine-tuning in six leave-one-performance-out folds raises this to 9.95 dB. On held-out performances the graph keeps most of its ranking quality (ρ = 0.71, 76.6% pair order, 44.1% strongest edge). On 46 real Saraga concert recordings, where no references exist, the median estimated graph is unequal and asymmetric: its edges span 8 dB, and mridangam→ghatam is the strongest path, 5 dB above the reverse.

---

## Audio examples

Five-second clips. All signals of one microphone share one gain. The [interactive page](https://listeningtech.github.io/girnet/) adds the Attention and HTDemucs outputs, spectrograms, and the bleed matrix for each example.

### MUSDB18-HQ example 1 (test mixture 2017, <i>T</i><sub>60</sub> = 0.8 s)

| Microphone | Input | GIRNet | Reference |
|---|---|---|---|
| Vocals | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/vocals_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/vocals_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/vocals_reference.wav"></audio> |
| Drums | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/drums_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/drums_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/drums_reference.wav"></audio> |
| Bass | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/bass_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/bass_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/bass_reference.wav"></audio> |
| Other | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/other_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/other_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/heterogeneous/other_reference.wav"></audio> |

### MUSDB18-HQ example 2 (test mixture 1954, <i>T</i><sub>60</sub> = 0.4 s)

| Microphone | Input | GIRNet | Reference |
|---|---|---|---|
| Vocals | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/vocals_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/vocals_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/vocals_reference.wav"></audio> |
| Drums | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/drums_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/drums_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/drums_reference.wav"></audio> |
| Bass | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/bass_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/bass_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/bass_reference.wav"></audio> |
| Other | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/other_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/other_girnet.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/best_sisdri/other_reference.wav"></audio> |

### Saraga live concert 1: A. V. K. Rajasimhan, “Nera Nammiti”

No isolated reference exists for live concerts.

| Microphone | Input | GIRNet |
|---|---|---|
| Vocals | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/vocals_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/vocals_girnet.wav"></audio> |
| Violin | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/violin_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/violin_girnet.wav"></audio> |
| Mridangam | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/mridangam_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/mridangam_girnet.wav"></audio> |
| Ghatam | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/ghatam_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert1/ghatam_girnet.wav"></audio> |

### Saraga live concert 2: Akkarai Sisters, “Brova Barama”

| Microphone | Input | GIRNet |
|---|---|---|
| Vocals | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/vocals_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/vocals_girnet.wav"></audio> |
| Violin | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/violin_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/violin_girnet.wav"></audio> |
| Mridangam | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/mridangam_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/mridangam_girnet.wav"></audio> |
| Ghatam | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/ghatam_input.wav"></audio> | <audio controls preload="none" style="width:100%;min-width:150px" src="https://listeningtech.github.io/girnet/assets/audio/saraga/concert2/ghatam_girnet.wav"></audio> |
