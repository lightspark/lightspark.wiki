Development tasks for potential new contributors, that require very little or no familiarity with the Flash world.

* Clean up logging:
  LOG_NO_INFO is misnamed - it is basically INFO, but has higher prio than LOG_ERROR which it should not. See
http://developer.gnome.org/glib/2.29/glib-Message-Logging.html for some saner logging levels. Evaluate using either glib's log API, or see if Boost has logging facilities. Boost would be preferable so we don't rely on both utility libs.

* Refactor/clean up shader loading, clean up text file reader (some legacy C code) used by shader loader.

* Make the Tamarin test suite run with LS to have a much broader coverage than with the current tests