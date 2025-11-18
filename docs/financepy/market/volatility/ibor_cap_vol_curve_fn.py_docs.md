# Documentation: ibor_cap_vol_curve_fn.py

## File Metadata

- **Path**: `financepy/market/volatility/ibor_cap_vol_curve_fn.py`
- **Type**: .py
- **Size**: 1,581 bytes
- **Lines**: 50
- **Characters**: 1,532

## Original Source

```py
##############################################################################
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane
##############################################################################

import numpy as np

from ...utils.error import FinError
from ...utils.date import Date
from ...utils.global_vars import G_DAYS_IN_YEAR

########################################################################################
# TODO: Market calibration (fitting)
########################################################################################


from typing import Any, Union


class IborCapVolCurveFn:
    """Class to manage a term structure of caplet volatilities using the
    parametric form suggested by Rebonato (1999)."""

    def __init__(self, curve_dt: Date, a: float, b: float, c: float, d: float) -> None:

        self._curve_dt = curve_dt
        self._a = a
        self._b = b
        self._c = c
        self._d = d

    ###########################################################################

    def cap_floorlet_vol(self, dt: Union[Date, float]) -> float:
        """Return the caplet volatility."""

        if isinstance(dt, Date):
            t = (dt - self._curve_dt) / G_DAYS_IN_YEAR
        else:
            t = dt

        vol = (self._a + self._b * t) * np.exp(-self._c * t) + self._d

        if vol < 0.0:
            raise FinError("Negative volatility. Not permitted.")

        return vol


########################################################################################

```

## Overview

**Python Module Analysis**

### Imports (5)

- `import numpy as np`
- `from ...utils.error import FinError`
- `from ...utils.date import Date`
- `from ...utils.global_vars import G_DAYS_IN_YEAR`
- `from typing import Any, Union`

### Classes (1)

- **IborCapVolCurveFn**
  - Methods: __init__, cap_floorlet_vol

### Module Docstring

Class to manage a term structure of caplet volatilities using the
    parametric form suggested by Rebonato (1999).

