# Documentation: currency.py

## File Metadata

- **Path**: `financepy/utils/currency.py`
- **Type**: .py
- **Size**: 694 bytes
- **Lines**: 29
- **Characters**: 666

## Original Source

```py
##############################################################################
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane
##############################################################################

# This is an exhaustive list of all option types

from enum import Enum

########################################################################################


class CurrencyTypes(Enum):
    """Enumeration of currency types."""

    USD = 1
    EUR = 2
    GBP = 3
    CHF = 4
    CAD = 5
    AUD = 6
    NZD = 7
    DKK = 8
    SEK = 9
    HKD = 10
    NONE = 11


########################################################################################

```

## Overview

**Python Module Analysis**

### Imports (1)

- `from enum import Enum`

### Classes (1)

- **CurrencyTypes**

### Module Docstring

Enumeration of currency types.

