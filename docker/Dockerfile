FROM python:3.11-slim-bookworm

ARG SYRI_VERSION=1.7.1
ARG SYRI_SOURCE_SHA256=37dc0ff99669e1111110843620719d88641075081c3104d37460525146f4705e
ARG CYTHON_VERSION=0.29.37
ARG NUMPY_VERSION=1.26.4
ARG PANDAS_VERSION=2.2.3
ARG PYTHON_DATEUTIL_VERSION=2.9.0.post0
ARG PYTZ_VERSION=2025.2
ARG TZDATA_VERSION=2025.2
ARG SIX_VERSION=1.17.0
ARG SCIPY_VERSION=1.14.1
ARG PSUTIL_VERSION=6.1.1
ARG IGRAPH_VERSION=0.11.8
ARG TEXTTABLE_VERSION=1.7.0
ARG PYSAM_VERSION=0.22.1
ARG PULP_VERSION=2.9.0
ARG LRS_VERSION=1.0.1
ARG LRS_WHEEL_SHA256=202da0be7e5d862589f249edb48191e9f27193c05041170d3838f160e5063412
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
            gzip \
            minimap2 \
            mummer \
            samtools; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/syri

RUN set -eux; \
    python -m venv /opt/syri/venv; \
    /opt/syri/venv/bin/python -m pip install --no-cache-dir --only-binary=:all: \
      "Cython==${CYTHON_VERSION}" \
      "numpy==${NUMPY_VERSION}" \
      "pandas==${PANDAS_VERSION}" \
      "python-dateutil==${PYTHON_DATEUTIL_VERSION}" \
      "pytz==${PYTZ_VERSION}" \
      "tzdata==${TZDATA_VERSION}" \
      "six==${SIX_VERSION}" \
      "scipy==${SCIPY_VERSION}" \
      "psutil==${PSUTIL_VERSION}" \
      "igraph==${IGRAPH_VERSION}" \
      "texttable==${TEXTTABLE_VERSION}" \
      "pysam==${PYSAM_VERSION}" \
      "pulp==${PULP_VERSION}"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://files.pythonhosted.org/packages/42/0d/edf67a8ec260ce1181f2ccbd677b82f9c2da7014ffd68effaf60094cb8b8/longestrunsubsequence-${LRS_VERSION}-py3-none-any.whl" \
      -o "/tmp/longestrunsubsequence-${LRS_VERSION}-py3-none-any.whl"; \
    echo "${LRS_WHEEL_SHA256}  /tmp/longestrunsubsequence-${LRS_VERSION}-py3-none-any.whl" | sha256sum -c -; \
    /opt/syri/venv/bin/python -m pip install --no-cache-dir --no-deps "/tmp/longestrunsubsequence-${LRS_VERSION}-py3-none-any.whl"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/schneebergerlab/syri/archive/refs/tags/v${SYRI_VERSION}.tar.gz" \
      -o syri.tar.gz; \
    echo "${SYRI_SOURCE_SHA256}  syri.tar.gz" | sha256sum -c -; \
    tar -xzf syri.tar.gz --strip-components=1; \
    /opt/syri/venv/bin/python -m pip install --no-cache-dir --no-build-isolation --no-deps .; \
    mkdir -p /opt/syri/share/doc/syri /opt/syri/share/licenses/syri /opt/syri/share/syri; \
    cp -a README.md README.rst example test /opt/syri/share/doc/syri/; \
    cp -a syri/scripts /opt/syri/share/syri/scripts; \
    install -m 0644 LICENSE /opt/syri/share/licenses/syri/LICENSE; \
    ln -sf /opt/syri/venv/bin/syri /usr/local/bin/syri; \
    ln -sf /opt/syri/venv/bin/chroder /usr/local/bin/chroder; \
    rm -f "/tmp/longestrunsubsequence-${LRS_VERSION}-py3-none-any.whl" syri.tar.gz

ENV PATH=/opt/syri/venv/bin:${PATH}
ENV PYTHONNOUSERSITE=1

RUN set -eux; \
    syri --version | grep -Fx "${SYRI_VERSION}" >/dev/null; \
    chroder --version | grep -Fx "${SYRI_VERSION}" >/dev/null; \
    syri -h 2>&1 | grep -F "Input Files" >/dev/null; \
    chroder -h 2>&1 | grep -F "coords" >/dev/null; \
    python3 -c 'import syri, numpy, pandas, scipy, psutil, igraph, pysam, pulp, longestrunsubsequence; assert syri.__version__ == "1.7.1"'; \
    command -v show-snps >/dev/null; \
    command -v nucmer >/dev/null; \
    minimap2 --version >/dev/null; \
    samtools --version >/dev/null

RUN set -eux; \
    mkdir -p /tmp/taf-syri-check; \
    cd /tmp/taf-syri-check; \
    printf '1\t240\t1\t240\t240\t240\t99.9\t1\t1\tChrA\tChrA\n' > coords.tsv; \
    if ! syri \
      -c coords.tsv \
      -F T \
      --nosv \
      --nosnp \
      --novcf \
      -k \
      --prefix smoke. \
      >/tmp/taf-syri-check.log 2>&1; then \
      cat /tmp/taf-syri-check.log >&2; \
      exit 1; \
    fi; \
    test -s smoke.synOut.txt; \
    if ! python3 -c 'from pathlib import Path; lines = Path("smoke.synOut.txt").read_text().splitlines(); assert lines[0].startswith("#\tChrA\t1\t240\t"); assert lines[1] == "1\t240\t1\t240"'; then \
      cat /tmp/taf-syri-check.log >&2; \
      cat smoke.synOut.txt >&2; \
      exit 1; \
    fi; \
    python3 -c 'print(">ChrA"); print("ACGT" * 60)' > ref.fa; \
    cp ref.fa qry.fa; \
    if ! chroder coords.tsv ref.fa qry.fa -F T -o smoke_chroder >/tmp/taf-chroder-check.log 2>&1; then \
      cat /tmp/taf-chroder-check.log >&2; \
      exit 1; \
    fi; \
    test -s smoke_chroder.qry.fasta; \
    test -s smoke_chroder.anno; \
    cd /; \
    rm -rf /tmp/taf-syri-check /tmp/taf-syri-check.log /tmp/taf-chroder-check.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=syri
