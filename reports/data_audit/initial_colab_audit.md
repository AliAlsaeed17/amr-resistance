# Initial data integration audit

**Status:** Preliminary; based on the Colab outputs reported on 5 December 2026. This is not the final data-audit report required by Phase 2.

| Item | Result |
|---|---:|
| Genotype records | 261,295 |
| Unique genotype BioSample IDs | 23,544 |
| Unique AMR element markers | 454 |
| Ampicillin phenotype records | 18,200 |
| Ciprofloxacin phenotype records | 20,279 |
| Combined phenotype records | 38,479 |
| Conflicting sample–antibiotic groups | 26 (13 per antibiotic) |
| Preliminary labeled phenotype records after exclusions | 32,336 |
| Genotype-matched observations | 31,901 |
| Matched unique samples | 17,798 |
| Repeated matched sample–antibiotic groups | 37 |
| Conflicting labels among those 37 repeated groups | 0 |
| Unique sample–antibiotic pairs after preliminary deduplication | 31,864 |

## Interpretation and limitations

- The 454-marker matrix represents the presence/absence of the markers observed in the genotype file; a zero means the marker was not recorded in this feature set, not proof that the isolate has no resistance mechanism.
- The deduplicated sample–antibiotic table keeps one row per pair for preliminary categorical modelling only. The observation-level merged table must be retained for MIC and laboratory-method analyses.
- The current cleaning decisions are provisional. AST label harmonisation, MIC units and censoring, EUCAST breakpoint compatibility, metadata completeness, assembly coverage, and lineage assignment remain open tasks.
