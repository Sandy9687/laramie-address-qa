# Address points and street centerlines: an E911 data quality audit for Laramie County, Wyoming

This audit checks whether Laramie County's address points agree with its street centerlines and their address ranges. Dispatch maps and 911 call routing depend on the two layers matching.

The notebook is `address_qa.ipynb`, in 11 sections. Each section explains what it does, why, and the logic behind it.

## Checks

The checks follow NENA GIS data model guidance:

1. The street name exists in the centerlines.
2. The point lies near a centerline with that name.
3. The house number is in the address range of a nearby segment.
4. The odd or even number is on the correct side of the street.
5. Duplicate addresses.
6. The point's ZIP code matches its segment's ZIP code on that side.
7. Centerline range consistency:
   - mixed parity on one side;
   - the same parity on both sides;
   - ranges that overlap within the same street.

## Main results

Data: 45,751 address points and 9,878 centerline segments, as served on 21 Dec 2026.

| Check | Points flagged | Share checked |
|---|---|---|
| Odd or even on the wrong side of the street | 3,045 | 7.5% |
| ZIP code differs from the street segment | 1,219 | 3.0% |
| Street name not in the centerlines | 1,064 | 2.3% |
| Number outside the ranges of nearby segments | 930 | 2.3% |
| Over 1 km from its street | 324 | 0.7% |
| Duplicate address | 2 | under 0.1% |

**Wrong-side flags cluster in segments.**
- 254 segments have every checked point on the wrong side.
- Those segments hold 70% of all wrong-side flags.
- The likely causes are swapped left and right ranges, or segments drawn against their ranges. One edit fixes each segment.
- Wrong-side share by town:
  - Albin 100%;
  - Pine Bluffs 85%;
  - Burns 75%;
  - Cheyenne 5.5%.
- The segments are listed in `outputs/segments_to_flip.csv`.

**Unmatched names.**
- Most are F.E. Warren Air Force Base streets (830 points). These are not in the county centerline layer.
- Oil lease roads ("OIL ROAD 206" and similar) are also unmatched.

**Centerlines.**
- 141 segments mix parity on one side.
- 196 carry the same parity on both sides.
- 621 overlap another segment of the same street.

## Data

All data is public; no account is needed.

- Laramie County GIS, `https://maps.laramiecounty.com/arcgis/rest/services/`:
  - `features/Address/FeatureServer/0`, address points.
  - `features/Streets/FeatureServer/1`, `13` and `14`: interstates, major streets and local streets. The same centerlines are split by class for labeling. An early run used only layer 14 and wrongly flagged major roads as missing.

The address layer also holds owner names and mailing addresses. The notebook never requests those fields, and it checks that they are absent.

## Run

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace address_qa.ipynb
```

Downloads are cached in `data/raw/`, which is not in git. Delete the cache to audit the current county data.

## Outputs

- `outputs/error_log.csv`: one row per point per problem, with address, town, source and detail.
- `outputs/qa_summary.csv` and `outputs/qa_by_source.csv`.
- `outputs/centerline_checks.csv`, `outputs/segments_to_flip.csv` and `outputs/worst_streets.csv`.
- `outputs/address_qa_map.html`: an interactive map with one layer per check.
- `outputs/fig_checks.png`.

## Limits

- Flags are leads for review, not verdicts. Examples:
  - Rural homes can sit more than 1 km from the road they are addressed on.
  - ZIP boundaries can split a street.
  - Duplicates can be deliberate.
- The side test uses each segment's digitized direction. A very short or curved segment near the point can give the wrong side.
