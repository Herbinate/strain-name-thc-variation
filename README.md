---
license: cc-by-4.0
language:
- en
pretty_name: "Same strain name, different THC: 17,791 cannabis flower lab tests in Nevada"
size_categories:
- n<1K
tags:
- medical-cannabis
- thc
- cannabis-strains
- lab-testing
- potency
- product-labelling
configs:
- config_name: strains
  data_files: "strains.csv"
  default: true
---

# Same strain name, different THC: 17,791 cannabis flower lab tests in Nevada

How much total THC varies between batches of cannabis flower sold under the same strain name. Results of 17,791 state-required lab tests of flower in Nevada from 2020 to 2023, summarised for 132 strain names grown by at least three licensed growers each.

Edition 2026-12. Author: Andrew Damian. Published by [Herbinate](https://herbinate.com/). Source page: https://herbinate.com/research/strain-name-thc-variation

## Main results

The strain name explains less than half of the difference in strength between batches. Across 132 names, it accounted for 45% of the variation in total THC between batches. Name and grower together accounted for 65%.

For a typical strain, total THC in the middle 80% of batches spanned 7.5 percentage points. A strong batch (90th percentile) had 1.4 times the THC of a weak one (10th percentile). For 43 of the 132 names it was 1.5 times or more, and for Gelato and Sweet Tea about twice.

| Strain name | Tests | Growers | Weak batch (10th percentile) | Median | Strong batch (90th percentile) |
|---|---|---|---|---|---|
| Wedding Cake | 967 | 24 | 19.2% | 23.3% | 28.1% |
| GG4 (Gorilla Glue 4) | 909 | 23 | 17.0% | 21.4% | 26.1% |
| Ice Cream Cake | 600 | 18 | 18.9% | 24.1% | 28.0% |
| Blue Dream | 272 | 14 | 15.7% | 19.5% | 23.2% |
| Gelato | 190 | 11 | 14.8% | 24.9% | 30.1% |
| Sour Diesel | 82 | 8 | 20.1% | 23.7% | 26.8% |

Growers differ too. For 73 names we could compare at least three growers with five or more tests each. The typical gap between the growers with the highest and the lowest median was 6.1 percentage points.

For someone who uses cannabis for a symptom, this means that the same amount of flower with the same name can carry a noticeably different dose of THC. The lab result on the package describes the batch. The strain name does not.

## Columns in `strains.csv`

One row is one strain name.

- `tests`, `growers`, `labs`: number of lab tests, licensed growers and laboratories.
- `thc_p10`, `thc_median`, `thc_p90`: total THC in percent of weight. One batch in ten is below `thc_p10` and one in ten is above `thc_p90`.
- `range_p10_p90`, `ratio_p90_p10`: the difference and the ratio between the two.
- `first_test`, `last_test`: dates of the first and last test. The date is missing in about 9% of the source records.
- `growers_with_5_tests`, `lowest_grower_median`, `highest_grower_median`: how many growers had at least five tests of this strain, and the lowest and highest median among them. Growers are not named.

## Source and method

The source is the Nevada part of [Cannabis Results by Cannlytics](https://huggingface.co/datasets/cannlytics/cannabis_results), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We changed it as follows. Cannlytics did not take part in this work and does not endorse it.

1. We kept tests of flower that passed state testing and had a total THC result. Total THC is THC plus 0.877 times THCA.
2. We removed repeated records, infused flower, pre-rolls, trim, small buds and blends, and results below 1% or above 40%.
3. A script took the strain name from the product name by removing words such as "flower", "bulk" and batch codes. Common spellings of the same name were merged, for example GG4 and Gorilla Glue.
4. We kept names with at least 30 tests and at least three growers.

The share explained by the name is adjusted for the number of names. The result is similar when each of the two largest laboratories is looked at alone: the typical range is 7.3 and 6.2 percentage points.

## How to read the numbers

- **One state, 2020 to 2023.** Other states and later harvests may differ.
- **Names come from product labels.** Some names may cover plants with different genetics. That is part of what a buyer meets in a store.
- **Part of the spread is measurement.** Laboratories and samples differ, and we cannot separate this from differences between plants. Cannabis potency results have also been criticised as inflated in several US states.
- **Large growers weigh more.** A grower with hundreds of tests influences the numbers of its strain.
- **THC is not the whole effect.** Dose, way of use, tolerance and other compounds matter as well. This is not medical advice.

## Files

- `strains.csv`: 132 rows, 14 columns

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the source with a link:

> Andrew Damian, Herbinate (2026). Same strain name, different THC: 17,791 cannabis flower lab tests in Nevada. Edition 2026-12. https://herbinate.com/research/strain-name-thc-variation https://doi.org/10.5281/zenodo.25643023
