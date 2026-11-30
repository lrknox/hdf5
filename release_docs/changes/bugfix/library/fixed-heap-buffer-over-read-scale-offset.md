### Fixed a heap buffer over-read in scale-offset decode

   The scale-offset filter's decode path used the size computed from the user's filter
   parameters for the decompressed output without checking it against the actual
   compressed chunk. This caused a heap out-of-bound read when encountered a malformed
   file. The issue is now fixed with bound guards.

   Fixes CVE-2026-19029
