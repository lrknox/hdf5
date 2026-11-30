- The static HDF5 library now uses the threads library in default builds wherever a threading
  package is available. Previously, it was only used in builds with thread-safety, concurrency,
  or the Subfiling VFD. Projects that link the static library without CMake or pkg-config must
  include the threads link flag (usually `-pthread`) on systems where the thread functions aren't
  part of the C library, (e.g. Linux with glibc < 2.34). HDF5's pkg-config file already listed this
  flag, but default builds did not require it until now. The flag is supplied by
  `pkg-config --static --libs hdf5`.
