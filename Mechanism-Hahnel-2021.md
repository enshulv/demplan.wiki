# Mechanism: Hahnel (2021) participatory annual planning

This page states, for readers who want the model behind `HahnelBook2021`, the coordination
procedure behind the results in chapter 9 of Hahnel (2021). It follows the program that produced
the book's tables, `csvgen.clj` in `msszczep/pequod-cljs` at commit `71e44d3`, and the notation of
the library's implementation, `demplan.prefabs.hahnel` (class `HahnelBook2021`). How to run it is
in [Reference: Hahnel prefab](Reference-Hahnel).

| Section | What it gives |
|---|---|
| [Participants and commodities](#participants-and-commodities), [Notation](#notation) | who takes part, and every symbol with its field in demplan and in dep1ex |
| [One round](#one-round) | the order of steps in a round |
| [Worker councils](#worker-councils) | production, objective, the closed-form solution and when it is unique |
| [Consumer councils](#consumer-councils) | utility, demand, and how public goods are priced |
| [Facilitation board](#facilitation-board) | supply and demand, the stopping rule and the price-adjustment rule |
| [Starting prices](#starting-prices) | cold and warm start |
| [Parameters in dep1ex01](#parameters-in-dep1ex01) | the ranges of every parameter, with the script that computes them |
| [Properties that follow from the functional forms](#properties-that-follow-from-the-functional-forms) | what the Cobb-Douglas forms fix, and what the model assumes |
| [Sources](#sources) | the book, the paper, the program and demplan's files |

## Participants and commodities

- **Commodities** fall into five classes: private goods, public goods, intermediate goods, natural
  resources and kinds of labour. In the dep1ex files there are 100 of each.
- **Worker councils** $`i`$ each produce one commodity $`o(i)`$ from a set of inputs.
- **Consumer councils** $`h`$ each state a demand for private and public goods out of a fixed budget.
- **The facilitation board** announces indicative prices, adds up the proposals and adjusts the
  prices.

## Notation

| Symbol | Meaning | Field in demplan | Field in dep1ex |
|---|---|---|---|
| $`p_j`$ | indicative price of commodity $`j`$ | `valuation["indicative_price"]` of the plan | |
| $`\lambda_i = p_{o(i)}`$ | price of council $`i`$'s own output | | |
| $`Q_i`$ | output of worker council $`i`$ | `plan.output` | |
| $`x_{ij}`$ | use of input $`j`$ by council $`i`$ | `plan.input_use` | |
| $`e_i`$ | effort of council $`i`$ | `plan.extra["effort"]` | |
| $`a_i`$ | total factor productivity | `economy.technology_scale` | `a` |
| $`b_{ij}`$ | exponent of input $`j`$ | `economy.input_coefficient` | `input-exponents`, `nature-exponents`, `labor-exponents` |
| $`B_i = \sum_j b_{ij}`$ | sum of the input exponents | | |
| $`c_i`$ | exponent of effort in production | `unit_extra["effort_c"]` | `c` |
| $`s_i`$ | weight of the disutility of effort | `unit_extra["effort_s"]` | `s` |
| $`k_i`$ | exponent of the disutility of effort | `unit_extra["effort_k"]` | `du` |
| $`y_{hj}`$ | demand of consumer council $`h`$ for commodity $`j`$ | | |
| $`\alpha_{hj}`$ | utility exponent of council $`h`$ for $`j`$ | `consumer_extra["utility_exponent"]` | `utility-exponents`, `public-good-exponents` |
| $`A_h = \sum_j \alpha_{hj}`$ | sum of council $`h`$'s utility exponents | | |
| $`I_h`$ | budget (entitlement) of council $`h`$ | `consumer_extra["entitlement"]` | `income` |
| $`N`$ | number of consumer councils | `economy.n_consumers` | |
| $`R_j`$ | endowment of commodity $`j`$ | `economy.endowment` | none; set by the loader |

The subscripts $`i`$ and $`h`$ are dropped below where only one council is concerned.

## One round

1. The board announces prices $`p`$.
2. Every worker council chooses its output, effort and inputs at $`p`$.
3. Every consumer council states its demand at $`p`$.
4. The board adds up supply and demand and computes each commodity's relative imbalance. If every
   imbalance is below the threshold, the procedure stops and the proposals of this round are the
   plan. Otherwise the board adjusts the prices and the next round starts at step 2.

Steps 2 and 3 use the same prices and neither depends on the other, so their order does not
matter.

## Worker councils

Each worker council maximises the value of its output minus the cost of its inputs and the
disutility of its effort, and has a closed-form solution.

### Production

```math
Q = a\, e^{c} \prod_{j} x_j^{\,b_j}, \qquad B = \sum_j b_j
```

The product runs over the council's inputs: intermediate goods, natural resources and kinds of
labour. A council in dep1ex01 has three to eight inputs.

Effort $`e`$ is a separate factor with its own exponent $`c`$, and the council chooses it every
round. Its cost is the disutility below. It uses no commodity and does not enter the balance of
supply and demand.

### Objective

```math
\max_{x,\,e}\;\; W = \lambda\, Q \;-\; \sum_j p_j\, x_j \;-\; s\, e^{k}
```

The first term is the value of the output at its indicative price, the second the cost of the
inputs at theirs, the third the disutility of effort. In dep1ex01, $`s = 1`$ for every worker
council.

<details>
<summary>The same model in Szczepanczyk (2023), and how its letters differ</summary>

Szczepanczyk (2023, p. 4) writes the same model as $`z = q\,x^{a} r^{b} l^{c} e^{d}`$ and
$`WB(x, r, l, e) = [\,p_z\, q\, x^{a} r^{b} l^{c} e^{d} - [\,p_x x + p_r r + p_l l\,]\,] - e^{f}`$,
with $`x`$, $`r`$, $`l`$ the vectors of intermediate goods, natural resources and labour.

The letters do not correspond. The paper's $`c`$ is the labour exponent and $`d`$ the effort
exponent, while here $`c`$ is the effort exponent.

</details>

### First-order conditions

```math
\frac{\partial W}{\partial x_j} = 0 \;\Longrightarrow\; p_j\, x_j = b_j\, \lambda\, Q
\qquad\qquad
\frac{\partial W}{\partial e} = 0 \;\Longrightarrow\; \lambda\, c\, Q = s\, k\, e^{k}
```

Spending on each input is a fixed share $`b_j`$ of the value of the output, and the value of the
marginal product of effort equals its marginal disutility.

### Closed form

The first-order conditions and the production function give

```math
\ln Q = \frac{k \ln a + k \sum_j b_j \ln b_j - k \sum_j b_j \ln p_j + (c + kB)\ln\lambda + c\ln c - c\ln k - c\ln s}{k(1 - B) - c}
```

and then

```math
x_j = \frac{b_j\, \lambda\, Q}{p_j}, \qquad e = \left( \frac{\lambda\, c\, Q}{s\, k} \right)^{1/k}.
```

<details>
<summary>Derivation: three linear equations in the logarithms</summary>

Taking logarithms of the two conditions and of the production function gives three linear
equations in $`\ln Q`$, $`\ln e`$ and $`\ln x_j`$:

```math
\begin{aligned}
\ln x_j &= \ln b_j + \ln\lambda + \ln Q - \ln p_j
\\ k \ln e &= \ln\lambda + \ln c + \ln Q - \ln s - \ln k
\\ \ln Q &= \ln a + c \ln e + \textstyle\sum_j b_j \ln x_j
\end{aligned}
```

Eliminating $`x_j`$ and $`e`$ gives the expression for $`\ln Q`$ above.

</details>

<details>
<summary>How demplan computes it, and what the tests check</summary>

`CouncilModel._propose` in `councils.py` computes $`\ln Q`$ with numerator and denominator
multiplied by $`-1`$; its denominator is $`c - k + kB`$. It obtains $`e`$ by solving the
production function for it once $`Q`$ and $`x`$ are known. Both give the same values.

The tests in `tests/test_hahnel_councils.py` check the output against the closed form of the
upstream implementations, the same expression as `csvgen.clj` line 500, and the effort against
the production function.

</details>

### Response to prices

```math
\frac{\partial \ln Q}{\partial \ln \lambda} = \frac{c + kB}{k(1-B) - c},
\qquad
\frac{\partial \ln Q}{\partial \ln p_j} = \frac{-\,k\, b_j}{k(1-B) - c}
```

With the denominator positive, output rises with the price of the council's own product and falls
with the price of each input.

<details>
<summary>Councils that use their own product as an input</summary>

Some councils use their own product as an input: 255 input entries in dep1ex01. For them
$`\lambda`$ and that input's price are the same price, and the total elasticity of output with
respect to it is $`\big(c + k(B - b_{\text{own}})\big) / \big(k(1-B) - c\big)`$, which is still
positive.

</details>

### Conditions for a unique maximum

The first-order conditions give a finite, unique maximum exactly when $`B \lt 1`$ and
$`c \lt k(1 - B)`$, that is, when the denominator $`k(1-B) - c`$ is positive. Every council in
dep1ex01 satisfies the sufficient conditions below (see [Parameters in dep1ex01](#parameters-in-dep1ex01)).

A sufficient pair of conditions is $`c + B \lt 1`$ and $`k \gt 1`$:

- $`c + B \lt 1`$: decreasing returns to scale in inputs and effort together;
- $`k \gt 1`$: convex disutility.

<details>
<summary>Why the sufficient conditions give a positive denominator, and the case B ≥ 1</summary>

Under the sufficient conditions $`W`$ is strictly concave and

```math
k(1-B) - c \;\gt \; k(1-B) - (1-B) \;=\; (k-1)(1-B) \;\gt \; 0 .
```

If $`B \ge 1`$, scaling all inputs up by the same factor raises the value of output at least in
proportion to their cost, so $`W`$ has no finite maximum whenever some scale is profitable.

</details>

## Consumer councils

Each consumer council maximises a Cobb-Douglas utility out of a fixed budget, and so spends a fixed
share of the budget on each good.

### Utility and budget

```math
\max_{y}\;\; U = \prod_j y_j^{\,\alpha_j} \qquad \text{subject to} \qquad \sum_j p_j\, y_j = I
```

The product runs over the goods the council has a weight for: in dep1ex01, all 100 private goods
and all 100 public goods.

<details>
<summary>How Szczepanczyk (2023) prints the budget</summary>

Szczepanczyk (2023, p. 6) prints the budget with the exponents inside,
$`I_{cc} = (p_{y_1} y_1^{a}) + (p_{y_2} y_2^{b})`$. The program and this library use the budget
above, $`\sum_j p_j y_j = I`$.

</details>

### Demand

```math
p_j\, y_j = \frac{\alpha_j}{A}\, I, \qquad y_j = \frac{\alpha_j}{A} \cdot \frac{I}{p_j}.
```

Each council spends the fixed share $`\alpha_j / A`$ of its budget on commodity $`j`$. In the code
this is `_demand`: `entitlement * exponent / (total_exponent * price)`.

It follows that

```math
\frac{\partial \ln y_j}{\partial \ln p_j} = -1, \qquad
\frac{\partial \ln y_j}{\partial \ln p_i} = 0 \;\; (i \ne j), \qquad
\frac{\partial \ln y_j}{\partial \ln I} = 1 .
```

<details>
<summary>Derivation: the Lagrangian of the log utility</summary>

Maximising $`\ln U`$, with multiplier $`\mu`$ on the budget:

```math
\mathcal{L} = \sum_j \alpha_j \ln y_j - \mu \Big( \sum_j p_j\, y_j - I \Big),
\qquad
\frac{\alpha_j}{y_j} = \mu\, p_j \;\Longrightarrow\; p_j\, y_j = \frac{\alpha_j}{\mu}.
```

Summing over $`j`$ gives $`I = A/\mu`$, which gives the demand above.

</details>

### Public goods

A consumer council facing a public good pays its price divided by the number of consumer councils,
$`p_j / N`$ (Szczepanczyk 2023, p. 10). The board counts the resulting demand once, as the average
over the councils:

```math
y^{\text{pub}}_{hj} = \frac{\alpha_{hj}}{A_h} \cdot \frac{I_h}{p_j / N},
\qquad
D_j = \frac{1}{N} \sum_h y^{\text{pub}}_{hj} = \sum_h \frac{\alpha_{hj}}{A_h} \cdot \frac{I_h}{p_j}.
```

The two factors of $`N`$ cancel, so the total equals the demand the councils would state at the
full price $`p_j`$. The plan records it as `shared_use`.

## Facilitation board

The board adds up supply and demand, stops when every commodity is close enough to balance, and
otherwise moves each price by a step that depends on the commodity's imbalance.

### Supply and demand

```math
S_j = \sum_{i:\, o(i) = j} Q_i + R_j,
\qquad
D_j = \sum_i x_{ij} + \sum_h y_{hj}
```

The public-good demand is counted as above.

The dep1ex files carry no endowment. The program sets 1000 for every natural resource and every
kind of labour, and so does the loader by default; every other commodity has $`R_j = 0`$.

<details>
<summary>Where the endowment of 1000 is set</summary>

- The program: `csvgen.clj` lines 212–213.
- Szczepanczyk 2023, p. 9: "assigned in one instantiation at a value of 1000".
- The loader: `load_dep1ex(path, endowment=1000.0)`.

</details>

### Relative imbalance and stopping rule

```math
v_j = \left\lvert \frac{2\,(S_j - D_j)}{S_j + D_j} \right\rvert,
\qquad
\text{stop when } \max_j v_j \lt \theta
```

The book reports results for $`\theta = 5\%`$ and $`\theta = 3\%`$.

The imbalance is measured on the proposals made at the current prices, before those prices are
adjusted. The prices of the round that stops are therefore the prices the plan was made at.

### Price adjustment

For each commodity, in round $`t`$:

```math
\begin{aligned}
\beta_t &= 1.05 - 0.5^{\,v_t}
\\ m_t &= \min(v_t,\; 0.25), \qquad m_{-1} = 0.25
\\ w_t &= \max\!\big(0.001,\; \beta_t\, m_{t-1}\big)
\\ p_{t+1} &=
\begin{cases}
p_t\,(1 - w_t) & S \gt D
\\ p_t\,(1 + w_t) & S \lt D
\\ p_t & S = D
\end{cases}
\end{aligned}
```

The step multiplies $`\beta_t`$ by the previous round's imbalance capped at 0.25, and it is never
smaller than 0.001. This is the rule of `csvgen.clj` at `71e44d3` (line 647). The library's
implementation is `Book2021Rule` in `book_2021.py`, whose state carries $`m`$ from round to round.

The formulas printed in the sources differ from this rule and from each other. The tables in
chapter 9 come from the program, so the library implements the program's rule. The evidence is on
[Limitations of existing implementations](Limitations-of-Existing-Implementations#1-no-published-text-states-the-price-update-rule-the-published-runs-used).

<details>
<summary>What each printed formula says</summary>

- Hahnel (2021, p. 181) gives $`w = v\,(1.05 - 0.5^{v})`$, with $`v`$ capped at 0.25 where it
  multiplies but not in the exponent, using the current round's $`v`$ and no floor.
- Szczepanczyk (2023, p. 7) prints the same expression, "except when v > 0.25 then v = 0.25",
  without saying that the exponent keeps the uncapped $`v`$; read literally, both are capped.
- Szczepanczyk (2023, p. 10) gives pseudocode with the lag and the floor, multiplying the price
  adjustment "to the corresponding price adjustment of the previous round" and returning "this
  result or 0.001 whichever is larger". It has no 0.25 cap and does not say which quantity of the
  previous round is meant.

</details>

## Starting prices

- **Cold start.** Every commodity starts at the same price: 700 in the book (Hahnel 2021, p. 179)
  and in the library's default (`initial_price=700.0`). The rule state starts at $`m_{-1} = 0.25`$.
- **Warm start.** In the book's two-year experiments, year two perturbs every worker council's
  exponents and every consumer council's utility exponents and starts from year one's final prices
  (Hahnel 2021, pp. 182–183). In the library, `WarmStart` starts year two from the prices the
  rule returned in year one's last round (`valuation["next_indicative_price"]`), as the program's
  `augmented-reset` does, and carries the rule state $`m`$ with them.

## Parameters in dep1ex01

Every worker council in dep1ex01 has $`c + B \lt 1`$ and $`k \gt 1`$. The economy has 30,000
worker councils, 30,000 consumer councils and 500 commodities.

| Parameter | Minimum | Median | Maximum |
|---|---|---|---|
| $`c`$ | 0.0500 | 0.0750 | 0.1000 |
| $`k`$ | 3.0000 | 3.5017 | 4.0000 |
| $`s`$ | 1 | 1 | 1 |
| $`B`$ | 0.7534 | 0.7999 | 0.8462 |
| $`c + B`$ | 0.8136 | 0.8750 | 0.9400 |
| $`k(1-B) - c`$ | 0.3978 | 0.6235 | 0.9060 |
| inputs per worker council | 3 | 5 | 8 |
| $`\alpha_{hj}`$ | 0.0050 | 0.0075 | 0.0100 |
| $`A_h`$ | 1.4160 | 1.4998 | 1.5912 |
| $`I_h`$ | 5000 | 5000 | 5000 |

<details>
<summary>The script that computes the table, and its output</summary>

Run it in the folder that holds `dep1ex01.clj.gz`:

```python
import numpy as np
from demplan import load_dep1ex

economy = load_dep1ex("dep1ex01.clj.gz")
c = np.asarray(economy.unit_extra["effort_c"])
k = np.asarray(economy.unit_extra["effort_k"])
s = np.asarray(economy.unit_extra["effort_s"])
offsets = np.asarray(economy.input_offsets)
B = np.add.reduceat(np.asarray(economy.input_coefficient), offsets[:-1])
alpha = np.asarray(economy.consumer_extra["utility_exponent"])
income = np.asarray(economy.consumer_extra["entitlement"])

for name, x in [("c", c), ("k", k), ("s", s), ("B", B), ("c + B", c + B),
                ("k(1 - B) - c", k * (1 - B) - c), ("inputs per unit", np.diff(offsets)),
                ("alpha", alpha), ("A", alpha.sum(axis=1)), ("I", income)]:
    print(f"{name:16} {x.min():8.4f} {np.median(x):8.4f} {x.max():8.4f}")
```

```text
c                  0.0500   0.0750   0.1000
k                  3.0000   3.5017   4.0000
s                  1.0000   1.0000   1.0000
B                  0.7534   0.7999   0.8462
c + B              0.8136   0.8750   0.9400
k(1 - B) - c       0.3978   0.6235   0.9060
inputs per unit    3.0000   5.0000   8.0000
alpha              0.0050   0.0075   0.0100
A                  1.4160   1.4998   1.5912
I                5000.0000 5000.0000 5000.0000
```

</details>

## Properties that follow from the functional forms

With positive exponents, budgets and prices, the Cobb-Douglas forms fix the following for every
council:

- **Consumer councils.** The share of the budget spent on each good is constant; the own-price
  elasticity of demand is $`-1`$ and every cross-price elasticity is $`0`$; demand is proportional to
  the budget; demand is positive for every good with a positive weight.
- **Worker councils.** The elasticity of substitution between any two inputs is 1; output is zero
  if any input is zero; returns to scale are $`B`$ in the commodity inputs and $`c + B`$ in inputs and
  effort together, at every scale.

The model also assumes two properties that the functional forms do not fix:

- each worker council produces exactly one commodity, and the library refuses a unit with several
  outputs for this procedure;
- its technology is fixed within a period.

## Sources

- Hahnel, R. (2021). *Democratic Economic Planning.* Routledge. Chapter 9, pp. 178–185: the
  experiments, the starting price (p. 179), the printed price rule (p. 181), the two-year
  perturbation (pp. 182–183).
- Szczepanczyk, M. (2023). Pseudocode and algorithms for computer simulations of democratically
  planned economies. *Journal of Information Economics* 1(3), 43–54.
  <https://doi.org/10.58567/jie01030004>. Page numbers refer to the author's version,
  <http://www.szcz.org/img/jie-paper-2023.pdf>: production function and objective p. 4, consumer
  utility and budget p. 6, price formula p. 7, endowment p. 9, pseudocode of the price adjustment and
  public-good price p. 10.
- `msszczep/pequod-cljs`, `src/clj/pequod_cljs/csvgen.clj` at `71e44d3`: the price rule as run
  (line 647), the endowment (lines 212–213), the output closed form (line 500).
- demplan: `python/demplan/prefabs/hahnel/councils.py` and `book_2021.py`.
