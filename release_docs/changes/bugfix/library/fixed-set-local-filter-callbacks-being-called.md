### Fixed set_local and filter callbacks being called for filters whose can_apply callback returns false

   Fixed library to no longer execute the set_local and filter callbacks when an optional
   filter plugin's can_apply callback returned false, to match the documented behavior.
