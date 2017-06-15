## Usage

To run a simulation of 1000 rule applications of 2 compartments, type
```
mpirun -n 2 PISKa -i piskaFile -t 1000 -p 1000 -sync-t 1
```
This command will produce two files of 1000 point (`-p` option) containing the trajectory with 1000 time steps (`-t` option) with a synchronization time among compartments of 1 time steps (-sync-t). The number of processes (`-n` option) must be equal to the number of compartments in the model.

For a complete list of options, type:
```
PISKaS --help
```