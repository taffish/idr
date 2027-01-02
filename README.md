# IDR

IDR compares two ranked peak lists to measure reproducibility between experimental replicates.

IDR is developed by the [IDR project](https://github.com/kundajelab/idr). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `idr` · `2.0.4.2-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/idr/2.0.4.2-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/idr) and [GHCR](https://github.com/taffish/idr/pkgs/container/idr).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

IDR 2.0.4.2 provides `idr` for comparing two ranked peak lists and producing tables and optional PNG plots. Fitting needs at least 20 merged peaks. Use distinct new output paths because IDR can truncate files before validation.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install idr 2.0.4.2-r1
```

## Quick Start

Start in a fresh writable directory. Both example narrowPeak files are bundled with the tool.

```sh
taf-idr-v2.0.4.2-r1 -- -s /opt/idr/share/testdata/peak1_sub.narrowPeak  /opt/idr/share/testdata/peak2_sub.narrowPeak -o tiny.txt
```

Check that `tiny.txt` contains result rows. The small example tests the software only.

## Usage

### Install and run

```sh
taf install idr
taf-idr --version
taf-idr --help
taf-idr -- --version
taf-idr -- --help
```

The first two queries describe the package. After `--`, wrapper option
processing stops and command selection still applies. An option first selects
`idr`. Use `taf-idr idr ...` to select it explicitly. Native help, version and
errors can also echo the invocation to stdout.

Use a fresh writable directory for each example. Check the exit status as
well as the files. The two tiny examples in the image exercise a fit with
71 output rows.

```sh
taf-idr -- -s /opt/idr/share/testdata/peak1_sub.narrowPeak \
  /opt/idr/share/testdata/peak2_sub.narrowPeak -o tiny.txt
```

With two local files in the working directory, the following command writes
`idr.txt` and `idr.txt.png`.

```sh
taf-idr -- --samples replicate1.narrowPeak replicate2.narrowPeak \
  --input-file-type narrowPeak --rank signal.value --output-file idr.txt --plot
```

An explicit invocation without plotting is also supported.

```sh
taf-idr idr --samples rep1.narrowPeak rep2.narrowPeak \
  --input-file-type narrowPeak --output-file idr.txt
```

Use working-directory paths or configured mounts. **Prefer simple filenames.**
TAFFISH 0.13.0 generates a shell command. A space protected only by the
calling shell's quotes can split on the next pass and cause a missing or
incorrect file selection. For a literal filename `sample one`, pass
`-s "'sample one'" m2` so the inner quotes survive. Check `taf-idr --compile`
with the intended arguments first. When preparing a wrapper argument vector
programmatically, apply POSIX shell quoting to individual path tokens before
passing that vector. Do not interpolate untrusted shell text.

### TAFFISH help

```sh
taf-idr-v2.0.4.2-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/idr/2.0.4.2-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs and matching

Supply exactly two files with `-s` or `--samples`. Use a consistent input
format, including any oracle list (`-p` or `--peak-list`). A filename ending in
`.gz` selects gzip input. IDR takes file paths. A readable `/dev/stdin` can
supply one plain input when stdin is available. The tool does not call peaks
or generate pseudoreplicates.

| Input type | Rank and output guidance |
| --- | --- |
| `narrowPeak` | Default input. Use ten fields. Rank by `signal.value` (default), `p.value` or `q.value`. Default output has 20 columns. |
| `broadPeak` | Nine fields. Same usual rank choices as narrowPeak. Default output has 17 columns. |
| `bed` | Give `--rank score` or a positive 1-based index such as `--rank 7`. Include numeric fields 7–9 even when ranking by score. Use BED output (14 columns). |
| `gff` | Use numeric scores and omit `--rank`. Default output is BED. Check coordinates because IDR copies the start without a one-base adjustment. |

The following behaviors come from the
[tagged parser and writer](https://github.com/kundajelab/idr/blob/2.0.4.2/idr/idr.py).

- BED6 or an omitted BED rank fails. Zero and negative indexes may silently
  count from the end. Verify the selected column, field count and data type.
  A numeric rank fails on peak input. With a peak-file `--rank score`, prefer
  BED output because the ordinary peak writer can raise a lookup error.
  Likewise use BED output for BED and GFF input. For GFF even explicit
  `--rank score` can fail. Omit that option.
- **Check that all scores used for ranking or merging are finite.** Check
  both samples and any oracle list. One `nan` or `inf` can change ranks and
  the fitted results even if IDR exits 0 and both IDR columns look finite.
  Check the merged and replicate scores in the output too. If you find a
  nonfinite value, verify the source data before rerunning in a fresh directory.
- Check signs separately. The peak/BED loader can reject negative scores
  that GFF accepts.
  `--allow-negative-scores` bypasses the loader check. It does not guarantee a
  meaningful fit or valid logarithmic plot.
- Without an oracle, IDR groups overlapping intervals by contig and strand.
  The default merge is sum for signal, score and column indexes, or minimum
  for p/q ranks. `--peak-merge-method` accepts `sum`, `avg`, `min` and `max`.
  With an oracle, IDR selects one candidate per replicate within a connected
  group. A chain can include a candidate with no direct oracle overlap. Check
  the reported coordinates against the oracle. Check input summits too.
  An unavailable summit (`-1`) may produce a replicate offset of zero.
- `--use-nonoverlapping-peaks` without an oracle can leave partial rows and
  fail with an empty-sequence error when a retained peak lacks a partner.
  Omit this flag if paired-only results suffice. With an oracle, inspect
  missing matches for placeholder positions and zero scores. Avoid combining
  unmatched peaks with `--use-old-output-format`, which can also fail.

### Outputs and file safety

**Back up inputs and reserve separate new paths for every output.** The
default table is `idrValues.txt`. `-o -` writes a file named `-`. Leave logs on
stderr or give `-l` (`--log-output-file`) its own new file. IDR can open the
log during argument parsing and the table before validation. Reusing an input
path can truncate it. Failure can leave empty or partial files, merged rows,
a newly written PNG or an old plot.

**Check the log path against the table and both possible plot names.** With
`--plot`, reserve `<table>.png` and, with `--use-best-multisummit-IDR`,
`<table>.noalternatesummitpeaks.png`. If `-l` shares any of these output
paths, IDR can exit 0 while writing log text into the table or corrupting
the matching PNG. Even the PNG signature and file size can look right.
Check the exit status, log, row count and fields. Verify chunk checksums
(CRCs) and fully decode every expected image.

- Fitting needs at least 20 merged peaks. With fewer, IDR can write merged
  rows and then fail. `--only-merge-peaks` skips the fit and plotting, sets
  placeholder IDRs to 1 and can succeed with zero rows. A hard cutoff below
  1 drops all these placeholders.
- `--output-file-type` selects `narrowPeak`, `broadPeak` or `bed`. The normal
  table adds local and global IDRs as negative base-10 logarithms, capped
  at 5 and printed with six decimals, followed by replicate details. The
  legacy writer instead produces 12 columns with linear IDRs.
- **Use finite values for both cutoffs.** The hard cutoff (`-i` or
  `--idr-threshold`, default 1) keeps rows with global IDR at or below it
  on the original scale. The soft cutoff (`--soft-idr-threshold`) defaults
  to an explicit hard cutoff or to 0.05. It counts retained rows at or below
  that value and controls plot colors. Both log counts use all merged peaks
  as the denominator. Check the table against the hard count and read the
  soft count separately. Colors use strictly greater than, even where the
  title shows `>=`.
- On the tiny files above, the default run writes 71 rows and counts 53/71
  at the soft cutoff. With `-i 0.05` it writes 53 rows. Supplying `-i nan`
  alone can silently defeat filtering. IDR exited 0, wrote all 71 rows and
  reported 0/71 at the inherited `nan` cutoff. These values illustrate the
  software's behavior only.
- `--plot` saves `<table>.png` after fitting and before the table is written.
  Adding `--use-best-multisummit-IDR` assigns the best local IDR within a
  shared coordinate group and adds `<table>.noalternatesummitpeaks.png`.
  The table retains matching rows subject to the hard cutoff, and tied best
  values can survive in the second plot. When Matplotlib warns that a
  non-root cache is unwritable, check that its fallback under `/tmp` is
  writable and that the requested PNGs were produced.

## Technical Details

Release: [v2.0.4.2-r1](https://github.com/taffish/idr/tree/v2.0.4.2-r1) · [Package manifest](https://github.com/taffish/idr/blob/76e25938bde6419ddf7c411f77bca8854564f00d/taffish.toml) · Image: `ghcr.io/taffish/idr:2.0.4.2-r1`

<details>
<summary>Package overview</summary>

Compare two ranked peak lists with the upstream Irreproducible Discovery Rate
(IDR) command. Package `idr 2.0.4.2-r1` uses the
[kundajelab/idr 2.0.4.2 tag](https://github.com/kundajelab/idr/tree/2.0.4.2)
and the image `ghcr.io/taffish/idr:2.0.4.2-r1`.

**Why does IDR say 2.0.3?** The tag retains `2.0.3` in
[`idr/__init__.py`](https://github.com/kundajelab/idr/blob/2.0.4.2/idr/__init__.py).
The CLI and the Python distribution both use that string. Check the wrapper
version and the source record below to identify this package.

</details>

<details>
<summary>Runtime and verification</summary>

| Native platform | Engines exercised with this candidate |
| --- | --- |
| Linux amd64 (xjp, x86_64) | Docker, Podman and a read-only Apptainer SIF |
| Linux arm64 (Apple Silicon host, Linux VMs) | Docker and Podman |

Set `TAFFISH_CONTAINER_BACKEND` to `docker`, `podman` or `apptainer` where
available. Each listed engine ran the manifest commands independently without
network access. Docker and Podman also ran them as a nonzero user on a
read-only root with temporary scratch. Real wrapper runs used host files.
These checks use small fixtures and synthetic numbers. They test software
behavior and do not establish scientific accuracy or select analysis cutoffs.

The runtime includes Python 3.11, NumPy 1.23.5, SciPy 1.10.1 and Matplotlib
3.7.5 with the headless Agg backend. Plotting is a file operation. No database,
managed service, GPU, MPI or online update is required. The supported
interface is the upstream `idr` command. The Python interpreter and libraries
are also available. Dormant symbolic and old-estimator code needs additional
dependencies outside the CLI. Build-only Cython 0.29.37 regenerates the
`idr.inv_cdf` extension. Compilers stay in the builder. The visible runtime
excludes pip, the build tools, dependency test trees and static libraries
under the virtual environment.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0.

### Source and attribution

- [Tagged archive](https://codeload.github.com/kundajelab/idr/tar.gz/refs/tags/2.0.4.2),
  commit `fa44f8698fc5eea698bc3c94d3fa8554fcfe3035`.
- Archive SHA-256
  `407f874fbe567ade139311fc005f9feddb0bd84366a54f6f5e2a100267fd6a31`.
  The source is kept at `/opt/idr/share/source/idr/idr-2.0.4.2.tar.gz`.
  The installed `idr/idr.py` SHA-256 is
  `c931c661e41ba6dbfd1a907b63f31f30795efc0c623ae7910580187a3c5f9f07`.
- `/opt/idr/share/doc/idr/` contains the upstream README, `source.txt` and
  the build-time `requirements.freeze.txt`. The latter precedes removal of
  packaging tools. The Python base index is pinned in the Dockerfile.
  Debian build packages and wheel availability depend on their indexes.
- TAFFISH packaging is Apache-2.0. The tagged upstream source ships GPL v2
  text, retained at `/opt/idr/share/licenses/idr/LICENSE`. Its legacy setup
  metadata says both GPL3 and GPLv2+. The source and those notices are
  preserved. Bundled Python packages retain their own terms.
- See the [upstream manual](https://github.com/kundajelab/idr/blob/2.0.4.2/README.md)
  and [ENCODE software record](https://www.encodeproject.org/software/idr/).
  Cite Li Q, Brown JB, Huang H, Bickel PJ, “Measuring reproducibility of
  high-throughput experiments,” Annals of Applied Statistics 5(3), 2011,
  [doi:10.1214/11-AOAS466](https://doi.org/10.1214/11-AOAS466).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
