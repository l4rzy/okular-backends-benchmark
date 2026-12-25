# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.7.0-1.

Benchmark commit: `acc42565db19c769f72d8718b61e05663cff4a42`.

Run: [51744242687-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/51744242687), 2026-12-25T07:20:03.041084+00:00.

**Median paired rendering ratio: 2.175×** (95% bootstrap interval 2.164–2.178×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `f1e1f74861f44732`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.022× | 1690.652 | 3394.205 | 153.402 | 292.381 |
| 2609.09123v1 | 24 | 1.827× | 1553.694 | 2838.910 | 34.871 | 44.112 |
| 2610.26067v1 | 16 | 3.436× | 1987.441 | 6827.384 | 45.591 | 54.724 |
| 2312.00752v2 | 36 | 1.984× | 363.000 | 723.214 | 62.994 | 64.405 |
| 2307.03109v9 | 45 | 1.933× | 324.568 | 626.227 | 50.782 | 65.501 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 137.324011 | 142.373974 | 143.931785 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000281 | 0.002674 | 0.025939 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000180 | 0.000191 | 0.000340 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 57.269766 | 587.143903 | 634.446832 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 268.035172 | 274.645736 | 276.606375 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000190 | 0.003205 | 0.007882 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000181 | 0.000200 | 0.010385 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 132.110637 | 1186.578081 | 1298.158314 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 18.673431 | 21.602627 | 22.525187 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000290 | 0.008623 | 0.114281 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 144.211410 | 158.446224 | 163.970897 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000180 | 0.000321 | 0.008874 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 11.701220 | 854.645969 | 914.412709 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 21.023639 | 22.074263 | 22.325297 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000300 | 0.008663 | 0.115423 |
| 2609.09123v1 | poppler | random | miss | 63 | 577.802236 | 721.938615 | 741.952454 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000290 | 0.000321 | 0.013460 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 24.167431 | 1023.514891 | 1112.184020 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 27.806611 | 29.835596 | 29.995870 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000190 | 0.003245 | 0.009705 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000180 | 0.000190 | 0.000220 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 62.496842 | 502.514109 | 582.852044 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 30.774425 | 32.433835 | 63.880224 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000181 | 0.003005 | 0.009635 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000180 | 0.000201 | 0.000491 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 230.186447 | 2070.243880 | 2174.595081 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 47.849266 | 49.729173 | 49.907934 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000350 | 0.003946 | 0.017446 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 13.894757 | 17.280615 | 18.604313 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000181 | 0.000351 | 0.018518 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 16.246502 | 22.165221 | 27.035839 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 41.087353 | 43.109272 | 50.892334 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000310 | 0.003906 | 0.007552 |
| 2312.00752v2 | poppler | random | miss | 191 | 32.238750 | 39.759422 | 50.913371 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000191 | 0.000320 | 0.011277 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 36.093239 | 40.377488 | 63.559614 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 32.029813 | 34.070996 | 40.746643 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000411 | 0.003915 | 0.005118 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 16.066123 | 20.968705 | 45.624896 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000190 | 0.000401 | 0.004276 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 13.730019 | 33.296185 | 43.125734 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 39.221958 | 39.596214 | 39.604072 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000380 | 0.003465 | 0.007621 |
| 2307.03109v9 | poppler | random | miss | 249 | 34.168431 | 41.006790 | 75.606805 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000290 | 0.000421 | 0.003104 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 31.420274 | 39.281871 | 67.648691 |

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
    "version": "okular-mupdf-ng 0.7.0-1",
    "plugin_sha256": "7d38b1c1bd26f177fa70bd3147068c4df811bfe15f98e0dc62d02ea5fa5e0367"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "acc42565db19c769f72d8718b61e05663cff4a42",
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
