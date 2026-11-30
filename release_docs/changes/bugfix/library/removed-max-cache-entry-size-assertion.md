### Removed max cache entry size assertion

   Removed H5C_MAX_ENTRY_SIZE which caused an assertion to fail if a metadata cache entry
   was larger than 32 MiB. This was meant to detect corruption, not actually impose a
   limit on the maximum size of a metadata cache entry. This can cause assertion failures
   in legitimate use cases. While we could simply increase the size, there are already
   checks for a cache entry that is too big to fit in the file, and an assertion is
   inappropriate to check for file corruption, so this check has been removed.
