### MI50/MI60/RadeonVII-16GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N  45056 --NB 384`
* 2 GPU: `mpirun_rochpl -P 1 -Q 2 -N  64000 --NB 384`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N  90112 --NB 384`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  128000 --NB 384`

### MI50/MI60-32GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N  64000 --NB 384`
* 2 GPU: `mpirun_rochpl -P 1 -Q 2 -N  90112 --NB 384`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N  128000 --NB 384`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  180224 --NB 384`

### MI100-32GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N  64000 --NB 512`
* 2 GPU: `mpirun_rochpl -P 1 -Q 2 -N  90112 --NB 512`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N  128000 --NB 512`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  180224 --NB 512`

### MI250X/MI250/MI210-64GB 
* 1 GCD: `mpirun_rochpl -P 1 -Q 1 -N  90112 --NB 512`
* 2 GCD: `mpirun_rochpl -P 2 -Q 1 -N  128000 --NB 512`
* 4 GCD: `mpirun_rochpl -P 2 -Q 2 -N  180224 --NB 512`
* 8 GCD: `mpirun_rochpl -P 2 -Q 4 -N  256000 --NB 512`
