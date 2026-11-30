### Stopped publishing .deb and .rpm files with the release

   The `.deb` and `.rpm` files built on Ubuntu were not real distribution packages: they
   were CPack output with the layout and dependencies of the tarball, and they conflicted
   with the HDF5 packages the distributions themselves ship. Native packages come from the
   distributions and from the HDF Group's Linux package repositories instead; see
   [INSTALL_Linux_Packages.md](https://github.com/HDFGroup/hdf5/blob/develop/docs/INSTALL_Linux_Packages.md). The Linux tarballs are
   unaffected.
