# Rose Marie Pangborn Sensory Science Slides

This draft UC Davis Digital Collections package contains 17 slides from Box 1A, Sheet 16. They cover sensory evaluation scorecards, psychophysical graphs, and the design of experiments on butterfat in milk and sucrose in lemonade.

## Collection files

- `collection/pangborn.jsonld.json` contains the collection description and biographical text. The collection has a local thumbnail from slide 0017 and a FAST label service in `collection/pangborn/`.
- `items/pangborn_NNNN.jsonld.json` contains one item record per slide. The corresponding `items/pangborn_NNNN/` directory holds the exact `Pangborn_NNNN.tif` master and its adjacent JSON-LD sidecar. Each master has a primary scan and an embedded reduced-resolution preview.
- The local workspace contains the editable alt-text review workbook, an HTML reading copy, the source and output manifest, the structural audit, and an EZID request CSV keyed to the 17 items and the collection.

## Cataloging review

- The spreadsheet tab says “Box 1A, sheet 34.” Each populated Sheet cell says `16`, which also appears in all 17 titles. The draft uses Sheet 16 and retains the original tab name for provenance.
- The descriptions for `0007` and `0008` were transposed in the spreadsheet. `Pangborn_0007.tif` asks what strikes fear in the hearts of sensory scientists and answers “The Davis 20-point scale!” `Pangborn_0008.tif` contains the wine scorecard. The two item records reflect the scans and retain their respective slide numbers and filenames.
- Slide `0009` compares scoring systems and their point allocations. The notes about slide mounts for `0011`, `0012`, and `0016` are retained in the local manifest. The supplied scans show the slide content area.
- The draft uses a descriptive collection title. The source biography treats the separately cataloged [Rose Marie Pangborn Tribute Collection](https://library.ucdavis.edu/archives-and-special-collections/collection/rose-marie-pangborn-tribute-collection/) as related material. The workbook's backup tab includes a reference to [the Beckstoffer papers](https://library.ucdavis.edu/archives-and-special-collections/collection/beckstoffer-w-andrew-andy-papers/). The archival call number for the Pangborn slides remains unresolved.
- The draft preserves the catalog range `1955/1990`. Years shown in individual slides often identify cited works. Rights are unresolved for the collection and its items. Several slides cite or reproduce material from other works.

## Access and import review

Every TIFF and the collection thumbnail have visually checked short text alternatives in `schema:alternativeHeadline`. Item `schema:description` contains readable slide text or a detailed graph explanation, including axes, trends, and values where available. Counts estimated from the graph on slide 0012 are marked as estimates. Staff review is pending. [W3C guidance on complex images](https://www.w3.org/WAI/tutorials/images/complex/)

The local media-required audit verified 17 items, 18 binaries, and 37 JSON-LD files with zero structural errors. The 18 warnings are for unassigned ARKs. Staff must bind approved ARKs by stable key and perform the DAMS import.

Before making the DAMS collection public, test the actual collection, search results, item pages, image viewer, and download controls against the Title II web standard of WCAG 2.1 Level AA. Check that the image viewer exposes meaningful names for informative images and that a screen reader can reach and read the complete slide text. Check keyboard navigation, focus order and visibility, zoom and reflow, contrast, and the language assigned to the French source content on slide 0009. The checked-out DAMS viewer template contains an image element without an explicit `alt` attribute. Verify the behavior of the deployed viewer before signing off. [DOJ Title II web rule](https://www.ada.gov/resources/2024-03-08-web-rule/)
