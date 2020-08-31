1. Clone the project using ssh instead of https
    - `git clone git@github.com:xnd-project/rbc.git`

2. Create a new conda environment
    - `mamba env create --file=~/git/Quansight/pearu-sandbox/conda-envs/rbc-dev.yaml --name=rbc-release`

3. Move to the conda env `rbc-release`
    - `conda activate rbc-release`

3. Run the script to tag a new version number 
    - `./utils/tag-version version-number`

4. Go to github and create a new release for the latest release
[https://github.com/xnd-project/rbc/tags](https://github.com/xnd-project/rbc/tags)

5. Run the script `update-conda-pkg` to release RBC to conda:
    - `./utils/update-conda-pkg version-number`

6. Go to conda-forge and open a pull request there. i.e.:
[https://github.com/conda-forge/rbc-feedstock/pull/14](https://github.com/conda-forge/rbc-feedstock/pull/14)

7. Run the script to release RBC to pypi. Upload it to testPypi first just to make sure everything is working
    - `./utils/pypi-release-test.sh version-number` to update the package to testPypi.

8. **If** everything is working just fine, upload it to Pypi:
    - `./utils/pypi-release.sh version-number` to update the package to pypi.

Note that you cannot do the release of RBC more than once to pypi since it doesn't allow one to override packages. 

NOTE FOR THE FUTURE:
Test stuff using pypi test server before uploading it to pypi oficial package.