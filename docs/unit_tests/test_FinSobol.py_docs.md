# Documentation: test_FinSobol.py

## File Metadata

- **Path**: `unit_tests/test_FinSobol.py`
- **Type**: .py
- **Size**: 664 bytes
- **Lines**: 30
- **Characters**: 664

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

from financepy.models.sobol import get_uniform_sobol

########################################################################################


def test_fin_sobol():

    num_points = 1000
    dimensions = 3

    points = get_uniform_sobol(num_points, dimensions)

    for d in range(dimensions):
        av = 0.0
        var = 0.0

        for point in points[:, d]:
            av += point
            var += point**2

        av /= num_points
        var /= num_points

        av_error = abs(av - (1 / 2))
        var_error = abs(var - (1 / 3))
        assert av_error < 0.002
        assert var_error < 0.002

```

## Overview

**Python Module Analysis**

### Imports (1)

- `from financepy.models.sobol import get_uniform_sobol`

### Functions (1)

- `test_fin_sobol()`

