# PDF backend benchmark

MuPDF-NG commit / package: [1be70c3af5ab](https://github.com/l4rzy/okular-mupdf-ng/commit/1be70c3af5ab2ebb58c86affb99606bc9c2f133b).

Benchmark commit: `91b22a9f61b3c7ecffa84e47ffbc441fb95d0d7c`.

Run: [45208821591-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/45208821591), 2026-11-23T16:17:28.698866+00:00.

**Median paired rendering ratio: 2.302×** (95% bootstrap interval 2.294–2.307×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `0a02f482364ee764`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.494× | 2821.408 | 7020.777 | 251.271 | 623.567 |
| 2609.09123v1 | 24 | 1.833× | 2866.774 | 5256.803 | 62.449 | 45.877 |
| 2610.26067v1 | 16 | 4.051× | 3285.554 | 13326.400 | 80.507 | 62.492 |
| 2312.00752v2 | 36 | 1.887× | 691.228 | 1295.891 | 113.520 | 78.826 |
| 2307.03109v9 | 45 | 1.846× | 615.762 | 1134.834 | 90.043 | 80.719 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 225.216405 | 229.338942 | 245.730052 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000681 | 0.006362 | 0.010700 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000361 | 0.000751 | 0.003647 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 97.957300 | 943.288492 | 1000.362632 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 614.124605 | 622.580363 | 623.136472 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000481 | 0.006372 | 0.007795 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000451 | 0.000702 | 0.020309 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 237.122676 | 2636.191695 | 2705.240015 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 37.071304 | 39.098848 | 39.121373 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000652 | 0.007785 | 0.093124 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 236.548190 | 252.468455 | 255.345216 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000361 | 0.000801 | 0.016721 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 21.424956 | 1699.377507 | 1767.975782 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 38.619810 | 39.995003 | 40.134110 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000621 | 0.007174 | 0.130674 |
| 2609.09123v1 | poppler | random | miss | 63 | 1069.035709 | 1356.682659 | 1389.816803 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000601 | 0.000711 | 0.006122 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 44.509901 | 1725.764897 | 1789.105467 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 53.512045 | 55.275675 | 66.416274 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000581 | 0.006633 | 0.015860 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000360 | 0.000731 | 0.000971 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 104.891202 | 794.127540 | 843.876477 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 54.497048 | 58.154971 | 58.525051 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000490 | 0.005871 | 0.022973 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000472 | 0.000591 | 0.001362 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 458.520618 | 3904.503328 | 4012.371025 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 89.219876 | 91.009352 | 91.554604 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000801 | 0.008587 | 0.012603 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 27.228928 | 34.450291 | 49.344870 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000381 | 0.000881 | 0.009648 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 31.375861 | 40.305899 | 46.083211 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 71.029957 | 74.357573 | 104.762037 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000721 | 0.007724 | 0.024246 |
| 2312.00752v2 | poppler | random | miss | 191 | 56.833124 | 70.877055 | 87.180511 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000521 | 0.000811 | 0.008065 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 65.214985 | 71.900896 | 117.977657 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 60.301042 | 62.130845 | 62.896742 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000932 | 0.008126 | 0.021009 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 30.940986 | 41.235304 | 59.026038 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000591 | 0.000962 | 0.029335 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 26.728073 | 60.352331 | 65.892325 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 68.018288 | 69.598209 | 70.289735 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000812 | 0.007634 | 0.011351 |
| 2307.03109v9 | poppler | random | miss | 249 | 62.133959 | 70.786183 | 87.934561 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000601 | 0.000772 | 0.015329 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 57.412494 | 73.452707 | 83.567458 |

## Environment

```json
{
  "platform": "Linux-7.0.0-1020-azure-x86_64-with-glibc2.44",
  "machine": "x86_64",
  "cpu_model": "AMD EPYC 7763 64-Core Processor",
  "logical_cpus": 4,
  "available_cpus": 4,
  "python": "3.14.10",
  "plugin_build": {
    "CMAKE_BUILD_TYPE": "Release",
    "CMAKE_CXX_COMPILER": "/usr/sbin/clang++",
    "DISABLE_WORKER_SANDBOX": "OFF",
    "ENABLE_BUILD_TREE_WORKER": "ON",
    "ENABLE_LTO": "ON",
    "ENABLE_MU_DEBUG": "OFF",
    "MUPDF_CJK_FALLBACK": "droidfull",
    "MUPDF_OPTIMIZED_BUILD": "ON",
    "USE_SYSTEM_MUPDF": "OFF"
  },
  "protocol": "pdf-render-v1",
  "protocol_sha256": "8843c572bb81fb24fee3e7877bad432760f205c338332af06e938d80950fa7b2",
  "mupdf_package": null,
  "source_commit": "1be70c3af5ab2ebb58c86affb99606bc9c2f133b",
  "source_dirty": false,
  "benchmark_commit": "91b22a9f61b3c7ecffa84e47ffbc441fb95d0d7c",
  "benchmark_dirty": false,
  "runner_image": "local",
  "runner_image_version": "local",
  "container_image": "archlinux:latest",
  "versions": {
    "poppler": "26.11.0",
    "okular": "okular 26.08.3",
    "compiler": "clang version 23.1.5\nTarget: x86_64-pc-linux-gnu\nThread model: posix\nInstalledDir: /usr/bin",
    "mupdf": "1.28.6"
  }
}
```

## Interpretation limits

Paired trials reduce host-speed noise, but CPU architectures can favor the backends differently. Graph lines group runs by CPU model and Poppler version; other environment and benchmark settings remain recorded in the reports. Bootstrap intervals resample whole paired trial scores; repeated pages are not independent samples of all PDFs. This is an offscreen rendering benchmark, not a GUI scrolling, memory, or visual-fidelity measurement. OS file caches are warm/uncontrolled. No performance merge gate is applied.

Okular warning-bearing trials: 150. See `summary.json` and `samples.jsonl.gz` for details.

Artifacts: [summary](summary.json), [raw trials](samples.jsonl.gz), [corpus manifest](corpus-manifest.json).
