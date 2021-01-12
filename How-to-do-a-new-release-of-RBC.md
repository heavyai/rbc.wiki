1. Clone the project using ssh instead of https
    - `git clone git@github.com:xnd-project/rbc.git`

2. Create a new conda environment
    - `mamba env create --file=~/git/Quansight/pearu-sandbox/conda-envs/rbc-dev.yaml --name=rbc-release`

3. Move to the conda env `rbc-release`
    - `conda activate rbc-release`

3. Run the script to tag a new version number
    - `./utils/tag-version version-number`

This will trigger github actions and do a release of RBC to [test.pypi.org](https://test.pypi.org). Use this server to test if everything works as expected since PyPI does not allow one to overwrite a package after it is release.

4. Go to github and create a new release for the latest release
[https://github.com/xnd-project/rbc/tags](https://github.com/xnd-project/rbc/tags)

This event will trigger a github action to upload RBC to PyPI server.

5. Run the script `update-conda-pkg` to release RBC to conda:
    - `./utils/update-conda-pkg version-number`

6. Go to conda-forge and open a pull request there. i.e.:
[https://github.com/conda-forge/rbc-feedstock/pull/14](https://github.com/conda-forge/rbc-feedstock/pull/14)

NOTE FOR THE FUTURE:
Test stuff using pypi test server before uploading it to pypi oficial package.