# Documentation: test_FinVasicekRateModel.py

## File Metadata

- **Path**: `unit_tests/test_FinVasicekRateModel.py`
- **Type**: .py
- **Size**: 1,529 bytes
- **Lines**: 50
- **Characters**: 1,529

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

from financepy.models.vasicek_mc import zero_price, zero_price_mc

########################################################################################


def test_fin_model_rates_vasicek():

    r0 = 0.05
    a = 0.10
    b = 0.05
    sigma = 0.05

    num_paths = 1000
    dt = 0.02
    seed = 1968

    t = 0.0
    p_mc = zero_price_mc(r0, a, b, sigma, t, dt, num_paths, seed)
    p_mc2 = zero_price_mc(r0, a, b, sigma, t, dt, 10 * num_paths, seed)
    p = zero_price(r0, a, b, sigma, t)
    assert round(p, 4) == 1.0
    assert round(p_mc, 4) == 1.0
    assert round(p_mc2, 4) == 1.0

    t = 5.0
    p_mc = zero_price_mc(r0, a, b, sigma, t, dt, num_paths, seed)
    p_mc2 = zero_price_mc(r0, a, b, sigma, t, dt, 10 * num_paths, seed)
    p = zero_price(r0, a, b, sigma, t)
    assert round(p, 4) == 0.8077
    assert round(p_mc, 4) == 0.8042
    assert round(p_mc2, 4) == 0.8058

    t = 7.5
    p_mc = zero_price_mc(r0, a, b, sigma, t, dt, num_paths, seed)
    p_mc2 = zero_price_mc(r0, a, b, sigma, t, dt, 10 * num_paths, seed)
    p = zero_price(r0, a, b, sigma, t)
    assert round(p, 4) == 0.7626
    assert round(p_mc, 4) == 0.7567
    assert round(p_mc2, 4) == 0.7620

    t = 10.0
    p_mc = zero_price_mc(r0, a, b, sigma, t, dt, num_paths, seed)
    p_mc2 = zero_price_mc(r0, a, b, sigma, t, dt, 10 * num_paths, seed)
    p = zero_price(r0, a, b, sigma, t)
    assert round(p, 4) == 0.7483
    assert round(p_mc, 4) == 0.7392
    assert round(p_mc2, 4) == 0.7471

```

## Overview

**Python Module Analysis**

### Imports (1)

- `from financepy.models.vasicek_mc import zero_price, zero_price_mc`

### Functions (1)

- `test_fin_model_rates_vasicek()`

