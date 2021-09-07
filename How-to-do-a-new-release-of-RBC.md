## How to

1. Clone the project using ssh instead of https:
    - `git clone git@github.com:xnd-project/rbc.git`

2. Create a new conda environment (you may use conda instead of mamba):
    - `mamba env create --file=~/git/Quansight/pearu-sandbox/conda-envs/rbc-dev.yaml --name=rbc-release`

3. Move to the conda env `rbc-release`:
    - `conda activate rbc-release`

4. Run the script to run all rbc tests (omnisci related tests are skipped if its server is not available) and tag a new version number:
    - `cd rbc`
    - `bash ./utils/tag-version.sh version-number`

This event will trigger a couple of github actions that will release RBC automatically to PyPI and conda-forge.

Tagging a version number also sets a new rbc version string `rbc.__version__`.

### How to create a new release of RBC on conda-forge

- Run the script `update-conda-pkg` to release RBC to conda:
    - `bash ./utils/update-conda-pkg version-number`

- Go to conda-forge and open a pull request there. See
[https://github.com/conda-forge/rbc-feedstock/pull/14](https://github.com/conda-forge/rbc-feedstock/pull/14) for an example.

- If you're unsure of which commands to use to restart the CI for instance, see https://conda-forge.org/docs/maintainer/infrastructure.html
