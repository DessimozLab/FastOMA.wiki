
First clone the QFO benchmark https://github.com/qfo/benchmark-webservice and download the reference data.
```
git clone git@github.com:qfo/benchmark-webservice.git
python fetch_reference_data.py  2020.2
mv reference_data/2020.2/ reference_data/2020
```
(for group-based benchmarks at the level of Bilateria add `-b group-based-benchmarks`)


The QFO results are also available on the newest fastoma zenodo [here](https://zenodo.org/records/14811885).

Then consider you have the output of fastOMA with `case.orthoxml`, run this 
```
module purge               # depending on your HPC
module load singularityce


id="case"
NXF_VER=21.10.6 nextflow run main.nf -profile singularity --results_dir out_${id} --goldstandard_dir reference_data/2020 --event_year 2020  --participant_id ${id} --input ${id}.orthoxml
```


Alternatively, you can create submit your orthoxml or orthologous pairs to the QFO website at QFO [benchmark service](https://orthology.benchmarkservice.org/proxy/)   or directly on [openebench](https://openebench.bsc.es/vre/tools/QfO_2020/input.php?op=0)


