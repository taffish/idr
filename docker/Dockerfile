# Keep both stages on the same two-architecture Python index. To refresh,
# inspect the new index, pin its digest and repeat both native builds.
ARG PYTHON_IMAGE=python:3.11-slim-bookworm@sha256:239247b4474bd06f64928957080b8b3f0e6b889288c1d1c9cbe77ad489628254

FROM ${PYTHON_IMAGE} AS builder

ARG IDR_VERSION=2.0.4.2
ARG IDR_COMMIT=fa44f8698fc5eea698bc3c94d3fa8554fcfe3035
ARG IDR_SOURCE_SHA256=407f874fbe567ade139311fc005f9feddb0bd84366a54f6f5e2a100267fd6a31
ARG PIP_VERSION=25.1.1
ARG SETUPTOOLS_VERSION=75.8.2
ARG WHEEL_VERSION=0.45.1
ARG CYTHON_VERSION=0.29.37
ARG NUMPY_VERSION=1.23.5
ARG SCIPY_VERSION=1.10.1
ARG MATPLOTLIB_VERSION=3.7.5

ENV DEBIAN_FRONTEND=noninteractive
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
ENV PIP_NO_CACHE_DIR=1
ENV PYTHONNOUSERSITE=1

# The signed Debian package index can move. Recheck resolved build tools on
# a clean rebuild. No compiler packages are copied to the runtime.
RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "${attempt}" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

# Use the published pins from PyPI on both targets. Recheck resolved wheels
# if the index changes. A mismatched tag archive must stop the build until
# the repository, commit and archive have been compared with the originals.
RUN set -eux; \
    python -m venv /opt/idr-build; \
    /opt/idr-build/bin/python -m pip install \
      "pip==${PIP_VERSION}" \
      "setuptools==${SETUPTOOLS_VERSION}" \
      "wheel==${WHEEL_VERSION}" \
      "Cython==${CYTHON_VERSION}" \
      "numpy==${NUMPY_VERSION}"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://codeload.github.com/kundajelab/idr/tar.gz/refs/tags/${IDR_VERSION}" \
      -o "/tmp/idr-${IDR_VERSION}.tar.gz"; \
    echo "${IDR_SOURCE_SHA256}  /tmp/idr-${IDR_VERSION}.tar.gz" | sha256sum -c -; \
    mkdir -p /tmp/idr-source /tmp/idr-wheels; \
    tar -xzf "/tmp/idr-${IDR_VERSION}.tar.gz" -C /tmp/idr-source --strip-components=1; \
    /opt/idr-build/bin/python -m pip wheel \
      --no-build-isolation \
      --no-deps \
      --wheel-dir /tmp/idr-wheels \
      /tmp/idr-source; \
    python -m venv /opt/idr; \
    /opt/idr/bin/python -m pip install \
      "pip==${PIP_VERSION}" \
      "setuptools==${SETUPTOOLS_VERSION}" \
      "wheel==${WHEEL_VERSION}"; \
    /opt/idr/bin/python -m pip install --only-binary=:all: \
      "numpy==${NUMPY_VERSION}" \
      "scipy==${SCIPY_VERSION}" \
      "contourpy==1.3.2" \
      "cycler==0.12.1" \
      "fonttools==4.63.0" \
      "kiwisolver==1.5.0" \
      "matplotlib==${MATPLOTLIB_VERSION}" \
      "packaging==26.3" \
      "pillow==12.3.0" \
      "pyparsing==3.3.2" \
      "python-dateutil==2.9.0.post0" \
      "six==1.17.0"; \
    /opt/idr/bin/python -m pip install --no-deps /tmp/idr-wheels/idr-*.whl; \
    /opt/idr/bin/python -m pip check; \
    mkdir -p \
      /opt/idr/share/doc/idr \
      /opt/idr/share/licenses/idr \
      /opt/idr/share/source/idr \
      /opt/idr/share/testdata; \
    cp -a /tmp/idr-source/README.md /opt/idr/share/doc/idr/README.md; \
    cp -a /tmp/idr-source/LICENSE /opt/idr/share/licenses/idr/LICENSE; \
    cp -a /tmp/idr-source/tests/data/peak1_sub /opt/idr/share/testdata/peak1_sub.narrowPeak; \
    cp -a /tmp/idr-source/tests/data/peak2_sub /opt/idr/share/testdata/peak2_sub.narrowPeak; \
    cp -a "/tmp/idr-${IDR_VERSION}.tar.gz" \
      "/opt/idr/share/source/idr/idr-${IDR_VERSION}.tar.gz"; \
    /opt/idr/bin/python -m pip freeze --all | sort \
      > /opt/idr/share/doc/idr/requirements.freeze.txt; \
    { \
      printf 'upstream_repo=https://github.com/kundajelab/idr\n'; \
      printf 'upstream_tag=%s\n' "${IDR_VERSION}"; \
      printf 'upstream_commit=%s\n' "${IDR_COMMIT}"; \
      printf 'source_url=https://codeload.github.com/kundajelab/idr/tar.gz/refs/tags/%s\n' "${IDR_VERSION}"; \
      printf 'source_sha256=%s\n' "${IDR_SOURCE_SHA256}"; \
      printf 'reported_idr_version=2.0.3\n'; \
      printf 'python=3.11\n'; \
      printf 'build_only_cython=%s\n' "${CYTHON_VERSION}"; \
      printf 'numpy=%s\n' "${NUMPY_VERSION}"; \
      printf 'scipy=%s\n' "${SCIPY_VERSION}"; \
      printf 'matplotlib=%s\n' "${MATPLOTLIB_VERSION}"; \
    } > /opt/idr/share/doc/idr/source.txt; \
    find /opt/idr/lib/python3.11/site-packages -type d \
      \( -name tests -o -name test \) -prune -exec rm -rf '{}' +; \
    rm -rf \
      /opt/idr/lib/python3.11/site-packages/pip \
      /opt/idr/lib/python3.11/site-packages/pip-*.dist-info \
      /opt/idr/lib/python3.11/site-packages/pkg_resources \
      /opt/idr/lib/python3.11/site-packages/setuptools \
      /opt/idr/lib/python3.11/site-packages/setuptools-*.dist-info \
      /opt/idr/lib/python3.11/site-packages/wheel \
      /opt/idr/lib/python3.11/site-packages/wheel-*.dist-info; \
    rm -f /opt/idr/bin/pip /opt/idr/bin/pip3 /opt/idr/bin/pip3.11 /opt/idr/bin/wheel; \
    find /opt/idr -type d -name __pycache__ -prune -exec rm -rf '{}' +; \
    find /opt/idr -type f \( -name '*.pyc' -o -name '*.pyo' -o -name '*.a' \) -delete

FROM ${PYTHON_IMAGE}

ARG IDR_VERSION=2.0.4.2
# This tag keeps __version__ = 2.0.3. Verify the installed module separately.
ARG IDR_RUNTIME_VERSION=2.0.3
ARG IDR_SOURCE_SHA256=407f874fbe567ade139311fc005f9feddb0bd84366a54f6f5e2a100267fd6a31

ENV PATH=/opt/idr/bin:${PATH}
ENV PYTHONNOUSERSITE=1
ENV PYTHONDONTWRITEBYTECODE=1
ENV MPLBACKEND=Agg
ENV MPLCONFIGDIR=/tmp/matplotlib
ENV XDG_CACHE_HOME=/tmp

COPY --from=builder /opt/idr /opt/idr

RUN set -eux; \
    rm -rf \
      /usr/local/lib/python3.11/ensurepip \
      /usr/local/lib/python3.11/site-packages/pip \
      /usr/local/lib/python3.11/site-packages/pip-*.dist-info \
      /usr/local/lib/python3.11/site-packages/pkg_resources \
      /usr/local/lib/python3.11/site-packages/setuptools \
      /usr/local/lib/python3.11/site-packages/setuptools-*.dist-info \
      /usr/local/lib/python3.11/site-packages/wheel \
      /usr/local/lib/python3.11/site-packages/wheel-*.dist-info; \
    rm -f \
      /usr/local/bin/pip \
      /usr/local/bin/pip3 \
      /usr/local/bin/pip3.11 \
      /usr/local/bin/wheel; \
    ! command -v pip; \
    ! command -v wheel; \
    idr --version 2>&1 | grep -Fx "IDR ${IDR_RUNTIME_VERSION}" >/dev/null; \
    idr --help 2>&1 | grep -F 'Irreproducible Discovery Rate' >/dev/null; \
    python -c 'import importlib.metadata as md; assert md.version("idr") == "2.0.3"; import idr, idr.inv_cdf, matplotlib, numpy, scipy; print("idr-runtime-ok")' \
      | grep -Fx 'idr-runtime-ok' >/dev/null; \
    echo "c931c661e41ba6dbfd1a907b63f31f30795efc0c623ae7910580187a3c5f9f07  /opt/idr/lib/python3.11/site-packages/idr/idr.py" | sha256sum -c -; \
    echo "${IDR_SOURCE_SHA256}  /opt/idr/share/source/idr/idr-${IDR_VERSION}.tar.gz" \
      | sha256sum -c -; \
    tmp=/tmp/taf-idr-build; \
    mkdir -p "${tmp}"; \
    cp /opt/idr/share/testdata/peak1_sub.narrowPeak "${tmp}/peak1.narrowPeak"; \
    cp /opt/idr/share/testdata/peak2_sub.narrowPeak "${tmp}/peak2.narrowPeak"; \
    idr \
      --samples "${tmp}/peak1.narrowPeak" "${tmp}/peak2.narrowPeak" \
      --input-file-type narrowPeak \
      --output-file "${tmp}/idr.txt" \
      --quiet; \
    test -s "${tmp}/idr.txt"; \
    test "$(wc -l < "${tmp}/idr.txt")" -eq 71; \
    rm -rf "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=idr
