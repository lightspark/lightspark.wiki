Development tasks for potential new contributors, that require very little or no familiarity with the Flash world.

* Clean up logging:
  LOG_NO_INFO is now renamed to LOG_INFO to fit it's common usage more closely. It is also of lower priority than LOG_ERROR. We could still look at alternatives such as glib's log API, or see if Boost has logging facilities. Boost would be preferable so we don't rely on both utility libs.

* Refactor/clean up shader loading, clean up text file reader (some legacy C code) used by shader loader.

* Make the Tamarin test suite run with LS to have a much broader coverage than with the current tests