# Documentation: singleton.py

## File Metadata

- **Path**: `financepy/utils/singleton.py`
- **Type**: .py
- **Size**: 511 bytes
- **Lines**: 18
- **Characters**: 494

## Original Source

```py
from __future__ import print_function, division

__author__ = "saeedamen"  # Saeed Amen / saeed@cuemacro.com


class Singleton(type):
    """Singleton type which is used to ensure there is only one instance
    across the whole project."""

    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances.keys():
            cls._instances[cls] = super(Singleton, cls).__call__(
                *args, **kwargs
            )
        return cls._instances[cls]

```

## Overview

**Python Module Analysis**

### Imports (1)

- `from __future__ import print_function, division`

### Classes (1)

- **Singleton**
  - Methods: __call__

### Module Docstring

Singleton type which is used to ensure there is only one instance
    across the whole project.

