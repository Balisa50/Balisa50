## Abdoulie Balisa

Final-year statistics student at KNUST, from The Gambia, and a Mastercard
Foundation Scholar.

Many of the models used to make decisions in West Africa were built on data
from somewhere else: mortality tables, credit scores, poverty maps. My work asks
whether they still hold here. I test that on data the model has never seen,
usually a whole country held out, report the result even when it goes against
the hypothesis, and turn the methods that do hold up into working tools.

---

### Research

**[gambia-population-projection](https://github.com/Balisa50/gambia-population-projection)**
&middot; an independent population projection for The Gambia to 2074, based on
the 2024 census, with Bayesian and coherent Lee-Carter mortality models. Also
the code for a working paper showing that reconstructed mortality series
understate forecast uncertainty.

**[gambia-poverty-transfer](https://github.com/Balisa50/gambia-poverty-transfer)**
&middot; a pre-registered test of whether prediction intervals for satellite
poverty estimates hold across a national border, using twelve West African
DHS surveys. None of the four hypotheses was supported, and the paper reports
that in full.

**[cough-tb-invariance](https://github.com/Balisa50/cough-tb-invariance)**
&middot; removing the recording site from cough-audio representations, tested on
countries the model never saw. The site signal was removed; disease accuracy
did not improve.

### Applied work

**[nova](https://github.com/Balisa50/nova)** &middot; synthetic financial data,
generated from domain rules or learned from real records with a conditional
tabular GAN written in PyTorch, and checked on four validation metrics.

**[credit-risk-scorecard](https://github.com/Balisa50/credit-risk-scorecard)**
&middot; a Basel II-style credit scorecard for West African microfinance,
validated on a later group of loans. It reports results below production
thresholds and explains why.

**[life-insurance-risk](https://github.com/Balisa50/life-insurance-risk)**
&middot; an actuarial risk model built from first principles on synthetic data:
Gompertz-Makeham mortality, competing decrements, Cox proportional hazards and
Monte Carlo value-at-risk.

**[ayat](https://github.com/Balisa50/ayat)** &middot; an interactive map of the
Qur'an's 6,236 verses, arranged by meaning, searchable in plain language in the
browser.

---

### How I work

Assumptions are stated. Weak results are published with the reason they are
weak. Where a repository has tests, they check properties that must hold rather
than the numbers a particular run produced.

Python, R, SQL, TypeScript. PyMC, PyTorch, scikit-learn, lifelines, FastAPI,
Next.js.

[balisa50.github.io](https://balisa50.github.io) &middot;
[abdouliebalisa904@gmail.com](mailto:abdouliebalisa904@gmail.com)
