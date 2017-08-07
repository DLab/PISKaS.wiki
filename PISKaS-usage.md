### Usage

To run a simulation of 1000 rule applications (time steps) of 2 compartments, type
```
mpirun -n 2 PISKa -i piskaFile -t 1000 -p 1000 -sync-t 1
```
This command will produce two files of 1000 point (`-p` option) containing the trajectory with 1000 time steps (`-t` option) with a synchronization time among compartments of 1 time steps (`-sync-t` option). The number of processes (`-n` option) must be equal to the number of compartments in the model.

For a complete list of options, type:
```
PISKaS --help
```

### Precompiled binaries files
PISKaS is able to create precompiled files to run faster computations, saving time in system initialization. In this way, you create a precompiled file, then load this file and change only parameters of interest. To create a precompiled file you should use the `-make-sim` option, and to load the `-load-sim` option.

For example:
```
mpirun -n 2 PISKa -i piskaFile.cka -make-sim precomp_file.out -t 0 -p 0 -sync-t 1`
```
where `precomp_file.out` is the precompiled binary file. Then, to load we use
```
mpirun -n 2 PISKa -t 1000 -p 1000 -sync-t 1 -load-sim precomp_file.out
```
In this way the system will not initialize again, saving about 20% of the total simulation time. Now, if you want to change some parameters of the precompiled file, you can create a file (e.g. `parameters.cka`) with perturbations that update variables (e.g. `%mod: [true] do $UPDATE 'variable_name' variable_value`), and use it in this way:
```
`mpirun -n 2 PISKa -t 1000 -p 1000 -sync-t 1 -load-sim precomp_file.out -i parameters.cka`
```