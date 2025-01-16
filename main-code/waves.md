# Waves

## Waves direction

To use the computation of the Stockes drift on the fly, the direction of the wave should be given in degrees. Two parameters allows to gives the good orientation:

## `clockwise_dirw`

If the angle given is clockwise, should be at `1`, if it is counter-clockwise should be `0`. The conversion is done from clockwise to counterclockwise if needed by substracting the angle from 0°.

## `direction_dirw`

This parameter is a value in degree, which is added before the conversion from clockwise to counter-clockwise (if `clockwise_dirw` is at `1`). The amount should make the direction toward the east. For instance, for waves given from the south in counterclockwise the value should be `90` and `270` in counterclockwise.
