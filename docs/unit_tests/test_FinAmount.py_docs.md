# Documentation: test_FinAmount.py

## File Metadata

- **Path**: `unit_tests/test_FinAmount.py`
- **Type**: .py
- **Size**: 411 bytes
- **Lines**: 16
- **Characters**: 411

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

from financepy.utils.currency import CurrencyTypes
from financepy.utils.amount import Amount

########################################################################################


def test_amount():

    amt = Amount(101000.232)
    assert amt.amount() == 101000.232

    amt = Amount(101000.232, CurrencyTypes.CAD)
    assert repr(amt) == "CAD 101,000.23"

```

## Overview

**Python Module Analysis**

### Imports (2)

- `from financepy.utils.currency import CurrencyTypes`
- `from financepy.utils.amount import Amount`

### Functions (1)

- `test_amount()`

