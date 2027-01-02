# pyGenomeViz

pyGenomeViz draws comparative genome maps as static figures or HTML.

pyGenomeViz is developed by the [pyGenomeViz project](https://moshi4.github.io/pyGenomeViz/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `pygenomeviz` · `1.7.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/pygenomeviz/1.7.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/pygenomeviz) and [GHCR](https://github.com/taffish/pygenomeviz/pkgs/container/pygenomeviz).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Graphical Interface](#graphical-interface) · [Inputs and Outputs](#inputs-and-outputs) · [Citation](#license-and-citation)**

## What's Included

**pyGenomeViz 1.7.0** provides a command summary through `pygenomeviz`. Put the program you want after the launcher.

- **Comparison plots** — `pgv-blast`, `pgv-mummer`, `pgv-mmseqs` and `pgv-pmauve` use the included command-line backends.
- **Browser** — `pygenomeviz-gui` starts a Streamlit session. `pgv-gui` is the original launcher.
- **Scripts** — `python` runs **Python 3.12.13** with `import pygenomeviz`. A Jupyter server is separate.
- **Downloads** — `pgv-download` retrieves data over the network.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install pygenomeviz 1.7.0-r1
```

## Data and Databases

### Data Boundary

`pgv-download` can fetch upstream example datasets. Those examples are not
pre-downloaded into the TAFFISH image, and smoke tests do not use the network.
Production GenBank, GFF, FASTA, and output directories should be supplied by
the user through normal TAFFISH container mounts or by running from the working
directory.

## Quick Start

Place `genome1.gbk` and `genome2.gbk` in a writable working directory. Use a fresh `pgv-blast-out/` directory for the comparison.

```sh
taf-pygenomeviz-v1.7.0-r1 pgv-blast genome1.gbk genome2.gbk \
  -o pgv-blast-out --seqtype protein --show_scale_bar
```

Open the comparison figure in `pgv-blast-out/` and look for the scale bar.

## Usage

Select a comparison command such as `pgv-blast` or `pgv-mummer`, or use `python` to run a custom plotting script.

### CLI Usage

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

### Python API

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

### TAFFISH help

```sh
taf-pygenomeviz-v1.7.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/pygenomeviz/1.7.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Graphical Interface

For Streamlit, map host loopback port `8501` to container port `8501`, start `pygenomeviz-gui` and open the printed URL. Press Ctrl-C to stop.

### Browser GUI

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

## Inputs and Outputs

Typical inputs are GenBank or GFF files. Keep them in the working directory or mount their location. Figure formats include PNG, SVG and PDF, with HTML also available.

## Technical Details

Release: [v1.7.0-r1](https://github.com/taffish/pygenomeviz/tree/v1.7.0-r1) · [Package manifest](https://github.com/taffish/pygenomeviz/blob/3adb9ba2ede0ee650ce924202f605135d5598a93/taffish.toml) · Image: `ghcr.io/taffish/pygenomeviz:1.7.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for pyGenomeViz 1.7.0, a Python package and CLI suite for
comparative genome visualization based on Matplotlib. This app includes the
upstream `pgv-*` commands, Python API access, static figure/HTML output support,
and the optional Streamlit browser GUI.

</details>

<details>
<summary>Package Identity</summary>

- Package: `pygenomeviz`
- Version: `1.7.0-r1`
- Command: `taf-pygenomeviz`
- Image: `ghcr.io/taffish/pygenomeviz:1.7.0-r1`
- Kind: `tool`
- Native platforms: `linux/amd64`, `linux/arm64`
- Upstream: [moshi4/pyGenomeViz](https://github.com/moshi4/pyGenomeViz)
- Upstream license: MIT

</details>

<details>
<summary>Installation notes and alternatives</summary>

```bash
taf install pygenomeviz
```

After installation, check the installed command:

```bash
taf-pygenomeviz --help
```

</details>

<details>
<summary>Reproducibility Notes</summary>

- pyGenomeViz is installed from PyPI as `pygenomeviz[gui]==1.7.0`.
- External aligners are installed from Debian bookworm packages and smoke-tested
  for command availability.
- The smoke suite checks the pyGenomeViz runtime version, core CLI helps,
  external aligner availability, a minimal Python SVG rendering path, a tiny
  `pgv-pmauve` FASTA workflow, and basic `pygenomeviz-gui` Streamlit startup
  plus URL/Ctrl-C prompt output.
- Large comparative-genomics examples, remote dataset downloads, and manual
  browser interaction are outside the smoke scope.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Homepage: <https://moshi4.github.io/pyGenomeViz/>
- Source: <https://github.com/moshi4/pyGenomeViz>
- Version page: <https://github.com/moshi4/pyGenomeViz/releases/tag/v1.7.0>
- PyPI: <https://pypi.org/project/pygenomeviz/1.7.0/>
- License: MIT
- Citation: Shimoyama Y. pyGenomeViz: A genome visualization python package for
  comparative genomics.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
