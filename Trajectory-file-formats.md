Trajectories contain sequences of snapshots of molecular configurations. Many trajectory file formats exist. On this page we list recommendations for versatile file formats that are compatible with [[QUIP/libAtoms]], [[LAMMPS]], [[ASE]] and [[Ovito]].

## XYZ and extended-XYZ

The [XYZ](https://en.wikipedia.org/wiki/XYZ_file_format)-format is possibly the simplest. It is plain text and contains element names or numbers and position in a simple tabulated format. The [extended-XYZ](https://camtools.cam.ac.uk/wiki/site/5b59f819-0806-4a4d-0046-bcad6b9ac70f/extendedxyz.html) format uses the comment line of the standard XYZ to store additional information.

#### ASE

Extended-XYZ files can be read and written in [[ASE]].

```python
from ase.io import read, write
a = read('xxx.xyz', format='extxyz')
write('xxx.xyz', format='extxyz')
```

## NetCDF

[NetCDF](http://www.unidata.ucar.edu/software/netcdf/) is a binary database format that can be transferred between platforms, in particular between [big- and little-endian](https://en.wikipedia.org/wiki/Endianness) platforms. The [specification](http://ambermd.org/netcdf/nctraj.xhtml) was developed for the [AMBER](http://ambermd.org/) molecular dynamics code.

The modules below support this specification and extension to it.

#### LAMMPS

Writing NetCDF trajectories in [[LAMMPS]] requires an additional [NetCDF dump style](http://github.com/Atomistica/lammps-netcdf), to be compiled with [[LAMMPS]].

`dump 1 all nc 100 traj.nc type x y z vx vy vz`