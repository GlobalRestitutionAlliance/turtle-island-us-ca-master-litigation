# California Master Litigation - U.S. Domestic BW-Testing Vectors

[![Integrity Verification](https://github.com/GlobalRestitutionAlliance/turtle-island-us-ca-master-litigation/actions/workflows/integrity-verification.yml/badge.svg)](https://github.com/GlobalRestitutionAlliance/turtle-island-us-ca-master-litigation/actions/workflows/integrity-verification.yml)
[![Decentralized Mirror Sync](https://github.com/GlobalRestitutionAlliance/turtle-island-us-ca-master-litigation/actions/workflows/mirror-sync.yml/badge.svg)](https://github.com/GlobalRestitutionAlliance/turtle-island-us-ca-master-litigation/actions/workflows/mirror-sync.yml)

**Repo class:** State master-litigation repository (one per state; event-level work lives as vectors inside, never as standalone repos).
**Generated:** 2026-12-22
**Status:** SCAFFOLD - all vectors RESEARCH_QUEUE / PENDING_PRIMARY_SOURCE. No fabricated citations.
**Template reference:** Vector schema adapts the LATIN_AMERICA/US_CU_CUBA field vocabulary with honest-status fields (no archival locators, hashes, or VERIFIED claims until primary capture); domestic scaffold per .opencode/bolster_domestic.py conventions.
**Remote:** `GlobalRestitutionAlliance/turtle-island-us-ca-master-litigation` (public)
**Release:** v1.2.0

## Program background (secondary source, unverified)

Following World War II, the U.S. offensive biological-warfare program at Camp
Detrick conducted more than 200 secret domestic field tests to assess national
vulnerabilities to biological attack. An October 1948 report by Ira Baldwin - Camp Detrick's
scientific director during World War II, then teaching at the University of
Wisconsin and advising the government - posited the U.S. was "particularly vulnerable"
to enemy release of biological agents in American cities; the Army's Chemical
Corps responded by creating a Special Operations Division at Camp Detrick.
Tests ran from the August 1949 Pentagon infiltration through the 1953 St. Jo
Program mock anthrax attacks, the post-1957 Large Area Concept aerial
dispersal experiments, and open-air tests at Washington National Airport
(1965) and the New York City subway (1966). President Nixon terminated the
offensive BW program in 1969; the American public did not learn of the testing
until 1977.

**Source of record for this scaffold:** PBS American Experience - "Secret Testing in the United States" (https://www.pbs.org/wgbh/americanexperience/features/weapon-secret-testing/) - accessed
2026-12-22. Secondary source only; every vector below remains
PENDING_PRIMARY_SOURCE until primary records (NARA / DoD / Army Chemical Corps
holdings) are located, captured, and hashed. No archive identifiers, docket
numbers, or citations have been fabricated.

## Vectors in this repository (8 state-specific)

> Count reconciliation: 8 state-specific + 3 program-context = 11 total index entries. Cross-repository vector links are qualified by the `linked_vector_repos` header map in the vector-index files.

- `CA-VEC-0001` (1950-09) San Francisco Bay Serratia marcescens dispersal test
- `CA-VEC-0002` (1950-1951 (death approx. six months after the September 1950 test)) Edward Nevin - alleged test-linked death (nosocomial infection)
- `CA-VEC-0003` (1981) Nevin relatives lawsuit against the U.S. government (filed 1981) - causation failure in domestic BW-test litigation

### Additive report-derived leads (2026-12-22, second commit)

- `CA-VEC-0004` (1950-09 (eight days per KQED excerpt)) Operation Sea-Spray - eight-day September 1950 Bay Area dispersal campaign (detail)
- `CA-VEC-0005` (1950-1951) Stanford Hospital Serratia marcescens infection cluster after Operation Sea-Spray
- `CA-VEC-0006` (1981 and after (appellate dates TBC)) Nevin litigation - appellate chain, immunity defense, and expert strain-match argument
- `CA-VEC-0007` (1977 (study span 1950-1977)) Farmer/CDC 1977 strain-typing investigation of the test Serratia marcescens isolate
- `CA-VEC-0008` (1968-10-16) Edwards AFB, California - Serratia test of 16 October 1968 (last of the documented non-public-domain series)

### Program-context leads (tagged PROGRAM_CONTEXT, not state-specific)

- `PROG-CTX-0001` (1977-03) Army report publicized March 1977: 239 open-air BW tests between WWII and 1969
- `PROG-CTX-0002` (1977-03-08 / 1977-05-23) Congressional hearings of 8 March and 23 May 1977: public-domain vs non-public-domain Serratia test ranges
- `PROG-CTX-0003` (1945-10-02) 2 October 1945 Camp Detrick human-exposure experiment (Captain Tom Paine)

## Repository documents

- [`MANIFESTO.md`](MANIFESTO.md) - framework manifesto, program summary, guardrails
- [`GOVERNANCE.md`](GOVERNANCE.md) - council, registry status, evidentiary standards
- [`Master_Armory_Manifest.md`](Master_Armory_Manifest.md) - computed inventory (no instruments asserted)
- [`Master_Chain_of_Custody_Log.md`](Master_Chain_of_Custody_Log.md) - build ledger (`SCAFFOLD_LOGGED`)
- [`Expansion_and_Audit_Log.md`](Expansion_and_Audit_Log.md) - version history
- [`CONTRIBUTING.md`](CONTRIBUTING.md) / [`SECURITY.md`](SECURITY.md) / [`LICENSE.md`](LICENSE.md)
- `.github/` - CODEOWNERS, PR template, issue templates, integrity + mirror-sync CI

## Guardrails

- No fabrication: no invented citations, docket numbers, archival IDs, or quotes.
- Web/secondary captures remain unverified until primary artifacts are hashed (Phase F/G of the replication playbook).
- Legal conclusions require qualified counsel sign-off (Phase H).
