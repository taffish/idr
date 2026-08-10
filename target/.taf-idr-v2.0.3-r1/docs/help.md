taf-idr 2.0.3-r1

TAFFISH wrapper for IDR 2.0.3, comparing ranked peak lists from two replicates.

Usage:
  taf-idr [TAF-APP-OPTION]
  taf-idr -- [IDR-ARGS...]
  taf-idr idr [IDR-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show the TAFFISH package version
  --compile        Print the generated runner
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-idr -- --help
  taf-idr -- --version

Basic narrowPeak comparison:
  taf-idr -- \
    --samples replicate1.narrowPeak replicate2.narrowPeak \
    --input-file-type narrowPeak \
    --rank signal.value \
    --output-file idr.txt \
    --plot

Explicit command mode:
  taf-idr idr --samples rep1.narrowPeak rep2.narrowPeak -o idr.txt

Required option:
  --samples FILE1 FILE2       Exactly two ranked replicate peak files

Common options:
  --peak-list FILE            Optional oracle/merged peak list
  --input-file-type TYPE      narrowPeak, broadPeak, bed, or gff
  --rank FIELD                signal.value, p.value, q.value, score, or index
  -o, --output-file FILE      Tabular output; default idrValues.txt
  --output-file-type TYPE     narrowPeak, broadPeak, or bed
  -l, --log-output-file FILE  Log destination; default stderr
  -i, --idr-threshold FLOAT   Return peaks below this global IDR value
  --soft-idr-threshold FLOAT  Summary cutoff; default 0.05
  --plot                      Write <output-file>.png
  --use-nonoverlapping-peaks  Keep unmatched peaks with score zero
  --peak-merge-method METHOD  sum, avg, min, or max
  --only-merge-peaks          Merge matching peaks without model fitting
  --random-seed INTEGER       Tie-breaking seed; default 0
  --max-iter INTEGER          Maximum optimizer iterations; default 3000
  --convergence-eps FLOAT     Convergence tolerance; default 1e-6
  --verbose                   Additional diagnostic output
  --quiet                     Suppress status messages

Input and output notes:
  - Both sample files must use the selected input type.
  - Plain-text and gzip-compressed input files are supported.
  - narrowPeak/broadPeak default to signal.value. IDR 2.0.3 BED input requires
    explicit --rank and at least 9 fields; standard BED6 fails upstream.
  - --peak-list selects one overlapping replicate peak per oracle peak.
  - --plot uses the included headless Matplotlib runtime and writes PNG output.

Packaged commands and data:
  idr      Upstream IDR 2.0.3 command-line interface
  python   Python 3.11 with NumPy, SciPy, Matplotlib, and idr.inv_cdf
  /opt/idr/share/  Upstream source, license, docs, provenance, and tiny fixtures

Boundaries:
  - This app does not call peaks, create pseudoreplicates, or choose rank/threshold.
  - It exposes the public CLI unchanged; private upstream Python modules are unsupported.
  - Dormant symbolic/old-estimator internals need unbundled optional dependencies.
  - Upstream 2.0.3 may fail formatting truly unmatched --use-nonoverlapping-peaks.
  - No reference database, network service, GPU, MPI, or online update is used.
  - Paths must be accessible through the TAFFISH working directory or mounts.
  - Tiny smoke fixtures verify runtime behavior, not study-level validity.

Container:
  image: ghcr.io/taffish/idr:2.0.3-r1
  supported native platforms: linux/amd64, linux/arm64
  supported backends: apptainer, podman, docker

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream tagged source: GNU GPL version 2 license text; legacy setup.py
  contains inconsistent GPL3 and GPLv2+ labels. Original files are preserved.
  Bundled Python dependencies retain their own license terms.

Upstream:
  source:   https://github.com/nboley/idr
  release:  https://github.com/nboley/idr/releases/tag/2.0.3
  ENCODE:   https://www.encodeproject.org/software/idr/
  citation: https://doi.org/10.1214/11-AOAS466
