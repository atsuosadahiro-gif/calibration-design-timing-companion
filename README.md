# When to commit to a calibration design: Sharp constants at a fold with shared and varying input errors

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Companion v1.0.0

[Read the preprint on Hexagon](https://hexagonmath.org/2612.06929v1). The file main.tex is the submitted v1 source. Keep comparison.pdf beside it. Run `pdflatex -no-shell-escape main.tex` three times with a current TeX Live installation to resolve references.

## Verify the archive

Run `sha256sum -c SHA256SUMS` from the extracted directory before making changes. The original Hexagon upload ZIP had SHA-256 `f96f755751d2290367314a572bb9eb34480045356c473db4625c618b35c114d6`. This companion includes additional materials and has a different digest.

Use Bash and CPython 3.12 with assertions enabled. Create a virtual environment and run `python -m pip install -r requirements.txt` inside it. The calculations run offline.

## Reproduce the design comparison

The seven scripts and reference tables in repro/ come from the P3 S15 RC1 calculation archive. The submitted v1 manuscript supersedes the review text.

Run `bash run.sh` to execute the seven checks in a temporary directory and compare their text outputs and four CSV tables byte for byte. A mismatch stops the run. The original tables remain unchanged.

To regenerate the figure without overwriting the submitted PDF, run `mkdir -p build && (cd build && MPLBACKEND=Agg python ../figure.py)`. Compare the rendered pages, since PDF timestamps can differ. Only the figure requires NumPy and Matplotlib.

## Scope and credit

These finite checks do not independently verify the general proofs. ChatGPT contributed substantially to the manuscript, mathematical arguments and checks. See the paper for the author's disclosure.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Give credit, link the license and indicate changes.
