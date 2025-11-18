# Documentation: datelite.py

## File Metadata

- **Path**: `financepy/utils/datelite.py`
- **Type**: .py
- **Size**: 677 bytes
- **Lines**: 28
- **Characters**: 675

## Original Source

```py
from .date import Date

class DateLite:
    __slots__ = ("excel_dt",)

    def __init__(self, excel_dt: int):
        self.excel_dt = int(excel_dt)

    # Add days quickly
    def add_days(self, n: int) -> "DateLite":
        return DateLite(self.excel_dt + n)

    # Weekday using Excel convention (0=Mon … 6=Sun)
    def weekday(self) -> int:
        return (self.excel_dt + 5) % 7

    def is_weekend(self) -> bool:
        wd = self.weekday()
        return wd == 5 or wd == 6

    # Convert back to full Date when needed
    def to_date(self) -> "Date":
        return Date.from_excel(self.excel_dt)

    def __repr__(self):
        return f"DateLite({self.excel_dt})"


```

## Overview

**Python Module Analysis**

### Imports (1)

- `from .date import Date`

### Classes (1)

- **DateLite**
  - Methods: __init__, add_days, weekday, is_weekend, to_date, __repr__

