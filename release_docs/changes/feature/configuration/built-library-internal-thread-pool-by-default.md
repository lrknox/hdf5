### Built the library's internal thread pool by default

   The internal thread pool lets the library parallelize the internals of a
   single API call using its own worker threads. It adds no application
   threads, so it is not a build-time choice exposed through CMake. It is built
   in wherever a threading package is available, except in a static library on
   Windows.

   Note that nothing in the library is threaded until the application enables it via
   H5TSset_internal_threads().

   Linking the static library now requires the threads library on some systems; see
   Breaking Changes.

   The internal thread pool can now be used with the high-level, Fortran, Java and C++ interfaces.
