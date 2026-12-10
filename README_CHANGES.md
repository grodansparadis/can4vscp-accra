# Changes in can4vscp-accra

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Documentation: removed docs/start.md, an old start page with broken links that was not in the menu
- Documentation and MDF (version 7): the count event is CLASS1.MEASUREMENT type 1, the alarm event is type 2 and the frequency value is an integer, as in the firmware
- Documentation: replaced dead links and restored missing pictures
- Fixed measurement float byte order (now MSB first) and class bit 8 (256, not 512).
- Fixed counter reload values, alarm bits, and decision-matrix CAN filters.
- Corrected spelling in firmware and documentation.
- Updated license to CERN (647b2be)
- Added terminator picture (bd5619b)
- Removed old manual (7b4a4b0)
- Fixed typo (f179838)
- Fixed link to firmware (db7ad30)
- Fixed link to issues (8e3e33b)
- Changed license to MIT (3c556c9)
- Fixed links to changed URLs (c737308)
- Fixed compiler configuration for old xc8 v1.21 (c510941)
- Renamed files to update to latest naming convention (3c4e233)
- Smaller VSCP logo on cover page (1cb9444)
- Old manual retired (1c5cbe0)
- Corrected MDF version (20ad795)
- Updated links to MDF files (a22b7a2)
- Added links to manual etc (0aba49e)
- Converted layout to kicad (86c3a28)
- Moved order in README (e135a34)
- Added OSHW images (d6b1c83)
- Added links to resources (813d428)
- Removed sidebar logo (98d62bc)
- Updated info about firmware update of modules (f656843)
- Formatted history (9e58926)
- Updated some links in the documentation (62de305)
- Added link to documentation (732d8e3)
- Added missing file (board layout) (3729854)
- Fixed path to schematics (c3ca213)
- Added .nojekyll (387252f)
- Fixed link that is wrong (0e39598)
- Set theme jekyll-theme-hacker (b0294e9)
- Set theme jekyll-theme-cayman (7037c39)
- Set theme jekyll-theme-cayman (cf589a2)
- Set theme jekyll-theme-cayman (c4efc4b)
- Converted docs to Markdown (Docsify) (1b398a2)
- Spelling (b8826aa)
- Updated can module (6e49265)
- Fixed faulty include file (cbbb345)
- Updated firmware (435315b)
- Fixed type (ba415ba)

## v1.0.4 - 2020-05-14

- Fixed problem with init on power up. Fixed seconds counting. (e99d4d5)
- Added binary files pointers (bedf173)
- Updated MDF with firmware pointers (520d6dd)
