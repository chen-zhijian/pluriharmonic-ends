# Pluriharmonic functions and the ends of complex surfaces

**Zhijian Chen** · Version 2 · 12 December 2026

[Read the paper](papers/paper_v2.pdf) · [LaTeX source](papers/src/main.tex) · [Version 1](papers/paper_v1.pdf) · [Personal website](https://chen-zhijian.github.io/)

Suppose a connected noncompact complex surface can be exhausted by domains with smooth Levi-flat boundary and contains no local proper holomorphic family of compact curves. The manuscript proves that the surface has one or two ends.

In the two-ended case there is a proper pluriharmonic map onto an interval with connected fibers. In the one-ended case the analogous map exists outside a compact domain, and every global pluriharmonic function is constant. On the domain of the map, every plurisubharmonic function other than the constant $-\infty$ is a finite convex function of the pluriharmonic coordinate. The paper also treats normal surfaces with a plurisubharmonic exhaustion.

Section 5 applies [Yuan Liu’s theorem on linear coverings](https://arxiv.org/abs/2612.17032v1) to show that every connected linear regular covering of a compact Kähler surface admits a smooth plurisubharmonic exhaustion. If the covering is not holomorphically convex, it has two ends. A generator of a finite-index infinite cyclic subgroup of the deck group translates a proper pluriharmonic function $h$ by one. Its square is a real-analytic plurisubharmonic exhaustion, and every plurisubharmonic function other than the constant $-\infty$ is a finite convex function of $h$.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.
