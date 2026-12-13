# PetroLab website static QA — 10 December 2026

Build: PetroLab + CJ46 v0.1.63

## Checks performed
| Check | Result |
|---|---|
| Homepage begins with HTML5 doctype | PASS |
| PetroLab navigation and content retained | PASS (source layout preserved) |
| Offshore simulator payload replaced with CJ46 v0.1.63 | PASS (decompressed payload byte-equals master candidate) |
| Direct offshore simulator file matches master candidate | PASS |
| Existing onshore simulator extracted and retained | PASS |
| Direct simulator fallback path present | PASS |
| Homepage inline JavaScript syntax (`node --check`) | PASS |
| ZIP archive integrity | PASS |

## Not tested / not claimed
- No live website deployment has been performed.
- No GitHub repository was modified.
- No real browser rendering or WebGL runtime test was performed on this assembled website.
- No Android or desktop device test of the hosted URL was performed.
- No engineering validation of the illustrative rig model was performed.

## Release status
Static package assembled. Hosting and device/browser acceptance tests remain open.