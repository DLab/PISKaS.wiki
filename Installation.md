## Installation
To install PISKaS in Ubuntu 16.04 LTS, follow the next steps:
* Clone the repository
```
sudo apt-get install git
git clone https://github.com/DLab/PISKaS.git path
```
* Install opam and initialize
```
sudo apt-get install opam ocaml-native-compilers m4 mpi-default-dev
opam init
opam config env
opam update
opam install mpi
```
You should change the path in the Makefile to aims to opam installed mpi, e.g.:
```
OCAMLOPT = $(OCAMLBINPATH)ocamlopt.opt -I ~/.opam/system/lib/mpi unix.cmxa mpi.cmxa str.cmxa #-p #-g -ccopt -g -ccopt -pg
```

If install mpi doesn't work, please refer to the following instructions. You don't need to edit the Makefile to point the mpi folder.
```
opam switch 4.02.3
eval `opam config env`
```

* Compile PISKaS
```
make
```

This procedure should produce PISKaS binaries. You will need a plotting program (like gnuplot) to visualize curves.

If you are reinstalling just run:
```
make clean
make
```
Now that PISKaS is working you can put it in /usr/bin/ directory, so, as root:
```
cp PISKaS /usr/bin/
```

If after install PISKAs you have the error 
```
PISKa: error while loading shared libraries: libmpi.so.1: cannot open shared object file: No such file or directory
```
you should create a symbolic link in the /usr/lib folder

```
ln -s libmpi.so.12.0.2 libmpi.so.1
``` 