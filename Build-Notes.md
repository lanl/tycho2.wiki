# Build Notes for Tycho 2

## Building Metis
- In include/metis.h change IDXTYPEWIDTH and REALTYPEWIDTH to 64
- make config prefix=<dir>
- make
- make install