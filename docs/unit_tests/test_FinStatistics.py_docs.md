# Documentation: test_FinStatistics.py

## File Metadata

- **Path**: `unit_tests/test_FinStatistics.py`
- **Type**: .py
- **Size**: 1,064 bytes
- **Lines**: 46
- **Characters**: 1,064

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

import numpy as np

from financepy.utils.stats import mean, stdev, correlation

seed = 1972
np.random.seed(seed)
num_trials = 1000000
x = np.random.normal(0.0, 1.0, size=num_trials)
y = np.random.normal(0.0, 1.0, size=num_trials)

########################################################################################


def test_mean():

    np_result = x.mean()
    fp_result = mean(x)
    assert round(fp_result, 10) == round(np_result, 10)


########################################################################################


def test_stdev():

    np_result = x.std()
    fp_result = stdev(x)
    assert round(fp_result, 10) == round(np_result, 10)


# TODO: tests for stderr, var, moment

########################################################################################


def test_correlation():

    beta = 0.4
    z = x * beta + y * np.sqrt(1.0 - beta * beta)

    np_result = np.corrcoef(x, z)[0, 1]
    fp_result = correlation(x, z)
    assert round(fp_result, 10) == round(np_result, 10)

```

## Overview

**Python Module Analysis**

### Imports (2)

- `import numpy as np`
- `from financepy.utils.stats import mean, stdev, correlation`

### Functions (3)

- `test_mean()`
- `test_stdev()`
- `test_correlation()`

