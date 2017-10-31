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
If install mpi doesn't work, you should install mpi from the source
[ocamlmpi-source](https://github.com/xavierleroy/ocamlmpi) and then rewrite in the Makefile:

```
OCAMLOPT = $(OCAMLBINPATH)ocamlopt.opt -I /usr/local/lib/ocaml/4.02.3/mpi unix.cmxa mpi.cmxa str.cmxa #-p #-g -ccopt -g -ccopt -pg
```
or copy the mpi folder to ~/.opam/system/lib folder

* Compile PISKaS
```
make
```
This procedure should produce PISKaS binaries. You will need a plotting program (like gnuplot) to visualize curves. If `make` doesn't works (Error: Unbound module MPI), you should change the path in the Makefile to aims to opam installed mpi, e.g.:
```
OCAMLOPT = $(OCAMLBINPATH)ocamlopt.opt -I ~/.opam/system/lib/mpi unix.cmxa mpi.cmxa str.cmxa #-p #-g -ccopt -g -ccopt -pg
```
notice that compile ocaml mpi will generate a folder with name ocamlmpi, so you should replace in the path `../mpi` with `../ocamlmpi`. Now, run `make` again.

If you are reinstalling just run:
```
opam config env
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