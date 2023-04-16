Options to further improve performace:

## parallel processing

Currently, two steps are parallelized in asari: mass track extraction and peak detection.

More can be done.

## replacing performance critical functions by C code

## compiling

Early experiment with numba didn't return goods...
```
from numba import jit

# @jit(nopython=True)

```