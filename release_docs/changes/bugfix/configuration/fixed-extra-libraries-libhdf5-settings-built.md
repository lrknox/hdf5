### Fixed "Extra libraries" in libhdf5.settings and the built-in settings

  `libhdf5.settings` listed the extra libraries separated by semicolons, and
  the settings compiled into the library (printed when `H5check_version()`
  detects a version mismatch) used a different list that contained CMake
  target names such as `Threads::Threads` and left out the compression
  libraries. Both now list the same libraries as linker flags,
  separated by spaces, for example `-lm -ldl -lz`.
