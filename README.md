# ecmi-2022-optimization-parametric-policies

Project of ECMI Modelling Week 2022 in Verona: Time-space optimization of risk concentration for rainfall parametric insurance policies

Worked together by: Gianluca Cappellari, Boróka Jankus, King Hang Mok, Dora Mokri, Ahsen Naeem

Supervised by: Giovanni Poccobelli (REVO-SPAC)

---

*The text above is the original README from July 2022 (only the spelling of one name was corrected).
The project work was done during ECMI Modelling Week at the University of Verona in July 2022.
In December 2026 I added the notebooks, data and figures below and wrote the rest of this README.
The notebooks and data are copied unchanged from 2022, with their saved outputs. The code was not
cleaned up or re-run. Only one notebook was renamed (see the file table).*

## Problem

An insurer sells rainfall parametric policies in Lombardy. Each policy has a location, a start date,
a duration, a premium and a payout. The insurer wants as much premium as possible. But in any area of
radius r, the total payout of the policies that are active at the same time must stay below a given
exposure b. Which policies should be accepted?

We assumed:

- the weather inside a circle of radius r is perfectly correlated, and there is no correlation outside it,
- the payout is proportional to the premium,
- an accepted policy is covered for its whole duration.

## Formulation

Let N be the number of policies. Policy i has location $s_i$, start date $t_i$, duration $d_i$, premium
$p_i$ and payout $\alpha_i$. The variable $x_i \in \{0,1\}$ says whether we accept it.

We first wrote the problem with one variable per day and policy. An accepted policy has to stay active,
so one variable per policy is enough. The total payout in a circle only increases when a new policy starts,
so it is enough to check the exposure on start dates. For policy $i$ let

$$A_i = \{\, j : \operatorname{dist}(s_i, s_j) \le r,\ \ t_j \le t_i < t_j + d_j \,\}$$

be the policies close to $i$ that are active when $i$ starts ($i$ itself included). The constraint for $A_i$
is only needed if $i$ is accepted. Multiplying it by $x_i$ would make it nonlinear, so we used the big-M method:

$$\max_{x \in \{0,1\}^N} \sum_i p_i x_i \quad \text{s.t.} \quad \sum_{j \in A_i} \alpha_j x_j \le b + M (1 - x_i), \qquad i = 1, \dots, N.$$

In matrix form this is $(A\,\mathrm{diag}(\alpha) + M I)\,x \le M\mathbf{1} + b\mathbf{1}$, where $A_{ij} = 1$ if
$j \in A_i$ and 0 otherwise. We used r = 6 km and M = 10^9. The exposure was b = 10 000 € with
payout = 10 × premium. In the code this appears as b = 1000 with payout = premium, which is the same
constraint divided by 10.

The group report also proposed two extensions that were not implemented:

- Weight each $\alpha_j$ by a weather correlation $C_{ij}$ that decreases with distance (a step, ladder or
  Gaussian function, see `shapes.png`), estimated from weather-station data.
- Weight each pair by the time overlap $L_{ij} = k\,|P_i \cap P_j| / \min(|P_i|, |P_j|)$, where $P_i$ is the
  set of days on which policy $i$ is active.

## Files

All in `codes/`:

| File | Content |
|---|---|
| `ECMI_KingHang.ipynb` | The big-M model above, built with PuLP and solved with CBC (Google Colab). Contains the saved result. |
| `ecmi_insurance.ipynb` | An earlier notebook: a first random policy generator (payout = 10 × premium, up to 45 days) and the matrix form of the model. No solver run. |
| `correlation_shapes.ipynb` | Julia notebook for the extension figures (`shapes.png`, `step.png`, `ladder.png`, `gaussian.png`). Originally called `Untitled.ipynb`; only the file name was changed. |
| `generated_data.csv` | 1000 synthetic policies: uniform locations inside Lombardy, start dates in September 2022, premium 10–999, duration 1–19 days, `payout` = `premium`. |
| `active_policies.json` | For each policy id i: the policies j with $t_j \le t_i < t_j + d_j$. |
| `active_neighboring_dict.json` | The sets $A_i$ (the above, restricted to 6 km). Cached output of cell 15 of `ECMI_KingHang.ipynb`. |

All policy data is randomly generated. There is no real customer data.

## Saved result

This is the original output saved in `ECMI_KingHang.ipynb` in 2022. It was not produced by re-running the
notebook or by a corrected model. It was run on `generated_data.csv` with r = 6 km and b = 1000:

```
Optimal
max 363469.0      total premium of the accepted policies
752.0             accepted policies out of 1000
```

The group report gives 369 275 with 753 policies for what appears to be the same data. That run was done
with a version of the code that is not here.

## Known limitations

- In `get_policy_dist_dict` the coordinates are passed to geopy as (longitude, latitude) instead of
  (latitude, longitude). So the 6 km neighbourhoods are really narrower in the east–west direction.
- Cell 18 sets `M = 10^40`, which in Python is XOR and gives 34. The saved model printout shows that
  M = 10^9 from cell 3 was used.
- The exposure is only checked at start dates, in circles centred at accepted policies.
- The data is synthetic and the assumptions are strong, so the numbers only illustrate the method.

## Running the notebooks

- The Lombardy boundary file `lombardia.txt` (GeoJSON) is not included. The map plots, and the cells that
  generate random locations inside the region, need this file in the working directory (`codes/`).
  The optimization itself only needs `generated_data.csv`. Note that cell 3 of `ECMI_KingHang.ipynb`, which
  defines `M` and `n_policies`, also generates locations and so needs the file too.
- In `ECMI_KingHang.ipynb` the cells were not run top to bottom. From the saved outputs, the order was
  0–3, 7, 8, 10, 15, 19–22; skip cell 18. Cell 15 is slow. I worked out this order and have not run it again.
- Packages used in 2022: pandas, numpy, matplotlib, shapely, geopy, PuLP 2.6.0 with CBC. Julia 1.6 with
  Plots.jl was used for `correlation_shapes.ipynb`.
