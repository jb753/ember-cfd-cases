# Meshes for ember's examples

Data that the examples of [ember](https://github.com/jb753/ember) download with
`ember.cases.fetch`.

| File | Contents |
|---|---|
| `ls89.npy` | One blade-to-blade plane of an H mesh of the LS-89 turbine vane: axial and tangential coordinates [m], shape (153, 65, 2) |
| `ls89_mach.txt` | Measured isentropic Mach number on the vane at condition MUR43 |
| `lisa.p3d` | 26-block mesh of the LISA one-and-a-half stage turbine, Plot3D, Fortran unformatted, single precision, little endian [m] |
| `lisa.fvbnd` | Its inlet, outlet, mixing plane and periodic patches |
| `sco2_cascade.p3d` | 8-block O-H mesh of one passage of a compressor cascade, on a thin slab of span at a radius of 5 m, Plot3D, Fortran unformatted, single precision, little endian [m] |
| `sco2_cascade.fvbnd` | Its inlet, outlet and periodic patches |

Sources: LS-89, Arts, Lambert de Rouvroit and Rutherford, VKI Technical Note 174,
1990. LISA, Behr, Diss. ETH No. 17283, 2007.

## Licence

The meshes and patches, `ls89.npy`, `lisa.p3d`, `lisa.fvbnd`,
`sco2_cascade.p3d` and `sco2_cascade.fvbnd`, were made by
James Brind and are under the GNU General Public License, version 3 or later, as
ember is: see `COPYING`. The measurements in `ls89_mach.txt` are from the VKI
technical note cited above, and are not covered by it.
