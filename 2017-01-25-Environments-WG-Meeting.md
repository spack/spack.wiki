## Participants
1. Todd Gamblin (LLNL)
1. Brett Viren (BNL)
1. Massimiliano Culpo (EPFL)
1. Elizabeth Fischer (NASA-GISS)
1. Jim Amundson (Fermilab)
1. Patrick Gartung (Fermilab)
1. Peter Scheibel (LLNL)
1. Mario Melara (NERSC)
1. Cyrus Harrison (LLNL)
1. Matthew Krafczyk (NCSA)
1. Greg Lee (LLNL)
1. Greg Becker (LLNL)
1. Robert French (ORNL)
1. Ivo Gimenez (UCSC)

## Preliminary brainstorming
Wow, there was a lot of feedback.

1. [Charter and background from Todd](Spack Environments WG)
1. [[Elizabeth's Conceptual Framework for Environments]]
  * Todd: I actually like this overview a lot, with some caveats:
    * Thinking about specs as functional expressions is exactly the language that Nix and Guix use, though they take a much finer-grained approach to hashing things and I generally find that they don't really offer the same level of templating that Spack offers. They build a fixed stack based on the current state of package files and IMHO you can’t swap things as easily or consistently – there’s no concretization step where you can let custom policies handle decisions.  I think this is an advantage of Spack.
     * I think the terminology could use some work and might throw people off (maybe this is Spack’s fault).
     * I am not so sure about what the right way to manage conflicts within environments.
       * Should environments even allow conflicting packages?

1. [[Elizabeth's WG use case]]
1. [[Massimiliano Culpo's developer requirements]]
1. [[Brett Viren's ideas]]
1. [[Brett's use cases]]
1. [[Matthew Krafczyk's WG ideas]]

## Distilling feedback into requirements


## Plan
