# Two-sided oscillation of Mertens sums in two quadratic fields

**Kenan Jiang and Chengjian Xu** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/quadratic-mertens)

In each quadratic field of discriminant $-3$ or $5$, the normalized ideal Mertens sum $M_K(x)/\sqrt{x}$ exceeds one and falls below minus one arbitrarily far out. Combined with the theorem of Hu, Kaneko, Martin and Schildkraut, this gives at least one direction of failure in every quadratic field.

## Reproduce the calculations

Use Python with [python-flint 0.9.0](https://pypi.org/project/python-flint/0.9.0/). The program generates the zero enclosures and the four residue bounds from scratch. Run from the repository root.

```sh
python -B verify_quadratic_mertens.py
```

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
