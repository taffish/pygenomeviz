ARG PYGENOMEVIZ_VERSION=1.7.0

FROM python:3.12-slim-bookworm

ARG PYGENOMEVIZ_VERSION

ENV DEBIAN_FRONTEND=noninteractive
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
ENV PIP_NO_CACHE_DIR=1

RUN apt-get -o Acquire::Retries=5 update \
 && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
      bash \
      ca-certificates \
      curl \
      fonts-dejavu-core \
      libgomp1 \
      mmseqs2 \
      mummer \
      ncbi-blast+ \
      progressivemauve \
 && rm -rf /var/lib/apt/lists/*

RUN python -m venv /opt/pygenomeviz

ENV PATH=/opt/pygenomeviz/bin:${PATH}
ENV PYTHONNOUSERSITE=1
ENV STREAMLIT_SERVER_ADDRESS=0.0.0.0
ENV STREAMLIT_SERVER_HEADLESS=true
ENV STREAMLIT_BROWSER_GATHER_USAGE_STATS=false

RUN python -m pip install --upgrade pip setuptools wheel \
 && python -m pip install "pygenomeviz[gui]==${PYGENOMEVIZ_VERSION}" \
 && python -m pip check

COPY docker/pygenomeviz /usr/local/bin/pygenomeviz
COPY docker/pygenomeviz-gui /usr/local/bin/pygenomeviz-gui

RUN chmod 755 /usr/local/bin/pygenomeviz /usr/local/bin/pygenomeviz-gui

RUN set -eux; \
    test "$(python -c 'import pygenomeviz; print(pygenomeviz.__version__)')" = "${PYGENOMEVIZ_VERSION}"; \
    pygenomeviz --version | grep -Fx "pyGenomeViz ${PYGENOMEVIZ_VERSION}" >/dev/null; \
    pgv-blast --version | grep -Fx "v${PYGENOMEVIZ_VERSION}" >/dev/null; \
    pgv-mummer --version | grep -Fx "v${PYGENOMEVIZ_VERSION}" >/dev/null; \
    pgv-mmseqs --version | grep -Fx "v${PYGENOMEVIZ_VERSION}" >/dev/null; \
    pgv-pmauve --version | grep -Fx "v${PYGENOMEVIZ_VERSION}" >/dev/null; \
    pgv-gui --help | grep -F "pyGenomeViz CLI for launching Streamlit Web Application" >/dev/null; \
    pygenomeviz-gui --help | grep -F "Start the pyGenomeViz Streamlit GUI" >/dev/null; \
    command -v blastn >/dev/null; \
    command -v nucmer >/dev/null; \
    command -v mmseqs >/dev/null; \
    command -v progressiveMauve >/dev/null; \
    python -c "from pygenomeviz import GenomeViz; gv=GenomeViz(); t=gv.add_feature_track('seq1', 1000); t.add_feature(100, 300, 1, label='geneA'); t.add_promoter(400); t.add_lollipop(500); t.add_highlight((600, 700)); gv.savefig('/tmp/pygenomeviz-check.svg')"; \
    test -s /tmp/pygenomeviz-check.svg; \
    grep -F "<svg" /tmp/pygenomeviz-check.svg >/dev/null; \
    rm -f /tmp/pygenomeviz-check.svg

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=pygenomeviz
