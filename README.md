**English** | [简体中文](README_zh.md)

# ddv2sfca: Data-driven, area-specific V2SFCA

This repository provides a Python notebook for measuring **spatial accessibility** with the area-specific V2SFCA, with a step-by-step explanation of every calculation.

The method is a data-driven extension of the Variable-catchment Two-Step Floating Catchment Area method (V2SFCA): instead of being assumed, the distance decay functions and catchment sizes are calibrated from observed travel flows, and they are set separately for each area type (area-specific).

It applies to any setting with **demand** located in spatial units and **supply** located at facilities, for example services, amenities, jobs or retail.

The method was introduced in:

> Li, H., Wang, F., Zhang, R., Qin, A., Javan, E., Reddy, R., Harper, L., Hung, P., & Kang, Y. (2026).
> Measuring maternal healthcare accessibility in Florida by a data-driven extension of V2SFCA.
> *Health & Place*, 98, 103608. https://doi.org/10.1016/j.healthplace.2026.103608

## Why area-specific

Conventional floating catchment methods assume one distance decay function and one catchment size for everybody. In reality, people in different kinds of places travel very differently: residents of less urbanised areas may have a higher tolerance for long trips than residents of metropolitan areas.

In the area-specific V2SFCA, each **area type** has its own decay function and its own catchment threshold. Every demand unit–facility pair is weighted with the function and threshold of the area type of the *demand unit*, and the same weight is used in both steps of the calculation. This preserves the **supply–demand balance**: the demand-weighted mean accessibility equals total supply divided by total demand.

## What is in this repository

```
ddv2sfca/
├── area_specific_v2sfca.ipynb   # the analysis, step by step
├── parameters.csv               # decay function and thresholds of each area type
├── data/
│   ├── demand.csv               # demand units
│   ├── supply.csv               # facilities
│   └── od.csv                   # travel cost between every unit and every facility
├── outputs/
│   └── accessibility.csv        # result written by the notebook
├── requirements.txt
├── CITATION.cff
└── LICENSE
```

## Quick start

```bash
git clone https://github.com/Hanqi1010/ddv2sfca.git
cd ddv2sfca
pip install -r requirements.txt   # numpy, pandas, matplotlib
jupyter lab                       # or open the notebook in VS Code
```

Open `area_specific_v2sfca.ipynb` and run it from top to bottom. It

1. loads the data and the parameters,
2. gives every unit–facility pair a weight,
3. computes the supply-to-demand ratio of each facility (step 1),
4. computes the accessibility of each demand unit (step 2),
5. checks the supply–demand balance, and
6. summarises and saves the results.

## The parameter file

`parameters.csv` has one row per area type. It can be edited in any text editor or spreadsheet program.

| Column | Meaning |
|---|---|
| `area_type` | name of the area type, as written in `demand.csv` |
| `function` | name of the distance decay function |
| `beta` | friction coefficient of that function |
| `d_min` | minimum travel cost: the weight is 1 up to this value |
| `d0` | catchment threshold: the weight is 0 beyond this value |

```
area_type,function,beta,d_min,d0
Metropolitan,lognormal,0.1965,1.92,95.18
Micropolitan,normal,0.0008,6.20,173.83
Small Town,normal,0.0017,11.52,164.25
Rural,lognormal,0.1962,19.85,141.61
```

The values provided are the empirical estimates reported in Li et al. (2026), where they were calibrated from observed travel flows; travel cost is in minutes. Replace them with values suited to your own study.

### Distance decay functions

Different area types may use different functions. With the adjusted travel cost `x = travel_cost - d_min`:

| Name | Formula |
|---|---|
| `power` | `f(x) = (x + 1)^(-beta)` |
| `exponential` | `f(x) = exp(-beta * x)` |
| `sqrt_exponential` | `f(x) = exp(-beta * sqrt(x))` |
| `normal` | `f(x) = exp(-beta * x^2)` |
| `lognormal` | `f(x) = exp(-beta * ln(x + 1)^2)` |

The weight of a pair is 1 when `travel_cost <= d_min`, follows `f` between `d_min` and `d0`, and is 0 when `travel_cost > d0`.

**Using your own function.** Any other form can be added in section 2 of the notebook with one line, and then used by name in `parameters.csv`:

```python
DECAY_FUNCTIONS["my_logistic"] = lambda x, beta: 1.0 / (1.0 + beta * x ** 1.5)
```

The function receives the adjusted travel cost `x` (a NumPy array, `x >= 0`) and the coefficient `beta`, and must return weights between 0 and 1, with 1 at `x = 0`.

## Input data

| File | One row per | Columns |
|---|---|---|
| `demand.csv` | demand unit | `unit_id`, `demand`, `area_type` |
| `supply.csv` | facility | `facility_id`, `capacity` |
| `od.csv` | unit–facility pair | `unit_id`, `facility_id`, `travel_cost`, `flow` |

* `od.csv` must list **every** unit–facility pair with its `travel_cost` (any unit; minutes in the example). The notebook does not compute travel costs: bring them from your routing tool of choice.
* `area_type` is the group that is allowed to have its own travel behaviour. The example uses four types: Metropolitan, Micropolitan, Small Town and Rural.
* `flow` is the simulated number of trips for each pair. It is **not used** by the notebook; it illustrates the kind of observed flow data from which decay parameters can be calibrated, as described in the paper.

### About the example data

The data in `data/` are **synthetic**. They were simulated to resemble the structure of a real supply–demand system: 300 demand units (180 / 60 / 30 / 30 across the four area types), 20 facilities, and the travel cost between every pair. Demand units and facilities are abstract codes without coordinates. The data exist so that the notebook runs out of the box; the numbers carry no real-world meaning.

## Using your own data

1. Replace the three files in `data/` with your own tables, keeping the column names (`flow` is optional).
2. Edit `parameters.csv`: one row per area type found in your `demand.csv`.
3. If you need a decay function that is not built in, add it in section 2 of the notebook.
4. Run the notebook from top to bottom.

## Requirements

Python 3.9 or later with `numpy`, `pandas` and `matplotlib`, plus Jupyter (JupyterLab, Jupyter Notebook or VS Code) to open the notebook.

## Citation

If you use this workflow, please cite the paper above. Citation metadata are provided in `CITATION.cff`.

## License

Released under the MIT License. See `LICENSE`.
