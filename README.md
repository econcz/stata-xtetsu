# xtetsu

Best exponential smoothing state space model ETS(*E,T,S*) in every panel of a heterogeneous panel, selected by [`etsauto`](https://github.com/econcz/stata-etsauto).

[SSC](https://ideas.repec.org/c/boc/bocode/s460086.html) · [Conda](https://anaconda.org/ilyabolotov/stata-xtetsu) · [Releases](https://github.com/econcz/stata-xtetsu/releases) · [License](#license)

This page is the help file of the command (`help xtetsu` in Stata). Underlined letters in the names of options are the shortest abbreviation.

## Contents

[Installation](#installation) · [Requirements](#requirements) · [Syntax](#syntax) · [Description](#description) · [Methods](#methods) · [Postestimation](#postestimation) · [Remarks](#remarks) · [Examples](#examples) · [Stored results](#stored-results) · [Warnings and troubleshooting](#warnings-and-troubleshooting) · [Limitations](#limitations) · [What's new in version 1.0.4](#whats-new-in-version-104) · [What's new in version 1.0.2](#whats-new-in-version-102) · [What's new in version 1.0.0](#whats-new-in-version-100) · [Author](#author) · [References](#references) · [License](#license)

## Installation

From SSC, in Stata:

```stata
ssc install xtetsu, replace
```

From Conda, in a terminal:

```sh
conda install -c ilyabolotov stata-xtetsu
```

Then add the folder of the package to the search path of Stata, with the path of the Conda environment in place of `prefix`:

```stata
adopath ++ "prefix/share/stata/ado"
```

Or copy the files of the [latest release](https://github.com/econcz/stata-xtetsu/releases/latest) into a folder on the `adopath`, e.g., the PERSONAL folder. The version on SSC can be older than the one here.

## Requirements

Stata 16 or later and [`etsauto`](https://github.com/econcz/stata-etsauto) 1.1.0 or later ([SSC](https://github.com/econcz/stata-etsauto) or the conda channel **ilyabolotov**). No other packages are needed.

## Syntax

<pre><b>xtetsu</b> <i>varname</i> [<i>if</i>] [<i>in</i>] [<b>,</b> <i>options</i>]</pre>

<pre><b>xtetsu</b></pre>

The second form replays the results of the last `xtetsu`.

| Option | Description |
|:---|:---|
| **Panel wrapper** | |
| <code><ins>pre</ins>estimation(<i>string</i>)</code> | Command or program (defined with `program define`, possibly running several commands) run before the estimation of each series. |
| <code><ins>post</ins>estimation(<i>string</i>)</code> | Command or program run after the estimation of each series, e.g. `predict`. |
| <code>export(<i>filename</i>)</code> | Append the estimates of every panel to the file *filename*`.ster` (otherwise they are stored as **ets\_**<i>#</i>). |
| <code><ins>on</ins>error(<i>string</i>)</code> | A panel whose estimation fails: **stop** (the default) stops with its error, **warn** displays a warning and keeps a row of missing values with the return code in `r(models)`, **skip** leaves the panel out. |
| <code><ins>gap</ins>s(<i>string</i>)</code> | Gaps in the time variable of a panel: **warn** (the default) displays a warning and treats the series as equally spaced, **stop** stops, **fill** fills the gaps with missing values (`tsfill`). |
| <code><ins>rev</ins>erse</code> | Estimate every series in reverse time order, so that the forecasts are backcasts (see [`xtrevu`](https://github.com/econcz/stata-xtrevu)). |
| **Forecasts** | |
| <code><ins>for</ins>ecast(<i>#</i>)</code> | Forecast every best model *#* periods ahead, with prediction intervals, in `r(forecasts)`. |
| <code><ins>fl</ins>evel(<i>#</i>)</code> | Level of the prediction intervals (default `c(level)`). |
| <code><ins>het</ins>erogeneity</code> | Display the dispersion of the selected components across the panels, in `r(heterogeneity)`. |
| **Model selection (options of [`etsauto`](https://github.com/econcz/stata-etsauto))** | |
| <code>ic(<i>string</i>)</code> | Selection criterion: **aicc**, **aic** or **bic** (default **aicc**). |
| <code><ins>m</ins>odel(<i>string</i>)</code> | Three letters of the error, trend and season, each fixed (**A**, **M** or **N**) or selected (**Z**) (default **ZZZ**). |
| <code><ins>damp</ins>ed(<i>true&#124;false</i>)</code> | Only damped or only undamped trends (default: both). |
| <code><ins>add</ins>itive</code> | Only additive models. |
| <code><ins>mtr</ins>end</code> | Also multiplicative trends. |
| <code><ins>norest</ins>rict</code> | Also models with infinite variance. |
| <code><ins>per</ins>iod(<i>#</i>)</code> | Seasonal period (default **4** for quarterly, **12** for monthly, **2** for half-yearly and **1** for other data). |
| **Estimation (options of [`etsauto`](https://github.com/econcz/stata-etsauto))** | |
| <code><ins>bound</ins>s(<i>string</i>)</code> | Parameter space: **both**, **usual** or **admissible** (default **both**). |
| <code><ins>low</ins>er(<i># # # #</i>)</code> | Lower bounds of alpha, beta, gamma and phi (default **1e-4 1e-4 1e-4 0.8**). |
| <code><ins>upp</ins>er(<i># # # #</i>)</code> | Upper bounds of alpha, beta, gamma and phi (default **0.9999 0.9999 0.9999 0.98**). |
| <code>nmse(<i>#</i>)</code> | Number of steps of the average multistep mean squared error (default **3**). |
| **Reporting** | |
| `trace` | Display the output of [`etsauto`](https://github.com/econcz/stata-etsauto) for each panel. |

The data must be `xtset` (or `tsset`) with a panel variable.

`by`, `collect`, `rolling` and `statsby` are not allowed; see `prefix`.

See [**Postestimation**](#postestimation) for features available after estimation.

## Description

`xtetsu` selects the best exponential smoothing state space model ETS(*E,T,S*) of Hyndman et al. (2002, 2008) in every panel of a panel dataset. Each series is a separate time series: `xtetsu` runs [`etsauto`](https://github.com/econcz/stata-etsauto) in each panel, collects the best models in one table, forecasts them and describes how much the selected components differ across the panels. The panels are heterogeneous: nothing is pooled.

[`etsauto`](https://github.com/econcz/stata-etsauto) is a port of `ets()` of the R package **forecast**, so `xtetsu` corresponds to `panelauto()` of the R package **rpanelauto** 1.1.0 with `estimate = forecast::ets`.

`xtetsu` is an estimation command: the estimates of every panel are stored as **ets\_**<i>#</i> (*#* being the position of the panel) or appended to a `.ster` file. Its sister programs are [`xtarimau`](https://github.com/econcz/stata-xtarimau) (\[S\]ARIMA\[X\] models in every panel) and [`xtrevu`](https://github.com/econcz/stata-xtrevu) (reverse regressions).

**Version of the R package forecast.** `xtetsu` 1.0.4 corresponds, with [`etsauto`](https://github.com/econcz/stata-etsauto) 1.1.0, to **rpanelauto** 1.1.0 with `ets()` of **forecast** 9.1.0 (CRAN, December 10, 2026).

## Methods

**Procedure.** For each panel, in the order of the panel variable, `xtetsu`:

- keeps the observations of the panel selected by `if` and `in` (a panel without observations is left out);
- checks the time variable for gaps, as set by `gaps()`, and with `reverse` reverses the time order;
- runs `preestimation()`, [`etsauto`](https://github.com/econcz/stata-etsauto) with the options given, and `postestimation()`;
- stores the estimates (**ets\_**<i>#</i> or `export()`), adds a row to `r(models)` and, with `forecast()`, the forecasts of [`etsauto`](https://github.com/econcz/stata-etsauto) to `r(forecasts)`;
- merges the new variables created by the commands back into the dataset.

A failure of [`etsauto`](https://github.com/econcz/stata-etsauto) in a panel is handled by `onerror()`; the break key always stops.

**Model selection.** In every panel, [`etsauto`](https://github.com/econcz/stata-etsauto) estimates each model of the model space by maximum likelihood and selects the one with the smallest criterion (see [*Methods*](https://github.com/econcz/stata-etsauto) there). The components are coded in `r(models)` as **error** 1 (A) or 2 (M), **trend** and **season** 0 (N), 1 (A) or 2 (M), and **damped** 0 or 1.

**Forecasts.** With <code>forecast(<i>#</i>)</code>, the forecasts and prediction intervals are those of [`etsauto`](https://github.com/econcz/stata-etsauto) (`forecast()` in R). With `reverse`, they are backcasts, the values before the first observation, and their time is missing.

**Heterogeneity.** The selected components are discrete, so their dispersion across the panels is described without a test: for each component, the number of series, of distinct values, the most frequent value (the smallest if several), its share, the mean and the standard deviation.

**Comparison with R.** `xtetsu` corresponds to `panelauto()` of **rpanelauto** 1.1.0:

| *xtetsu* | *R's rpanelauto* |
|:---|:---|
| `xtetsu` *varname* | `panelauto(d, var, c(id, time), estimate = forecast::ets)` |
| `r(models)` | `as.data.frame()` (R gives the letters of **error_type**, **trend**, **season** and a logical **damped**) |
| `r(heterogeneity)` | `panelauto_heterogeneity()` |
| `forecast()`, `flevel()` | `panelauto_forecast(r, h, level)` |
| `onerror()`, `gaps()` | `on_error`, `gaps` |
| `reverse` | `reverse = TRUE` |
| <code>period(<i>#</i>)</code> | `frequency` |

## Postestimation

The estimates of each panel are those of [`etsauto`](https://github.com/econcz/stata-etsauto). After `estimates restore ets_`<i>#</i> (or `estimates use`), `predict` gives fitted values, residuals and forecasts (see [*etsauto*](https://github.com/econcz/stata-etsauto)). Commands to run in every panel are given in `postestimation()`; the variables they create are merged into the dataset, e.g.<br>`xtetsu calories, postestimation(predict double fit)`

**Replay.** `xtetsu` without arguments displays the table of the last `xtetsu` again.

## Remarks

**Agreement with R.** The selected models, criteria, forecasts and prediction intervals agree with `panelauto()` of **rpanelauto** 1.1.0 and **forecast** 9.1.0. In a test of 105 annual, quarterly and monthly series, also in reverse time order, Stata, Python and Julia gave the same models, and criteria, parameters and forecasts within 1e-10 (relative). R gave the same results except for a few quarterly series, where rounding in its admissibility test matters (see [*etsauto*](https://github.com/econcz/stata-etsauto)).

**Equivalents in other languages.** The same panel wrapper is available in R ([rpanelauto](https://github.com/econcz/rpanelauto); version 1.1.0 or later), Python ([pypanelauto](https://github.com/econcz/pypanelauto)) and Julia ([PanelAuto.jl](https://github.com/econcz/PanelAuto.jl), a port of rpanelauto). They give the same models, criteria and forecasts, e.g. for Example 6:

> R: `r <- panelauto(d, "invest", c("company", "year"), estimate = forecast::ets); as.data.frame(r); panelauto_forecast(r, h = 2)`<br>Python: `r = pa.panelauto(d, ["invest"], ["company", "year"], estimate=pa.ets); pa.as_data_frame(r); pa.panelauto_forecast(r, h=2)`<br>Julia: `r = panelauto(d, ["invest"], ["company", "year"]; estimate=ets); PanelAuto.as_data_frame(r); panelauto_forecast(r, 2)`

Their READMEs contain similar examples with their output.

## Examples

Examples 1 to 4 show the use of `xtetsu` with Stata data, including its Stata-specific features (pre- and postestimation commands, stored estimates). Examples 5 and 6 reproduce `panelauto()` of **rpanelauto** 1.1.0; the lines `* in R:` show the call that gives the same models, and the comments below them the result of R (**forecast** 9.1.0) and of `xtetsu`.

```stata
* Example 1: the best model in every panel
* sample (calories of 3 persons, daily, 2002)
sysuse xtline1, clear

* model: one etsauto search per person
xtetsu calories
* best models: ETS(M,N,N), ETS(M,Ad,N) and ETS(M,Ad,N)

* another criterion and the dispersion of the components
xtetsu calories, ic(bic) heterogeneity
* best models: ETS(M,N,N) in all three panels

* a fixed model and a restricted model space
xtetsu calories, model(ANN)
xtetsu calories, damped(false) additive
* best models: ETS(A,N,N) in all three panels
```

```stata
* Example 2: estimates and postestimation
* the estimates saved to a file
capture erase xtetsu_test.ster
xtetsu calories, export(xtetsu_test)
estimates describe using xtetsu_test, number(1)

* fitted values of every panel, then the estimates of panel 1
xtetsu calories, postestimation(predict double fit)
summarize fit
estimates restore ets_1
estimates replay ets_1
```

```stata
* Example 3: forecasts and backcasts
xtetsu calories, forecast(5) flevel(80) heterogeneity
matrix list r(forecasts)
* panel 1, 1 January 2003: 3726.41 [3710.05, 3742.77]
matrix list r(heterogeneity)
xtetsu calories, reverse forecast(2)
* panel 1, the day before the sample: 3700.54 [3675.69, 3725.38]
```

```stata
* Example 4: gaps and failing panels
drop if person == 1 & inrange(_n, 10, 11)

* a warning by default, an error with gaps(stop)
xtetsu calories
capture noisily xtetsu calories, gaps(stop)

* filled gaps
xtetsu calories, gaps(fill)

* a panel with 3 observations has a model without criteria, as in R
sysuse xtline1, clear
drop if person == 2 & day > day[1] + 2
xtetsu calories

* a panel without observations fails (r(2000))
replace calories = . if person == 2
capture noisily xtetsu calories
xtetsu calories, onerror(warn)
xtetsu calories, onerror(skip)
```

```stata
* Example 5: ets() of R in every panel
* sample (Grunfeld investment data, 10 companies, 1935-1954)
webuse grunfeld, clear

* in R: panelauto_heterogeneity(panelauto(d, "invest",
*            c("company", "year"), estimate = forecast::ets))
xtetsu invest, heterogeneity
* R and xtetsu: multiplicative errors in 6 panels (share 0.6), an
* additive trend in panels 6 to 8 (no trend: share 0.7)
```

```stata
* Example 6: forecasts and backcasts as in R
* in R: r <- panelauto(d[d$company <= 3, ], "invest",
*            c("company", "year"), estimate = forecast::ets)
*       as.data.frame(r); panelauto_forecast(r, h = 2)
xtetsu invest if company <= 3, forecast(2) heterogeneity
* R and xtetsu: ETS(M,N,N), ETS(A,N,N) and ETS(A,N,N); AICc 254.632,
* 254.170 and 202.200; panel 1 in 1955: 1486.68 [836.90, 2136.46]

* backcasts: reverse = TRUE in R
xtetsu invest if company <= 3, reverse forecast(2)
* R and xtetsu: panel 1, the year before the sample:
* 322.42 [187.10, 457.74]

* options of etsauto (ets() in R): the BIC, no seasonal component
xtetsu mvalue, ic(bic) model(ZZN)

* results and the replay
return list
matrix list r(models)
xtetsu
```

## Stored results

`xtetsu` stores the following in `r()`:

**Macros**

| Result | Description |
|:---|:---|
| `r(ic)` | criterion of the model selection |

**Matrices**

| Result | Description |
|:---|:---|
| `r(models)` | best model of each panel: one row per panel (row names: the panel values) with **error**, **trend**, **damped**, **season**, the period **m**, **alpha beta gamma phi**, the selection criterion, **llf aic aicc bic sigma2**, **N**, the number of coefficients **k** (smoothing parameters and initial states, R's **ncoef**) and the return code **rc** |
| `r(heterogeneity)` | for the components **error_type**, **trend**, **damped** and **season**: **series**, **distinct**, **mode**, **modal_share**, **mean** and **sd** (with `heterogeneity`) |
| `r(forecasts)` | one row per panel and step: **panel step time mean lower upper** (with `forecast()`) |

The estimates of each panel are stored as **ets\_**<i>#</i> (*#* being the position of the panel) or appended to the file of `export()`.

## Warnings and troubleshooting

`xtetsu` stops with an error message in the following cases:

- *etsauto not found* (r(499)): install [`etsauto`](https://github.com/econcz/stata-etsauto) 1.1.0 or later;
- *command requires panel data* (r(459)): `xtset` the data with a panel variable;
- *gaps() must be fill, warn or stop* (r(198)): correct the option;
- *onerror() must be stop, warn or skip* and *forecast() must be a positive integer* (r(198)): correct the option;
- *operation will exceed system limit* (r(1000)): more than 300 panels; add `export()`;
- *panel* *#: # gap(s) in* *timevar* (r(459)): with <code>gaps(<i>stop</i>)</code>; use <code>gaps(<i>warn</i>)</code> or <code>gaps(<i>fill</i>)</code>;
- *panel* *#: etsauto failed* (the error of [`etsauto`](https://github.com/econcz/stata-etsauto)): with <code>onerror(<i>stop</i>)</code>; see the message of [`etsauto`](https://github.com/econcz/stata-etsauto) (e.g. too few observations), or use <code>onerror(<i>warn</i>)</code> or <code>onerror(<i>skip</i>)</code>.

With <code>onerror(<i>warn</i>)</code>, `xtetsu` displays *warning: panel #: etsauto failed with r(#)*, and the column **rc** of `r(models)` holds the return code; the number of failures is displayed below the table. With <code>gaps(<i>warn</i>)</code>, it displays *warning: panel #: # gap(s) in timevar; the series is treated as equally spaced*.

## Limitations

- **Gaps.** With <code>gaps(<i>fill</i>)</code>, the missing values are filtered over, as in R. <code>gaps(<i>warn</i>)</code> treats the series as equally spaced; the time of its forecasts follows the last observation, as in Python and Julia (**rpanelauto** 1.1.0 counts from the first observation, so that the time can fall into the sample).
- **Missing values.** Missing values at the start and the end of a panel are left out, unless the option `missing` of [`etsauto`](https://github.com/econcz/stata-etsauto) is specified: R keeps them.
- **Short panels.** A very short panel gets the model of `HoltWinters()`, as in R, without a likelihood: its criteria are missing in `r(models)`.
- **Number of panels.** Stata keeps at most 300 stored estimates; with more panels, `export()` is required.
- **Simulated intervals.** Where R simulates the prediction intervals (multiplicative trends, some models of `norestrict`), [`etsauto`](https://github.com/econcz/stata-etsauto) gives none (see [*etsauto*](https://github.com/econcz/stata-etsauto)).
- **Precision.** Data read from text files in single precision (`float`) differ slightly from R's doubles.

## What's new in version 1.0.4

Version 1.0.4 refers to **forecast** 9.1.0 and [`etsauto`](https://github.com/econcz/stata-etsauto) 1.1.0, which corrects some forecasts and intervals.

With <code>gaps(<i>warn</i>)</code>, the time of the forecasts in `r(forecasts)` now follows the last observation, as in Python and Julia; it was missing. <code>gaps(<i>fill</i>)</code> is available, and constant, incomplete and very short panels get the models of R (see [`etsauto`](https://github.com/econcz/stata-etsauto)).

## What's new in version 1.0.2

Version 1.0.2 changes the documentation only: the citation below points to the entry of `xtetsu` in RePEc, and the R package **rpanelauto** is referred to by its current version, 1.1.0. The results are those of version 1.0.0.

## What's new in version 1.0.0

Version 1.0.0 is the first release. `xtetsu` runs [`etsauto`](https://github.com/econcz/stata-etsauto) in every panel and corresponds to `panelauto()` of the R package **rpanelauto** 1.1.0 with `estimate = forecast::ets` (and to the Python package **pypanelauto** and the Julia package **PanelAuto.jl**):

- the same models, criteria, forecasts and prediction intervals in every panel;
- `r(models)`, `r(heterogeneity)` (with the rows of R, e.g. **error_type**) and `r(forecasts)`;
- the options `onerror()`, `gaps()` and `reverse`;
- the `if` and `in` sample subsets every panel before the estimation, and the estimates of every panel are kept (**ets\_**<i>#</i> or `export()`).

## Author

**Ilya Bolotov**<br>Prague University of Economics and Business<br>Prague, Czech Republic<br>[ilya.bolotov@vse.cz](mailto:ilya.bolotov@vse.cz)

`xtetsu` was prepared with the assistance of Claude (Anthropic), an AI assistant.

Thanks for citing this software and my works on the topic:

> Bolotov, I. (2026). XTETSU: Stata module to find the best exponential smoothing state space models in heterogeneous panels with the help of etsauto. Available from <https://ideas.repec.org/c/boc/bocode/s460086.html>.

## References

Hyndman, R. J., A. B. Koehler, J. K. Ord, and R. D. Snyder. 2008. *Forecasting with Exponential Smoothing: The State Space Approach*. Berlin: Springer.

Hyndman, R. J., A. B. Koehler, R. D. Snyder, and S. Grose. 2002. A state space framework for automatic forecasting using exponential smoothing methods. *International Journal of Forecasting* 18: 439–454.

Hyndman, R. J., and Y. Khandakar. 2008. Automatic time series forecasting: The forecast package for R. *Journal of Statistical Software* 27(3): 1–22.

## License

GNU General Public License, version 3 (GPL-3.0-only). See [LICENSE](LICENSE).
