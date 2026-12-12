# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.6.8-1.

Benchmark commit: `6198b2be27d646816190afb97dd053c07d192cbf`.

Run: [48938419501-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/48938419501), 2026-12-12T06:15:10.947176+00:00.

**Median paired rendering ratio: 2.107×** (95% bootstrap interval 2.101–2.119×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `1353939bbd464232`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.321× | 2474.028 | 5731.516 | 217.426 | 529.947 |
| 2609.09123v1 | 24 | 1.781× | 2338.521 | 4161.500 | 52.390 | 54.249 |
| 2610.26067v1 | 16 | 3.517× | 2953.376 | 10370.431 | 64.582 | 66.761 |
| 2312.00752v2 | 36 | 1.730× | 578.551 | 998.161 | 89.594 | 78.887 |
| 2307.03109v9 | 45 | 1.679× | 526.885 | 880.803 | 73.308 | 80.668 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 193.923102 | 207.930073 | 216.283621 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000420 | 0.008042 | 0.011637 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000260 | 0.000511 | 0.000821 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 87.799868 | 815.266006 | 854.082768 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 504.573343 | 525.027288 | 538.664050 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000241 | 0.006190 | 0.135593 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000240 | 0.000260 | 0.017927 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 193.307573 | 2169.939619 | 2217.886215 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 29.175699 | 30.401170 | 38.304216 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000420 | 0.009505 | 0.019740 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 217.986527 | 231.292897 | 234.951350 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000240 | 0.000481 | 0.007862 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 20.113842 | 1249.791506 | 1322.075759 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 30.355821 | 32.045134 | 32.561015 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000411 | 0.007982 | 0.141022 |
| 2609.09123v1 | poppler | random | miss | 63 | 832.782154 | 1025.976660 | 1046.434708 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000250 | 0.000471 | 0.008373 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 35.112561 | 1417.388984 | 1515.898726 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 40.786981 | 43.696233 | 45.556796 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000411 | 0.005939 | 0.010406 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000240 | 0.000280 | 0.000791 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 92.237798 | 739.354666 | 811.351956 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 43.009417 | 52.545032 | 54.719635 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000241 | 0.005869 | 0.012849 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000240 | 0.000261 | 0.002764 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 346.385205 | 3033.481364 | 3124.867730 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 68.779984 | 70.865048 | 90.886843 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000491 | 0.009384 | 0.010756 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 22.695369 | 28.403930 | 38.111897 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000400 | 0.000521 | 0.009915 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 26.335904 | 34.201087 | 40.961795 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 55.332750 | 57.056669 | 66.033102 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000471 | 0.007241 | 0.019970 |
| 2312.00752v2 | poppler | random | miss | 191 | 43.908569 | 53.857375 | 67.724083 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000405 | 0.000501 | 0.007852 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 50.110318 | 54.837512 | 75.825186 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 47.623525 | 49.081927 | 49.305552 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000511 | 0.009734 | 0.011097 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 26.687304 | 34.718748 | 43.365960 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000411 | 0.000581 | 0.010856 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 23.114020 | 48.575210 | 51.642661 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 53.042523 | 53.955783 | 61.961170 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000511 | 0.007491 | 0.021452 |
| 2307.03109v9 | poppler | random | miss | 249 | 48.178630 | 54.675100 | 78.820793 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000420 | 0.000520 | 0.008122 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 44.406966 | 56.689681 | 75.542834 |

## Environment

```json
{
  "platform": "Linux-7.0.0-1020-azure-x86_64-with-glibc2.44",
  "machine": "x86_64",
  "cpu_model": "AMD EPYC 9V74 80-Core Processor",
  "logical_cpus": 4,
  "available_cpus": 4,
  "python": "3.14.10",
  "plugin_build": {},
  "protocol": "pdf-render-v1",
  "protocol_sha256": "8843c572bb81fb24fee3e7877bad432760f205c338332af06e938d80950fa7b2",
  "mupdf_package": {
    "name": "okular-mupdf-ng",
    "version": "okular-mupdf-ng 0.6.8-1",
    "plugin_sha256": "2cfab864df8c88b6d5e5465ec02a444c51fe584a83414d85c3569f420ad1a4dd"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "6198b2be27d646816190afb97dd053c07d192cbf",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.11.0",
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
