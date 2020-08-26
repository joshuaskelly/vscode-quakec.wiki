This is just a rough draft area where we put down features to be implemented and their dependencies.
Sub-features implicitly require their parent. Be sure to check if any features required by yours are checked off if you check off the feature.

Marks: 
* F = FTEQCC
* G = GMQCC
* V = vanilla (qcc)

Features:
* ☐ Preprocessor support (FG)
  * ☐ `#define` (FG)
    * ☐ simple macro values `#define NAME VALUE` (FG)
    * ☐ macro functions `#define NAME(ARGS) VALUE` (FG)
    * ☐ variadric macros `#define NAME(...) __VA_ARGS__ / __VA_COUNT__` (FG)
  * ☐ `#include` (FG)
* ☐ new-style progs.src support (F) (need to check G) [requires `☐ Preprocessor support`, `☐ #include`]
  * `#output` (F)
  * progs.src parsed as if it was a regular QC file & is implicitly the "entry point" (first and only QC file to parse, everything else is included via this file)
* ☑ Ternary operator support `a ? b : c` (FG)
  * ☑ Shorthand ternary operator support `a ?: b` (F) (need to check G)
  * ☐ b and c must be the same type (FG)
