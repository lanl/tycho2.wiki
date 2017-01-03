# Build Notes for Tycho 2
For typical builds, you will need the PETSc library and the Metis library.
I typically build Metis since it is small and easy to build.
I will use the PETSc builds on clusters, if they exist.

## Step 1 - Build sweep.x
First, build the main application, `sweep.x`.
- Copy `make.inc.example` to `make.inc`.
- Set variables appropriate for your environment in `make.inc`.
- Then type `make` (or `make -j4` to build in paralllel with 4 processes)

## Step 2 - Build utilities
There are a few utilities you will need to build in the `util` directory.
You will most likely need the two utilities: `PartitionMetis.x` and `RefineSerialMesh.x`.
The `PartitionMetis.x` utility requires the Metis library.
- Copy `make.inc.example` to `make.inc`.
- Set variables appropriate for your environment in `make.inc`.
- Then type `make PartitionMetis` and `make RefineSerialMesh`.

Alternatively, you can use the `PartitionColumns.x` utility which does not require any library dependencies.
However, you must specify how to partition the mesh into columns: i.e. 2x4, 8x10, etc.

## Step 3 - Run the application
Go back to the main directory.
Copy `input.deck.example` to `input.deck` and copy `run.sh.*` to `run.sh` (choose the most appropriate run.sh.* file for your platform and amend as needed).
At this point you should be able to run the application using the `run.sh` script.

## Miscellaneous - Building Metis
To build Metis do the following.
- In include/metis.h change IDXTYPEWIDTH and REALTYPEWIDTH to 64
- make config prefix=<dir>
- make
- make install