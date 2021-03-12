## How to

1. Clone the project using ssh instead of https
    - `git clone git@github.com:xnd-project/rbc.git`

2. Create a new conda environment
    - `mamba env create --file=~/git/Quansight/pearu-sandbox/conda-envs/rbc-dev.yaml --name=rbc-release`

3. Move to the conda env `rbc-release`
    - `conda activate rbc-release`

3. Run the script to tag a new version number
    - `./utils/tag-version version-number`

This event will trigger a couple of github actions that will release RBC automatically to PyPI and conda-forge.

### How to create a new release of RBC on conda-forge

- Run the script `update-conda-pkg` to release RBC to conda:
    - `./utils/update-conda-pkg version-number`

- Go to conda-forge and open a pull request there. i.e.:
[https://github.com/conda-forge/rbc-feedstock/pull/14](https://github.com/conda-forge/rbc-feedstock/pull/14)
