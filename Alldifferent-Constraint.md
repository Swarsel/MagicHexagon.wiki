The Alldifferent constraint ensures that all values have different assignments.

Currently we have two different implementations, one that gives tighter bounds but has 
much more computational intensity and one that is less expensive but gives less tight bounds.

Currently we run the one with better bounds at the end (after applying all constraints) to save some leaves from getting explored.
For now it is not super effective and actually results in a bit of a slowdown, but stack backtracking this might improve.