### Stopped exporting the built-in filter class structs

   The class structs of the built-in filters (H5Z_DEFLATE, H5Z_SHUFFLE, H5Z_FLETCHER32,
   H5Z_NBIT, H5Z_SCALEOFFSET, and H5Z_SZIP) were exported from the shared library. Filter
   plugins built from a copy of HDF5's filter source, such as netCDF-C's deflate, shuffle,
   and fletcher32 plugins, define globals with the same names, and on ELF platforms the
   plugin's references to its own struct were resolved to the library's copy instead. The
   structs are now static to their source files, so a plugin always uses its own.
