# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.6.9-1.

Benchmark commit: `237c1f8720d5c5b1842cd9c43f6f3a15befd4446`.

Run: [50233869490-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/50233869490), 2026-12-18T05:56:58.839149+00:00.

**Median paired rendering ratio: 2.128×** (95% bootstrap interval 2.115–2.144×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `f1e1f74861f44732`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.008× | 1840.881 | 3688.997 | 166.683 | 317.893 |
| 2609.09123v1 | 24 | 1.816× | 1691.499 | 3073.230 | 40.166 | 49.332 |
| 2610.26067v1 | 16 | 3.379× | 2071.259 | 6987.354 | 48.247 | 57.022 |
| 2312.00752v2 | 36 | 1.883× | 413.699 | 774.067 | 69.071 | 69.502 |
| 2307.03109v9 | 45 | 1.917× | 354.243 | 671.213 | 55.581 | 70.429 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 147.948879 | 157.774490 | 158.081786 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000210 | 0.008332 | 0.011537 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000190 | 0.000220 | 0.000311 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 64.460864 | 624.576140 | 672.326858 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 290.425110 | 320.609473 | 329.721527 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000191 | 0.007441 | 0.015243 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000190 | 0.000201 | 0.001372 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 142.947969 | 1280.544283 | 1338.723801 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 21.063972 | 22.332169 | 22.378022 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000300 | 0.009765 | 0.119395 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 155.416505 | 168.621629 | 193.261039 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000190 | 0.000321 | 0.008273 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 13.280962 | 926.607671 | 993.177238 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 23.579076 | 31.858239 | 32.256992 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000301 | 0.009444 | 0.146886 |
| 2609.09123v1 | poppler | random | miss | 63 | 617.257603 | 772.704388 | 790.559602 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000301 | 0.000371 | 0.010586 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 26.867849 | 1117.243468 | 1205.595356 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 29.256759 | 36.010681 | 45.042724 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000190 | 0.003405 | 0.010015 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000180 | 0.000191 | 0.010296 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 64.937605 | 515.438251 | 605.170292 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 31.973596 | 33.403853 | 33.646471 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000190 | 0.004126 | 0.018738 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000181 | 0.000200 | 0.000331 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 235.903909 | 2110.965316 | 2228.723934 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 51.331999 | 53.332377 | 53.721132 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000351 | 0.009745 | 0.017276 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 15.964990 | 20.806384 | 24.740039 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000190 | 0.000401 | 0.011527 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 18.476623 | 24.573632 | 33.577498 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 43.760006 | 47.523640 | 50.274641 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000321 | 0.008603 | 0.015033 |
| 2312.00752v2 | poppler | random | miss | 191 | 33.988035 | 42.429619 | 52.368532 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000191 | 0.000331 | 0.010435 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 38.321212 | 43.021173 | 66.674892 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 34.848022 | 40.878946 | 46.034388 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000441 | 0.007311 | 0.150757 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 17.335266 | 22.296824 | 24.561235 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000191 | 0.000380 | 0.007070 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 14.991326 | 35.477414 | 43.839881 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 42.254985 | 53.437053 | 68.653691 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000391 | 0.007301 | 0.011207 |
| 2307.03109v9 | poppler | random | miss | 249 | 36.112781 | 41.545653 | 46.445419 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000300 | 0.000420 | 0.010136 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 33.546702 | 42.106952 | 59.230028 |

## Environment

```json
{
  "platform": "Linux-7.0.0-1024-azure-x86_64-with-glibc2.44",
  "machine": "x86_64",
  "cpu_model": "AMD EPYC 9V45 96-Core Processor",
  "logical_cpus": 4,
  "available_cpus": 4,
  "python": "3.14.10",
  "plugin_build": {},
  "protocol": "pdf-render-v1",
  "protocol_sha256": "8843c572bb81fb24fee3e7877bad432760f205c338332af06e938d80950fa7b2",
  "mupdf_package": {
    "name": "okular-mupdf-ng",
    "version": "okular-mupdf-ng 0.6.9-1",
    "plugin_sha256": "1d3310997b638b18b5d2fbdbadbe7092f2aa920261df3e3ddadd6badcc46d98d"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "237c1f8720d5c5b1842cd9c43f6f3a15befd4446",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.12.0",
    "okular": "okular 26.12.0",
    "compiler": "c++ (GCC) 16.2.1 20260810\nCopyright (C) 2026 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.",
    "mupdf": "okular-mupdf-ng 0.6.9-1"
  }
}
```

## Interpretation limits

Paired trials reduce host-speed noise, but CPU architectures can favor the backends differently. Graph lines group runs by CPU model and Poppler version; other environment and benchmark settings remain recorded in the reports. Bootstrap intervals resample whole paired trial scores; repeated pages are not independent samples of all PDFs. This is an offscreen rendering benchmark, not a GUI scrolling, memory, or visual-fidelity measurement. OS file caches are warm/uncontrolled. No performance merge gate is applied.

Okular warning-bearing trials: 150. See `summary.json` and `samples.jsonl.gz` for details.

Artifacts: [summary](summary.json), [raw trials](samples.jsonl.gz), [corpus manifest](corpus-manifest.json).
