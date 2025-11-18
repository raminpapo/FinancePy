# Documentation: TestFinVolatilityCurve.py

## File Metadata

- **Path**: `golden_tests/TestFinVolatilityCurve.py`
- **Type**: .py
- **Size**: 1,141 bytes
- **Lines**: 42
- **Characters**: 1,141

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

import numpy as np

import add_fp_to_path

from financepy.market.volatility.equity_vol_curve import EquityVolCurve
from financepy.utils.date import Date

from FinTestCases import FinTestCases, global_test_case_mode

test_cases = FinTestCases(__file__, global_test_case_mode)

PLOT_GRAPHS = False

########################################################################################


def test_fin_volatility_curve():

    value_dt = Date(20, 6, 2012)
    expiry_dt = Date(20, 12, 2012)
    strikes = np.linspace(70, 130, 7)
    vols = np.array([0.23, 0.24, 0.267, 0.29, 0.31, 0.33, 0.35])
    polynomial = 5
    vol_curve = EquityVolCurve(value_dt, expiry_dt, strikes, vols, polynomial)

    interp_strikes = np.linspace(50, 150, 10)
    interp_vols = vol_curve.volatility(interp_strikes)

    if PLOT_GRAPHS:
        import matplotlib.pyplot as plt

        plt.plot(strikes, vols, "o", interp_strikes, interp_vols)
        plt.show()


########################################################################################

test_fin_volatility_curve()
test_cases.compare_test_cases()

```

## Overview

**Python Module Analysis**

### Imports (5)

- `import numpy as np`
- `import add_fp_to_path`
- `from financepy.market.volatility.equity_vol_curve import EquityVolCurve`
- `from financepy.utils.date import Date`
- `from FinTestCases import FinTestCases, global_test_case_mode`

### Functions (1)

- `test_fin_volatility_curve()`

