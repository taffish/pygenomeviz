# taf-pygenomeviz

TAFFISH wrapper for pyGenomeViz 1.7.0, a Python package and CLI suite for
comparative genome visualization based on Matplotlib. This app includes the
upstream `pgv-*` commands, Python API access, static figure/HTML output support,
and the optional Streamlit browser GUI.

## Package Identity

- Package: `pygenomeviz`
- Version: `1.7.0-r1`
- Command: `taf-pygenomeviz`
- Image: `ghcr.io/taffish/pygenomeviz:1.7.0-r1`
- Kind: `tool`
- Native platforms: `linux/amd64`, `linux/arm64`
- Upstream: [moshi4/pyGenomeViz](https://github.com/moshi4/pyGenomeViz)
- Upstream license: MIT

## Installation

```bash
taf install pygenomeviz
```

You can also run the versioned wrapper produced by `taf publish` directly:

```bash
taf-pygenomeviz --help
```

## CLI Usage

pyGenomeViz does not provide one single umbrella analysis command. The TAFFISH
default command therefore prints a short command-suite summary:

```bash
taf-pygenomeviz -- --help
taf-pygenomeviz -- --version
```

For real work, call the upstream commands inside the same TAFFISH app
environment:

```bash
taf-pygenomeviz pgv-blast --help
taf-pygenomeviz pgv-mummer --help
taf-pygenomeviz pgv-mmseqs --help
taf-pygenomeviz pgv-pmauve --help
taf-pygenomeviz pgv-download --help
```

Typical upstream workflows use GenBank or GFF inputs and can write PNG, SVG,
PDF, HTML, or other Matplotlib-supported outputs. Mount or run from the
directory that contains your input files:

```bash
taf-pygenomeviz pgv-blast genome1.gbk genome2.gbk \
  -o pgv-blast-out --seqtype protein --show_scale_bar
```

The image includes the external tools used by the upstream CLI workflows:

- `pgv-blast`: NCBI BLAST+
- `pgv-mummer`: MUMmer
- `pgv-mmseqs`: MMseqs2
- `pgv-pmauve`: progressiveMauve

## Python API

The package can also be used from Python in the container:

```bash
taf-pygenomeviz python plot.py
```

Jupyter itself is not bundled as a server in this app. For reproducible
TAFFISH usage, prefer scripts or one-off Python commands. If a future workflow
needs a notebook server, that should be treated as a separate browser-service
design.

For small API checks, write a short script and run it through command mode:

```python
from pygenomeviz import GenomeViz

gv = GenomeViz()
track = gv.add_feature_track("seq1", 1000)
track.add_feature(100, 300, 1, label="geneA")
gv.savefig("pygenomeviz.svg")
```

```bash
taf-pygenomeviz python plot.py
```

Avoid relying on complex `python -c '...'` one-liners through the wrapper; a
script file is clearer and avoids shell-quoting differences across backends.

## Browser GUI

The recommended `pygenomeviz-gui` helper starts the upstream Streamlit browser
UI on container port `8501`. It prints the host URL, an SSH tunnel example, a
Ctrl-C stop instruction, and keeps internal Streamlit logs in
`/tmp/pygenomeviz-gui.log` unless startup fails.

Map the port from Docker or Podman before launching:

```bash
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8501:8501 -v \"$PWD:/work\"" \
taf-pygenomeviz pygenomeviz-gui --port 8501
```

The helper will print this default URL:

```text
http://127.0.0.1:8501/
```

For Podman:

```bash
TAFFISH_CONTAINER_BACKEND=podman \
TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:8501:8501 -v \"$PWD:/work\"" \
taf-pygenomeviz pygenomeviz-gui --port 8501
```

For an alternate host port, update both the host mapping and the GUI port if
you also change the container port:

```bash
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8510:8501 -v \"$PWD:/work\"" \
taf-pygenomeviz pygenomeviz-gui --port 8501 --host-port 8510
```

On a remote server, keep the app bound to localhost and tunnel the port:

```bash
ssh -L 8501:127.0.0.1:8501 user@server
```

Then open the same `http://127.0.0.1:8501/` URL in your local browser.

This is a Streamlit service, not a noVNC desktop. Ctrl-C stops the foreground
container session. Raw upstream `pgv-gui` is still available through command
mode if you want Streamlit's original terminal output, but `pygenomeviz-gui` is
the TAFFISH-style entry point. The app does not add TLS or authentication; keep
host port bindings on `127.0.0.1` on shared machines unless site access control
is in place. Apptainer browser-service behavior is site-dependent because port
and network policy vary across clusters.

## Data Boundary

`pgv-download` can fetch upstream example datasets. Those examples are not
pre-downloaded into the TAFFISH image, and smoke tests do not use the network.
Production GenBank, GFF, FASTA, and output directories should be supplied by
the user through normal TAFFISH container mounts or by running from the working
directory.

## Reproducibility Notes

- pyGenomeViz is installed from PyPI as `pygenomeviz[gui]==1.7.0`.
- External aligners are installed from Debian bookworm packages and smoke-tested
  for command availability.
- The smoke suite checks the pyGenomeViz runtime version, core CLI helps,
  external aligner availability, a minimal Python SVG rendering path, a tiny
  `pgv-pmauve` FASTA workflow, and basic `pygenomeviz-gui` Streamlit startup
  plus URL/Ctrl-C prompt output.
- Large comparative-genomics examples, remote dataset downloads, and manual
  browser interaction are outside the smoke scope.

## Upstream

- Homepage: <https://moshi4.github.io/pyGenomeViz/>
- Source: <https://github.com/moshi4/pyGenomeViz>
- Version page: <https://github.com/moshi4/pyGenomeViz/releases/tag/v1.7.0>
- PyPI: <https://pypi.org/project/pygenomeviz/1.7.0/>
- License: MIT
- Citation: Shimoyama Y. pyGenomeViz: A genome visualization python package for
  comparative genomics.
