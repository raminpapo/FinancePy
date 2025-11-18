# Comprehensive Repository Book

**Repository**: /home/user/FinancePy

**Commit**: 68ac2d633f8c61bf9b6e0d57cfaa3ede0c2a7b70

**Generated**: 2025-11-18T07:56:31.233489

---

# Folder Documentation: Root

## Purpose

This folder `root` contains 9 files and 5 subdirectories.

## Contents

- **Files**: 9
- **Subdirectories**: 5

## Structure

```
root/
├── docs/
├── financepy/
├── golden_tests/
├── notebooks/
├── unit_tests/
├── CHANGELOG.md
├── LICENSE
├── MANIFEST.in
├── README.md
├── generate_repo_book.py
├── mkdocs.yml
├── pyproject.toml
├── requirements.txt
├── setup.py
```



---

# Chapter 1: financepy

# Folder Documentation: financepy

## Purpose

This folder `financepy` contains 1 files and 4 subdirectories.

## Contents

- **Files**: 1
- **Subdirectories**: 4

## Structure

```
financepy/
├── market/
├── models/
├── products/
├── utils/
├── __init__.py
```



---

# Chapter 2: financepy/market

# Folder Documentation: financepy/market

## Purpose

This folder contains market data structures and curves.

## Contents

- **Files**: 2
- **Subdirectories**: 3

## Structure

```
market/
├── curves/
├── prices/
├── volatility/
├── README.md
├── __init__.py
```



---

# Chapter 3: financepy/market/curves

# Folder Documentation: financepy/market/curves

## Purpose

This folder `curves` contains 13 files and 0 subdirectories.

## Contents

- **Files**: 13
- **Subdirectories**: 0

## Structure

```
curves/
├── README.md
├── __init__.py
├── composite_discount_curve.py
├── discount_curve.py
├── discount_curve_flat.py
├── discount_curve_ns.py
├── discount_curve_nss.py
├── discount_curve_poly.py
├── discount_curve_pwf.py
├── discount_curve_pwf_onf.py
├── discount_curve_pwl.py
├── discount_curve_zeros.py
├── interpolator.py
```



---

# Chapter 4: financepy/market/prices

# Folder Documentation: financepy/market/prices

## Purpose

This folder `prices` contains 2 files and 0 subdirectories.

## Contents

- **Files**: 2
- **Subdirectories**: 0

## Structure

```
prices/
├── README.md
├── __init__.py
```



---

# Chapter 5: financepy/market/volatility

# Folder Documentation: financepy/market/volatility

## Purpose

This folder `volatility` contains 9 files and 0 subdirectories.

## Contents

- **Files**: 9
- **Subdirectories**: 0

## Structure

```
volatility/
├── README.md
├── __init__.py
├── equity_vol_curve.py
├── equity_vol_surface.py
├── fx_vol_surface.py
├── fx_vol_surface_plus.py
├── ibor_cap_vol_curve.py
├── ibor_cap_vol_curve_fn.py
├── swaption_vol_surface.py
```



---

# Chapter 6: financepy/models

# Folder Documentation: financepy/models

## Purpose

This folder contains model implementations and related code.

## Contents

- **Files**: 42
- **Subdirectories**: 0

## Structure

```
models/
├── README.md
├── __init__.py
├── bachelier.py
├── bdt_tree.py
├── bk_tree.py
├── black.py
├── black_scholes.py
├── black_scholes_analytic.py
├── black_scholes_mc.py
├── black_scholes_mc_tests.py
├── black_shifted.py
├── cir_montecarlo.py
├── equity_asian_option_mc.py
├── equity_barrier_option_bs.py
├── equity_barrier_option_mc.py
├── equity_compound_option_bs.py
├── equity_crr_tree.py
├── equity_lsmc.py
├── finite_difference.py
├── finite_difference_psor.py
├── gauss_copula.py
├── gauss_copula_lhp.py
├── gauss_copula_lhplus.py
├── gauss_copula_onefactor.py
├── gbm_process_simulator.py
├── heston.py
├── hw_tree.py
├── lmm_mc.py
├── loss_dbn_builder.py
├── merton_firm.py
├── merton_firm_mkt.py
├── model.py
├── option_implied_dbn.py
├── process_simulator.py
├── rates_ho_lee.py
├── sabr.py
├── sabr_shifted.py
├── sobol.py
├── sobolcoeff.npz
├── student_t_copula.py
├── vasicek_mc.py
├── volatility_fns.py
```



---

# Chapter 7: financepy/products

# Folder Documentation: financepy/products

## Purpose

This folder contains financial product implementations.

## Contents

- **Files**: 1
- **Subdirectories**: 6

## Structure

```
products/
├── bonds/
├── credit/
├── equity/
├── fx/
├── inflation/
├── rates/
├── __init__.py
```



---

# Chapter 8: financepy/products/bonds

# Folder Documentation: financepy/products/bonds

## Purpose

This folder `bonds` contains 17 files and 0 subdirectories.

## Contents

- **Files**: 17
- **Subdirectories**: 0

## Structure

```
bonds/
├── README.md
├── __init__.py
├── bond.py
├── bond_annuity.py
├── bond_callable.py
├── bond_convertible.py
├── bond_frn.py
├── bond_future.py
├── bond_market.py
├── bond_mortgage.py
├── bond_option.py
├── bond_portfolio.py
├── bond_yield_curve.py
├── bond_zero.py
├── bond_zero_curve.py
├── curve_fits.py
├── yield_curve.py
```



---

# Chapter 9: financepy/products/credit

# Folder Documentation: financepy/products/credit

## Purpose

This folder `credit` contains 9 files and 0 subdirectories.

## Contents

- **Files**: 9
- **Subdirectories**: 0

## Structure

```
credit/
├── README.md
├── __init__.py
├── cds.py
├── cds_basket.py
├── cds_curve.py
├── cds_index_option.py
├── cds_index_portfolio.py
├── cds_option.py
├── cds_tranche.py
```



---

# Chapter 10: financepy/products/equity

# Folder Documentation: financepy/products/equity

## Purpose

This folder `equity` contains 23 files and 0 subdirectories.

## Contents

- **Files**: 23
- **Subdirectories**: 0

## Structure

```
equity/
├── README.md
├── __init__.py
├── equity_american_option.py
├── equity_asian_option.py
├── equity_barrier_option.py
├── equity_basket_option.py
├── equity_binomial_tree.py
├── equity_chooser_option.py
├── equity_cliquet_option.py
├── equity_compound_option.py
├── equity_digital_option.py
├── equity_fixed_lookback_option.py
├── equity_float_lookback_option.py
├── equity_forward.py
├── equity_index_option.py
├── equity_model_types.py
├── equity_one_touch_option.py
├── equity_option.py
├── equity_rainbow_option.py
├── equity_swap.py
├── equity_swap_leg.py
├── equity_vanilla_option.py
├── equity_variance_swap.py
```



---

# Chapter 11: financepy/products/fx

# Folder Documentation: financepy/products/fx

## Purpose

This folder `fx` contains 15 files and 0 subdirectories.

## Contents

- **Files**: 15
- **Subdirectories**: 0

## Structure

```
fx/
├── README.md
├── __init__.py
├── fx_barrier_option.py
├── fx_digital_option.py
├── fx_double_digital_option.py
├── fx_double_one_touch_option.py
├── fx_fixed_lookback_option.py
├── fx_float_lookback_option.py
├── fx_forward.py
├── fx_mkt_conventions.py
├── fx_one_touch_option.py
├── fx_option.py
├── fx_rainbow_option.py
├── fx_vanilla_option.py
├── fx_variance_swap.py
```



---

# Chapter 12: financepy/products/inflation

# Folder Documentation: financepy/products/inflation

## Purpose

This folder `inflation` contains 5 files and 0 subdirectories.

## Contents

- **Files**: 5
- **Subdirectories**: 0

## Structure

```
inflation/
├── FinInflationBond.py
├── FinInflationIndexCurve.py
├── FinInflationSwap.py
├── FinInflationSwapCurve.py
├── __init__.py
```



---

# Chapter 13: financepy/products/rates

# Folder Documentation: financepy/products/rates

## Purpose

This folder `rates` contains 26 files and 1 subdirectories.

## Contents

- **Files**: 26
- **Subdirectories**: 1

## Structure

```
rates/
├── swaps/
├── README.md
├── __init__.py
├── callable_swap.py
├── dual_curve.py
├── ibor_basis_swap.py
├── ibor_benchmarks_report.py
├── ibor_bermudan_swaption.py
├── ibor_cap_floor.py
├── ibor_conventions.py
├── ibor_curve_risk_engine.py
├── ibor_deposit.py
├── ibor_dual_curve.py
├── ibor_fixed_float_swap.py
├── ibor_fra.py
├── ibor_future.py
├── ibor_lmm_products.py
├── ibor_single_curve.py
├── ibor_single_curve_par_shocker.py
├── ibor_single_curve_smoothing_calibrator.py
├── ibor_swap.py
├── ibor_swaption.py
├── ois.py
├── ois_basis_swap.py
├── ois_curve.py
├── swap_fixed_leg.py
├── swap_float_leg.py
```



---

# Chapter 14: financepy/products/rates/swaps

# Folder Documentation: financepy/products/rates/swaps

## Purpose

This folder `swaps` contains 7 files and 0 subdirectories.

## Contents

- **Files**: 7
- **Subdirectories**: 0

## Structure

```
swaps/
├── FinFixedFixedXCcySwap.py
├── IborIborSwap.py
├── IborIborXCcySwap.py
├── __init__.py
├── fixed_fixed_cross_ccy.py
├── fixed_float_cross_ccy_swap.py
├── float_float_cross_ccy_swap.py
```



---

# Chapter 15: financepy/utils

# Folder Documentation: financepy/utils

## Purpose

This folder contains utility functions and helper modules.

## Contents

- **Files**: 27
- **Subdirectories**: 0

## Structure

```
utils/
├── README.md
├── __init__.py
├── amount.py
├── calendar.py
├── currency.py
├── date.py
├── date_arrays.py
├── date_format.py
├── datelite.py
├── day_count.py
├── distribution.py
├── error.py
├── frequency.py
├── global_types.py
├── global_vars.py
├── helpers.py
├── latex.py
├── math.py
├── polyfit.py
├── schedule.py
├── singleton.py
├── solver_1d.py
├── solver_cg.py
├── solver_nm.py
├── stats.py
├── tenor.py
├── tension_spline.py
```



---

# Chapter 16: golden_tests

# Folder Documentation: golden_tests

## Purpose

This folder `golden_tests` contains 119 files and 4 subdirectories.

## Contents

- **Files**: 119
- **Subdirectories**: 4

## Structure

```
golden_tests/
├── compare/
├── data/
├── differences/
├── golden/
├── FinTestCases.py
├── README.md
├── TestFinAmount.py
├── TestFinBond.py
├── TestFinBondAnnuity.py
├── TestFinBondConvertible.py
├── TestFinBondEmbeddedOptionBK.py
├── TestFinBondEmbeddedOptionHW.py
├── TestFinBondFRN.py
├── TestFinBondFutures.py
├── TestFinBondMortgage.py
├── TestFinBondOptionBDTModel.py
├── TestFinBondOptionBKModel.py
├── TestFinBondOptionHWModel.py
├── TestFinBondPortfolio.py
├── TestFinBondYieldCurve.py
├── TestFinBondZSpread.py
├── TestFinBondZeroCoupon.py
├── TestFinBondZeroCurve.py
├── TestFinCDS.py
├── TestFinCDSBasket.py
├── TestFinCDSCurve.py
├── TestFinCDSIndex.py
├── TestFinCDSIndexAdjustHazards.py
├── TestFinCDSIndexAdjustSpreads.py
├── TestFinCDSIndexOption.py
├── TestFinCDSIndexPortfolio.py
├── TestFinCDSOption.py
├── TestFinCDSTranche.py
├── TestFinCalendar.py
├── TestFinDate.py
├── TestFinDateAdjust.py
├── TestFinDayCount.py
├── TestFinDiscountCurve.py
├── TestFinDiscountCurveFlat.py
├── TestFinDiscountCurveNS.py
├── TestFinDiscountCurveNSS.py
├── TestFinDiscountCurvePolynomial.py
├── TestFinDiscountCurveZeros.py
├── TestFinDiscountCurves.py
├── TestFinEquityAmericanMC.py
├── TestFinEquityAmericanOption.py
├── TestFinEquityAsianOption.py
├── TestFinEquityBarrierOption.py
├── TestFinEquityBasketOption.py
├── TestFinEquityBinomialTree.py
├── TestFinEquityChooserOption.py
├── TestFinEquityCliquetOption.py
├── TestFinEquityCompoundOption.py
├── TestFinEquityDigitalOption.py
├── TestFinEquityForward.py
├── TestFinEquityLookbackOption.py
├── TestFinEquityOneTouchOption.py
├── TestFinEquityRainbowOption.py
├── TestFinEquitySwap.py
├── TestFinEquityVanillaOption.py
├── TestFinEquityVarianceSwap.py
├── TestFinEquityVolSurface.py
├── TestFinFXAmericanOption.py
├── TestFinFXBarrierOption.py
├── TestFinFXDigitalOption.py
├── TestFinFXDoubleDigitalOption.py
├── TestFinFXDoubleOneTouchOption.py
├── TestFinFXForward.py
├── TestFinFXLookbackOption.py
├── TestFinFXOneTouchOption.py
├── TestFinFXOptionSABR.py
├── TestFinFXVanillaOption.py
├── TestFinFXVolSurface.py
├── TestFinFXVolSurfacePlus.py
├── TestFinGBMProcess.py
├── TestFinIborBenchmarksReport.py
├── TestFinIborBermudanSwaption.py
├── TestFinIborCapFloor.py
├── TestFinIborCapVolCurve.py
├── TestFinIborCurveParRateShock.py
├── TestFinIborCurveRiskEngine.py
├── TestFinIborDualCurve.py
├── TestFinIborFuture.py
├── TestFinIborLMMProducts.py
├── TestFinIborSingleCurve.py
├── TestFinIborSwap.py
├── TestFinIborSwaption.py
├── TestFinInflationBond.py
├── TestFinInflationIndexCurve.py
├── TestFinInterpolate.py
├── TestFinInterpolatedForwards.py
├── TestFinLossDbnBuilder.py
├── TestFinMath.py
├── TestFinMathAccruedInterp.py
├── TestFinModelBlack.py
├── TestFinModelBlackScholes.py
├── TestFinModelBlack_SABR_HW.py
├── TestFinModelCIR.py
├── TestFinModelHeston.py
├── TestFinModelMerton.py
├── TestFinModelRatesBDT.py
├── TestFinModelRatesBK.py
├── TestFinModelRatesHW.py
├── TestFinModelRatesLMM.py
├── TestFinModelSABR.py
├── TestFinModelShiftedSABR.py
├── TestFinNumbaNumpySpeed.py
├── TestFinOIS.py
├── TestFinOISCurve.py
├── TestFinOptionImpliedDbn.py
├── TestFinPieceCurve.py
├── TestFinProcessSimulator.py
├── TestFinSchedule.py
├── TestFinSobol.py
├── TestFinStatistics.py
├── TestFinSwapLegs.py
├── TestFinSwaptionVolSurface.py
├── TestFinVasicekRateModel.py
├── TestFinVolatilityCurve.py
├── __init__.py
├── add_fp_to_path.py
├── helpers.py
├── run_all_tests.py
```



---

# Chapter 17: golden_tests/data

# Folder Documentation: golden_tests/data

## Purpose

This folder `data` contains 9 files and 0 subdirectories.

## Contents

- **Files**: 9
- **Subdirectories**: 0

## Structure

```
data/
├── CDX_NA_IG_S7_SPREADS.csv
├── DowJonesPricesFromYahoo.pkl
├── GBP_OIS_20120919.csv
├── ff_assets.pkl
├── ff_factors.pkl
├── gilt_bond_prices.txt
├── ibor_benchmarks_example.csv
├── test_cases_bond_ror.csv
├── test_cases_bond_zero_ror.csv
```



---

# Chapter 18: golden_tests/golden

# Folder Documentation: golden_tests/golden

## Purpose

This folder `golden` contains 122 files and 0 subdirectories.

## Contents

- **Files**: 122
- **Subdirectories**: 0

## Structure

```
golden/
├── TestFinAmount_GOLDEN.testLog
├── TestFinBondAnnuity_GOLDEN.testLog
├── TestFinBondConvertible_GOLDEN.testLog
├── TestFinBondEmbeddedOptionBK_GOLDEN.testLog
├── TestFinBondEmbeddedOptionHW_GOLDEN.testLog
├── TestFinBondFRN_GOLDEN.testLog
├── TestFinBondFutures_GOLDEN.testLog
├── TestFinBondMortgage_GOLDEN.testLog
├── TestFinBondOptionBDTModel_GOLDEN.testLog
├── TestFinBondOptionBKModel_GOLDEN.testLog
├── TestFinBondOptionHWModel_GOLDEN.testLog
├── TestFinBondPortfolio_GOLDEN.testLog
├── TestFinBondYieldCurve_GOLDEN.testLog
├── TestFinBondZSpread_GOLDEN.testLog
├── TestFinBondZeroCoupon_GOLDEN.testLog
├── TestFinBondZeroCurve_GOLDEN.testLog
├── TestFinBond_GOLDEN.testLog
├── TestFinCDSBasket_GOLDEN.testLog
├── TestFinCDSCurve_GOLDEN.testLog
├── TestFinCDSIndexAdjustHazards_GOLDEN.testLog
├── TestFinCDSIndexAdjustSpreads_GOLDEN.testLog
├── TestFinCDSIndexOption_GOLDEN.testLog
├── TestFinCDSIndexPortfolio_GOLDEN.testLog
├── TestFinCDSIndex_GOLDEN.testLog
├── TestFinCDSOption_GOLDEN.testLog
├── TestFinCDSTranche_GOLDEN.testLog
├── TestFinCDS_GOLDEN.testLog
├── TestFinCalendar_GOLDEN.testLog
├── TestFinDateAdjust_GOLDEN.testLog
├── TestFinDate_GOLDEN.testLog
├── TestFinDayCount_GOLDEN.testLog
├── TestFinDiscountCurveFlat_GOLDEN.testLog
├── TestFinDiscountCurveNSS_GOLDEN.testLog
├── TestFinDiscountCurveNS_GOLDEN.testLog
├── TestFinDiscountCurvePolynomial_GOLDEN.testLog
├── TestFinDiscountCurveZeros_GOLDEN.testLog
├── TestFinDiscountCurve_GOLDEN.testLog
├── TestFinDiscountCurves_GOLDEN.testLog
├── TestFinEquityAmericanMC_GOLDEN.testLog
├── TestFinEquityAmericanOption_GOLDEN.testLog
├── TestFinEquityAsianOption_GOLDEN.testLog
├── TestFinEquityBarrierOption_GOLDEN.testLog
├── TestFinEquityBasketOption_GOLDEN.testLog
├── TestFinEquityBinomialTree_GOLDEN.testLog
├── TestFinEquityChooserOption_GOLDEN.testLog
├── TestFinEquityCliquetOption_GOLDEN.testLog
├── TestFinEquityCompoundOption_GOLDEN.testLog
├── TestFinEquityDigitalOption_GOLDEN.testLog
├── TestFinEquityForward_GOLDEN.testLog
├── TestFinEquityLookbackOption_GOLDEN.testLog
├── TestFinEquityOneTouchOption_GOLDEN.testLog
├── TestFinEquityRainbowOption_GOLDEN.testLog
├── TestFinEquitySwap_GOLDEN.testLog
├── TestFinEquityVanillaOption_GOLDEN.testLog
├── TestFinEquityVarianceSwap_GOLDEN.testLog
├── TestFinEquityVolSurface_GOLDEN.testLog
├── TestFinFXAmericanOption_GOLDEN.testLog
├── TestFinFXBarrierOption_GOLDEN.testLog
├── TestFinFXBasketOption_GOLDEN.testLog
├── TestFinFXChooserOption_FINISH_GOLDEN.testLog
├── TestFinFXCompoundOption_GOLDEN.testLog
├── TestFinFXDigitalOption_GOLDEN.testLog
├── TestFinFXDoubleDigitalOption_GOLDEN.testLog
├── TestFinFXDoubleOneTouchOption_GOLDEN.testLog
├── TestFinFXForward_GOLDEN.testLog
├── TestFinFXLookbackOption_GOLDEN.testLog
├── TestFinFXOneTouchOption_GOLDEN.testLog
├── TestFinFXOptionSABR_GOLDEN.testLog
├── TestFinFXVanillaOption_GOLDEN.testLog
├── TestFinFXVolSurfacePlus_GOLDEN.testLog
├── TestFinFXVolSurface_GOLDEN.testLog
├── TestFinFixedIborSwap_GOLDEN.testLog
├── TestFinFixedOIRSwap_GOLDEN.testLog
├── TestFinIborBenchmarksReport_GOLDEN.testLog
├── TestFinIborBermudanSwaption_GOLDEN.testLog
├── TestFinIborCapFloor_GOLDEN.testLog
├── TestFinIborCapVolCurve_GOLDEN.testLog
├── TestFinIborCurveParRateShock_GOLDEN.testLog
├── TestFinIborCurveRiskEngine_GOLDEN.testLog
├── TestFinIborCurve_GOLDEN.testLog
├── TestFinIborDualCurve_GOLDEN.testLog
├── TestFinIborFuture_GOLDEN.testLog
├── TestFinIborLMMProducts_GOLDEN.testLog
├── TestFinIborSingleCurve_GOLDEN.testLog
├── TestFinIborSwap_GOLDEN.testLog
├── TestFinIborSwaption_GOLDEN.testLog
├── TestFinInflationBond_GOLDEN.testLog
├── TestFinInflationIndexCurve_GOLDEN.testLog
├── TestFinInterpolate_GOLDEN.testLog
├── TestFinInterpolatedForwards_GOLDEN.testLog
├── TestFinLossDbnBuilder_GOLDEN.testLog
├── TestFinMathAccruedInterp_GOLDEN.testLog
├── TestFinMath_GOLDEN.testLog
├── TestFinModelBlackScholes_GOLDEN.testLog
├── TestFinModelBlack_GOLDEN.testLog
├── TestFinModelBlack_SABR_HW_GOLDEN.testLog
├── TestFinModelCIR_GOLDEN.testLog
├── TestFinModelHeston_GOLDEN.testLog
├── TestFinModelMerton_GOLDEN.testLog
├── TestFinModelRatesBDT_GOLDEN.testLog
├── TestFinModelRatesBK_GOLDEN.testLog
├── TestFinModelRatesHW_GOLDEN.testLog
├── TestFinModelRatesLMM_GOLDEN.testLog
├── TestFinModelSABR_GOLDEN.testLog
├── TestFinModelShiftedSABR_GOLDEN.testLog
├── TestFinNumbaNumpySpeed_GOLDEN.testLog
├── TestFinOIRSwap_GOLDEN.testLog
├── TestFinOISCurve_GOLDEN.testLog
├── TestFinOISSingleCurve_GOLDEN.testLog
├── TestFinOIS_GOLDEN.testLog
├── TestFinOptionImpliedDbn_GOLDEN.testLog
├── TestFinOvernightIndexSwap_GOLDEN.testLog
├── TestFinPieceCurve_GOLDEN.testLog
├── TestFinProcessSimulator_GOLDEN.testLog
├── TestFinSchedule_GOLDEN.testLog
├── TestFinSobol_GOLDEN.testLog
├── TestFinStatistics_GOLDEN.testLog
├── TestFinSwapLegs_GOLDEN.testLog
├── TestFinSwaptionVolSurface_GOLDEN.testLog
├── TestFinVasicekRateModel_GOLDEN.testLog
├── TestFinVolatilityCurve_GOLDEN.testLog
├── testfingbmprocess_GOLDEN.testLog
```



---

# Chapter 19: notebooks

# Folder Documentation: notebooks

## Purpose

This folder `notebooks` contains 4 files and 4 subdirectories.

## Contents

- **Files**: 4
- **Subdirectories**: 4

## Structure

```
notebooks/
├── finutils/
├── market/
├── models/
├── products/
├── IMPORT_LOADING_ANALYSIS.ipynb
├── README.md
├── TestNotebooks.py
├── cleanErrors.bat
```



---

# Chapter 20: notebooks/finutils

# Folder Documentation: notebooks/finutils

## Purpose

This folder `finutils` contains 7 files and 0 subdirectories.

## Contents

- **Files**: 7
- **Subdirectories**: 0

## Structure

```
finutils/
├── FINCALENDAR_IntroductionToUsingCalendars.ipynb
├── FINDATES_TestingDateInternals.ipynb
├── FINDATE_CreatingAndManipulatingFinDates.ipynb
├── FINDAYCOUNT_Introduction.ipynb
├── FINSCHEDULE_ExamplesOfScheduleGeneration.ipynb
├── FINSCHEDULE_ScheduleGenerationTestCases.ipynb
├── TENSIONSPLINE_Example.ipynb
```



---

# Chapter 21: notebooks/market

# Folder Documentation: notebooks/market

## Purpose

This folder contains market data structures and curves.

## Contents

- **Files**: 0
- **Subdirectories**: 2

## Structure

```
market/
├── curves/
├── volatility/
```



---

# Chapter 22: notebooks/market/curves

# Folder Documentation: notebooks/market/curves

## Purpose

This folder `curves` contains 8 files and 0 subdirectories.

## Contents

- **Files**: 8
- **Subdirectories**: 0

## Structure

```
curves/
├── FINDISCOUNTCURVEFLAT_ExaminationOfDiscountCurveFlat.ipynb
├── FINDISCOUNTCURVENSS_IntroductionToTheNelsonSiegelSvenssonCurve.ipynb
├── FINDISCOUNTCURVENS_ExaminingTheNelsonSiegelCurve.ipynb
├── FINDISCOUNTCURVEPOLY_SimpleAnalysis.ipynb
├── FINDISCOUNTCURVEZERO_ConvertZeroCurveToDiscountCurve.ipynb
├── FINDISCOUNTCURVE_AnalysisOfInterpolationSchemes.ipynb
├── FINDISCOUNTCURVE_Introduction.ipynb
├── FINDISCOUNTCURVE_PieceWiseFlatOverNightForwardRateDiscountCurve.ipynb
```



---

# Chapter 23: notebooks/market/volatility

# Folder Documentation: notebooks/market/volatility

## Purpose

This folder `volatility` contains 5 files and 0 subdirectories.

## Contents

- **Files**: 5
- **Subdirectories**: 0

## Structure

```
volatility/
├── EquityVolSurfaceConstructionSVI.ipynb
├── FXVolSurfaceConstructionPartOne.ipynb
├── FXVolSurfaceConstructionPartThree.ipynb
├── FXVolSurfaceConstructionPartTwo.ipynb
├── SimpleBuildFXVolatilitySurface25Delta.ipynb
```



---

# Chapter 24: notebooks/models

# Folder Documentation: notebooks/models

## Purpose

This folder contains model implementations and related code.

## Contents

- **Files**: 10
- **Subdirectories**: 0

## Structure

```
models/
├── CHOLESKY CHECK.ipynb
├── FINGBMPROCESS_generatePaths.ipynb
├── FINITE_DIFFERENCE.ipynb
├── FINITE_DIFFERENCE_PSOR.ipynb
├── FINMODEL_GAUSSIANCOPULA_PortfolioLossDistributionBuilder.ipynb
├── FINMODEL_SABRSHIFTED_InterestRates.ipynb
├── FINMODEL_SABRSHIFTED_VolatilitySmile.ipynb
├── FINMODEL_SABR_InterestRates.ipynb
├── FINVOLFUNCTIONS_SSVI_MODEL.ipynb
├── MERTON_CREDIT_MODEL.ipynb
```



---

# Chapter 25: notebooks/products

# Folder Documentation: notebooks/products

## Purpose

This folder contains financial product implementations.

## Contents

- **Files**: 0
- **Subdirectories**: 4

## Structure

```
products/
├── bonds/
├── credit/
├── equity/
├── rates/
```



---

# Chapter 26: notebooks/products/bonds

# Folder Documentation: notebooks/products/bonds

## Purpose

This folder `bonds` contains 28 files and 1 subdirectories.

## Contents

- **Files**: 28
- **Subdirectories**: 1

## Structure

```
bonds/
├── data/
├── FINANNUITY_Valuation.ipynb
├── FINBONDCONVERTIBLE_ComparisonWithQLExample.ipynb
├── FINBONDCONVERTIBLE_ValuationAndConvergenceTest.ipynb
├── FINBONDEMBEDDEDOPTION_Valuation.ipynb
├── FINBONDFRN_CitigroupExample.ipynb
├── FINBONDFRN_ComparisonWithML_PROBLEM.ipynb
├── FINBONDFUTURES_ExampleContracts.ipynb
├── FINBONDMARKET_DatabaseOfConventions.ipynb
├── FINBONDMORTGAGE_SimpleCalculator.ipynb
├── FINBONDOPTION_All_Models_Valuation_Analysis.ipynb
├── FINBONDOPTION_BK_ModelValuationAnalysis.ipynb
├── FINBONDOPTION_HW_EXAMPLE_MATCH_DERIVA_GEN.ipynb
├── FINBONDOPTION_HW_Model_Jamshidian.ipynb
├── FINBONDOPTION_Tree_Convergence_With_Volatility.ipynb
├── FINBONDOPTION_Tree_Convergence_Zero_Vol.ipynb
├── FINBONDYIELDCURVES_FittingExample.ipynb
├── FINBONDYIELDCURVE_FittingToAswAndZSpreads.ipynb
├── FINBONDYIELDCURVE_FittingToBondMarketPrices.ipynb
├── FINBONDZEROCURVE_BootstrapOutstandingBonds.ipynb
├── FINBOND_CalculateOptionAdjustedSpread.ipynb
├── FINBOND_CalculatePriceUsingSurvivalCurve.ipynb
├── FINBOND_CalculatingTheAssetSwapSpread.ipynb
├── FINBOND_ComparisonWithQLExample.ipynb
├── FINBOND_DiscountingBondCashflowsFinDiscountCurve.ipynb
├── FINBOND_ExampleAppleCorp.ipynb
├── FINBOND_ExampleUSTreasury_CUSIP_91282CFX4.ipynb
├── FINBOND_Key_Rate_Durations_Example.ipynb
├── FINBOND_QuantStackExchangeQuestion.ipynb
```



---

# Chapter 27: notebooks/products/bonds/data

# Folder Documentation: notebooks/products/bonds/data

## Purpose

This folder `data` contains 4 files and 0 subdirectories.

## Contents

- **Files**: 4
- **Subdirectories**: 0

## Structure

```
data/
├── GBP_OIS_20120919.csv
├── Key_rate_duration_US91282CFB28.png
├── Yield_curve_data_for_krds.png
├── giltBondPrices.txt
```



---

# Chapter 28: notebooks/products/credit

# Folder Documentation: notebooks/products/credit

## Purpose

This folder `credit` contains 12 files and 1 subdirectories.

## Contents

- **Files**: 12
- **Subdirectories**: 1

## Structure

```
credit/
├── data/
├── FINCDSBASKET_ValuationModelComparison.ipynb
├── FINCDSCURVE_BuildingASurvivalCurve.ipynb
├── FINCDSINDEXOPTION_CompareValuationApproaches.ipynb
├── FINCDSINDEX_ValuingCDSIndex.ipynb
├── FINCDSOPTION_ValuingCDSOption.ipynb
├── FINCDSTRANCHE_CalculatingFairSpread.ipynb
├── FINCDS_ComparisonWithMarkitCDSModel.ipynb
├── FINCDS_ComparisonWithMarkitCDSModelV2.ipynb
├── FINCDS_CreatingAndValuingACDS.ipynb
├── FINCDS_ForwardAndBackward.ipynb
├── FINCDS_ValuingCDSCompareToMarkit.ipynb
├── FINCDS_ValuingCDSCompareToMarkitV2.ipynb
```



---

# Chapter 29: notebooks/products/credit/data

# Folder Documentation: notebooks/products/credit/data

## Purpose

This folder `data` contains 1 files and 0 subdirectories.

## Contents

- **Files**: 1
- **Subdirectories**: 0

## Structure

```
data/
├── CDX_NA_IG_S7_SPREADS.csv
```



---

# Chapter 30: notebooks/products/equity

# Folder Documentation: notebooks/products/equity

## Purpose

This folder `equity` contains 25 files and 0 subdirectories.

## Contents

- **Files**: 25
- **Subdirectories**: 0

## Structure

```
equity/
├── EQUITY_AMERICANOPTION_BARONE_ADESI_WHALEY_APPROX.ipynb
├── EQUITY_AMERICANOPTION_BJERKSUND_STENSLAND_APPROX.ipynb
├── EQUITY_AMERICANOPTION_ComparisonWithQLExample.ipynb
├── EQUITY_ASIAN_OPTIONS.ipynb
├── EQUITY_BARRIER_OPTIONS.ipynb
├── EQUITY_BASKET_OPTIONS.ipynb
├── EQUITY_CHOOSER_OPTION.ipynb
├── EQUITY_CHOOSER_OPTION_ComparisonWithML.ipynb
├── EQUITY_CLIQUET_OPTION.ipynb
├── EQUITY_COMPOUND_OPTION_CompareWithML.ipynb
├── EQUITY_DIGITALOPTION_BasicValuation.ipynb
├── EQUITY_DIGITAL_CASH_OR_NOTHING_OPTION.ipynb
├── EQUITY_FIXED_LOOKBACK_OPTION.ipynb
├── EQUITY_FLOAT_LOOKBACK_OPTION.ipynb
├── EQUITY_ONE_TOUCH_OPTION.ipynb
├── EQUITY_RAINBOW_OPTION.ipynb
├── EQUITY_VANILLA_AMERICAN_STYLE_OPTION.ipynb
├── EQUITY_VANILLA_EUROPEAN_STYLE_MONTE_CARLO_SOBOL.ipynb
├── EQUITY_VANILLA_EUROPEAN_STYLE_MONTE_CARLO_TIMINGS.ipynb
├── EQUITY_VANILLA_EUROPEAN_STYLE_OPTION HIGH VOL LIMIT.ipynb
├── EQUITY_VANILLA_EUROPEAN_STYLE_OPTION.ipynb
├── EQUITY_VANILLA_EUROPEAN_STYLE_OPTION_VECTORISATION.ipynb
├── EQUITY_VANILLA_OPTION_IntradayValuationAndGreeks.ipynb
├── EQUITY_VANILLA_OPTION_ValuationAndGreeks_ERROR.ipynb
├── EQUITY_VARIANCESWAP_Basic_Example.ipynb
```



---

# Chapter 31: notebooks/products/rates

# Folder Documentation: notebooks/products/rates

## Purpose

This folder `rates` contains 29 files and 0 subdirectories.

## Contents

- **Files**: 29
- **Subdirectories**: 0

## Structure

```
rates/
├── FINIBORBERMUDANSWAPTION_All_Valuation_Models.ipynb
├── FINIBORBERMUDANSWAPTION_Hull_White_Tree.ipynb
├── FINIBORCAPFLOOR_ComparisonWithQLExample.ipynb
├── FINIBORCAPFLOOR_ValuationAcrossAllModels.ipynb
├── FINIBORDUALCURVE_BuildingASimpleDualIborCurve.ipynb
├── FINIBORDUALCURVE_BuildingEuriborDualCurveFollowingQLExample.ipynb
├── FINIBORDUALCURVE_BuildingUSDDualCurveSwapValuationQLExampleDeriscope.ipynb
├── FINIBORDUALCURVE_Building_EURIBOR_DualCurve_Bloomberg_Example.ipynb
├── FINIBORDUALCURVE_ValueUSDSwapUsingDifferentCurveBuildingAssumptions.ipynb
├── FINIBORSINGLECURVE_AnalysisOfForwards.ipynb
├── FINIBORSINGLECURVE_BuildingASimpleIborCurve.ipynb
├── FINIBORSINGLECURVE_BuildingAnIborCurve.ipynb
├── FINIBORSINGLECURVE_BuildingIborCurveInterpolationCOMPLEX.ipynb
├── FINIBORSINGLECURVE_BuildingIborCurveInterpolationSIMPLE.ipynb
├── FINIBORSINGLECURVE_BuildingInterpolationChoice.ipynb
├── FINIBORSINGLECURVE_IborCurveApplyParBump.ipynb
├── FINIBORSINGLECURVE_IborCurveCalibrateSmooth.ipynb
├── FINIBORSINGLECURVE_ReplicatingBBGExample.ipynb
├── FINIBORSINGLECURVE_ReplicatingQuantlibExample.ipynb
├── FINIBORSWAPTION_All_Models_Analysis.ipynb
├── FINIBORSWAPTION_ComparisonWithMLExample.ipynb
├── FINIBORSWAPTION_ComparisonWithQLExample.ipynb
├── FINIBORSWAPTION_ValuingAcrossModels.ipynb
├── FINIBORSWAP_BusinessDayConventions.ipynb
├── FINIBORSWAP_ComparisonWithQLExample.ipynb
├── FINIBORSWAP_DefiningAFixedFloatingSwap.ipynb
├── FINIBORSWAP_SettingTheScheduleDirectly.ipynb
├── FINOISCURVE_BuildingAnOISCurveWithMeetingDates.ipynb
├── FINOISCURVE_BuildingEONIACurveFollowingQLExample.ipynb
```



---

# Chapter 32: unit_tests

# Folder Documentation: unit_tests

## Purpose

This folder `unit_tests` contains 102 files and 1 subdirectories.

## Contents

- **Files**: 102
- **Subdirectories**: 1

## Structure

```
unit_tests/
├── data/
├── __init__.py
├── helpers.py
├── test_FinAmount.py
├── test_FinBond.py
├── test_FinBondAnnuity.py
├── test_FinBondConvertible.py
├── test_FinBondEmbeddedOption.py
├── test_FinBondFRN.py
├── test_FinBondFutures.py
├── test_FinBondMortgage.py
├── test_FinBondOption.py
├── test_FinBondPortfolio.py
├── test_FinBondYieldCurve.py
├── test_FinBondZSpread.py
├── test_FinBondZeroCurve.py
├── test_FinCDS.py
├── test_FinCDSBasket.py
├── test_FinCDSCurve.py
├── test_FinCDSIndex.py
├── test_FinCDSIndexAdjustHazards.py
├── test_FinCDSIndexAdjustSpreads.py
├── test_FinCDSIndexOption.py
├── test_FinCDSIndexPortfolio.py
├── test_FinCDSOption.py
├── test_FinCDSTranche.py
├── test_FinCalendar.py
├── test_FinDateAdjust.py
├── test_FinDayCount.py
├── test_FinDiscountCurveComposite.py
├── test_FinDiscountCurveFlat.py
├── test_FinDiscountCurveNS.py
├── test_FinDiscountCurveNSS.py
├── test_FinDiscountCurvePWFONF.py
├── test_FinDiscountCurveZeros.py
├── test_FinEquityAmericanOption.py
├── test_FinEquityAsianOption.py
├── test_FinEquityBarrierOption.py
├── test_FinEquityBasketOption.py
├── test_FinEquityBinomialTree.py
├── test_FinEquityChooserOption.py
├── test_FinEquityCliquetOption.py
├── test_FinEquityCompoundOption.py
├── test_FinEquityDigitalOption.py
├── test_FinEquityForward.py
├── test_FinEquityIndexOption.py
├── test_FinEquityLookbackOption.py
├── test_FinEquityOneTouchOption.py
├── test_FinEquityRainbowOption.py
├── test_FinEquitySwap.py
├── test_FinEquityVanillaOption.py
├── test_FinEquityVarianceSwap.py
├── test_FinEquityVolSurface.py
├── test_FinFXAmericanOption.py
├── test_FinFXBarrierOption.py
├── test_FinFXForward.py
├── test_FinFXLookbackOption.py
├── test_FinFXOptionSABR.py
├── test_FinFXVanillaOption.py
├── test_FinFXVolSurface.py
├── test_FinFXVolSurfacePlus.py
├── test_FinIborBenchmarksReport.py
├── test_FinIborBermudanSwaption.py
├── test_FinIborCapFloor.py
├── test_FinIborCapVolCurve.py
├── test_FinIborCurveParRateShock.py
├── test_FinIborCurveRiskEngine.py
├── test_FinIborDualCurve.py
├── test_FinIborFuture.py
├── test_FinIborSingleCurve.py
├── test_FinIborSingleCurveSmoothCalibrator.py
├── test_FinIborSwap.py
├── test_FinIborSwaption.py
├── test_FinInflationBond.py
├── test_FinInflationIndexCurve.py
├── test_FinInterpolate.py
├── test_FinInterpolatedForwards.py
├── test_FinLossDbnBuilder.py
├── test_FinMath.py
├── test_FinModelBlack.py
├── test_FinModelBlackScholes.py
├── test_FinModelCIR.py
├── test_FinModelHeston.py
├── test_FinModelMerton.py
├── test_FinModelRatesBDT.py
├── test_FinModelRatesBK.py
├── test_FinModelRatesHW.py
├── test_FinModelRatesLMM.py
├── test_FinModelSABR.py
├── test_FinModelShiftedSABR.py
├── test_FinOIS.py
├── test_FinOISCurve.py
├── test_FinSchedule.py
├── test_FinSobol.py
├── test_FinStatistics.py
├── test_FinSwapLegs.py
├── test_FinVasicekRateModel.py
├── test_TensionSpline.py
├── test_date.py
├── test_finite_difference.py
├── test_finite_difference_PSOR.py
├── test_lsmc.py
├── test_tenor.py
```



---

# Chapter 33: unit_tests/data

# Folder Documentation: unit_tests/data

## Purpose

This folder `data` contains 7 files and 0 subdirectories.

## Contents

- **Files**: 7
- **Subdirectories**: 0

## Structure

```
data/
├── CDX_NA_IG_S7_SPREADS.csv
├── GBP_OIS_20120919.csv
├── gilt_bond_prices.txt
├── ibor_benchmarks_example.csv
├── test_cases_bond_cfets.csv
├── test_cases_bond_ror.csv
├── test_cases_bond_zero_ror.csv
```



---

