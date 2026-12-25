# Okular Backends Benchmark

Benchmarks comparing the **[MuPDF-NG backend](https://github.com/l4rzy/okular-mupdf-ng)** with **[Okular’s official Poppler
backend](https://github.com/KDE/okular/tree/master/generators/poppler)**, using a versioned PDF corpus and tracking performance over time.

The separate [MuPDF-NG vs PDFium history](PDFIUM.md) is measured after the existing Poppler benchmark completes. The manual [packaged MuPDF-NG workflow](.github/workflows/benchmark-packaged.yml) installs MuPDF-NG from `home_23ro_Arch` and builds PDFium to benchmark against both Poppler and PDFium.

<!-- benchmark-history:start -->
## Backend performance history

![Paired rendering ratio over time](trend.svg)

Median ratio = Poppler / MuPDF-NG rendering time; **above 1 favors MuPDF-NG**. Opening and worker startup are excluded. Each PDF has equal weight. Lines group runs by CPU model and Poppler version. Intervals describe within-run variability, not hardware-independent uncertainty.

| Date | MuPDF-NG commit / package | Median ratio (95% interval) | Pairs/PDF | Report |
|---|---|---:|---:|---|
| 2026-12-25 | okular-mupdf-ng 0.7.0-1 | 2.175× (2.164–2.178) | 30 | [details](reports/package-7d38b1c1bd26f177fa70bd3147068c4df811bfe15f98e0dc62d02ea5fa5e0367/51744242687-1/report.md) |
| 2026-12-25 | okular-mupdf-ng 0.7.0-1 | 2.180× (2.155–2.188) | 30 | [details](reports/package-7d38b1c1bd26f177fa70bd3147068c4df811bfe15f98e0dc62d02ea5fa5e0367/51738163769-1/report.md) |
| 2026-12-18 | okular-mupdf-ng 0.6.9-1 | 2.128× (2.115–2.144) | 30 | [details](reports/package-1d3310997b638b18b5d2fbdbadbe7092f2aa920261df3e3ddadd6badcc46d98d/50233869490-1/report.md) |
| 2026-12-16 | okular-mupdf-ng 0.6.8-1 | 2.179× (2.174–2.182) | 30 | [details](reports/package-f1386e1cccc9ecf377ebe0716c20177f153f16bd30f42d83f7a7d8d6d8e33074/49731465937-1/report.md) |
| 2026-12-12 | okular-mupdf-ng 0.6.8-1 | 2.107× (2.101–2.119) | 30 | [details](reports/package-2cfab864df8c88b6d5e5465ec02a444c51fe584a83414d85c3569f420ad1a4dd/48938419501-1/report.md) |
| 2026-12-06 | okular-mupdf-ng 0.6.7-1 | 2.201× (2.194–2.203) | 30 | [details](reports/package-2c1fc7ac147aadbae0a068327682dd5e871fd0645929ce3ec9f2a0fb88064236/47619187263-1/report.md) |
| 2026-12-03 | okular-mupdf-ng 0.6.6-1 | 2.266× (2.262–2.268) | 30 | [details](reports/package-2e397d039472b91b19a85eb986f8e149e06045ad36bf803d2163bcb3e1886f3f/47057018687-1/report.md) |
| 2026-11-23 | [1be70c3af5ab](https://github.com/l4rzy/okular-mupdf-ng/commit/1be70c3af5ab2ebb58c86affb99606bc9c2f133b) | 2.282× (2.268–2.291) | 30 | [details](reports/1be70c3af5ab2ebb58c86affb99606bc9c2f133b/45213630750-1/report.md) |
| 2026-11-23 | [1be70c3af5ab](https://github.com/l4rzy/okular-mupdf-ng/commit/1be70c3af5ab2ebb58c86affb99606bc9c2f133b) | 2.302× (2.294–2.307) | 30 | [details](reports/1be70c3af5ab2ebb58c86affb99606bc9c2f133b/45208821591-1/report.md) |
| 2026-11-21 | okular-mupdf-ng 0.6.5-1 | 2.241× (2.235–2.246) | 30 | [details](reports/package-fcbeda5993cfa6b2d492f8169528b3763abd26438e624cd92557873534c8c093/44864767601-1/report.md) |
| 2026-11-16 | okular-mupdf-ng 0.6.4-1 | 2.214× (2.205–2.222) | 30 | [details](reports/package-a2ec04cd7edc9e648be6b97530f739938eb4c0f4239ee6f82417e34cdf2e57ee/43975757323-1/report.md) |
| 2026-11-16 | [0c2aca4cd5ed](https://github.com/l4rzy/okular-mupdf-ng/commit/0c2aca4cd5ed25f310e30c3a332f92971e2e18bc) | 2.048× (2.034–2.056) | 30 | [details](reports/0c2aca4cd5ed25f310e30c3a332f92971e2e18bc/43879235720-1/report.md) |
| 2026-11-15 | okular-mupdf-ng 0.6.4-1 | 2.092× (2.084–2.100) | 30 | [details](reports/package-509b88133744dd354b5ce74ee41bf5ab6ba61c352a1f84e17fdbfe1dce48825b/43747655757-1/report.md) |
| 2026-11-14 | okular-mupdf-ng 0.6.3-1 | 2.186× (2.180–2.193) | 30 | [details](reports/package-b19952a915905e8d56dd77e465494a42eb11f5ed7572a6192ef205e9c683774b/43651081683-1/report.md) |
| 2026-11-09 | [5173bb41e254](https://github.com/l4rzy/okular-mupdf-ng/commit/5173bb41e2547a625eb14c1428682a51abf8f31c) | 2.098× (2.094–2.102) | 30 | [details](reports/5173bb41e2547a625eb14c1428682a51abf8f31c/42630933393-1/report.md) |
| 2026-11-07 | [6605372dedb3](https://github.com/l4rzy/okular-mupdf-ng/commit/6605372dedb3bf14c8245b6a840d927e9a8e19d7) | 2.232× (2.219–2.236) | 30 | [details](reports/6605372dedb3bf14c8245b6a840d927e9a8e19d7/42337580678-1/report.md) |
| 2026-11-02 | [aafe97a17e70](https://github.com/l4rzy/okular-mupdf-ng/commit/aafe97a17e70c1a69ba44a30a64f728317764be0) | 2.250× (2.239–2.255) | 30 | [details](reports/aafe97a17e70c1a69ba44a30a64f728317764be0/41454854322-1/report.md) |
| 2026-11-02 | [aafe97a17e70](https://github.com/l4rzy/okular-mupdf-ng/commit/aafe97a17e70c1a69ba44a30a64f728317764be0) | 2.236× (2.233–2.242) | 30 | [details](reports/aafe97a17e70c1a69ba44a30a64f728317764be0/41363436621-1/report.md) |
| 2026-10-30 | [b94a3ad12c2d](https://github.com/l4rzy/okular-mupdf-ng/commit/b94a3ad12c2d71bd6b09c3b9db9955bd7e03c240) | 2.234× (2.231–2.243) | 30 | [details](reports/b94a3ad12c2d71bd6b09c3b9db9955bd7e03c240/40991003023-1/report.md) |
| 2026-10-29 | [901e4c7046a2](https://github.com/l4rzy/okular-mupdf-ng/commit/901e4c7046a271c447e827f89e52120a71f249fa) | 2.147× (2.132–2.156) | 20 | [details](reports/901e4c7046a271c447e827f89e52120a71f249fa/40823113502-1/report.md) |
| 2026-10-28 | [a277ab1c5922](https://github.com/l4rzy/okular-mupdf-ng/commit/a277ab1c5922f3c941ac35f25cdbcfd3e986244a) | 2.229× (2.221–2.236) | 30 | [details](reports/a277ab1c5922f3c941ac35f25cdbcfd3e986244a/40748151792-1/report.md) |
| 2026-10-27 | [c009bf850cb1](https://github.com/l4rzy/okular-mupdf-ng/commit/c009bf850cb10fb85ee4d5dea6db2f774085bc89) | 2.214× (2.209–2.227) | 30 | [details](reports/c009bf850cb10fb85ee4d5dea6db2f774085bc89/40444225258-1/report.md) |
| 2026-10-26 | [fe1e49a3aef7](https://github.com/l4rzy/okular-mupdf-ng/commit/fe1e49a3aef7d3dc080155190f3a5d95de37adcb) | 2.248× (2.245–2.259) | 30 | [details](reports/fe1e49a3aef7d3dc080155190f3a5d95de37adcb/40313897634-1/report.md) |
| 2026-10-26 | [fe1e49a3aef7](https://github.com/l4rzy/okular-mupdf-ng/commit/fe1e49a3aef7d3dc080155190f3a5d95de37adcb) | 2.246× (2.234–2.259) | 20 | [details](reports/fe1e49a3aef7d3dc080155190f3a5d95de37adcb/40267419123-1/report.md) |
| 2026-10-26 | [38b3be7377a6](https://github.com/l4rzy/okular-mupdf-ng/commit/38b3be7377a60d08ff61efdde29c5e174398d413) | 2.224× (2.213–2.233) | 20 | [details](reports/38b3be7377a60d08ff61efdde29c5e174398d413/40264209914-1/report.md) |
| 2026-10-25 | [719a45dc838b](https://github.com/l4rzy/okular-mupdf-ng/commit/719a45dc838b57fb452312596f02749590f241e4) | 2.288× (2.284–2.291) | 30 | [details](reports/719a45dc838b57fb452312596f02749590f241e4/40234409410-1/report.md) |
| 2026-10-25 | [90636515fd15](https://github.com/l4rzy/okular-mupdf-ng/commit/90636515fd158d7a8662bfd1a82497d853e0f5a7) | 2.455× (2.453–2.462) | 20 | [details](reports/90636515fd158d7a8662bfd1a82497d853e0f5a7/40216383522-1/report.md) |
| 2026-10-25 | [fee75c813b74](https://github.com/l4rzy/okular-mupdf-ng/commit/fee75c813b7455a2607915a7115f74ddc5972d59) | 2.260× (2.257–2.263) | 30 | [details](reports/fee75c813b7455a2607915a7115f74ddc5972d59/40203127246-1/report.md) |
| 2026-10-25 | [fee75c813b74](https://github.com/l4rzy/okular-mupdf-ng/commit/fee75c813b7455a2607915a7115f74ddc5972d59) | 2.433× (2.428–2.435) | 20 | [details](reports/fee75c813b7455a2607915a7115f74ddc5972d59/40177805050-1/report.md) |

The latest 50 runs are listed here; all detailed reports remain under `reports/`.
<!-- benchmark-history:end -->

## Corpus v1

Five unmodified arXiv PDFs cover graphics, equations, and dense text and tables.
Versions and hashes are pinned in [the manifest](corpus/manifest.json).
See [CREDITS.md](CREDITS.md) for paper details, attribution, and CC BY 4.0 licenses.
Keep corpus v1 unchanged; additions or replacements require a new version.

Verify the PDFs:

```sh
sha256sum --check corpus/SHA256SUMS
```

## Run benchmarks

Build MuPDF-NG separately, then run `make bench`. See the
[setup and methodology](bench/README.md) for dependencies and options.

CI runs weekly on Mondays at 05:23 UTC or manually through
**Actions → PDF backend benchmark**. Reports and raw samples are saved in
[reports/](reports/).

## License

The harness and automation use [GPL-3.0-or-later](COPYING). Papers use CC BY 4.0;
retain the attribution in [CREDITS.md](CREDITS.md) and original license notices
when redistributing them.
