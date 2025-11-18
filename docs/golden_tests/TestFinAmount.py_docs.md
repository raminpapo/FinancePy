# Documentation: TestFinAmount.py

## File Metadata

- **Path**: `golden_tests/TestFinAmount.py`
- **Type**: .py
- **Size**: 723 bytes
- **Lines**: 32
- **Characters**: 723

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

import add_fp_to_path

from financepy.utils.currency import CurrencyTypes
from financepy.utils.amount import Amount

from FinTestCases import FinTestCases, global_test_case_mode

test_cases = FinTestCases(__file__, global_test_case_mode)

########################################################################################


def test_amount():

    test_cases.header("LABEL", "AMOUNT")
    x = Amount(101000.232)

    test_cases.print("Amount", x)

    x = Amount(101000.232, CurrencyTypes.CAD)

    test_cases.print("Amount", x)


########################################################################################

test_amount()

test_cases.compare_test_cases()

```

## Overview

**Python Module Analysis**

### Imports (4)

- `import add_fp_to_path`
- `from financepy.utils.currency import CurrencyTypes`
- `from financepy.utils.amount import Amount`
- `from FinTestCases import FinTestCases, global_test_case_mode`

### Functions (1)

- `test_amount()`

