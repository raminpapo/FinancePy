# Documentation: test_FinInflationIndexCurve.py

## File Metadata

- **Path**: `unit_tests/test_FinInflationIndexCurve.py`
- **Type**: .py
- **Size**: 783 bytes
- **Lines**: 26
- **Characters**: 783

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

from financepy.products.inflation.FinInflationIndexCurve import (
    FinInflationIndexCurve,
)
from financepy.utils.date import Date

########################################################################################


def test_fin_inflation_index_curve():

    # Create a curve from times and discount factors
    index_dates = [Date(15, 1, 2008), Date(1, 4, 2008), Date(1, 5, 2008)]
    index_values = [209.49645, 214.823, 216.632]
    lag = 3  # months

    curve = FinInflationIndexCurve(index_dates, index_values, lag)
    ref_date = Date(22, 7, 2008)

    value = curve.index_value(ref_date)
    assert round(value, 4) == 216.0485

    index_ratio = curve.index_ratio(ref_date)
    assert round(index_ratio, 4) == 1.0313

```

## Overview

**Python Module Analysis**

### Imports (2)

- `from financepy.products.inflation.FinInflationIndexCurve import (`
- `from financepy.utils.date import Date`

### Functions (1)

- `test_fin_inflation_index_curve()`

