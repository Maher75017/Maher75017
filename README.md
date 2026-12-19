### Maher EL HMISSI
IT systems & software consultant. I like problems where a computer can check every case.

**Website: [elhmissi.fr](https://elhmissi.fr)**, the formula for π, its proof, and a live demo of its convergence.

Contact: [contact@elhmissi.fr](mailto:contact@elhmissi.fr) · ORCID: [0009-0004-5529-1789](https://orcid.org/0009-0004-5529-1789)

<a href="https://github.com/Maher75017/new-theorem-1-over-pi-minus-3#figures"><img src="https://raw.githubusercontent.com/Maher75017/new-theorem-1-over-pi-minus-3/main/figures/fig1_generating_function_3d.png" width="560" alt="Relief of the generating function behind the continued fraction for 1/(π−3)"></a>

*The generating function behind my continued fraction for 1/(π−3): its only singularity on the circle |z| = 1/8 is at z = 1/8, and that is where π − 3 comes from. [More figures](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3#figures).*

**Recent work**
- **[new-theorem-1-over-pi-minus-3](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3)**: a new **theorem** on π, the continued fraction 1/(π−3) = 7 + 2/(31 + 72/(69 + …)), found by a GPU search and **proved** in December 2026, with three companion theorems (preprint [doi:10.5281/zenodo.24855297](https://doi.org/10.5281/zenodo.24855297); [proof, PDF](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3/blob/main/note/EL_HMISSI_proof_pi.pdf); [en français](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3/blob/main/note/EL_HMISSI_proof_pi_fr.pdf); [discussed on MathOverflow](https://mathoverflow.net/questions/518279)), and an infinite proved family including 2/ln(27/16) and 3/ln(1024/729). Henri Cohen's shift of the π formula, a continued fraction for log(1+√2)/√2, is proved too ([proof, PDF](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3/blob/main/note/EL_HMISSI_proof_log.pdf); [en français](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3/blob/main/note/EL_HMISSI_proof_log_fr.pdf)). The normalised numerators 4ⁿp(n)/(2n+1)! of the π formula are integers, proved on 8 December 2026 ([note, PDF](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3/blob/main/note/EL_HMISSI_integrality.pdf); [en français](https://github.com/Maher75017/new-theorem-1-over-pi-minus-3/blob/main/note/EL_HMISSI_integrality_fr.pdf); [doi:10.5281/zenodo.24971100](https://doi.org/10.5281/zenodo.24971100)). DOI [10.5281/zenodo.24485588](https://doi.org/10.5281/zenodo.24485588)
- **llama.cpp**: [PR #35117](https://github.com/ggml-org/llama.cpp/pull/35117), **merged** on 19 December 2026. The exact GELU returned 0 for every input below -5.54, where `1.0f + erff(x)` cancels in float32 while the true value is still representable down to -38.6: 23,635,726 float32 inputs were wrong, the worst by 16,777,215 ULP. Fixed by taking `erfcf` only in that tail, which corrects the same inputs for 0.8 % added time on CPU and none on GPU, where the kernel is bandwidth-bound.
- **Tenstorrent tt-metal**: [PR #66809](https://github.com/tenstorrent/tt-metal/pull/66809), FP32 `erf` for the Tenstorrent SFPU (Blackhole, Wormhole). At most 1 ULP on every input, down from 8, checked exhaustively on a bit-exact model of the hardware. Under review.
- **[exact-exp32](https://github.com/Maher75017/exact-exp32)**: correctly rounded single-precision exponentials, and a GPU genetic-programming search where every candidate is checked on all 2^32 inputs. DOI [10.5281/zenodo.24485607](https://doi.org/10.5281/zenodo.24485607)
- **[tt-erf-fp32](https://github.com/Maher75017/tt-erf-fp32)**: the model, coefficients and logs behind the Tenstorrent PR. DOI [10.5281/zenodo.24485626](https://doi.org/10.5281/zenodo.24485626)

**How I work:** exact or exhaustive verification, controls fixed in advance, negative results published. Code and analysis written with the help of Claude (Anthropic).

**Tools:** C/C++, CUDA (RTX 5090), Python, SFPI, genetic programming.
