# Documentation: add_fp_to_path.py

## File Metadata

- **Path**: `golden_tests/add_fp_to_path.py`
- **Type**: .py
- **Size**: 286 bytes
- **Lines**: 12
- **Characters**: 286

## Original Source

```py
import sys
import os

# Add the *parent of the script's parent directory* to sys.path
sys.path.append(
    os.path.dirname(  # go up one directory
        os.path.dirname(  # go up two directories
            os.path.abspath(__file__)  # absolute path to current file
        )
    )
)

```

## Overview

**Python Module Analysis**

### Imports (2)

- `import sys`
- `import os`

