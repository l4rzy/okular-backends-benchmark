# MuPDF-NG vs PDFium benchmark history

Ratio = PDFium rendering time / MuPDF-NG rendering time; values above 1 favor MuPDF-NG. Opening and worker startup are excluded. Each PDF has equal weight.

<!-- pdfium-history:start -->
![MuPDF-NG vs PDFium rendering history](pdfium-trend.svg)

Lines group runs by CPU, PDFium library, corpus, and workload. Intervals describe within-run variability.

| Date | MuPDF-NG commit / package | PDFium commit | Median ratio (95% interval) | Repeats/PDF | Run |
|---|---|---|---:|---:|---|
| 2026-12-25 | okular-mupdf-ng 0.7.0-1 | [ef6b4a540735](https://github.com/l4rzy/okular-backend-pdfium/commit/ef6b4a5407357e694cc03f0d6a17e57017d0e74f) | 0.839× (0.834–0.843) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/51744242687) |
| 2026-12-25 | okular-mupdf-ng 0.7.0-1 | [ef6b4a540735](https://github.com/l4rzy/okular-backend-pdfium/commit/ef6b4a5407357e694cc03f0d6a17e57017d0e74f) | 0.762× (0.755–0.765) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/51738163769) |
| 2026-12-18 | okular-mupdf-ng 0.6.9-1 | [ef6b4a540735](https://github.com/l4rzy/okular-backend-pdfium/commit/ef6b4a5407357e694cc03f0d6a17e57017d0e74f) | 0.827× (0.820–0.831) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/50233869490) |
| 2026-12-16 | okular-mupdf-ng 0.6.8-1 | [ef6b4a540735](https://github.com/l4rzy/okular-backend-pdfium/commit/ef6b4a5407357e694cc03f0d6a17e57017d0e74f) | 0.879× (0.876–0.881) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/49731465937) |
| 2026-12-12 | okular-mupdf-ng 0.6.8-1 | [ef6b4a540735](https://github.com/l4rzy/okular-backend-pdfium/commit/ef6b4a5407357e694cc03f0d6a17e57017d0e74f) | 0.756× (0.749–0.765) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/48938419501) |
| 2026-12-06 | okular-mupdf-ng 0.6.7-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.884× (0.882–0.886) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/47619187263) |
| 2026-12-03 | okular-mupdf-ng 0.6.6-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.879× (0.878–0.882) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/47057018687) |
| 2026-11-23 | [1be70c3af5ab](https://github.com/l4rzy/okular-mupdf-ng/commit/1be70c3af5ab2ebb58c86affb99606bc9c2f133b) | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.920× (0.914–0.931) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/45213630750) |
| 2026-11-23 | [1be70c3af5ab](https://github.com/l4rzy/okular-mupdf-ng/commit/1be70c3af5ab2ebb58c86affb99606bc9c2f133b) | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.777× (0.774–0.780) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/45208821591) |
| 2026-11-21 | okular-mupdf-ng 0.6.5-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.843× (0.842–0.845) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/44864767601) |
| 2026-11-16 | okular-mupdf-ng 0.6.4-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.742× (0.739–0.745) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/43975757323) |
| 2026-11-16 | [0c2aca4cd5ed](https://github.com/l4rzy/okular-mupdf-ng/commit/0c2aca4cd5ed25f310e30c3a332f92971e2e18bc) | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.732× (0.728–0.734) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/43879235720) |
| 2026-11-15 | okular-mupdf-ng 0.6.4-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.791× (0.788–0.796) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/43747655757) |
| 2026-11-14 | okular-mupdf-ng 0.6.3-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.732× (0.730–0.734) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/43651081683) |
| 2026-11-14 | okular-mupdf-ng 0.6.3-1 | [9faa704a1051](https://github.com/l4rzy/okular-backend-pdfium/commit/9faa704a10511654cf5e38e2285a61167cd65947) | 0.734× (0.730–0.736) | 30 | [details](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/43649250177) |
<!-- pdfium-history:end -->

<!-- pdfium-latest:start -->
## Latest per-document results

Ratios are medians of paired trial ratios. Times are median milliseconds.

| PDF | Pages | PDFium / MuPDF-NG | MuPDF-NG render | PDFium render |
|---|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 0.922× | 1690.652 | 1553.299 |
| 2609.09123v1 | 24 | 0.923× | 1553.694 | 1438.207 |
| 2610.26067v1 | 16 | 0.791× | 1987.441 | 1572.282 |
| 2312.00752v2 | 36 | 0.728× | 363.000 | 263.779 |
| 2307.03109v9 | 45 | 0.839× | 324.568 | 272.151 |

Latest run: [51744242687-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/51744242687); PDFium library SHA-256 `340067b494c56e33cd99e952cb0f35e34b66e2bc5a92681b877ea3a54162c931`.
<!-- pdfium-latest:end -->
