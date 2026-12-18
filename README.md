# A/B Testing: Homepage Conversion

An A/B test comparing the conversion rates of two homepage versions, using a two-sample t-test to decide which version to launch.

## Setup
Simulated experiment data (fixed random seed for reproducibility):
- **Version A:** 1,000 visitors, true conversion rate 10%
- **Version B:** 1,000 visitors, true conversion rate 15%

## Approach
1. Generated conversion outcomes (0/1) for each visitor.
2. Calculated the observed conversion rate per version.
3. Ran a **two-sample t-test** (`scipy.stats.ttest_ind`) at a 5% significance level.
4. Turned the result into a business recommendation.

## Results
| Version | Conversion rate |
|---|---|
| A | 10.0% |
| B | 15.2% |

- t-statistic: −3.51
- **p-value: 0.00045**, which is below 0.05, so the difference is statistically significant.
- **Recommendation:** launch Version B as the default homepage.

## Next steps
- Calculate the required sample size up front with a power analysis.
- Use a two-proportion z-test or chi-square test, which are designed for conversion (yes/no) data, and report confidence intervals for the uplift.
- Check guardrail metrics (e.g. bounce rate) before rolling out.

## Tech stack
Python · NumPy · pandas · SciPy
