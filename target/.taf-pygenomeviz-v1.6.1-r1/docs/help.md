taf-pygenomeviz 1.6.1-r1

TAFFISH wrapper for pyGenomeViz, a Python package and CLI suite for
comparative genome visualization with static figure/HTML output and an
optional Streamlit browser GUI.

Common use:
  taf-pygenomeviz -- --help
  taf-pygenomeviz -- --version
  taf-pygenomeviz pgv-blast --help
  taf-pygenomeviz pgv-mummer --help
  taf-pygenomeviz pgv-mmseqs --help
  taf-pygenomeviz pgv-pmauve --help
  taf-pygenomeviz pgv-download --help
  taf-pygenomeviz python plot.py

CLI workflows:
  taf-pygenomeviz pgv-blast genome1.gbk genome2.gbk \
    -o pgv-blast-out --seqtype protein --show_scale_bar

  taf-pygenomeviz pgv-mummer genome1.gbk genome2.gbk \
    -o pgv-mummer-out --show_scale_bar

  taf-pygenomeviz pgv-mmseqs genome1.gbk genome2.gbk \
    -o pgv-mmseqs-out --show_scale_bar

  taf-pygenomeviz pgv-pmauve genome1.gbk genome2.gbk \
    -o pgv-pmauve-out --show_scale_bar

Browser GUI:
  TAFFISH_CONTAINER_BACKEND=docker \
  TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8501:8501 -v \"$PWD:/work\"" \
  taf-pygenomeviz pygenomeviz-gui --port 8501

The helper prints the URL, an SSH tunnel example, and how to stop the
foreground GUI session with Ctrl-C. The default URL is:
  http://127.0.0.1:8501/

Podman GUI example:
  TAFFISH_CONTAINER_BACKEND=podman \
  TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:8501:8501 -v \"$PWD:/work\"" \
  taf-pygenomeviz pygenomeviz-gui --port 8501

Alternate host port:
  TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8510:8501 -v \"$PWD:/work\"" \
  taf-pygenomeviz pygenomeviz-gui --port 8501 --host-port 8510

Remote server over SSH:
  On the server, run pygenomeviz-gui with a localhost port mapping.
  From your laptop, tunnel the port:
    ssh -L 8501:127.0.0.1:8501 user@server
  Then open the same 127.0.0.1 URL in your local browser.

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Command-mode notes:
  pyGenomeViz has multiple upstream commands rather than one umbrella analysis
  command. The default pygenomeviz command only prints a short suite summary.
  Run pgv-blast, pgv-mummer, pgv-mmseqs, pgv-pmauve, pgv-download,
  pygenomeviz-gui, pgv-gui, python, or other container commands directly
  through command mode.

Included external tools:
  - pgv-blast uses NCBI BLAST+
  - pgv-mummer uses MUMmer
  - pgv-mmseqs uses MMseqs2
  - pgv-pmauve uses progressiveMauve

Data and GUI notes:
  - Mount host data or run from the input directory when using GenBank, GFF,
    FASTA, or output files.
  - pgv-download requires network access and is not used by smoke tests.
  - Jupyter is not bundled as a notebook server; use Python scripts or command
    mode for reproducible API usage.
  - Prefer taf-pygenomeviz python script.py for Python API usage. Complex
    python -c one-liners can be fragile through generated shell wrappers.
  - pygenomeviz-gui is the recommended TAFFISH GUI helper. Raw upstream pgv-gui
    remains available if you want Streamlit's original terminal output.
  - The GUI is a Streamlit service, not a noVNC desktop. Keep host port
    bindings on 127.0.0.1 on shared machines unless access control is in place.
  - Apptainer browser-service support is site-dependent.

Container:
  image: ghcr.io/taffish/pygenomeviz:1.6.1-r1
  supported backends: apptainer, podman, docker
  supported native platforms: linux/amd64, linux/arm64

Upstream:
  project: pyGenomeViz
  homepage: https://moshi4.github.io/pyGenomeViz/
  source:   https://github.com/moshi4/pyGenomeViz
  version:  v1.6.1
  package:  pypi://pygenomeviz[gui]==1.6.1
  license: MIT
  citation: Shimoyama Y. pyGenomeViz: A genome visualization python package
            for comparative genomics.
