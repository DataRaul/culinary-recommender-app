# BBQ R3 — bounded direct-source evidence recovery, 2026-12-13

Status: evidence candidate packet; not corpus admission or pilot PASS.

## Baseline and authority

Main generated state blob 486ad70a43944e6cac1a42cf09637e394d82cfbd; prior PR 446 and continuity-state barbecue CURRENT. Independent source counts chicken 6, brisket 8, ribs 5, fish 2, vegetables 4. Three completed syntheses remain untouched. Existing contract requires five independent lineages per leaf; existing replay validates previously discovered YouTube pointers, not new non-video sources. KC AGENTS.md and Atlas review boundary require claim-specific provenance, no automatic promotion. No YouTube Search or Data API calls, paid services, new credentials, public App or D1 changes.

## Reviewed alternative evidence (not counted)

| Leaf | Named lineage | Evidence and bounded observations | Disposition |
|---|---|---|---|
| Fish | Aitor Arregi / Elkano | https://www.bculinary.com/es/cursos-profesionales/cocina-producto-y-tecnica/pescado-a-la-parrilla-producto-y-territorio-por-aitor-arregi ; https://2021.sansebastiangastronomika.com/en/Magazine/Post/aitor-arregi ; https://www.lavanguardia.com/mediterranean/20240903/9909914/elkano-aitor-arregi-memory-father-basque-country-spain-restaurant-food-gastronomy-grill-getaria-fish.html . Named professional fish-grill educator; whole flatfish with skin retained, intense relatively short heat exposure with separation from embers. | Strong direct-source candidate; admission transport not implemented. |
| Fish | Bittor Arginzoniz / Etxebarri | https://www.the50.com/stories/News/victor-arguinzoniz-chefs-choice-award.html ; https://www.latimes.com/food/la-fo-0426-virbila-sidebar1-20140426-story.html ; https://cadenaser.com/euskadi/2026/07/02/el-mejor-parrillero-del-mundo-revela-el-error-que-casi-todos-cometen-al-hacer-una-barbacoa-radio-bilbao/ . Named independent grill specialist; heat control through embers and adjustable separation. | Candidate; exact fish-specific method and independent lineage still require full-text adjudication. |
| Fish | Rick Stein | https://www.sainsburysmagazine.co.uk/lifestyle/food/rick-stein-s-charcoal-grilled-fish-with-a-basque-vinaigrette ; https://www.nine.com.au/lifestyle/food/rick-stein-interview-cooking-mistake-barbeque-grill-seafood-20241011-p5ojtt.html . Named seafood chef, charcoal-grilled fish with acidic finish; discusses adjustable grill height. | Candidate; verify whether method is independently authored rather than derived from Elkano or other existing lineage. |
| Vegetables | Francis Mallmann | https://www.foodandwine.com/cooking-techniques/grilling/francis-mallmann-green-fire-cookbook-vegetables ; https://www.publishersweekly.com/9781648290725 ; https://hauteliving.com/2022/05/francis-mallmann-releases-latest-book-green-fire/712762/ . Named live-fire specialist with vegetable-specific published work. | Candidate; select exact conventional direct-grate vegetable method, excluding plancha-only, oven and buried cooking. |

These observations are qualitative, not safety endpoints, complete recipes or Spanish-authenticity claims. No source is counted twice based on publisher. No numeric values inferred. Search results and prior corpus evidence are insufficient for final semantic adjudication; full-text source verification remains necessary.

## Required next implementation

Extend the existing corpus admission path to explicitly distinguish independently sourced written technique evidence from YouTube candidate pointers; preserve existing evidence/lineage gates and immutable R3 ledgers. Validate exact identity, technique and independence for each added record. Retain all 25 unresolved historical occurrences until exact decisions are supported. Add deterministic tests for mixed source types, duplicate lineage, out-of-scope method, and fail-closed missing evidence. Complete fish and vegetable synthesis only after five independent qualified lineages each, all twelve axes with uncertainty, and separate official safety constraints. Run pinned quality protocol and required CI before merge. Reconcile continuity state after integration. Do not equate this evidence packet with implementation or clearance.

No scheduler changes. No canonical KC writes. No change in verified coverage (3/5).
