# PDF backend benchmark

MuPDF-NG commit / package: okular-mupdf-ng 0.6.6-1.

Benchmark commit: `50750e658a1d4cfd486a1b8350941bcd9b2e24f3`.

Run: [47057018687-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/47057018687), 2026-12-03T07:40:42.086380+00:00.

**Median paired rendering ratio: 2.266×** (95% bootstrap interval 2.262–2.268×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `8e6eaf4315490467`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.427× | 2113.797 | 5133.108 | 177.139 | 451.175 |
| 2609.09123v1 | 24 | 1.860× | 1969.970 | 3665.618 | 39.898 | 33.287 |
| 2610.26067v1 | 16 | 3.595× | 2547.408 | 9158.282 | 53.018 | 45.242 |
| 2312.00752v2 | 36 | 1.928× | 476.000 | 914.498 | 74.406 | 54.546 |
| 2307.03109v9 | 45 | 1.905× | 428.090 | 815.538 | 60.463 | 55.989 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 158.855440 | 162.719379 | 162.929908 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000299 | 0.003624 | 0.004818 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000239 | 0.000333 | 0.001250 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 79.361868 | 696.886491 | 734.185050 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 444.476672 | 448.562618 | 452.757333 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000265 | 0.003726 | 0.008534 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000237 | 0.000280 | 0.001448 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 173.709070 | 1940.264501 | 1967.990787 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 22.013770 | 23.825929 | 24.317688 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000312 | 0.009453 | 0.097062 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 188.398837 | 199.142289 | 202.710827 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000237 | 0.000411 | 0.005363 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 15.429930 | 1098.642474 | 1117.850813 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 28.179502 | 28.680565 | 29.044908 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000321 | 0.009002 | 0.012949 |
| 2609.09123v1 | poppler | random | miss | 63 | 692.235717 | 864.312460 | 880.916078 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000305 | 0.000412 | 0.007895 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 32.989530 | 1262.344303 | 1314.147101 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 34.021082 | 35.315815 | 35.585579 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000291 | 0.003846 | 0.007652 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000233 | 0.000292 | 0.003690 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 78.373797 | 654.387778 | 668.802457 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 39.657388 | 40.514484 | 40.689039 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000257 | 0.003563 | 0.007842 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000233 | 0.000292 | 0.016989 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 307.173383 | 2687.950780 | 2716.434161 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 57.950948 | 59.504659 | 59.870445 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000344 | 0.003932 | 0.022301 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 18.684173 | 22.585411 | 24.329470 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000242 | 0.000379 | 0.004053 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 21.789702 | 28.013265 | 31.047498 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 49.668231 | 50.246266 | 50.310849 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000381 | 0.006165 | 0.007854 |
| 2312.00752v2 | poppler | random | miss | 191 | 41.161487 | 49.105362 | 50.994468 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000273 | 0.000394 | 0.006171 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 45.959187 | 49.866382 | 57.127964 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 40.610501 | 41.087457 | 41.321260 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000407 | 0.004154 | 0.005520 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 21.881565 | 27.999303 | 29.561097 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000266 | 0.000447 | 0.006059 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 18.276290 | 41.248231 | 43.996585 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 47.922981 | 51.860905 | 51.896440 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000411 | 0.005958 | 0.012585 |
| 2307.03109v9 | poppler | random | miss | 249 | 44.262388 | 50.644909 | 54.882194 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000318 | 0.000425 | 0.015841 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 41.415177 | 51.701520 | 62.863332 |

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
    "version": "okular-mupdf-ng 0.6.6-1",
    "plugin_sha256": "2e397d039472b91b19a85eb986f8e149e06045ad36bf803d2163bcb3e1886f3f"
  },
  "source_commit": null,
  "source_dirty": false,
  "benchmark_commit": "50750e658a1d4cfd486a1b8350941bcd9b2e24f3",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.11.0",
    "okular": "okular 26.08.3",
    "compiler": "c++ (GCC) 16.2.1 20260810\nCopyright (C) 2026 Free Software Foundation, Inc.\nThis is free software; see the source for copying conditions.  There is NO\nwarranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.",
    "mupdf": "okular-mupdf-ng 0.6.6-1"
  }
}
```

## Interpretation limits

Paired trials reduce host-speed noise, but CPU architectures can favor the backends differently. Graph lines group runs by CPU model and Poppler version; other environment and benchmark settings remain recorded in the reports. Bootstrap intervals resample whole paired trial scores; repeated pages are not independent samples of all PDFs. This is an offscreen rendering benchmark, not a GUI scrolling, memory, or visual-fidelity measurement. OS file caches are warm/uncontrolled. No performance merge gate is applied.

Okular warning-bearing trials: 150. See `summary.json` and `samples.jsonl.gz` for details.

Artifacts: [summary](summary.json), [raw trials](samples.jsonl.gz), [corpus manifest](corpus-manifest.json).
