# Release Errata

This is the canonical correction log for Portugal SynthPop. Each published
release also contains an `ERRATA.md` file pinned to that release.

## Current status

Nine entries in the log below:
- three recorded 2026-10-05 and resolved by v1.0.3;
- the 2026-10-06 licence change;
- one documentation correction of 2026-10-07;
- one data entry of 2026-10-30, declared for v1.0.0–v1.0.3 and fixed in v1.1;
- one data entry of 2026-11-10, declared for v1.0.0–v1.0.3 and v1.1, and fixed in v1.2.0;
- two entries of 2026-12-11 for v1.2.0: its changed household rows, and three census attributes
  that must not be read at município level.

Each package pins the entries known at its own build in its `ERRATA.md` (v1.0.0's and v1.0.1's
had none; v1.0.2's shows `nuts2` open; v1.0.3's shows it resolved). The licence entry is in every
release published by 2026-10-06 (v1.0.0, v1.0.1, v1.0.3), added when each was relabelled.

**If you used v1.0.3.** Four things change in v1.2.0:
- **Households file.** Each resident of a collective quarter (care home, prison, barracks and the
  like) is its own one-person row, `is_institutional = 1`; v1.0.3 had one row per collective
  quarter. Filter `is_institutional = 0` for household questions; the private households are
  4,149,096 in both releases.
- **No A/B/C grades.** Read each parish's size band, that band's reliability note and the parish's
  own error in `quality/` instead.
- **The census attributes layer is new** (`layers/census_attributes/`); three of its attributes
  are not reliable within a município (2026-12-11 entry below).
- **The excess of people aged 90+ is fixed** (2026-11-10 entry below).

Below the log, the sections *v1.1* and *v1.2* list the v1.0 defects each national removes and the
limitations that remain.

| Date | Affected release | Severity | Description | User impact | Resolution | Verification |
|---|---|---|---|---|---|---|
| 2026-10-05 | v1.0.0 public bundle; the microdata are not affected | Display | The public answers applied launch thresholds that predate the decision to publish every parish: cells under 10 read "Suprimido", the 1,611 tier-C parishes were answered with their município's numbers, 2,316 answers were refused, empty categories were missing instead of 0, and the daily game left the tier-C parishes out. Reported by the website integration. | About half of the parish answers showed something other than the parish's own numbers. | **v1.0.1**: every parish answers with its own numbers and quality tier; zeros shown; all 3,092 parishes in the game. | Response counts by decision, 0 suppressed cells; `validate-public-bundle`; `verify-release --release-ready`. |
| 2026-10-05 | v1.0.0–v1.0.2: household `nuts2`, quality-table `nuts2` | Data | `nuts2` is derived from the parish's district, not INE's NUTS-2013 regions (417 of 3,092 parishes, 10.8% of residents): the Aveiro-district part of the Porto metropolitan area, Tâmega e Sousa and Douro read Centro, not Norte; Oeste and Médio Tejo read Lisboa, not Centro; Lezíria do Tejo and Alentejo Litoral read Lisboa, not Alentejo. Found by the project (doc 204h) before release; not disclosed in v1.0.0 or v1.0.1. | Totals by `nuts2` misstate regions (Lisboa +24.6%, Alentejo −43.0%, Norte −11.6% of residents). Generation, fitting and every quality figure use the parish's NUTS-2013 NUTS3, which is correct. | **v1.0.3** (Bernardo, 2026-10-05): `nuts2` is derived at packaging from the parish's NUTS-2013 NUTS3; it changes on 417 parishes (448,214 households) and nothing else does. Disclosed in v1.0.2's ERRATA. | Parish-level comparison against INE's NUTS-2013 table (doc 204h §1); v1.0.2 vs v1.0.3 column-by-column diff; residents by `nuts2` within 0.06% of INE's regional totals. |
| 2026-10-05 | v1.0.0 and v1.0.1 public bundles; package município names | Display / metadata | Dot decimals under `pt-PT`; age bands sorted as text; portrait titles without their population; household questions counting institutional living quarters, and "who lives alone" counting care-home residents as living with others; the game's similarity reading a missing feature as 0; município names from CAOP 2024.1 (two indistinguishable "Calheta"). Reported by the website integration. The project then found one more: the public scorecard JSON counted a size band whose error is *below* (better than) its pre-registered range as "not in band", so it read `coverage_in_band` 0.0 and "stop_and_investigate" for bands that all fit better than expected (the website shows only the medians). | Presentation only; no published number changed. | **v1.0.2**: `pt-PT` decimals, numeric band order, titled populations, household questions on private households, the average for a missing game feature, INE Censos 2021 município names ("Calheta (R.A.M.)", "Calheta (R.A.A.)", "Lagoa (R.A.A.)"; the microdata's `municipio_name` changes for those three only); each scorecard size band states whether it sits below, inside or above its range. | Unit tests; `verify-release --release-ready` on a clean checkout and a fresh clone. |
| 2026-10-06 | Every release (v1.0.0, v1.0.1, v1.0.3; v1.0.2 was never published) and every later one: `LICENSE_DATA.md`, `ATTRIBUTION.txt`, `README.md`, `CITATION.cff`, `metadata.json` (`license`, `ine_attribution`) | Documentation-only (licence) | From 2026-10-06 the synthetic population is licensed CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial 4.0 International; Bernardo, 2026-10-06). INE's source data (Censos 2021 published tables and FUP) remain INE's, reused under CC BY 4.0. | Commercial use of the synthetic population is not licensed. No number changed. | Each release relabelled in place under its own version (not a patch release, by the publisher's decision): new licence statements, `ERRATA.md` (this entry), `metadata.json`, `checksums.sha256` and zip; `checksums.sha256` v1.0.0 `e85bc2da…` → `a85e4134…`, v1.0.1 `5145f815…` → `9f451477…`, v1.0.3 `c5a00967…` → `0992bcfe…`; `package-release` writes CC BY-NC 4.0 for any version. | Persons, households, quality and public files byte-identical (checksums unchanged); unchanged zip entries copied byte for byte; `verify-release --release-ready` on each relabelled zip. |
| 2026-10-07 | v1.0.0–v1.0.3 model card (documentation; no data file changed) | Documentation | The model card's "rare combinations" figures were measured on the generated private population, before the institutional residents were appended. On the published population: fitted person tables ~8,960 entries in published-zero cells (0.087%; was stated as ~7,900 / 0.08%), and 4,768 residents aged 90+ (0.046%) at exact ages INE publishes as zero for their parish, which the card did not mention. Corrected 2026-10-08: the cause is the institutional append, which draws every appended 90+ resident's exact age evenly between 90 and 99 (none 100+); the first entry named the age pass. Found by the project re-counting the shipped tree. | Quoted shares of impossible combinations were understated by about 0.05 percentage points; no other figure changes. | Model card corrected (Bernardo, 2026-10-07: declare now, fix in v1.1). | `scripts/doc205/miss_mass.py` on the shipped tree; the 4,768 checked against the v1.0.3 persons file (all institutional). |
| 2026-10-30 | v1.0.0–v1.0.3 persons | Data | 2,257 persons (0.022%) hold an education level or marital status that their exact age on census day does not allow. Either they completed a level before its minimum age under the school calendar (Lei n.º 46/86 art. 6.º: 1.º ciclo before 9, 2.º ciclo before 11, 3.º ciclo before 14, secundário before 17, mestrado before 22), or they are married, divorced or widowed under 16 (Código Civil art. 1601.º). 1,537 are generated persons: the model's education and marital rules were set per 5-year age band, and these minimum ages fall inside a band. 720 are appended institutional residents: their education was copied from a generated person of the same sex in a wide age group (under 15, or a 5-year band), whatever their own exact age. Found by the project while adding single-year rules for v1.1. | Cross-tabulations of education or marital status by exact age near these thresholds include a few impossible persons. By level: 1.º ciclo 128, 2.º ciclo 321, 3.º ciclo 406, secundário 906, mestrado 444, doutoramento 5; married under 16: 47. No one under 18 holds a university degree. | Declared, fixed in v1.1: the generator is trained and sampled under single-year rules, and the institutional append copies only records the resident's exact age allows. No v1.0 patch (Bernardo, 2026-10-30). In v1.2 the generator keeps the single-year rules and the residents are generated, not copied; on the packaged v1.2 persons the full single-year floor count is 0 (its release gates also show `university_degree_under_18` 0 and `marital_status_under_12` 0). | `bed_read_l6.floor_counts` (`scripts/doc228/`) on `pt-synthpop-v1.0.3/national/persons.parquet`: 2,257 of 10,340,441 (generated 1,537 of 10,194,433; institutional 720 of 146,008). |
| 2026-11-10 | v1.0.0–v1.0.3 and v1.1 persons | Data | Too many residents aged 90+: v1.0.3 has 130,939 against the census's 122,296 (+8,643, +7.1%), v1.1 130,720 (+8,424, +6.9%), with ages 75–89 short by about 5,500. The single-year age table fitted for ages 12–14 and 90–99 counts all residents, care-home residents included, but is fitted to the private households before the care-home residents are appended; every other fitted person table is adjusted for them, this one was not. Found by the project (doc 230 §3.6). | Counts of people aged 90+ are about 7% too high nationally and more in parishes with a care home (in private households, +11.5% across the 1,545 parishes with care-home residents aged 90+, −0.7% in the other 1,547); ages 75–89 slightly low. | Declared in v1.0's log and for v1.1; **fixed in v1.2.0** (Bernardo, 2026-11-10, DECISIONS §63). v1.2 generates the care-home residents inside the fit, so every person table, this one included, is fitted on the resident population it counts, and nothing needs netting. No v1.0 patch. | doc 230 §3.6: residents aged 90+ against INE's `sex_age5`; the fitted 90–99 target equals the resident count in the national input cache (142106: 314, against a private 90+ target of 85). v1.2: 90+ residents equal to the published counts in every size band of both test beds (doc 238 §1d); the residents exact to INE 12381 by sex and 5-year age group in every parish of the national (146,008 of 146,008). On the packaged v1.2 persons: 122,108 residents aged 90+ against the census's 122,296 (−0.15%); the largest shortfall is men aged 99, 354 against 403. |
| 2026-12-11 | v1.2.0 households file and every household count made from it | Documentation (changed definition) | From v1.2.0 the release holds 10,339,177 people: 4,149,096 private households and 146,008 residents of collective quarters, each resident its own one-person row in the households file (`is_institutional = 1`). The package's `counts.households` (4,295,104) counts each resident of a collective quarter as a unit of one, while v1.0.3's 4,154,571 counted each collective quarter once; neither is INE's household universe, which is the private households. v1.0.3 held the same residents in 5,475 container households. | Household counts taken over all rows are not comparable across the two releases, and are not INE's household universe. The private households are 4,149,096 in both. | Filter `is_institutional = 0` for household questions, as the website does. Stated in the README and the model card. | `p15_national_v12_gates.json` (private households 4,149,096; persons in private households 10,193,169); `p15_national_v12_exact_v12.json` (146,008 residents). |
| 2026-12-11 | v1.2.0 census-attributes layer (`layers/census_attributes/`): `birth_country`, `arrival_period`, `abroad_country` | Quality (declared limitation) | Country groups are fitted nationally. In the shipped file, a município × sex share can differ from INE's table by up to 17 points (birth_country), 8 points (arrival_period) or 10 points (abroad_country). The largest gaps are all in groups of fewer than 50 people. In groups of 200 or more the largest gap is 4, 3 and 2.5 points, and 95% of shares are within 1.4, 0.5 and 0.4 points. Tabulate them at NUTS II or national level. Measured by the layer's own check against the published município × sex tables (C6, doc 150 §4: at least 95% of município × sex groups within 1 point, over the five draws): `birth_country` 55.6% within (worst gap 18.4 pt), `arrival_period` 90.9% (9.4 pt), `abroad_country` 91.6% (8.3 pt), against the 95% bar. The three are not shown on the parish pages. | Município and parish tabulations of these three attributes can be several points off the published shares, most in small municípios. At NUTS II and national level they hold. | Declared with v1.2.0; the three attributes stay in the layer, download only. | `metadata.json` → `column_dictionary` → `layers` → `census_attributes` → `census_attributes_v1.2.parquet`: each column's `anchor` carries its C6 result (`share_within`, `worst_gap_pt`, `passes`); the parish-page attributes C6 checks (`lived_abroad`, `literate`, and `birthplace`, shown labelled as modelled) pass it. |

The launch-readiness documents describe pre-release experiments. Their edits
are not changes to a published data release.

## v1.1: v1.0 defects the v1.1 national fixes

v1.1 was an internal national run and was never published; the last public release before
v1.2.0 is v1.0.3. Readers coming from v1.0.3 get the changes of both this section and the *v1.2*
section in v1.2.0.

The v1.1 national is `p14_national_v11a3l_g` (generated 2026-10-31 → 11-09, its passes re-run
with the donor guard 2026-11-10; doc 229 §10.7–§10.9). The v1.0 figures are v1.0's, measured on its
published tree unless the row says "raw" (the generated private households, before the
institutional residents are appended). The bed is a fixed test set of 24 parishes; bed figures
are not national figures. Every v1.1 change carries into v1.2, except where the *v1.2* section
says it is replaced.

v1.1 is a new national run with a new configuration (doc 229 §1). It does not patch
v1.0's files: v1.0.0–v1.0.3 stay as published.

| Defect in v1.0 | Size in v1.0 | v1.1 change | Bed evidence | Verification on v1.1 |
|---|---|---|---|---|
| **Published zeros filled in fitted person tables.** People in cells INE publishes as 0 for their parish, mostly combinations the training sample never holds, so the generator's zero check could not see them. | About 8,960 entries, at most 0.087% of persons: labour × education 3,208, education 2,541, labour status 2,390, marital status 817 (2026-10-07 entry above; doc 205 §6). | W1: a generated household with any member in such a cell is rejected and replaced (doc 207). | 34 / 36 → 0 / 0 people, at no measurable cost to fit (doc 207 §9). | 0 people in published-zero cells of every fitted table, raw and wired (`scripts/doc205/miss_mass.py`). |
| **Impossible family shapes.** Family nuclei that no household in the sample has. | Raw tree: one-person nuclei 8,763 (0.28%; sample 0.0006%), more nuclei than half the members 2,166, a declared nucleus count that disagrees with the people 2,056 (doc 205 §2). | STRUCT-MF: a generation mask that never forms these groupings, and a frame split that never asks for them (doc 208). | Four impossible kinds → 0; all unusual nuclei 476 → 203 (doc 208 §5). | Each of the four kinds 0 on the v1.1 national (v1.0: 8,763 / 2,166 / 2,056 / 3,131). |
| **Care-home ages spread evenly over 90–99.** The appended institutional residents aged 90+ got an exact age drawn evenly between 90 and 99, never 100+. | 30,846 residents, about 3,000 at each age; 4,768 (0.046% of persons) at an age INE counts nobody at in their parish. Their marital status added 415 entries to published-zero cells (doc 205 W11; doc 209 §8). | W11: their ages come from the parish's published single-year counts, 100+ included (doc 209). | 23 / 23 → 0 / 0; centenarians appear (doc 209 §6). | 0 residents at a published-zero single-year age; 0 marital entries added by the append. |
| **Appended residents' education and labour in published-zero cells.** Their education and labour come from private donors, who carried the private population's own filled zeros. | +202 education, +203 labour, +249 labour × education entries (doc 209 §8). | W1 removes the donors' filled zeros, and a donor guard: a donor must be one the resident's exact age and the parish's published zeros allow, in all six tables these attributes enter (doc 229 §10.3–§10.4). | 0 / 0 / 0 on the bed (doc 209 §8). | 0 / 0 / 0 filled entries, after the guard. One resident (parish 090765) had no allowed donor, so her four borrowed attributes are blank (doc 229 §10.6–§10.7). |
| **Impossible commutes and workplaces.** Workers in transport, place-of-work, industry or occupation cells INE publishes as 0 for the parish. These tables are not fitted. | Raw tree: transport 96,993 persons (1.78%), industry 14,571 (0.33%), place of work 11,337 (0.18%), occupation 3,683 (0.08%) (doc 205 §2). | W2b: those published zeros are forbidden, as every fitted table's are; the counts stay unfitted (doc 211; DECISIONS §17 Q7). | 975 / 940 → 0 / 0. | 0 in all four tables. |
| **Three parishes shipped without a re-run.** 110661 and 110665 stopped their final search on the clock while running 3 at a time; 050225's exact selection stopped at its guard (doc 205 §1). | 3 parishes; 110665 the furthest from its size band (median 0.023). | Re-realized inside the v1.1 national like every parish. | — | 050225's exact selection finished. 110661 and 110665 again stopped on the clock (running three at a time). |
| **Education and marital status impossible at a person's exact age** (entry of 2026-10-30 above). | 2,257 persons (0.022%): 1,537 generated, 720 appended institutional residents. | The generator is trained and sampled under single-year schooling and marriage rules (doc 228 §23–§25); the institutional append copies only records the resident's exact age allows (doc 229 §10.4). | The shipped generator alone: 0 of 614,610 persons (doc 228 §25). | 0 of 10,341,263 (generated 0, institutional 0), `bed_read_l6.floor_counts`; the same script reads 2,257 on v1.0. |
| **Implausible family relationships** (declared in the v1.0 model card's *Family structure*). | Mother–child gaps above 50 years: 6,333 pairs; nuclei with neither a couple nor a parent-aged member: 9,125. | A household layer re-weights candidate households toward the sample's rates of 29 household relationships (doc 228e). | 12 paired bed runs: no relationship moves away from the sample, 23 of 29 move toward it. | 504 pairs (0.039%; sample 0.026%) and 1,388 nuclei (0.044%; sample 0.005%). |

**Known limitations of v1.1** (each one's status in v1.2 is in the *v1.2* section):

- **Too many people aged 90+** (entry of 2026-11-10 above): v1.1 130,720 against the census's
  122,296 (+6.9%).
- **INE 12462 (household activity) scored but not fitted**, and nothing masked its zeros
  (DECISIONS §22). v1.0: 24,608 households (0.59%) in its published-zero cells; v1.1: 24,786 (0.60%).
- **Workplace and commuting the weakest attributes**, generated and not fitted per parish.
- **Small published cells not reproduced**: about 39,000 in v1.1, 87.4% single-person or
  single-household cells (v1.0 on the same count: about 44,600).
- **Two kinds of unusual family nucleus**: no member aged 15+ (v1.1: 726; v1.0: 1,434; the sample
  has none); neither a couple nor a parent-aged member (v1.1: 1,388; v1.0: 9,125).
- **Clock-bound search in large parishes**: v1.1 105 (103 above 10,000 residents, plus 110661 and
  110665); the exact selection stopped on its time limit in 040905 and 051001.
- **The appended institutional residents are partial records**, and one (parish 090765) has four
  blank attributes.
- **One run (R = 1):** no across-run range and no rank claims.
- **The household links are modelled,** not observed.

**Parish quality without grades (from v1.1).** The quality table no longer grades parishes A, B
or C: the grades followed size, read 13 person tables where the release ruler reads 12, and moved
with the training seed. Each parish in `quality/` carries its size band, that band's reliability
note and its own error (`person_srmse_median`, the median over the 12 fitted person tables).
`fallback_geography` is gone (it always equalled `municipio`). `metadata.json` →
`quality_schema` states the rule, the run-to-run spread, and that one run (R = 1) supports no
ranking of parishes (DECISIONS §26 D1; doc 221). This carries into v1.2.0.

## v1.2: what the v1.2.0 national changes

The v1.2 national is `p15_national_v12` (realization finished 2026-12-04, passes and gates
finished 2026-12-11; doc 238 §1j), released as v1.2.0, dated 2026-12-11. It is a
new run with a new generator checkpoint (`d234_C2_s0_sel`, SHA-256
`d4eb4eb8f35fcff67a59c073e444f9431d8e3a2bad5423c034c87a97861ab210`). It does not patch any earlier
release. v1.1 figures below are v1.1's; v1.2 figures are measured on the v1.2 national unless the
row says otherwise.

| Item from v1.0 / v1.1 | In v1.1 | v1.2 change | Verification on v1.2 |
|---|---|---|---|
| **Too many people aged 90+** (2026-11-10 entry) | +8,424 (+6.9%) | **Fixed.** The residents of collective living quarters are generated inside the fit (DECISIONS §65), so the single-year age table is fitted on the resident population it counts (DECISIONS §63; doc 237 §1 row 6). | 90+ residents at the published counts on both test beds (doc 238 §1d); residents exact to INE 12381 in every cell of every parish (146,008 of 146,008). National: 122,108 residents aged 90+ against the census's 122,296 (−0.15%). |
| **Appended institutional residents are partial records**; one with four blank attributes | 146,008 appended, attributes copied from donors; 1 blank | **Replaced.** Each resident is generated by the model as a one-person unit with its INE 12381 institution type, exact by parish, sex, 5-year age group and type. Nothing is appended, copied or netted. | EXACT_GATE_V12: 146,008 published = 146,008 generated, 0 failing parishes. |
| **INE 12462 scored but not fitted** | median error 0.3336 / 0.2473 / 0.1514 / 0.0720 by size band | **Fitted** per parish inside the household choice; its published zeros become targets of zero (DECISIONS §64). | Median error 0.0637 / 0.0674 / 0.0235 / 0.0057 (under 500 / 500–2,000 / 2,000–10,000 / over 10,000 residents). Households left in its published-zero cells: not measured. |
| **Workplace and commuting not fitted per parish** | occupation 0.5697 / 0.3217 / 0.1957 / 0.1104; transport mode 2.6098 / 1.7349 / 1.2972 / 1.0217 | **Fitted** per parish after the household choice (arm c′; DECISIONS §64, §64a). | Median error by size band: occupation 0.0000 / 0.0161 / 0.0029 / 0.0006; industry 0.0000 / 0.0531 / 0.0088 / 0.0020; place of work 0.0824 / 0.0343 / 0.0135 / 0.0061; transport mode 0.0000 / 0.0747 / 0.0178 / 0.0026 (doc 238 §1j). The zeros under 500 residents are exact fits, not missing tables: all four tables are evaluated in all 882 of those parishes, and the generated workers match the published table exactly in 647 (occupation), 450 (industry) and 562 (transport mode), every one of them with published workers (at least 7). |
| **Two kinds of unusual family nucleus; mother–child gaps above 50** | 726; 1,388; 504 pairs | Not targeted. | 855 nuclei with no member aged 15+; 1,508 with neither a couple nor a parent-aged member; 563 mother–child pairs above 50 years (release gates). A little higher than v1.1. |
| **Small published cells not reproduced; clock-bound search** | about 39,000 cells; 105 parishes | Not targeted. | Published cells of 1 to 3 people left empty: 29,062 of 1.29 million (4.7% under 500 residents, 1.9% at 500–2,000, 0.4% above 2,000). 103 parishes stopped on the search's time budget, 102 of them above 10,000 residents, with lower error than their band's. |

**New in v1.2, declared:**
- **Cost under 500 residents.** Fitting 12462 inside the household choice costs the person tables
  in parishes under 500 residents: the person-12 median is 0.0850 against v1.1's 0.0840. From 500
  up v1.2 is better (0.0541 / 0.0096 / 0.0016 against 0.0563 / 0.0160 / 0.0069). In
  institution-heavy parishes of 500–2,000 persons the building-period table is worse on the test
  bed (doc 238 §1d).
- **Top-up bounds raised for the whole run.** The realizer's support top-up rounds 8 → 12
  (DECISIONS §67, after parish 090326) and its resident top-up rounds 6 → 12 (DECISIONS §68, after
  parish 091414). Parishes realized before each change were re-stamped to the new contract only
  after a probe under 12 reproduced a sample byte for byte and every parish's own record showed
  the old bound never reached (doc 238 §1g). One realize contract covers all 3,092 parishes; nothing
  was spliced.
- **091414** is the one parish under 500 persons outside the mid-run under-500 read (doc 238 §1f).
- **The household rows changed definition** (2026-12-11 entry above).
- **`collective_dwelling_type_code` is held** out of v1.2.0: generated, not published.
- **The census-attributes layer ships in v1.2.0** (`layers/census_attributes/`, CC BY-NC 4.0;
  source INE, Censos 2021, CC BY 4.0): 19 attributes for every one of the 10,339,177 persons,
  drawn by the doc 239 C+ model and tilted to INE's published tables (doc 240). The three
  country and arrival attributes are not reliable within a município (2026-12-11 entry above). The
  146,008 residents of collective living quarters carry the layer's attributes, but they are not
  validated on that population. The income layer ships later, with its own per-file licence in
  that release's `release.json`.

**Known limitations that remain in v1.2.0** (declared in the v1.2.0 model card): the cost under 500
residents above; the family-structure counts above; household relationships still off the sample
(v1.1's figures, not re-measured); small published cells not reproduced (29,062 cells of 1 to 3
people); clock-bound search (103 parishes, with lower error than their band's); one run (R = 1); the
household links are modelled; inference through a linked relative not measured by the privacy audit;
the census attributes `birth_country`, `arrival_period` and `abroad_country` not reliable within a
município.

## What belongs here

An erratum is required when a published artifact has:

- an incorrect value, label, file, checksum, or citation;
- a material omission from its quality, privacy, or provenance disclosure;
- a public query result that does not match the pinned release;
- a broken stable URL; or
- a source revision that changes the interpretation of the release.

Every entry must state:

| Field | Required content |
|---|---|
| Date | Date the problem was confirmed |
| Affected release | Exact release version and files or URLs |
| Severity | Documentation-only, display, data, quality, privacy, or provenance |
| Description | What was wrong and how it was detected |
| User impact | Which uses or claims may be affected |
| Resolution | Corrected documentation, patch release, withdrawal, or no change |
| Verification | How the correction was checked |

Published release files are immutable. A data correction creates a new patch
release; it does not silently replace an existing file at the same URL.

## Reporting a problem

Open a repository issue with the release version, affected file or permalink,
and enough detail to reproduce the discrepancy. Do not include personal or
restricted source microdata.

The companion [source revision policy](SOURCE_REVISION_POLICY.md) explains how
changes in INE source material are evaluated.
