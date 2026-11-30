### Fixed a double free in h5repack

   The tool h5repack produced a double free crash on a malicious HDF5 file in copy_refs_attr()
   while duplicating reference-valued attributes.  Some cleanup was done to remove the
   double free and memory leaks.

   Fixes CVE-2026-102935
