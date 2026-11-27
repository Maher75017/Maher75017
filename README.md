### Maher El Hmissi
IT systems & software consultant. I like problems where a computer can check every case.

**Recent work**
- **Tenstorrent tt-metal**: [PR #66809](https://github.com/tenstorrent/tt-metal/pull/66809), FP32 `erf` for the Tenstorrent SFPU (Blackhole, Wormhole). At most 1 ULP on every input, down from 8, checked exhaustively on a bit-exact model of the hardware. Under review.
- **[gpu-pcf-conjectures](https://github.com/Maher75017/gpu-pcf-conjectures)**: three new polynomial continued fractions for 1/(π−3), 2/ln(27/16) and 3/ln(1024/729), found by a GPU search and verified to about 220 digits. DOI [10.5281/zenodo.24485589](https://doi.org/10.5281/zenodo.24485589)
- **[exact-exp32](https://github.com/Maher75017/exact-exp32)**: correctly rounded single-precision exponentials, and a GPU genetic-programming search where every candidate is checked on all 2^32 inputs. DOI [10.5281/zenodo.24485607](https://doi.org/10.5281/zenodo.24485607)
- **[tt-erf-fp32](https://github.com/Maher75017/tt-erf-fp32)**: the model, coefficients and logs behind the Tenstorrent PR. DOI [10.5281/zenodo.24485626](https://doi.org/10.5281/zenodo.24485626)

**How I work:** exact or exhaustive verification, controls fixed in advance, negative results published. Code and analysis written with the help of Claude (Anthropic).

**Tools:** C/C++, CUDA (RTX 5090), Python, SFPI, genetic programming.
