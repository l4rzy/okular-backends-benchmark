# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.6.8-1.

Benchmark commit: `96212bbb1a15ad70c66d1d7a327db87df9be9e53`.

Run: [49731465937-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/49731465937), 2026-12-16T06:23:32.089798+00:00.

**Median paired rendering ratio: 2.179×** (95% bootstrap interval 2.174–2.182×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `8c1974ff7e143baf`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.086× | 2133.746 | 4455.980 | 178.968 | 372.711 |
| 2609.09123v1 | 24 | 1.791× | 1985.200 | 3552.035 | 40.639 | 51.534 |
| 2610.26067v1 | 16 | 3.358× | 2561.226 | 8599.432 | 53.408 | 63.999 |
| 2312.00752v2 | 36 | 1.992× | 474.916 | 944.679 | 74.425 | 73.215 |
| 2307.03109v9 | 45 | 1.964× | 427.050 | 836.912 | 60.507 | 74.522 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 160.811112 | 162.792612 | 163.623921 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000290 | 0.004652 | 0.018660 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000237 | 0.000294 | 0.001027 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 81.240520 | 697.968781 | 737.554205 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 348.497835 | 351.199599 | 352.013289 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000254 | 0.006074 | 0.008315 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000238 | 0.000286 | 0.001558 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 171.631414 | 1547.061960 | 1607.013903 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 22.480463 | 24.003205 | 24.274593 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000285 | 0.010304 | 0.094725 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 187.290765 | 202.554910 | 205.020238 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000235 | 0.000383 | 0.015342 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 15.784011 | 1101.575552 | 1131.378574 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 28.768744 | 29.041345 | 30.491271 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000314 | 0.008645 | 0.118128 |
| 2609.09123v1 | poppler | random | miss | 63 | 691.852717 | 861.114576 | 869.760916 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000301 | 0.000383 | 0.033387 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 33.723424 | 1281.397193 | 1327.462893 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 34.150971 | 35.836596 | 37.129242 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000273 | 0.004423 | 0.010174 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000233 | 0.000272 | 0.000329 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 79.701880 | 657.083061 | 670.188460 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 40.541219 | 41.666154 | 47.179454 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000246 | 0.005851 | 0.009343 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000235 | 0.000288 | 0.000388 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 296.236473 | 2595.451472 | 2647.127605 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 58.090132 | 59.604837 | 60.027983 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000326 | 0.003984 | 0.005056 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 18.462045 | 22.368460 | 24.589889 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000263 | 0.000400 | 0.004136 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 21.740972 | 27.908956 | 29.945143 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 50.968340 | 60.767845 | 62.645577 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000356 | 0.005903 | 0.009053 |
| 2312.00752v2 | poppler | random | miss | 191 | 41.843679 | 51.535755 | 55.445693 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000265 | 0.000375 | 0.005460 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 47.479732 | 51.808168 | 61.801087 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 40.615944 | 44.904226 | 50.954991 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000383 | 0.004098 | 0.021408 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 21.613090 | 27.704295 | 29.536581 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000252 | 0.000411 | 0.004226 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 18.202393 | 41.025616 | 52.366321 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 48.977478 | 50.862428 | 60.230056 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000397 | 0.006644 | 0.015206 |
| 2307.03109v9 | poppler | random | miss | 249 | 46.030461 | 52.376308 | 56.476963 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000300 | 0.000412 | 0.026255 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 42.443107 | 52.883326 | 62.452267 |

## Environment

```json
{
  "platform": "Linux-7.0.0-1018-aws-x86_64-with-glibc2.44",
  "machine": "x86_64",
  "cpu_model": "Intel(R) Xeon(R) 6975P-C",
  "logical_cpus": 4,
  "available_cpus": 4,
  "python": "3.14.10",
  "plugin_build": {},
  "protocol": "pdf-render-v1",
  "protocol_sha256": "8843c572bb81fb24fee3e7877bad432760f205c338332af06e938d80950fa7b2",
  "mupdf_package": {
    "name": "okular-mupdf-ng",
    "version": "okular-mupdf-ng 0.6.8-1",
    "plugin_sha256": "f1386e1cccc9ecf377ebe0716c20177f153f16bd30f42d83f7a7d8d6d8e33074"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "96212bbb1a15ad70c66d1d7a327db87df9be9e53",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.12.0",
    "okular": "okular 26.12.0",
    "compiler": "c++ (GCC) 16.2.1 20260810\nCopyright (C) 2026 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.",
    "mupdf": "okular-mupdf-ng 0.6.8-1"
  }
}
```

## Interpretation limits

Paired trials reduce host-speed noise, but CPU architectures can favor the backends differently. Graph lines group runs by CPU model and Poppler version; other environment and benchmark settings remain recorded in the reports. Bootstrap intervals resample whole paired trial scores; repeated pages are not independent samples of all PDFs. This is an offscreen rendering benchmark, not a GUI scrolling, memory, or visual-fidelity measurement. OS file caches are warm/uncontrolled. No performance merge gate is applied.

Okular warning-bearing trials: 150. See `summary.json` and `samples.jsonl.gz` for details.

Artifacts: [summary](summary.json), [raw trials](samples.jsonl.gz), [corpus manifest](corpus-manifest.json).
