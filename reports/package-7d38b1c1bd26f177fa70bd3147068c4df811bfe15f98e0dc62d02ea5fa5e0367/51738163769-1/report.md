# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.7.0-1.

Benchmark commit: `2c49a816635ff2bf268d6dcc7837d295c38dfd0f`.

Run: [51738163769-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/51738163769), 2026-12-25T06:44:38.038750+00:00.

**Median paired rendering ratio: 2.180×** (95% bootstrap interval 2.155–2.188×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `d1f7388e5e0c1b37`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.071× | 2898.933 | 6010.668 | 252.316 | 494.547 |
| 2609.09123v1 | 24 | 1.858× | 2685.262 | 4987.797 | 58.748 | 70.355 |
| 2610.26067v1 | 16 | 3.659× | 3385.592 | 12350.737 | 76.571 | 86.527 |
| 2312.00752v2 | 36 | 1.894× | 699.645 | 1322.742 | 107.413 | 104.563 |
| 2307.03109v9 | 45 | 1.850× | 625.588 | 1151.678 | 86.670 | 107.006 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 227.629191 | 258.684288 | 279.038969 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000671 | 0.006401 | 0.020168 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000351 | 0.000681 | 0.000912 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 102.788756 | 968.545797 | 1011.019328 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 460.142401 | 466.969437 | 510.539890 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000441 | 0.005581 | 0.131206 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000431 | 0.000491 | 0.001302 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 237.171268 | 2056.609394 | 2110.755075 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 34.078523 | 35.859226 | 45.435428 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000591 | 0.007333 | 0.089518 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 247.935020 | 259.041876 | 262.933619 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000341 | 0.000741 | 0.006522 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 22.703778 | 1468.558971 | 1538.089289 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 38.266307 | 41.138321 | 41.950489 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000612 | 0.006693 | 0.109716 |
| 2609.09123v1 | poppler | random | miss | 63 | 1048.112515 | 1372.964832 | 1683.966941 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000451 | 0.000751 | 0.018424 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 44.664832 | 1659.443337 | 1793.740116 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 50.468800 | 52.853422 | 53.142948 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000381 | 0.005451 | 0.016090 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000350 | 0.000391 | 0.000891 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 108.339645 | 832.332369 | 876.222192 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 53.965171 | 55.467721 | 57.928703 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000441 | 0.005100 | 0.006742 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000421 | 0.000711 | 0.004569 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 433.278164 | 3710.891939 | 3832.136270 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 84.345478 | 103.503731 | 103.995928 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000831 | 0.008185 | 0.029686 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 27.574982 | 33.851840 | 35.930056 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000361 | 0.000882 | 0.006733 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 32.120119 | 42.285672 | 52.786513 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 72.298132 | 75.037072 | 87.844056 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000671 | 0.006612 | 0.129884 |
| 2312.00752v2 | poppler | random | miss | 191 | 57.386973 | 72.890570 | 100.174952 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000471 | 0.000722 | 0.026339 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 66.626464 | 74.576093 | 105.466216 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 57.714485 | 70.633888 | 75.047494 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000912 | 0.007364 | 0.019567 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 31.449758 | 41.422994 | 52.138523 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000361 | 0.000892 | 0.007555 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 27.556109 | 59.181377 | 89.140702 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 69.337546 | 76.782859 | 84.967410 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000701 | 0.006633 | 0.029505 |
| 2307.03109v9 | poppler | random | miss | 249 | 62.531159 | 72.052087 | 83.002291 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000571 | 0.000702 | 0.016912 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 58.295390 | 74.950677 | 118.113989 |

## Environment

```json
{
  "platform": "Linux-7.0.0-1024-azure-x86_64-with-glibc2.44",
  "machine": "x86_64",
  "cpu_model": "AMD EPYC 7763 64-Core Processor",
  "logical_cpus": 4,
  "available_cpus": 4,
  "python": "3.14.10",
  "plugin_build": {},
  "protocol": "pdf-render-v1",
  "protocol_sha256": "8843c572bb81fb24fee3e7877bad432760f205c338332af06e938d80950fa7b2",
  "mupdf_package": {
    "name": "okular-mupdf-ng",
    "version": "okular-mupdf-ng 0.7.0-1",
    "plugin_sha256": "7d38b1c1bd26f177fa70bd3147068c4df811bfe15f98e0dc62d02ea5fa5e0367"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "2c49a816635ff2bf268d6dcc7837d295c38dfd0f",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.12.0",
    "okular": "okular 26.12.0",
    "compiler": "c++ (GCC) 16.2.1 20260810\nCopyright (C) 2026 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.",
    "mupdf": "okular-mupdf-ng 0.7.0-1"
  }
}
```

## Interpretation limits

Paired trials reduce host-speed noise, but CPU architectures can favor the backends differently. Graph lines group runs by CPU model and Poppler version; other environment and benchmark settings remain recorded in the reports. Bootstrap intervals resample whole paired trial scores; repeated pages are not independent samples of all PDFs. This is an offscreen rendering benchmark, not a GUI scrolling, memory, or visual-fidelity measurement. OS file caches are warm/uncontrolled. No performance merge gate is applied.

Okular warning-bearing trials: 150. See `summary.json` and `samples.jsonl.gz` for details.

Artifacts: [summary](summary.json), [raw trials](samples.jsonl.gz), [corpus manifest](corpus-manifest.json).
