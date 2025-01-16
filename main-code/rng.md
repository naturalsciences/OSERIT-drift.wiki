# Randomness

A `main_numgen` is created at the start of the simulation and closed at the end. All processes can use it, the id of it is in `rng_library.f90`. It is opened in `rng_init` and closed in `rng_finalize`, along with all the other opened `numgen`.

To use the rng, simply call the `main_numgen` as id for the numgen in any random subroutine.
