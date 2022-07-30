
### Setup conda environments

```
conda create -y -n heavydb611_cuda heavydb=6.1.1=*_cuda

conda create -n omniscidb550_cuda omniscidb=5.5.0=*_cuda
conda create -n omniscidb550_cpu omniscidb=5.5.0=*_cpu
conda create -n omniscidb541_cuda omniscidb=5.4.1=*_cuda
conda create -n omniscidb541_cpu omniscidb=5.4.1=*_cpu
conda create -n omniscidb522_cuda omniscidb=5.2.2=*_cuda
conda create -n omniscidb522_cpu omniscidb=5.2.2=*_cpu
```

### Run HeavyDB server

```
cd test
conda activate heavydb611_cuda
rm -rf heavydb_data; mkdir heavydb_data; initheavy heavydb_data
heavydb --data heavydb_data --enable-dev-table-functions --enable-udf-registration-for-all-users
conda deactivate
```

### Run OmnisciDB server [TO BE DEPRECATED]

```
conda activate omniscidb550_cpu
rm -rf omniscidb_data; mkdir omniscidb_data; omnisci_initdb omniscidb_data
omnisci_server --data omniscidb_data/ --enable-runtime-udf --enable-table-functions
conda deactivate
```

Repeat the above for all conda environments set up above.

Notes:
1. When using CUDA enabled omniscidb, you may need to wait for a couple of minutes before it is ready for usage.

### Run RBC tests (in a different terminal)

Use [rbc-dev.yaml](https://raw.githubusercontent.com/Quansight/pearu-sandbox/master/conda-envs/rbc-dev.yaml) to create a development environment for rbc.

```
cd ~/git/xnd-project/rbc
pytest -sv rbc/tests -x
```