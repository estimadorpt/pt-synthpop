# Portugal SynthPop Model Card

> Evidence paths under `data/products/` and document numbers ("doc 238") refer to the
> modelling repository (estimador-microsynthesis), where the audits, fit records and
> decision records are kept.

**Status:** v1.2.0, dated 2026-12-11. v1.2 is a new Census 2021 national: a new
generator checkpoint, a new configuration and a new run. It is not a patch of v1.0.3, which
stays citable from its own package.

Comparisons in this card are against two earlier nationals:
- **v1.0**, the population of the published releases v1.0.0 to v1.0.3;
- **v1.1**, the national `p14_national_v11a3l_g` (generator A‴), the base v1.2 was tested
  against. v1.1 was an internal national run and was never published; the last public release
  before v1.2.0 is v1.0.3. Every figure labelled "v1.1" was measured on that national and has not been
  re-measured on v1.2.

## Model and data product

**Name:** População Sintética de Portugal / Portugal SynthPop  
**Publisher:** estimador.pt  
**Data vintage:** INE Censos 2021  
**Geography:** freguesia; every parish is published, with its size band and its own measured error  
**Record levels:** households and persons  
**Release:** v1.2.0 (2026-12-11)

Portugal SynthPop generates household and person records whose aggregate
distributions follow published Census constraints. The records support
combinations that are unavailable in published small-area tables.

The release is synthetic data produced by estimador.pt. It is not official INE
microdata, and INE is not responsible for its contents.

## Intended uses

- descriptive demographic exploration;
- small-area household and population analysis within published quality rules;
- journalism and civic-data applications;
- education and reproducible research;
- aggregate scenario and poststratification work that propagates uncertainty;
- testing tools that require realistic but non-identifying population records.

## Uses that are not supported

- identifying, locating, or making decisions about real people;
- treating a synthetic row as an individual, family, or address;
- treating a synthetic parent or partner link as a real relationship;
- unrestricted cross-tabulation in tiny or weak-quality parishes;
- claims based on fields marked unvalidated;
- causal conclusions about policy effects;
- behavioral prediction or agent-based simulation without a separate validated
  model;
- replacing official Census statistics;
- legal, credit, insurance, employment, policing, or eligibility decisions.

## Training and calibration data

The model uses:

- the public-use Census 2021 household/person sample as its relationship seed;
- published INE Census 2021 aggregate tables as geographic constraints, including
  INE 12381 (residents of collective living quarters by institution type);
- geographic reference data for DICOFRE names and concordance.

The public-use seed is not redistributed with the release. Full reproduction
therefore requires obtaining it under its source terms.

## Method

v1.2 is a constrained generative process on the A′ / v10 engine (docs 107 and 139;
the earlier VAE pipeline is retained only as a fallback and produced nothing in this
release):

1. **The generator.** An autoregressive generator over person-attribute tokens learns
   household and person relationships from the public-use sample: each member's place in
   the household's family nuclei, who is whose parent and spouse, single-year ages and the
   workplace attributes. Its training and its generation share the same hard rules: someone
   in a union has the partner at home, a child's two parents are its nucleus's couple, no
   completed schooling level below the school calendar's age for it, and no marriage under 16.
   The rules arrived in steps: A″ added the two couple rules to A′ (doc 228 §16), and A‴,
   v1.1's generator, added the schooling and marriage floors at single-year grain (doc 228
   §23–§25). **v1.2's checkpoint, `d234_C2_s0_sel`, is A‴ (seed 1) continued with the
   residents of collective living quarters in a 20,000-step run, taken at step 8,000 and
   selected on a held-out half** (arm C2; doc 234 §6.3, doc 237 §1, DECISIONS §65). It is
   trained once for the release and frozen for the run.
2. **Per parish, a candidate pool is generated and tilted by maximum entropy onto the
   published Census tables,** after a universe/mass check that refuses any population whose
   tables imply inconsistent totals. From v1.2 the tilt also fits INE 12462 (households by
   size, members working or seeking work, and dependents) inside the household choice
   (DECISIONS §64). Candidate households are admissible only if no member, and not the
   household, sits in a cell INE publishes as zero for the parish (fitted tables and the four
   workplace tables), and only if their family-nucleus shape occurs in the census sample. A
   household layer then re-weights whole candidates toward the sample's rates of 29 household
   relationships, refitted for v1.2's network (`C2s0_l5reg4`). An integer allocation draws
   the exact household and person counts.
3. **The residents of collective living quarters are generated in the same tilt** (new in
   v1.2; DECISIONS §65). Each resident is a one-person unit carrying its institution type, and
   the units are drawn exactly to INE 12381 by parish, sex, 5-year age group and type. Nothing
   is appended after the fit and nothing is netted: the person tables are fitted on the
   resident population, residents included. This replaces v1.0 and v1.1's appended partial
   records, whose education, labour status, income and religion were copied from privately
   housed donors.
4. **The work tables are fitted after the household choice** (new in v1.2; arm c′,
   DECISIONS §64). With every household fixed, each person's occupation, industry, place of
   work and transport mode are redrawn from the generator's own conditional and projected
   onto the parish's four published work tables. Nothing else moves; the run's stop rules
   check that on every parish (doc 238 §3).
   v1.0 and v1.1 generated these columns without fitting them per parish.
5. **Two passes then derive the fine occupation and industry codes and the single-year ages
   the generator does not write.** The occupation code is published. The industry code is
   held pending a decision, because no published table carries parish information below
   the section.
6. **Packaging ships exactly one declared public schema.** Every published column has a
   declared meaning and label map, and everything else is dropped with a recorded reason
   (`metadata.json` → `dropped_columns`).

The final population must therefore be described as a **constrained generative
pipeline**, not as the untouched output of one neural network.

## What changed in v1.2

| Change | What it does | Where tested | v1.2 national |
|---|---|---|---|
| Residents generated (C2) | The generator writes the residents of collective living quarters as typed one-person units, exact to INE 12381 by parish, sex, 5-year age group and type (DECISIONS §65) | Institution-heavy bed (doc 234 §6.4): person-12 better than v1.1's method in all four size bands; 90+ residents equal to the published counts in every band | 146,008 residents generated, 146,008 published, in every cell of every parish (`p15_national_v12_exact_v12.json`) |
| 90+ excess fixed | v1.0 and v1.1 had too many people aged 90+ (see *Corrected in v1.2*) | Both beds: 90+ residents at the published counts (doc 238 §1d) | Fixed by construction: the targets are the resident counts and the residents are generated, so nothing needs netting (doc 237 §1 row 6) |
| Household activity inside (12462) | INE 12462 is fitted per parish in the household choice; its published zeros become targets of zero (DECISIONS §64) | Paired read, both beds: 12462 better in every band; costs declared below (doc 238 §1d) | Its own table's median error, v1.2 / v1.1: 0.0637 / 0.3336 under 500 residents, 0.0674 / 0.2473 at 500–2,000, 0.0235 / 0.1514 at 2,000–10,000, 0.0057 / 0.0720 above 10,000 |
| Work tables fitted (c′) | Occupation, industry, place of work and transport mode fitted per parish after the household choice (DECISIONS §64, §64a) | Known-truth bench (doc 235): work joints clearly better than the control in 54 of 54 pairs | All four work tables better in every size band (table in *Quality position*) |
| Top-up bounds | The realizer's support top-up rounds raised 8 → 12 (DECISIONS §67) and the resident top-up rounds 6 → 12 (DECISIONS §68), for the whole run | Byte-identity re-stamp: the parishes realized under the old bounds reproduce byte for byte under 12 on a probe sample, and none had reached the old bound (doc 238 §1g) | One realize contract for all 3,092 parishes (`3b9ad717…`) |
| Household layer refitted | The 29-relationship layer refitted on v1.2's network | Every registered gate passed (doc 237 §1 row 2) | See *Known limitations* for the family-structure figures |

**Declared costs of fitting 12462 inside the household choice** (doc 238 §1d, kept by the
publisher's decision of 2026-11-16):
- In parishes under 500 persons the person tables pay a small cost. On the 24-parish bed,
  v1.2 against v1.1 moved the person-12 error by +0.022, inside its 0.026 run-to-run
  threshold, on education, income and their joints with labour status; on the
  institution-heavy bed, +0.019 against the new generator alone, on income and professional
  status. On the v1.2 national the under-500 median is 0.0850 against v1.1's 0.0840.
- In institution-heavy parishes of 500–2,000 persons the building-period table is worse on
  the bed (+0.0076 against a null bar of 0.0052).
- Against them: 12462 and the four work tables are better in every band, and the person-12
  error is better in every other band.

**Binding the work tables inside the household choice** (arm a) was tested against fitting
them after it (arm c′) on the known-truth bench. Above about 2,000 persons, binding inside
came out marginally closer on the work joints (a median 3% of level, within the
seed-to-seed spread), and it was declined for its cost in fit to the published tables
(DECISIONS §64a).

**Not in v1.2:**
- the município workplace context (arm M), which failed its test in v1.1's preparation (doc 218 §6);
- the lift (elevator): INE counts it per building, not per dwelling (DECISIONS §17);
- `collective_dwelling_type_code`, the institution type of each resident's unit. The model
  generates it and the residents are drawn exactly by type, but it is held out of v1.2.0 with
  the rest of the dwelling block (`metadata.json` → `dropped_columns`);
- the income layer. It ships later, as separate files, with its own per-file licence in that
  release's `release.json`. (The census-attributes layer ships in v1.2.0; see below.)

## What came in v1.1 and carries into v1.2

v1.1's changes are all part of v1.2's configuration, except where a v1.2 change replaces
them. Each was tested alone, against a control, on a fixed set of 24 parishes (the "bed").
The right-hand column is **v1.1's** national; v1.2 has not re-measured these figures unless
the row says so.

| Change | What it does | v1.1 national | In v1.2 |
|---|---|---|---|
| Published zeros (W1) | Rejects a generated household with a member in a cell INE publishes as zero, in every fitted table | 0 people in published-zero cells of every fitted table (v1.0: about 8,960) | Carried; not re-counted |
| Family structure (STRUCT-MF) | Never forms a family-nucleus shape the sample never has | each of the four impossible kinds 0 (v1.0: 8,763 one-person nuclei and three other kinds) | Re-measured: one-person nuclei 0, more nuclei than half the members 0, nucleus counts that disagree with the people 0 (release gates) |
| Institutional ages (W11) | Drew appended residents' ages from the parish's single-year counts | 0 people at a single-year age INE publishes as zero (v1.0: 4,768) | Replaced: residents are generated, exact by sex and 5-year age group |
| Impossible commutes (W2b) | Rejects a worker in a workplace or commute cell INE publishes as zero | 0 people in published-zero cells of the four workplace tables | Carried; not re-counted |
| Building period (Y) | Fits households by building period (INE 11541) and publishes it | own table's median error 0 under 500 and at 2,000–10,000, 0.05% above 10,000, 0.84% at 500–2,000 | Carried; not re-measured |
| Household links (P) | Generates each person's parents and spouse in the household, and publishes them | link rates within 1 point of the sample at every age | Carried; privacy audit re-run. On v1.2's private households 49.65% of persons have a spouse link and 31.55% a parent link (sample 49.97% and 31.54%); the rates by age are not re-measured |
| Small-parish pool (S) | Gives every parish at least 9,600 candidate households | — | Carried |
| Single-year rules (A‴) | Schooling and marriage floors at single-year grain | 0 persons below a single-year schooling floor or married under 16 (v1.0: 2,257) | Carried in the generator; the release gates re-measure `university_degree_under_18` 0 and `marital_status_under_12` 0; the full single-year floor count on the packaged persons is 0 |
| Household layer (L) | Re-weights candidates toward the sample's rates of 29 household relationships | twins 4.73% (sample 4.30%); siblings more than 20 years apart 0.51% (0.44%) | Refitted on v1.2's network; rates not re-measured |

## Parent and partner links

Each person row carries three links to other rows of the same household:

- `parent_a_index` and `parent_b_index`: the row positions of up to two parents
  who live in the household. Positions are 0-based, in published row order within
  the household. "a" and "b" are an order (the earlier and the later row), not
  mother and father. A parent is always at an earlier row than the child.
- `spouse_index`: the row position of the person's spouse or de facto partner in
  the household. It is symmetric: if row i points at row j, row j points at i.

A null means no such member lives in the household. A resident of a collective living
quarter is a one-person unit, so carries no links.

**How they are made.** The generator writes the links as part of each person,
together with the rest of the household (doc 216 §1). Masks forbid links the
census sample shows to be impossible: a parent at a later row than the child or
outside the sample's parent–child age gap, a second spouse, a spouse under 15 or
not married or in a union, a spouse in another family nucleus. Each mask forbids
none of the sample's real links. INE publishes no parent or partner table for
parishes, so the links are fitted to no INE table.

**How they read on v1.1's national** (privately housed people; the rates by age are not
re-measured on v1.2):

| | v1.1 | sample |
|---|---|---|
| married or partnered, 15+, with a spouse link | 97.2% | 97.7% |
| parent link, aged 0–4 | 99.3% | 99.5% |
| 10–14 | 98.4% | 98.5% |
| 20–24 | 81.5% | 82.1% |
| 25–29 | 50.9% | 51.3% |
| 40–44 | 15.2% | 14.5% |
| 60–64 | 5.1% | 4.9% |
| 80–84 | 0.01% | 0.02% |

- In v1.1, 0.059% of parent links named a parent less than 12 years older than the child
  (sample 0.053%); of the 52 people aged 80+ with a parent link, 5 had a parent less than 12
  years older.
- Rare in the sample and rare in v1.1: a parent under 15 (10 of 5.4 million parent links; the
  sample has none), a first-named parent less than 12 years older than a child under 18 (15;
  the sample has none), and a child under 15 with no one aged 18+ at home (20 of 1.3 million
  children under 15; the sample has 1 of 66,275). The parent-age rule allows every gap the sample holds, and the sample holds
  parent links down to 0 years, so it cannot forbid them without also forbidding real ones.
- On v1.2's private households, against the census sample: a spouse link 49.65% of persons
  (sample 49.97%), a parent link 31.55% (31.54%), adults 25+ with a parent link 12.20% (12.10%),
  three linked generations in 4.71% of households (4.66%). Two kinds are the model's alone: 15
  parent links name a parent under 15 (the sample has none), and 69 children have two parents who
  are not each other's spouse (0.003% of persons; the sample 0.001%).
- Packaging and `verify-release` refuse any broken link (out of range, a parent not at an
  earlier row, an asymmetric spouse).

**What they are not.** A link says that the model placed these two synthetic
people in that relationship. It is not an observed relationship, and no real
person stands behind either row. `partner_index`, the rule-derived couple of the
older VAE pipeline, is a different column and is not in this release.

## Building period

`building_period_code` is when the dwelling's building was built, in INE 11541's
ten bands: before 1919, 1919–1945, 1946–1960, 1961–1980, 1981–1990, 1991–2000,
2001–2005, 2006–2010, 2011–2015 and 2016–2021 (codes 21 to 30).

- It is fitted per parish to INE 11541: private households in classic dwellings
  of usual residence, the same universe as tenure (`hh_tenure_code`).
- It is never null inside that universe. Outside it it may be null or set, as in the
  census sample. It is null for the residents' one-person units.
- Labels are INE's Portuguese wording. English labels are not in the package yet; they come
  with the other English label tables (DECISIONS §26, D5).
- On the bed its own table's error fell in 48 of 48 runs, at the cost of a small loss of fit in
  parishes under 200 households (doc 214 §8; v1.1's test).
- Its fit has not been re-measured on v1.2; v1.1's figures are in the table above.

## Residents of collective living quarters (new in v1.2)

- 10,339,177 people: 4,149,096 private households and 146,008 residents of collective
  quarters. Each resident is its own one-person row in the households file, with
  `is_institutional = 1`. The package's `counts.households` (4,295,104) counts each resident
  of a collective quarter as a unit of one, while v1.0.3's 4,154,571 counted each collective
  quarter once; neither is INE's household universe, which is the private households. The
  private households are 4,149,096 in both releases.
- For household questions use the private households (`is_institutional = 0`), INE's
  household universe.
- The residents are generated by the model with their institution type as context, and
  carry generated attributes. They are not copies of privately housed people.
- Their institution type (`collective_dwelling_type_code`) is held out of v1.2.0.

## Census attributes layer (new in v1.2.0)

`layers/census_attributes/` adds 19 Census 2021 attributes to every person of the release:
birthplace, country of birth, NUTS III of birth, citizenship and its country, whether the
person lived abroad for a year or more, arrival period, country lived in abroad and reason for
coming, residence on 31 December 2019 (and its NUTS III and country), school attendance,
literacy, field of study, licenciatura length, whether the person lives here most of the year,
availability for work and first-job seeking. It is a separate file that joins the persons on `(freguesia, synthetic_hh_id,
person_row)`, and covers each of the 10,339,177 persons exactly once (layer check C10).

- **How it is made** (doc 240). A second model (doc 239's C+, seed 0) draws the attributes
  for each person from the person's core record and household context. The draw is tilted to
  six published anchors (INE 12274, 12296 and 12297, with the BGRI) and checked against the
  structural rules (layer check C8: 0 violations in all five draws). Five draws were made per
  município; the person file ships draw 0. The parish file
  (`census_attributes_v1.2_parish.parquet`, 3,092 parishes) gives each parish's shares as the
  mean over the five draws, with their spread. The website shows that five-draw mean. A count
  made from the person file (draw 0) can differ from it: typically by less than half a point,
  but in small parishes by several points (up to 12 points for residence in 2019).
- **Fit to the published tables** (layer check C6, doc 150 §4). Share of groups within the
  limit, against the bar:
  - parish × sex: `literate` 99.87% (0.5 pt, bar 99%), `birthplace` 97.35% and
    `lived_abroad` 97.35% (1 pt, bar 95%), all pass;
  - município × sex: `birth_country` 55.6%, `arrival_period` 90.9% and `abroad_country`
    91.6% (1 pt, bar 95%), all three below the bar. **Country groups are fitted nationally.
    In the shipped file, a município × sex share can differ from INE's table by up to 17
    points (birth_country), 8 points (arrival_period) or 10 points (abroad_country). The
    largest gaps are all in groups of fewer than 50 people. In groups of 200 or more the
    largest gap is 4, 3 and 2.5 points, and 95% of shares are within 1.4, 0.5 and 0.4
    points. Tabulate them at NUTS II or national level.**
    (See [ERRATA.md](ERRATA.md).)
- **On the parish pages:** `lived_abroad` and `literate`, which published tables fix and which
  pass C6; and, labelled as modelled, `birthplace` (INE table 12296 fixes, per parish, the
  share of Portuguese nationals born abroad, and the rest of the split is the model's; it passes
  C6), `residence_2019` and `school_attendance`. The other attributes are in the download only.
- **Not validated:** the 146,008 residents of collective living quarters carry the layer's
  attributes, but the model was fitted on private households and has not been validated on
  them. Two of them look implausible for care-home residents (57% of the 146,008 are aged 80+,
  and 115,892 live in social-support quarters): 94% of residents aged 80+ are shown in the same
  dwelling as in 2019 (private households 92%), and 54% were born in the parish where the
  institution is (private 44%). Use `residence_2019` and `birthplace` for collective residents
  with care. Thirteen of the 19 attributes are tilted to no published table: they are as the
  model draws them.
- **Licence:** CC BY-NC 4.0; source INE, Censos 2021 (CC BY 4.0).
- **Files:** person file SHA-256 `443d449a59ecc9adf7cc3a88535770884e29664b748a33b5028a29dafe9febe3`
  (10,339,177 rows); parish file `603827553a72587b1159f5ab774a96690a568e44959b81ed1da9e1ee0178fcb8`
  (52,564 rows).

## Quality position — the v1.2 national (completed 2026-12-11)

**The release gates.** These are the fail-closed decisions the release depends on. All pass,
with 0 unresolved reasons (`p15_national_v12_gates.json`, `p15_national_v12_release_candidate.json`):

- coverage complete: 25 scored tables in all 3,092 parishes and all 308 municipalities;
- structural violations: 0;
- the child share, no worse than −10% in every region and size stratum: the minimum is
  +0.019% (no stratum short);
- the exact under-15 total in 3,092 of 3,092 parishes (1,331,188 children), in the resident
  universe;
- the residents exact: 146,008 generated against 146,008 published, in every parish and cell
  (`p15_national_v12_exact_v12.json`); and
- an integrity audit of every parish against the run's manifest, with 0 errors
  (`p15_national_v12_integrity.json`).

**Totals.** 10,339,177 persons against INE's 10,343,066 residents (3,889 fewer, all aged
15 or over; the under-15 total is exact). 4,149,096 private households, equal to INE's
private-household total the evaluator scores against.

**Fit to the published tables.** For each parish, the error is the median, over the 12
person tables the model is fitted to, of each table's all-cell SRMSE against INE's
published counts, on the published resident population. The table gives the median over
the parishes of each size (bands as in the quality table). It is reported, not gated
(doc 190). 0.0850 means about 8.5% of an average cell.

| Parish size | Parishes | v1.2 | v1.1 |
|---|---|---|---|
| fewer than 500 residents | 882 | 0.0850 | 0.0840 |
| 500–2,000 | 1,215 | 0.0541 | 0.0563 |
| 2,000–10,000 | 755 | 0.0096 | 0.0160 |
| more than 10,000 | 240 | 0.0016 | 0.0069 |
| all | 3,092 | 0.0403 | 0.0424 |

- **Under 500 residents v1.2 is not better than v1.1** (0.0850 against 0.0840, slightly
  worse). That is the declared cost of fitting 12462 inside the household choice (above). From
  500 residents up v1.2 is better, most of all above 2,000.
- **Municipalities:** the median over the 308 municipalities is 0.0112.
- **Regions:** grouped by district (Norte, Centro, Lisboa e Vale do Tejo, Alentejo,
  Algarve, Açores, Madeira; these are the evaluator's strata, not NUTS II), the median
  ranges from 0.0093 (Algarve) to 0.0552 (Açores). Regions with more small parishes read
  higher, because the error depends mostly on size.
- **No quality grades.** v1.0's A/B/C tiers are gone: they encoded size (every parish
  under 500 people was C by rule). Each parish carries its size band, a plain-language
  note for that band, and its own error (DECISIONS §26, D1).

**The work tables and the household-activity tables**, v1.2 / v1.1, the median over parishes
of each table's SRMSE (doc 238 §1j). v1.1 did not fit the four work tables per parish; v1.2
does (DECISIONS §64).

| Parish size | occupation | industry | place of work | transport mode | 12462 | 12463 |
|---|---|---|---|---|---|---|
| fewer than 500 | 0.0000 / 0.5697 | 0.0000 / 0.6721 | 0.0824 / 0.8499 | 0.0000 / 2.6098 | 0.0637 / 0.3336 | 0.0000 / 0.0000 |
| 500–2,000 | 0.0161 / 0.3217 | 0.0531 / 0.4566 | 0.0343 / 0.6152 | 0.0747 / 1.7349 | 0.0674 / 0.2473 | 0.0344 / 0.0473 |
| 2,000–10,000 | 0.0029 / 0.1957 | 0.0088 / 0.2919 | 0.0135 / 0.5165 | 0.0178 / 1.2972 | 0.0235 / 0.1514 | 0.0106 / 0.0157 |
| more than 10,000 | 0.0006 / 0.1104 | 0.0020 / 0.1773 | 0.0061 / 0.3805 | 0.0026 / 1.0217 | 0.0057 / 0.0720 | 0.0022 / 0.0055 |
| all | 0.0044 / 0.3218 | 0.0210 / 0.4470 | 0.0306 / 0.6255 | 0.0324 / 1.7813 | 0.0486 / 0.2283 | 0.0190 / 0.0276 |

A median of 0.0000 means that in more than half of those parishes the table is matched
exactly. Under 500 residents the tables are present and fitted, not missing: all four work
tables are evaluated in all 882 of those parishes, and the generated workers match the
published table exactly in 647 (occupation), 450 (industry) and 562 (transport mode), each with
published workers (at least 7). Place of work is matched exactly in 62, hence its median above
zero. 12463 is evaluated in all 882 too and matched exactly in 505. It is a fit to the published one-way tables; combinations of work attributes with
other attributes that INE does not publish are not checked by it.

**How much one run can move.** Not re-measured on v1.2's generator. Two earlier bed
measurements on 24 parishes exist, and neither is v1.2's:
- the package's `metadata.json` → `quality_schema.run_to_run_spread` carries the one measured
  on an earlier configuration (doc 221 §5): a median move of 0.036 under 500 residents, 0.007
  at 500–2,000, 0.001 at 2,000–10,000 and 0.001 above 10,000;
- on v1.1's setup, training with a second seed moved a parish's error by a median of 0.024,
  0.0042, 0.0009 and 0.0003 (doc 229 §11.1).
Either way, under 500 residents the spread is close to the typical error itself, so two small
parishes' errors say little about which one is better fitted.

Release decisions taken earlier still apply (doc 156 §7, doc 158):

- a resident universe;
- exact under-15 totals as a fail-closed gate;
- **one replicate (R = 1) as a declared product downgrade:** no across-run variation
  layer and no rank claims;
- generated single-year ages; and
- a generated workplace type.

**The run.** The national `p15_national_v12` finished on 2026-12-11 (04:14:40 UTC) with no
hold, fatal error or out-of-memory exit after its last relaunch (doc 238 §1j). It stopped
twice during realization on parishes the old top-up bounds could not fill: 090326 (a
size-5 household with a single admissible cell) and 091414 (one resident short after the
resident top-ups). Each time the bound was raised for the whole run (DECISIONS §67, §68), the parishes
already realized were re-stamped only after a byte-identity check, and nothing was spliced.
091414 (under 500 persons) is the one under-500 parish outside the mid-run under-500 read
(doc 238 §1f), and was covered by the end-of-run convergence and child-gap check instead.

**Known limitations of v1.2, declared rather than hidden:**

- **Under 500 residents the person tables are slightly worse than v1.1's** (0.0850 against
  0.0840), the declared cost of fitting 12462 there.
- **Workplace and commuting.** The four work tables are now fitted per parish, one-way, after
  the household choice. Their joints with other attributes are what the generator gives; INE
  publishes none for parishes. Under 400 persons few candidates are left for the work draw, and
  whether the work joints stay sound there is an open question recorded with the decision
  (DECISIONS §64 §4).
- **Family structure** (private households, release gates, v1.2): nuclei with no member aged 15
  or over 855 of 3.13 million (v1.1: 726; the sample has none); nuclei with neither a couple nor
  a parent-aged member 1,508 (0.048%; v1.1: 1,388; the sample 0.005%); mother–child gaps above
  50 years 563 of 1.28 million pairs (0.044%; v1.1: 504; the sample 0.026%). All three are a
  little higher than v1.1's.
- **Household relationships still off the sample** (v1.1's figures; not re-measured): married
  people aged 15+ with no partner at home 3.45% (sample 2.83%); partner age gaps over 15 years
  1.86% (1.67%); siblings sharing an age 4.73% (4.30%); children under 15 with no parent link
  1.17% (1.04%); a parent with six or more children at home 0.13% of parents (0.05%).
  Partners of the same sex: 0.42% of couples (sample 0.38%).
- **Combinations no published table fixes** (v1.2, private households, measured 2026-12-15
  against the census sample). Most pairs of attributes keep the sample's association: over the
  168 pairs where the sample shows one, the median ratio of Cramér's V is 1.00, and within each
  NUTS II region most differences are at the level of sampling noise. Three are weaker:
  - owning or renting is only loosely tied to education and occupation. The link between a
    degree holder in the household and owning the home is about a third of the sample's
    (Cramér's V 0.022 against 0.068); occupation and tenure 0.065 against 0.086;
  - partners' age gaps are slightly too wide, mostly among couples aged 65+ (man 2–4 years
    older 29.3% of couples, sample 31.6%; 5–9 years older 21.4%, sample 19.9%), and
    mixed-nationality couples are about 10% fewer than in the sample;
  - in the census attributes layer, a child's migration history is not tied to the parents':
    10,908 households have a child born abroad and no adult born abroad or ever living abroad,
    against about 1,700 at the sample's rate.
- **Rare and missing cells** (v1.2, counted on the package): of the published cells of 1 to 3
  people in 20 published tables, 29,062 of 1.29 million are left empty (INE counts someone there
  and the population has no one): 4.7% under 500 residents, 1.9% at 500–2,000, 0.4% above
  2,000. The worst table is labour × income source (6.6%; 14.8% under 500). Cells of 4 or more
  people are almost never missed. v1.1 had 24,786 households (0.60%) in cells of 12462 that INE
  publishes as zero, when 12462 was not fitted; v1.2 fits its zeros as targets of zero, and 21
  such cells hold someone. A coverage top-up for the
  unreproduced cells was tested and closed for v1.1 on cost (doc 212 §8).
- **90+ on the national.** The 90+ excess is fixed: 122,108 residents aged 90+ against the
  census's 122,296 (−0.15%); men 34,589 against 34,727, women 87,519 against 87,569. The
  largest shortfall is men aged 99 (354 against 403, −12%).
- **Clock-bound optimisation** (v1.2, from each parish's realize record): 103 parishes stopped
  the allocator's final search at its 1,800-second budget rather than at convergence, 102 of
  the 240 above 10,000 residents and one at 2,000–10,000 (110661); their error is lower than
  their band's. In 1 parish (080401, under 500 residents) the exact selection stopped at its
  one-hour limit (v1.1: 105 parishes and 2). On six such parishes of v1.0,
  four times the search time left every fitted table unchanged (doc 210 §5). These results
  depend on machine speed; each parish's record names the exit.
- **Persons total.** 3,889 fewer persons aged 15+ than INE's residents (0.04%).
- **Links are modelled.** See *Parent and partner links*.
- **Held columns.** `collective_dwelling_type_code`, `industry_cae_code` and the housing
  columns no published table checks are generated but not published.

**Corrected in v1.2:**
- **Too many people aged 90 and over** (v1.0.0 to v1.0.3, and v1.1). The single-year age table
  for ages 12–14 and 90–99 counts every resident, care-home residents included, but it was
  fitted to the private households before the care-home residents were added: v1.0.3 had
  +8,643 (+7.1%) residents aged 90+, v1.1 +8,424 (+6.9%). In v1.2 the residents are generated
  inside the fit, so the table is fitted on the population it counts (DECISIONS §63; see
  [ERRATA.md](ERRATA.md)).
- **Residents as partial records.** v1.0 and v1.1 appended the residents with attributes
  copied from privately housed donors, and v1.1 left one resident (parish 090765) with four
  blank attributes because no donor was allowed. v1.2 generates every resident.

## Small-area publication policy

Every parish is published as microdata. There is no size floor: the project
decided on 2026-09-25 that all 3,092 parishes ship, because this is a synthetic
population (doc 201 §9.4). Small parishes carry quality labels instead of being
withheld. Each parish's row in the quality table carries its size band, that band's
reliability note (Portuguese and English) and the parish's own error over the 12 person
tables (`person_srmse_median`).

**Public answers.** A release-ready package carries the public answers bundle (packaging
refuses without one); `metadata.json` → `public_bundle_crosscheck` counts v1.2.0's answers,
with those from the census-attributes layer's parish file under `layers`. The website answers every question for
every parish with that parish's own numbers, its size band and its error. No cell is hidden, and a category with no one in it
shows 0. Household questions are asked of private households (INE's household universe), so
the residents of collective living quarters do not count as households there.

The machine-readable rules ship with the release as `public/response.schema.json`,
`public/bundle.schema.json` and `public/reason_glossary.json`.

## Variation and uncertainty

v1.2, like v1.0, publishes ONE synthesis run, as a declared product downgrade:
the per-number variation layer is out of the release, so no across-run range is
published and every directional or ranking claim between cells is refused by
code rather than discouraged in prose. From two runs onward the spread across runs
measures model-run variation and the range returns.

What the release does state is how far one run can move a parish's error, from a bed
measurement (see *Quality position*; `metadata.json` → `quality_schema.run_to_run_spread`).
That bed measurement was made on an earlier configuration, not on v1.2's generator.

On v1.2 itself, a second realization seed on 24 parishes under 10,000 residents
(2026-12-14) moved the parish's 12-table error by a median of 0.017 under 500 residents
(the band's typical error is 0.085), 0.0074 at 500–2,000 (error 0.054) and 0.0024 at
2,000–10,000 (error 0.010). In some small parishes the move was as large as the error
itself. The trained model was the same in both runs, so a second run with a re-trained
model would likely move the error more. Parishes above 10,000 residents were not measured.

It is not called a confidence interval unless empirical coverage is
demonstrated in the national evaluation. The public contract carries a
variation type and calibration status so interfaces cannot silently strengthen
the claim.

## Privacy position

The records are generated and are not intended to represent identifiable
people. They contain no names or addresses, and the release carries no donor
pointers. The household links point only at rows of the same synthetic household.

Some generated records can still share coarse attribute combinations with seed
records because those combinations are common and statistically redundant.
Synthetic does not mean that accidental attribute matches are impossible.

The national audit was run on the v1.2 population on 2026-12-11, against the same seed and
with the same settings as v1.1's (doc 238 §1k). It is stratified by region and size and
controlled by the SA/CO donor-replay benchmark, which the same audit flags `not_ready` (the
control fires). Fine occupation codes are compared at the seed's coarser granularity; an
exact match would otherwise be impossible by construction, and the audit would read that
impossibility as novelty. Samples: 40,000 synthetic persons, 40,000 households and 40,000
seed records, and 16,000 records per membership test.

**Decision: pass** (0 unresolved reasons).

- **Exact matching** on the 13 core person attributes, over the whole population: 10.79% of
  synthetic persons and 0.76% of synthetic households have an exact counterpart in the seed
  (v1.1: 10.79% and 0.86%). The household share is over every row of the households file, the
  146,008 one-person resident units included beside the 4,149,096 private households, so it is
  not strictly comparable with v1.1's, whose residents sat in container households. For the
  SA/CO replay, the figures are 99.07% and 99.91%.
- **Distance to the closest record:** 10.9% of sampled synthetic persons have an exact
  13-attribute match in the seed; among real seed persons, 75.1% have one in the rest of the
  seed. Synthetic persons are on average further from the seed (1.70 attributes) than real
  persons are from each other (0.30). Households (8 attributes) and the 11 generated person
  attributes pass too.
- **Membership inference:** the attack does no better on the synthetic data than on a real
  holdout. Excess AUC is −0.061 for persons and +0.0004 for households; the bar is +0.02.
- **Attribute inference:** predicting income source from sex, age band and marital status is
  as accurate from the synthetic data as from the real data (excess −0.00002; bar +0.02).
- **The links.** Each household is read as one record with every member's sex, age band,
  parents, spouse and children, and compared with the seed's own households read the same way.
  Distance to the closest record passes (mean difference +0.009), and membership inference
  passes (excess AUC +0.005). 910 of the 38,668 sampled households (2.35%) equal a household
  that is unique in the seed; among real seed households, 2.38% equal another unique one. This
  reading is reported, not gated: no threshold for it was declared. 322 of the 910 are unique
  only through their links.
- **Not measured:** inferring a person's attributes from a linked relative (for example their
  income source from their spouse's).

On the 11 attributes the model generates, 80.55% of synthetic persons share an attribute
combination with some seed person. Those are common profiles; the 11-attribute distance is
still larger than the seed's own.

Source: `data/products/validation/privacy_audit_p15_national_v12.json` and
`novelty_p15_national_v12.json`.

This model card is a technical disclosure, not legal advice.

## Provenance classes

Each public field is classified as:

- Census-calibrated;
- derived;
- modelled;
- carried forward; or
- unvalidated.

The release data dictionary records field meaning, code labels, universe,
source table, calibration status, and publication rule. Unvalidated seed-
correlated fields are withheld. The three household links are modelled; the
building period is calibrated per parish to INE 11541; the four work columns are
calibrated per parish to their one-way tables from v1.2.

## Release contents

The package contains:

- national and district-partitioned household/person parquet files;
- one quality row per freguesia, with its size band, reliability note and error;
- `metadata.json` (column dictionary, label maps, dropped columns with reasons, provenance);
- `release.json`, every file with its size, SHA-256 and licence;
- checksums and the model hash;
- the public schemas;
- the census-attributes layer (`layers/census_attributes/`: the person file and the parish file);
- citation, attribution, licence, disclosure, errata, and source-revision policy.

**v1.2.0**

- **Contents:** 3,092 parishes published, 0 suppressed; 10,339,177 people: 4,149,096 private
  households and 146,008 residents of collective quarters; the census-attributes layer
  for every person. The package lists its own files with their sizes, SHA-256 and licences in
  `release.json` and `checksums.sha256`; `metadata.json` → `code_commit` names the clean
  revision it was packaged from. The package is checked with `verify-release --release-ready`
  before it is released. The SHA-256 of each release asset, `checksums.sha256` included, is in
  the release's `SHA256SUMS`.
- **Model:** checkpoint `d234_C2_s0_sel`, SHA-256
  `d4eb4eb8f35fcff67a59c073e444f9431d8e3a2bad5423c034c87a97861ab210`
  (`metadata.json` → `model_sha256`). Realize contract
  `3b9ad717796baf34cc98639b86b1f6690cd9c59e1ad1d70feae0f0f3aba950e2` (support top-up 12,
  resident top-up 12).
- **Run:** one national run, `p15_national_v12`, one declared configuration and one realize
  contract for every parish, generated on one machine. Realization finished 2026-12-04; the
  passes, evaluation and gates finished 2026-12-11 (doc 238 §1j).
- **Provenance.** The run changed code in flight without changing the population
  configuration:
  - the two top-up bound amendments, with their byte-identity re-stamps (DECISIONS §67, §68);
  - on 28 November, on the owner's instruction, it was paused at a batch boundary at 2,474 of
    3,092 parishes and redeployed to run the work-table pass (c′) on a two-phase schedule
    (doc 238 §1i). The diff touched only that pass,
    its chain step and its scheduling, with no realizer, declaration, guard or contract file;
    2,474 parishes were re-adopted with nothing redone. A test shows the two-phase schedule
    writes byte-identical output to the earlier one;
  - a host crash on 5 December left parish 050710's files in the passes' output folder empty;
    the work-table pass failed on them on re-entry and the chain stopped. The empty files were
    set aside and the chain was relaunched on 8 December. After that relaunch no hold, fatal error, non-zero exit
    or out-of-memory exit followed (doc 238 §1j).
  Generation ran at revision `675f33d3` of the integration branch.
- **Licence:** CC BY-NC 4.0 for every file (`release.json`); INE's source data remain
  INE's, reused under CC BY 4.0. The census-attributes layer is CC BY-NC 4.0 too (source INE,
  Censos 2021, CC BY 4.0). No file with another licence ships in v1.2.0.

Release-ready packaging and independent verification are implemented in the
modelling repository. The final national command
will fail closed unless all 3,092 freguesias, evaluation results, model hash,
place names, public bundle, a zero size floor (every parish published), and
clean source revision are present.

## Public positioning

Recommended first-use wording:

> Tanto quanto nos foi possível apurar, a primeira população sintética de
> acesso aberto a cobrir todas as freguesias de Portugal, gerada a partir dos
> Censos 2021.

Do not shorten this to “the first synthetic population of Portugal.” The open,
national, and freguesia-level qualifiers are load-bearing.

The project may be described as a **foundation layer** for demographic
analysis. It is not described as a “foundation model” unless later adaptation
and weights-release evidence supports that term.

## Maintenance

- Stable releases remain citable.
- Corrections are recorded in a public errata log.
- INE source revisions trigger a documented patch or re-evaluation decision.
- A later 2025 update is its own version, and it must identify which fields were
  updated to 2025, carried forward from 2021, or newly modelled.
- Layers ship as separate files, each with its own per-file licence in `release.json`: the
  census-attributes layer from v1.2.0, the income layer later.
- Publishing weights requires a separate memorization, privacy, and licence
  review; output privacy does not clear the weights.

See the maintained [errata](ERRATA.md) and
[source revision policy](SOURCE_REVISION_POLICY.md). Every packaged release
contains pinned copies of both documents plus citation, attribution, licence,
disclosure, schemas, and checksums.
