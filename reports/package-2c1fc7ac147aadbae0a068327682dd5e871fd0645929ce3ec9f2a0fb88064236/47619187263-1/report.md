# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.6.7-1.

Benchmark commit: `dc47f0656a40b5f64f5a4cd472b2691b4a33408e`.

Run: [47619187263-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/47619187263), 2026-12-06T07:02:52.740581+00:00.

**Median paired rendering ratio: 2.201×** (95% bootstrap interval 2.194–2.203×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `8e6eaf4315490467`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.391× | 2159.245 | 5159.257 | 182.082 | 453.977 |
| 2609.09123v1 | 24 | 1.853× | 2001.425 | 3705.476 | 41.615 | 34.218 |
| 2610.26067v1 | 16 | 3.590× | 2572.828 | 9226.468 | 54.375 | 46.236 |
| 2312.00752v2 | 36 | 1.814× | 520.643 | 942.457 | 76.302 | 56.118 |
| 2307.03109v9 | 45 | 1.784× | 469.276 | 834.313 | 62.206 | 57.257 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 163.152310 | 171.909845 | 174.669223 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000285 | 0.008522 | 0.012491 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000233 | 0.000286 | 0.001324 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 81.727655 | 701.366955 | 742.578146 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 447.149022 | 461.814084 | 466.882964 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000264 | 0.008436 | 0.036559 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000233 | 0.000274 | 0.029339 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 176.809639 | 1941.026434 | 1968.681252 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 22.891667 | 28.511881 | 28.634158 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000313 | 0.010803 | 0.102425 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 187.567717 | 201.931985 | 205.976152 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000247 | 0.000477 | 0.011667 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 16.394578 | 1104.604306 | 1131.941347 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 29.023347 | 30.199328 | 30.544066 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000320 | 0.009535 | 0.123810 |
| 2609.09123v1 | poppler | random | miss | 63 | 693.439003 | 866.414066 | 900.585345 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000313 | 0.000392 | 0.009465 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 33.577140 | 1277.053604 | 1329.879969 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 34.697893 | 35.832607 | 35.929864 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000268 | 0.006151 | 0.011049 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000234 | 0.000282 | 0.001380 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 79.947361 | 659.048539 | 680.321686 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 40.571331 | 41.209047 | 42.192718 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000257 | 0.006504 | 0.009741 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000235 | 0.000280 | 0.001605 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 309.754749 | 2707.168665 | 2768.390651 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 59.080149 | 60.019509 | 63.317931 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000368 | 0.010120 | 0.023000 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 20.605477 | 24.860176 | 27.626975 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000250 | 0.000486 | 0.018167 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 23.882706 | 30.417788 | 36.007848 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 51.128619 | 52.052492 | 52.967065 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000396 | 0.009918 | 0.024276 |
| 2312.00752v2 | poppler | random | miss | 191 | 42.065511 | 50.928153 | 52.109372 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000273 | 0.000408 | 0.010634 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 47.502649 | 51.385218 | 56.886526 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 41.497222 | 42.320007 | 43.855302 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000441 | 0.010371 | 0.027975 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 24.309648 | 30.878444 | 32.692472 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000277 | 0.001033 | 0.012652 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 20.607112 | 43.705226 | 48.045745 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 49.005145 | 50.918689 | 52.800917 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000428 | 0.009926 | 0.033513 |
| 2307.03109v9 | poppler | random | miss | 249 | 45.268770 | 52.001514 | 60.752661 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000322 | 0.000425 | 0.010591 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 42.320846 | 53.103234 | 56.569459 |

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
    "version": "okular-mupdf-ng 0.6.7-1",
    "plugin_sha256": "2c1fc7ac147aadbae0a068327682dd5e871fd0645929ce3ec9f2a0fb88064236"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "dc47f0656a40b5f64f5a4cd472b2691b4a33408e",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.11.0",
    "okular": "okular 26.08.3",
    "compiler": "c++ (GCC) 16.2.1 20260810\nCopyright (C) 2026 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.",
    "mupdf": "okular-mupdf-ng 0.6.7-1"
  }
}
```

## Interpretation limits

Paired trials reduce host-speed noise, but CPU architectures can favor the backends differently. Graph lines group runs by CPU model and Poppler version; other environment and benchmark settings remain recorded in the reports. Bootstrap intervals resample whole paired trial scores; repeated pages are not independent samples of all PDFs. This is an offscreen rendering benchmark, not a GUI scrolling, memory, or visual-fidelity measurement. OS file caches are warm/uncontrolled. No performance merge gate is applied.

Okular warning-bearing trials: 150. See `summary.json` and `samples.jsonl.gz` for details.

Artifacts: [summary](summary.json), [raw trials](samples.jsonl.gz), [corpus manifest](corpus-manifest.json).
