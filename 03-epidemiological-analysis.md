# Descriptive Epidemiological Analysis
## Gambaga Humanitarian Health Outreach | October 2026

**Author:** Dr. Emmanuel Kwame Akuamoah, MBChB  
**Role:** Organizer, Team Lead and Volunteer Physician  
**Setting:** Gambaga, North East Region, Ghana  
**Related documentation:** [Outreach report](README.md) · [Humanitarian needs assessment](01-humanitarian-needs-assessment.md)

## 1. Background and rationale

The October 2026 humanitarian outreach provided clinical screening, consultations, preventive education and material assistance to residents of the Gambaga Outcast Home and surrounding community. Elevated blood pressure readings and reported stigma-related barriers to medication refills highlighted the importance of accessible chronic disease services.

This retrospective descriptive analysis quantifies the documented screening findings and considers their implications for intervention planning and longitudinal evaluation. It is not a representative prevalence survey or an evaluation of intervention effectiveness.

## 2. Objectives

- Describe the distribution of individuals reached by the outreach.
- Quantify the observed proportion of screened women with elevated blood pressure readings.
- Identify limitations of the available aggregate data.
- Inform clinical follow-up, resource allocation and the proposed DHEA Ghana evaluation.

## 3. Data source and analytical methods

The primary source is Section 4 of the [humanitarian outreach report](README.md), which states that the screening figures were verified by the Medical Superintendent of Gambaga. This analysis uses the reported aggregate counts; individual records and independent verification documents were not available for analysis.

The unit of analysis is the screened individual as reported in the aggregate counts. Participant-group percentages use 141 as the denominator. The elevated blood pressure proportion uses 87 screened women as its denominator. The report does not specify the BP threshold, measurement protocol, sampling frame or individual clinical histories.

Percentages were calculated as 100 × numerator / denominator and rounded to one decimal place. An illustrative 95% Wilson score interval is calculated for the elevated BP proportion under a binomial sampling model. No probability sampling design is documented; the interval is not a design-based population estimate and does not account for selection bias, measurement error or clustering.

## 4. Population distribution

| Participant group | Number | Percentage |
| --- | ---: | ---: |
| Women from the Gambaga Outcast Home | 87 | 61.7% |
| Children from the Gambaga Outcast Home | 40 | 28.4% |
| Members of the surrounding community | 14 | 9.9% |
| **Total** | **141** | **100.0%** |

**Figure 1. Distribution of screened participants**

```text
Women                 █████████████████████████  87 (61.7%)
Children              ███████████                40 (28.4%)
Surrounding community ████                       14 (9.9%)
```

Bars are approximate; counts and percentages are exact to the displayed precision. The distribution describes outreach reach, not the demographic composition of the wider community. Women and children from the home accounted for 127 of 141 screened individuals (90.1%).

## 5. Elevated blood pressure among screened women

| Indicator | Count | Percentage |
| --- | ---: | ---: |
| Reported elevated BP readings | 29 | 33.3% |
| Remaining screened women (not reported as elevated) | 58 | 66.7% |
| **Total women screened** | **87** | **100.0%** |

**Figure 2. Reported elevated BP among screened women**

```text
Elevated BP           ██████████                      29 (33.3%)
Remaining women       ████████████████████            58 (66.7%)
```

The remaining 58 are calculated by subtraction; they cannot be independently classified as normotensive or free of hypertension. Approximately one in three screened women had elevated BP readings. This finding warrants appropriate clinical reassessment and continuity of care. It does not establish a diagnosis of hypertension or indicate how many cases were newly detected.

### Statistical calculation

- Observed proportion: 29 / 87 = 0.333333.
- Illustrative 95% Wilson score interval: 24.3%–43.8%.
- Method: with p = 29/87, n = 87 and z = 1.959964, the lower and upper limits are calculated using the Wilson score formula below.

$$
\frac{p+z^2/(2n)\;\pm\;z\sqrt{p(1-p)/n+z^2/(4n^2)}}{1+z^2/n}
$$

The interval describes model-based uncertainty only under the assumed binomial model. The observed proportion is the primary result; neither it nor the interval should be generalized to all women in Gambaga. If the screened women constitute the entire target resident group, the observed proportion describes that group at screening, and a sampling interval is not needed to describe that finite group.

## 6. Healthcare access and social determinants

The outreach report documents clinical inquiries identifying stigma-related barriers to medication refills at a nearby health facility. The team responded by providing on-site antihypertensive refills from donated supplies and engaging community members in discussions about discrimination.

These observations identify a plausible pathway linking social exclusion, treatment access and chronic disease management. The number of women experiencing refill barriers, the frequency of treatment interruptions and the relationship between these barriers and elevated BP were not quantified. No causal association can be established from the available data.

## 7. Implications for intervention planning

| Finding | Proposed response | Proposed evaluation measure |
| --- | --- | --- |
| 29 women with elevated BP | Clinical reassessment and individualized follow-up | Proportion of eligible women reassessed |
| Reported refill barriers | Clinically supervised refill coordination | Refill continuity among patients prescribed ongoing medication |
| Reported stigma-related barriers | Respectful access pathways and community engagement | Participant-reported access barriers |
| 127 women and children from the home screened | DHEA Ghana access pathway, including caretaker-assisted access for children | Unique eligible beneficiaries using services |

The outreach report describes 90 Android phones procured and distributed, MTN TurboNet connectivity, training organized and doctors engaged from local facilities. DHEA Connect is described as under development. The 127 intended beneficiaries represent planned coverage, not confirmed digital service use or improved health outcomes.

## 8. Limitations

- No individual-level records, age distribution, diagnostic thresholds, repeated BP measurements or clinical histories are available for this analysis.
- The recruitment and sampling procedures are not sufficiently documented to support population-level inference.
- Missing measurements, measurement quality and duplicate screening cannot be independently assessed from aggregate counts.
- No elevated BP counts are supplied for children or surrounding community members; the 29 cases must not be treated as the total elevated BP burden among all 141 participants.
- Risk-factor associations, adjusted estimates and subgroup comparisons cannot be calculated.
- Refill barriers are qualitatively documented but not quantified.
- No baseline-to-follow-up outcome data are available to assess intervention effectiveness.

## 9. Proposed longitudinal evaluation

The first follow-up assessment is planned for January 2027, subject to appropriate permissions and clinical arrangements. Proposed data collection includes coded participant identifiers, age where appropriate, standardized BP measurements, clinical diagnosis and treatment status, refill access, healthcare utilization and participant-reported barriers. Collection should be limited to necessary information with appropriate consent, confidentiality and clinical governance.

Future analyses may describe follow-up completion, changes in paired BP measurements where available, treatment continuity and service utilization. Missing data and loss to follow-up should be reported. Changes over time should not be attributed causally to DHEA without an appropriate evaluation design. No follow-up results are claimed here.

## 10. Reproducibility

The following Python code reproduces the descriptive calculations using only the documented aggregate counts. It uses the standard library and does not create synthetic patient records.

```python
from math import sqrt

counts = {'Women': 87, 'Children': 40, 'Surrounding community': 14}
total = sum(counts.values())
assert total == 141
for group, count in counts.items():
    print(f'{group}: {count} ({100 * count / total:.1f}%)')

x, n = 29, counts['Women']
p = x / n
z = 1.959963984540054
center = (p + z*z/(2*n)) / (1 + z*z/n)
half = z * sqrt(p*(1-p)/n + z*z/(4*n*n)) / (1 + z*z/n)
print(f'Elevated BP: {x}/{n} ({100*p:.1f}%)')
print(f'Illustrative Wilson interval: {100*(center-half):.1f}%–{100*(center+half):.1f}%')
print(f'Intended beneficiaries: {counts["Women"] + counts["Children"]}')
```

## 11. Conclusion

The outreach reached 141 individuals, including 87 women and 40 children from the Gambaga Outcast Home. Elevated BP readings were reported in 29 of the 87 screened women (33.3%). Together with documented medication-access barriers, these findings support prioritizing clinical reassessment, continuity of treatment and accessible healthcare pathways. The analysis provides a descriptive foundation for intervention planning and subsequent evaluation while acknowledging the limits of aggregate outreach data.

**Methodological reference:** Wilson EB. Probable inference, the law of succession, and statistical inference. Journal of the American Statistical Association. 1927;22(158):209–212. doi:10.1080/01621459.1927.10502953.

[Back to Outreach Report](README.md)
