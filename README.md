# taf-idr

TAFFISH wrapper for IDR 2.0.3, the Irreproducible Discovery Rate command-line
tool for measuring reproducibility between two ranked peak lists from replicate
experiments.

## Package Identity

- Package: `idr`
- Version: `2.0.3-r1`
- Command: `taf-idr`
- Image: `ghcr.io/taffish/idr:2.0.3-r1`
- Kind: `tool`
- Native platforms: `linux/amd64`, `linux/arm64`
- Upstream: [nboley/idr](https://github.com/nboley/idr)
- Upstream version: `2.0.3`
- Upstream license: GPL-2.0

## Installation

```bash
taf install idr
```

You can also run the versioned wrapper produced by `taf publish` directly:

```bash
taf-idr --help
```

## Usage

IDR requires exactly two ranked peak files. A typical narrowPeak comparison is:

```bash
taf-idr -- \
  --samples replicate1.narrowPeak replicate2.narrowPeak \
  --input-file-type narrowPeak \
  --rank signal.value \
  --output-file idr.txt \
  --plot
```

The explicit command-mode form is equivalent:

```bash
taf-idr idr \
  --samples replicate1.narrowPeak replicate2.narrowPeak \
  --input-file-type narrowPeak \
  --output-file idr.txt
```

Use `taf-idr -- --help` for upstream help and `taf-idr -- --version` for the
upstream version. The bare wrapper options `taf-idr --help` and
`taf-idr --version` describe the TAFFISH package.

## Inputs and Ranking

IDR 2.0.3 accepts `narrowPeak`, `broadPeak`, `bed`, and `gff` input. Both sample
files must use the selected input type. Optional `--peak-list` supplies an
oracle peak list, such as peaks called on merged replicates.

For narrowPeak and broadPeak, the default rank is `signal.value`. You may instead
select `signal.value`, `p.value`, or `q.value` with `--rank`.

IDR 2.0.3 has an upstream BED parser limitation: BED input requires an explicit
`--rank score` or numeric column index and at least nine fields, because its
shared loader reads fields 7-9 even for BED. Standard BED6 therefore fails in
the unmodified upstream parser. Prefer narrowPeak/broadPeak when possible; for
BED-like input, provide BED9-or-wider rows and an explicit rank such as
`--rank 7`.

Ranked lists should not be pre-thresholded to only high-confidence peaks,
because IDR models the transition from reproducible signal to irreproducible
noise across the ranking.

Plain-text and gzip-compressed inputs are supported. Smoke tests cover official
narrowPeak fixtures in both forms.

## Outputs

`--output-file` controls the tabular result; the default is `idrValues.txt`.
The output follows the requested peak format and appends local/global IDR and
replicate-specific fields; GFF input defaults to BED output. `--idr-threshold`
filters the returned rows, while
`--soft-idr-threshold` controls summary statistics without imposing the same
output filter. `--plot` writes `<output-file>.png` using a headless Matplotlib
backend included in the image.

## Included Runtime

The image contains:

- IDR 2.0.3 built from the checksum-pinned upstream tag source.
- Python 3.11 with pinned NumPy 1.23.5, SciPy 1.10.1, Matplotlib 3.7.5, and
  their pinned transitive runtime dependencies.
- The compiled `idr.inv_cdf` extension regenerated with build-only Cython
  0.29.37 for Python 3.11 compatibility.
- Upstream README, GPL v2 license text, exact source archive, package freeze,
  provenance record, and two small official narrowPeak fixtures under
  `/opt/idr/share/`.

The compiler toolchain and Cython never enter the final stage. Python packaging
frontends are unavailable in the visible runtime filesystem; upstream dependency
test suites and static libraries are excluded from `/opt/idr`.

## Boundaries

This package exposes the upstream `idr` CLI without changing its statistical
algorithm, defaults, output schema, or two-sample interface. It does not call a
peak caller, create pseudoreplicates, choose a biologically appropriate ranking
metric, or interpret whether a given IDR threshold is suitable for a study.

The BED9/explicit-rank requirement described above is an IDR 2.0.3 upstream
boundary, not a TAFFISH wrapper restriction or container dependency failure.

IDR 2.0.3 can also fail while formatting output when
`--use-nonoverlapping-peaks` actually retains a peak with no match in the other
sample (`min() arg is an empty sequence`). TAFFISH leaves this upstream behavior
unchanged; omit that option unless the input pair has no unmatched retained
peaks.

The supported interface is the public upstream `idr` CLI. Dormant upstream
Python internals such as `idr.symbolic` (SymPy/Theano) and `old_estimator()` (a
separate native estimator library) are not called by that CLI and are not part
of this app's runtime contract.

IDR is a local batch command. It has no bundled reference database, managed
network service, GPU/MPI backend, or online update step. Input and output paths
must be accessible through the TAFFISH container working-directory or mount
configuration.

The image packages plotting support, but smoke tests only validate deterministic
tiny fixtures and basic PNG structure; they do not replace scientific
validation on representative experimental data.

## Reproducibility Notes

- Upstream tag: `2.0.3`
- Upstream tag commit: `5072772a02ea189cc3edbd7dd6578e05379aa3d1`
- Source SHA256:
  `63e3be099b2deadfa8c7ccc3ab83659afe683f6a35bd41b2319c6ad58ca74de6`
- Runtime Python dependencies are exact-version pinned and recorded in
  `/opt/idr/share/doc/idr/requirements.freeze.txt`.
- The upstream source archive is retained at
  `/opt/idr/share/source/idr/idr-2.0.3.tar.gz`.
- Smoke tests independently verify identity/imports, a real IDR fit, plotting,
  gzip input, and bundled provenance artifacts without network access.

## Upstream and Citation

- Source: <https://github.com/nboley/idr>
- Release: <https://github.com/nboley/idr/releases/tag/2.0.3>
- ENCODE software record: <https://www.encodeproject.org/software/idr/>
- License: the tagged source includes the GNU GPL version 2 license text. Its
  legacy `setup.py` also contains inconsistent `GPL3` and `GPLv2+` labels; the
  image preserves the original source and license unchanged.
- Citation: Li Q, Brown JB, Huang H, Bickel PJ. Measuring reproducibility of
  high-throughput experiments. Annals of Applied Statistics 5(3), 2011.
- DOI: <https://doi.org/10.1214/11-AOAS466>
