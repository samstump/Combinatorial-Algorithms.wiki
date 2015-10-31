Welcome to the Combinatorial-Algorithms wiki!

References are in the code. [NW1978] (https://www.math.upenn.edu/~wilf/website/CombinatorialAlgorithms.pdf) was particularly useful for the very tight code.  It was published in FORTRAN however, so translation isn't straightforward.  This is mainly due to the use of non-nested loops in the code (Imagine that you could terminate the 'outer' loop before the 'inner').  I made some changes based on available language features, but otherwise a pretty faithful translation.

I plan to add a C++ version.  I have had pieces of it done for many years, but I couldn't get a good design together.  The design [here] (https://github.com/samstump/graph/blob/master/backtrack.h) appeals to me and I think it could be a good fit.

