### Added new version of H5Z_class_t, H5Z_class3_t, to include feature flags

   Added a new version of the H5Z_class_t struct, H5Z_class3_t. This version has
   a new field, feature_flags, which indicates to the library which features the
   plugin supports. The currently supported flags are
   H5Z_FEAT_FILTER_THREADSAFE, which should be set when the filter callback is
   threadsafe, and H5Z_FEAT_FILTER_NO_H5_CALLS, which should be set when the
   filter makes no HDF5 calls except for H5OPEN, H5allocate_memory(),
   H5resize_memory(), H5free_memory(), and all H5E functions.
