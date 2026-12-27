# Chi-Han (Eric) Chiu

Digital IC design engineer. I design RTL for AI accelerators and networking chips, from architecture to measured silicon, with two ASIC tape-outs.

**[<img src="icons/website.svg" height="16" align="absmiddle" alt="">Website](https://inquitive.github.io/)** · **[<img src="icons/resume.svg" height="16" align="absmiddle" alt="">Résumé](https://inquitive.github.io/assets/resume.pdf)** · **[<img src="icons/linkedin.svg" height="16" align="absmiddle" alt="">LinkedIn](https://www.linkedin.com/in/chi-han-chiu/)** · **[<img src="icons/scholar.svg" height="16" align="absmiddle" alt="">Google Scholar](https://scholar.google.com/citations?user=0iCXfjAAAAAJ&hl=en)**

[![A walk through my website: open a project, follow its line from stop to stop, then jump to one design stage and see the projects there](https://raw.githubusercontent.com/inQuitiVe/inQuitiVe.github.io/main/media/site-tour.webp)](https://inquitive.github.io/)

*My projects as a walk through the chip design flow. Each line is a project and each stop is a design stage. [Take the walk](https://inquitive.github.io/)*

## Chips

| Chip | Process | Result |
|---|---|---|
| [**EEGDeep**](https://inquitive.github.io/assets/docs/eegdeep-biocas2026.pdf) classifies brain signals in real time for brain-computer interfaces | TSMC 90 nm, taped out and measured | 4.15 mW at 95.83% accuracy, 6.9× the normalized energy efficiency of prior work (TBioCAS 2022). First-author paper at IEEE BioCAS 2026 |
| [**Sparse GCN accelerator**](https://inquitive.github.io/assets/docs/gcn-accelerator-report.pdf) runs graph neural networks and skips the empty rows of the data | TSMC 0.18 µm, taped out | 100 MHz and 23.9 mW, post-layout |
| [**Dual-core attention accelerator**](https://inquitive.github.io/portfolio.html) computes the attention step of Transformer models on two cores with separate clocks | TSMC 65 nm, placed and routed | 1.0 GHz and 833 MHz, 0.30 mm², 52.6 mW |

## Projects

| Project | What it achieves |
|---|---|
| [sparse-gcn-accelerator](https://github.com/inQuitiVe/sparse-gcn-accelerator) | Works only on the non-zero features of a graph: 91% fewer multiplications for features times weights |
| [ECE284-Final-VLSI-Scream](https://github.com/inQuitiVe/ECE284-Final-VLSI-Scream) | Systolic array that switches precision and dataflow: up to 5.5× the useful work per cycle |
| [Full-Stack-Accelerator-Optimization](https://github.com/inQuitiVe/Full-Stack-Accelerator-Optimization) | Takes one parameter set to accuracy, area, timing and power. 41 builds of one core span 0.086 to 0.393 mm² |
| [riscv-soc-rtl2gds](https://github.com/inQuitiVe/riscv-soc-rtl2gds) | RISC-V chip from RTL to finished layout, with open tools only. Measures what each choice costs: 8 I/O pads instead of 32 save 22.7% of the area |
| [fast-fir-explorer](https://github.com/inQuitiVe/fast-fir-explorer) | Searches 84,599 circuits for the filter that needs the least energy: 17% to 68% less than the direct form |
| [cim-playground](https://github.com/inQuitiVe/cim-playground) | Finds the bottleneck of a compute-in-memory accelerator without a mapping search, [live in the browser](https://inquitive.github.io/cim-playground/) |
| [floatsd4-yolo](https://github.com/inQuitiVe/floatsd4-yolo) | Object detection with 4-bit weights: 7.3× smaller, 91% fewer multiplications |
| [Viterbi_Decoder](https://github.com/inQuitiVe/Viterbi_Decoder) | Repairs a noisy bit stream at one decoded bit per cycle |
| [voice-controlled-fpga-game](https://github.com/inQuitiVe/voice-controlled-fpga-game) | Game played by voice: real-time pitch detection with one multiplier, and no frame buffer |
| [force-directed-macro-placer](https://github.com/inQuitiVe/force-directed-macro-placer) | Shortens the wires of a chip by up to 8.3% by turning its large blocks |
| [rtl-interview-practice](https://github.com/inQuitiVe/rtl-interview-practice) | App that rehearses a whole RTL interview: 29 problems, with hidden testbenches that catch all 221 planted bugs |
| [MAML-PowerNet](https://github.com/inQuitiVe/MAML-PowerNet) | Predicts the supply voltage drop on chips it has never seen, with an error of 13% of the mean drop |
| [ECE228_PINN](https://github.com/inQuitiVe/ECE228_PINN) | Learns a fluid flow without flow data. Its optimizer runs on the GPU, 1.23× faster than on the CPU |
| [ECE-253](https://github.com/YuShuRChen/ECE-253) | Six ways to clean up phone video before a detector looks for a small, fast ball, compared with the detector held fixed. A cleaner picture is not always easier to detect |

## Background

- **Now:** M.S. in Computer Engineering at UC San Diego (expected March 2027), and research on compute-in-memory accelerators at the System Energy Efficiency Lab
- **Before:** Qualcomm (Modem AI hardware intern), Airoha of MediaTek Group (digital IC design engineer), Taiwan Semiconductor Research Institute (hardware research engineer)
- **B.S.** in Electrical Engineering, National Taiwan University
