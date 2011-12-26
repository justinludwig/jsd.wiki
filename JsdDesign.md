JSD Design
==========

### Files

The source code for jsd is organized into five different files:

1. `src/jsd.js`: The main jsd logic.
2. `src/jst.js`: The template-engine logic.
3. `src/utl.js`: Generic utility classes used by the other source files.
4. `src/rhino.js`: Utilities for running jsd via rhino (a java-based javascript runtime).
5. `conf/default.conf.js`: Default configuration settings.

### JSD Logic

The main jsd logic is invoked by creating a new `JSD` instance, configuring it, and calling its `run()` method. The run method executes these three steps:

1. `parse()`: This parses an input string (via rhino, the concatenation of a bunch of files) into an array of `JSD.Tag` objects.
2. `model()`: This runs an array of functions (by default configured via `JSD.modelers`), to annotate the `JSD` instance with other properties calculated from the original array of `JSD.Tag`s.
3. `print()`: This outputs the results of the modeling process.

By default `print()` just dumps the `JSD` instance. This doesn't make for very readable documentation. To print pretty documentation, use the `JSD.TemplateDriven` subclass instead of just `JSD`, and configure it with a template. In this case, `print()` will run the template, generating output that can be sliced up into files.
