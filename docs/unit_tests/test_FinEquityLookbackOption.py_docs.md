# Documentation: test_FinEquityLookbackOption.py

## File Metadata

- **Path**: `unit_tests/test_FinEquityLookbackOption.py`
- **Type**: .py
- **Size**: 2,201 bytes
- **Lines**: 90
- **Characters**: 2,201

## Original Source

```py
# Copyright (C) 2018, 2019, 2020 Dominic O'Kane

from financepy.utils.date import Date
from financepy.market.curves.discount_curve_flat import DiscountCurveFlat
from financepy.utils.global_types import OptionTypes
from financepy.products.equity.equity_fixed_lookback_option import (
    EquityFixedLookbackOption,
)
from financepy.products.equity.equity_float_lookback_option import (
    EquityFloatLookbackOption,
)


value_dt = Date(1, 1, 2015)
expiry_dt = Date(1, 1, 2016)
stock_price = 100.0
volatility = 0.3
interest_rate = 0.05
dividend_yield = 0.01
num_paths = 10000
stock_price_range = range(90, 110, 10)
num_steps_per_year = 252

discount_curve = DiscountCurveFlat(value_dt, interest_rate)
dividend_curve = DiscountCurveFlat(value_dt, dividend_yield)

########################################################################################


def test_european_call():

    opt_type = OptionTypes.EUROPEAN_CALL
    k = 100.0
    option = EquityFixedLookbackOption(expiry_dt, opt_type, k)

    stock_max = stock_price + 10.0
    value = option.value(
        value_dt,
        stock_price,
        discount_curve,
        dividend_curve,
        volatility,
        stock_max,
    )
    value_mc = option.value_mc(
        value_dt,
        stock_price,
        discount_curve,
        dividend_curve,
        volatility,
        stock_max,
        num_paths,
        num_steps_per_year,
    )

    assert round(value, 4) == 28.7477
    assert round(value_mc, 4) == 27.8713

########################################################################################


def test_european_put():

    opt_type = OptionTypes.EUROPEAN_PUT
    k = 100.0
    option = EquityFixedLookbackOption(expiry_dt, opt_type, k)

    stock_min = stock_price - 10
    value = option.value(
        value_dt,
        stock_price,
        discount_curve,
        dividend_curve,
        volatility,
        stock_min,
    )
    value_mc = option.value_mc(
        value_dt,
        stock_price,
        discount_curve,
        dividend_curve,
        volatility,
        stock_min,
        num_paths,
        num_steps_per_year,
    )

    assert round(value, 4) == 20.5366
    assert round(value_mc, 4) == 20.0334

```

## Overview

**Python Module Analysis**

### Imports (5)

- `from financepy.utils.date import Date`
- `from financepy.market.curves.discount_curve_flat import DiscountCurveFlat`
- `from financepy.utils.global_types import OptionTypes`
- `from financepy.products.equity.equity_fixed_lookback_option import (`
- `from financepy.products.equity.equity_float_lookback_option import (`

### Functions (2)

- `test_european_call()`
- `test_european_put()`

