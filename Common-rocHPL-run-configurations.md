### MI50/MI60/RadeonVII-16GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N   45056 --NB 384`
* 2 GPU: `mpirun_rochpl -P 1 -Q 2 -N   64000 --NB 384`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N   90112 --NB 384`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  128000 --NB 384`

### MI50/MI60-32GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N   63488 --NB 384`
* 2 GPU: `mpirun_rochpl -P 2 -Q 1 -N   89088 --NB 384`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N  126976 --NB 384`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  178176 --NB 384`

### MI100-32GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N   63488 --NB 512`
* 2 GPU: `mpirun_rochpl -P 2 -Q 1 -N   89088 --NB 512`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N  126976 --NB 512`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  178176 --NB 512`

### MI250X/MI250/MI210-64GB 
* 1 GCD: `mpirun_rochpl -P 1 -Q 1 -N   90112 --NB 512`
* 2 GCD: `mpirun_rochpl -P 2 -Q 1 -N  128000 --NB 512`
* 4 GCD: `mpirun_rochpl -P 2 -Q 2 -N  180224 --NB 512`
* 8 GCD: `mpirun_rochpl -P 2 -Q 4 -N  256000 --NB 512`

### MI300A-128GB 
* 1 APU: `mpirun_rochpl -P 1 -Q 1 -N  121536 --NB 576`
* 2 APU: `mpirun_rochpl -P 2 -Q 1 -N  171648 --NB 576`
* 4 APU: `mpirun_rochpl -P 2 -Q 2 -N  243072 --NB 576`

### MI300X-192GB 
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N  158080 --NB 640`
* 2 GPU: `mpirun_rochpl -P 2 -Q 1 -N  222720 --NB 640`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N  316160 --NB 640`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N  445440 --NB 640`

### MI355X-288GB
* 1 GPU: `mpirun_rochpl -P 1 -Q 1 -N 193280 --NB 896`
* 2 GPU: `mpirun_rochpl -P 2 -Q 1 -N 273280 --NB 896`
* 4 GPU: `mpirun_rochpl -P 2 -Q 2 -N 387072 --NB 896`
* 8 GPU: `mpirun_rochpl -P 2 -Q 4 -N 546560 --NB 896`
