One of PerlPowerTools's goals is to create single-file, drop-in replacements of BSD utilities. So far, that's meant that we created single files using only core modules. I think there might be another way through fat-packed programs, mostly because we are getting into areas where we want modular code that all the programs can share. 

(tagging @mknos, @Samuel-k-hy for comments, edits. Just go for it).

## Far-reaching problems

With the recent work from @Samuel-k-hu, I think there's a lot of work that we need to do to make almost all of the programs actually work on Windows:

* handle unix shell globs on Windows
* handle Windows code pages for correct Unicode output
* handle Windows command-line arguments as UTF-8
* and we should do the same for unix too (decoding command line args)
* and so on

Along with that, there are some programs that share code.

## Making all program modulinos

I've started to convert some programs to modulinos, mostly to make them easier to test. As a module, I can load the program and call various parts of it without having to run the whole program. And, I override the output things to capture output into strings that I can test.

## Inheriting from a base module

I envision a module, maybe `PerlPowerTools::Modulino::Base`, which acts like the base interface that each program inherits. This interface would have something like:

* all of the exit constants, or even methods for failure modes (so they are easy to override)
* routines for `output(...)`, `error(...)`, and so on so programs don't write to the standard filehandles directly, and use methods that tests can override to capture output.
* argument processing is unified
* help and version messages are common subs

Additionally, there are some other modules that duplicate code, and that stuff could be a shared module. 

## Fat-packing

We'd then fat-pack these base PerlPowerTools modules into the programs, which we would create ourselves and store in *bin/* under the final name so the distribution looks the same. Once we are doing that, we'd be able to add non-core, pure-Perl modules to the fatpack as long as they run on v5.8.

## Potential problems

* Anything that we fat-pack is stuff with that version of the module, and has to work with all Perl versions from v5.8 on.
* If a CPAN module updates, we might have to re-fatpack



