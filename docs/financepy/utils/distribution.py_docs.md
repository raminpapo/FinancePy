# Documentation: distribution.py

## File Metadata

- **Path**: `financepy/utils/distribution.py`
- **Type**: .py
- **Size**: 909 bytes
- **Lines**: 29
- **Characters**: 881

## Original Source

```py
########################################################################################
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane
########################################################################################


import numpy as np
from .error import FinError


class FinDistribution:
    """Container class for a probability density function."""

    def __init__(self, x, y):
        """Initialise FinDistribution with x values and associated vector of
        density times dx values."""

        if len(x) != len(y):
            raise FinError("Length of x and y not the same")

        self._x = np.array(x)
        self._densitydx = np.array(y)

    def sum(self):
        """This should equal 1.0 for the entire distribution."""
        return np.sum(self._densitydx)


########################################################################################

```

## Overview

**Python Module Analysis**

### Imports (2)

- `import numpy as np`
- `from .error import FinError`

### Classes (1)

- **FinDistribution**
  - Methods: __init__, sum

### Module Docstring

Container class for a probability density function.

