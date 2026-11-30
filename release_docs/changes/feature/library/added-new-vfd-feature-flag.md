### Added new VFD feature flag

   Added a new Virtual File Driver (VFD) feature flag,
   H5FD_FEAT_READWRITE_NO_H5_CALLS. This flag should be set when the read and
   write callbacks do not make any HDF5 calls except for H5OPEN.
