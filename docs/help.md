taf-idr 2.0.4.2-r1

Compare two ranked peak files with IDR. The packaged tag is 2.0.4.2.
The unmodified program and Python distribution still report 2.0.3.
IDR echoes the command on help, version and errors. Check exit status too.

Usage:
  taf-idr -h | --help               Show wrapper help
  taf-idr -v | --version            Show package version
  taf-idr --compile [ARGS...]       Print the generated runner
  taf-idr -- --help                 Show IDR options
  taf-idr -- --version              Show IDR's own version
  taf-idr -- [IDR-ARGS...]          End wrapper option parsing
  taf-idr idr [IDR-ARGS...]         Select the upstream command explicitly

Examples (use a fresh writable working directory for each run):
  taf-idr -- --samples replicate1.narrowPeak replicate2.narrowPeak \
    --input-file-type narrowPeak --rank signal.value --output-file idr.txt --plot
  taf-idr idr --samples rep1.narrowPeak rep2.narrowPeak -o idr.txt
  taf-idr -- -s /opt/idr/share/testdata/peak1_sub.narrowPeak \
    /opt/idr/share/testdata/peak2_sub.narrowPeak -o tiny.txt

Input:
  -s, --samples FILE1 FILE2    Exactly two files of the same type
  --input-file-type TYPE       narrowPeak (default), broadPeak, bed or gff
  -p, --peak-list FILE         Oracle list in the same format
  --rank FIELD                 Peak ranks include signal.value (default), p.value, q.value
  --peak-merge-method METHOD   sum, avg, min or max
  --only-merge-peaks           Skip fitting and plotting. IDRs are placeholders.

Use plain or gzip (.gz) files in the working directory or a configured mount.
No database, service or update is needed. Tiny files test the software only.
Use simple names. The generated shell can split a space after outer quotes
are removed. Preserve inner quotes, for example -s "'sample one'" m2.
Check --compile before running. Avoid untrusted shell text.

Output and fitting:
  -o, --output-file FILE       Table (default idrValues.txt). '-' is a filename.
  --output-file-type TYPE      narrowPeak, broadPeak or bed (GFF defaults to bed)
  -l, --log-output-file FILE   Log (default stderr)
  -i, --idr-threshold FLOAT    Keep global IDR <= cutoff (default 1)
  --soft-idr-threshold FLOAT   Summary/plot cutoff (defaults to -i or 0.05)
  --plot                       Write FILE.png after fitting, without a display
  --use-best-multisummit-IDR   With --plot also write FILE.noalternatesummitpeaks.png
  --random-seed INT            Tie breaking (0)
  --max-iter INT               Iteration limit (3000)
  --convergence-eps FLOAT      Tolerance (1e-6)
  --verbose | --quiet          More diagnostics or fewer status messages

Check these upstream behaviors before running:
  Back up inputs. Use separate new paths for the table and PNGs. Send logs to
  stderr or a separate new file. Even at exit 0, -l sharing the table or either
  --plot path can mix text into the table or corrupt the matching PNG.
  Check status, log and table fields. Check CRCs and fully decode every PNG.
  IDR can truncate files, even inputs, before validation. Failure can leave
  empty or partial tables, merged rows and stale or newly saved plots.
  Check that selected scores and both cutoffs are finite. One nan or inf score
  can change ranks and the fit despite exit 0 and finite IDRs. Check output scores.
  With -i nan alone, IDR can exit 0, keep all rows and count zero at the
  inherited soft cutoff. Check row counts against the hard cutoff. The soft
  count tests retained rows. Both summaries use all merged peaks as denominator.
  Fitting needs 20+ merged peaks. Merge-only IDR is 1. A hard cutoff < 1 drops all.
  Normal IDRs use -log10 (six decimals, capped at 5). Check input summits.
  Missing -1 can appear as replicate offset 0. Tied best values can remain
  in the second plot. Colors use > the soft cutoff even where labels say >=.
  A Matplotlib cache warning can indicate a non-root fallback under /tmp.
  For bed, use --rank score or a 1-based column like --rank 7. Columns 7-9
  must be numeric. BED6 or missing rank fails. Indexes <= 0 can count backward.
  For gff, omit --rank (explicit score can fail). Check starts, copied without
  subtracting one. Use bed output for bed, gff and peak files with --rank score.
  Numeric ranks fail on peak files. Check signs too. Peak and BED inputs can
  reject negative scores that GFF accepts.
  --use-nonoverlapping-peaks without an oracle can leave partial output
  and fail on an unmatched peak. Omit it for paired-only results.
  Check oracle matches. A chain can admit a peak with no direct overlap.
  --use-old-output-format changes columns and can fail with unmatched peaks.
  Use the normal table and verify replicate positions and scores.

Container:
  ghcr.io/taffish/idr:2.0.4.2-r1
  Linux amd64: Docker, Podman, Apptainer. Linux arm64: Docker, Podman.
  TAFFISH_CONTAINER_BACKEND=podman taf-idr -- --version
  TAFFISH_CONTAINER_BACKEND=docker taf-idr -- --version
  TAFFISH_CONTAINER_BACKEND=apptainer taf-idr -- --version
  Includes idr, Python 3.11, NumPy, SciPy, Matplotlib and idr.inv_cdf.
  Private symbolic and old-estimator internals require unbundled dependencies.
  See /opt/idr/share/ for the source, license, docs and fixtures.
  Packaging: Apache-2.0. Source ships GPL v2 text and mixed setup labels.
  Manual: https://github.com/kundajelab/idr/blob/2.0.4.2/README.md
  Citation: https://doi.org/10.1214/11-AOAS466
