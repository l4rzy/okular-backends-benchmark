# PDF backend benchmark

MuPDF-NG commit / package: [1be70c3af5ab](https://github.com/l4rzy/okular-mupdf-ng/commit/1be70c3af5ab2ebb58c86affb99606bc9c2f133b).

Benchmark commit: `91b22a9f61b3c7ecffa84e47ffbc441fb95d0d7c`.

Run: [45213630750-1](https://github.com/l4rzy/okular-backends-benchmark/actions/runs/45213630750), 2026-11-23T16:50:46.322235+00:00.

**Median paired rendering ratio: 2.282×** (95% bootstrap interval 2.268–2.291×).

Ratio = Poppler time / MuPDF-NG time; above 1 favors MuPDF-NG. Each trial uses the geometric mean of document ratios, giving each PDF equal weight. The headline is the median of those trial scores. The primary workload sums first-page and sequential-render request times, excluding document opening and worker startup. The worker stays alive for all requests in a trial.

MuPDF-NG uses **Relaxed sandbox enforcement**: available worker protections remain active, and incomplete host hardening does not block document opening.

300 successful backend trials; 30 pairs per PDF; series `c3ddbfa82d1adf4a`.

## Per-document results

Times are medians in milliseconds. Ratios are medians of paired ratios, not ratios of medians.

| PDF | Pages | Render ratio | MuPDF-NG render batch | Poppler render batch | MuPDF-NG open → first page | Poppler open → first page |
|---|---:|---:|---:|---:|---:|---:|
| 2609.00625v1 | 14 | 2.434× | 2087.310 | 5052.209 | 176.871 | 440.525 |
| 2609.09123v1 | 24 | 1.695× | 2166.513 | 3659.806 | 44.752 | 34.267 |
| 2610.26067v1 | 16 | 3.655× | 2440.197 | 8882.294 | 54.686 | 45.128 |
| 2312.00752v2 | 36 | 2.050× | 443.376 | 910.334 | 77.311 | 54.332 |
| 2307.03109v9 | 45 | 2.032× | 401.875 | 818.807 | 60.765 | 56.613 |

## Individual requests

Times are milliseconds; p95 is shown only for at least 20 samples. Cache hits are separate.

| PDF | Backend | Phase | Cache | N | Median | p95 | Maximum |
|---|---|---|---|---:|---:|---:|---:|
| 2609.00625v1 | mupdfng | first_page | miss | 30 | 156.119210 | 168.333055 | 171.369805 |
| 2609.00625v1 | mupdfng | random | hit | 420 | 0.000273 | 0.006250 | 0.022415 |
| 2609.00625v1 | mupdfng | revisit | hit | 420 | 0.000225 | 0.000311 | 0.002089 |
| 2609.00625v1 | mupdfng | sequential | miss | 390 | 77.963673 | 683.221242 | 766.974857 |
| 2609.00625v1 | poppler | first_page | miss | 30 | 433.668478 | 487.251008 | 493.102401 |
| 2609.00625v1 | poppler | random | hit | 420 | 0.000230 | 0.007419 | 0.010443 |
| 2609.00625v1 | poppler | revisit | hit | 420 | 0.000213 | 0.000253 | 0.000786 |
| 2609.00625v1 | poppler | sequential | miss | 390 | 174.047515 | 1885.035704 | 2091.383515 |
| 2609.09123v1 | mupdfng | first_page | miss | 30 | 24.909533 | 27.064942 | 27.277544 |
| 2609.09123v1 | mupdfng | random | hit | 537 | 0.000272 | 0.010720 | 0.091455 |
| 2609.09123v1 | mupdfng | random | miss | 63 | 187.975948 | 212.825128 | 216.196527 |
| 2609.09123v1 | mupdfng | revisit | hit | 600 | 0.000229 | 0.000353 | 0.010810 |
| 2609.09123v1 | mupdfng | sequential | miss | 570 | 15.416124 | 1223.502868 | 1363.295016 |
| 2609.09123v1 | poppler | first_page | miss | 30 | 29.007768 | 32.480287 | 32.543980 |
| 2609.09123v1 | poppler | random | hit | 537 | 0.000303 | 0.009946 | 0.129688 |
| 2609.09123v1 | poppler | random | miss | 63 | 699.924560 | 881.913706 | 939.985621 |
| 2609.09123v1 | poppler | revisit | hit | 600 | 0.000278 | 0.000398 | 0.011168 |
| 2609.09123v1 | poppler | sequential | miss | 570 | 33.639650 | 1245.729455 | 1407.406965 |
| 2610.26067v1 | mupdfng | first_page | miss | 30 | 34.458832 | 36.899383 | 37.921273 |
| 2610.26067v1 | mupdfng | random | hit | 480 | 0.000278 | 0.005022 | 0.009581 |
| 2610.26067v1 | mupdfng | revisit | hit | 480 | 0.000214 | 0.000305 | 0.001023 |
| 2610.26067v1 | mupdfng | sequential | miss | 450 | 73.531978 | 619.067975 | 699.736509 |
| 2610.26067v1 | poppler | first_page | miss | 30 | 39.478158 | 44.324940 | 44.744932 |
| 2610.26067v1 | poppler | random | hit | 480 | 0.000221 | 0.004854 | 0.007626 |
| 2610.26067v1 | poppler | revisit | hit | 480 | 0.000210 | 0.000259 | 0.007429 |
| 2610.26067v1 | poppler | sequential | miss | 450 | 292.997628 | 2569.269495 | 2922.220872 |
| 2312.00752v2 | mupdfng | first_page | miss | 30 | 59.849905 | 66.800102 | 68.052171 |
| 2312.00752v2 | mupdfng | random | hit | 409 | 0.000326 | 0.004272 | 0.008457 |
| 2312.00752v2 | mupdfng | random | miss | 191 | 17.178696 | 21.352625 | 24.766153 |
| 2312.00752v2 | mupdfng | revisit | hit | 600 | 0.000259 | 0.000888 | 0.004224 |
| 2312.00752v2 | mupdfng | sequential | miss | 570 | 20.165631 | 26.044489 | 31.588199 |
| 2312.00752v2 | poppler | first_page | miss | 30 | 49.521116 | 55.367216 | 55.538316 |
| 2312.00752v2 | poppler | random | hit | 409 | 0.000361 | 0.006148 | 0.009193 |
| 2312.00752v2 | poppler | random | miss | 191 | 40.657135 | 50.396812 | 71.735226 |
| 2312.00752v2 | poppler | revisit | hit | 600 | 0.000249 | 0.000394 | 0.005305 |
| 2312.00752v2 | poppler | sequential | miss | 570 | 46.113546 | 52.980264 | 58.611744 |
| 2307.03109v9 | mupdfng | first_page | miss | 30 | 40.129774 | 42.923178 | 46.674324 |
| 2307.03109v9 | mupdfng | random | hit | 351 | 0.000516 | 0.005153 | 0.014872 |
| 2307.03109v9 | mupdfng | random | miss | 249 | 20.332499 | 26.668568 | 32.744651 |
| 2307.03109v9 | mupdfng | revisit | hit | 600 | 0.000270 | 0.000966 | 0.007188 |
| 2307.03109v9 | mupdfng | sequential | miss | 570 | 17.055301 | 40.823505 | 50.555521 |
| 2307.03109v9 | poppler | first_page | miss | 30 | 48.387811 | 56.203231 | 75.004402 |
| 2307.03109v9 | poppler | random | hit | 351 | 0.000435 | 0.007701 | 0.022171 |
| 2307.03109v9 | poppler | random | miss | 249 | 44.019026 | 51.076705 | 56.303468 |
| 2307.03109v9 | poppler | revisit | hit | 600 | 0.000289 | 0.000438 | 0.010082 |
| 2307.03109v9 | poppler | sequential | miss | 570 | 41.185291 | 53.776834 | 61.660415 |

## Environment

```json
{
  "platform": "Linux-7.0.0-1020-azure-x86_64-with-glibc2.44",
  "machine": "x86_64",
  "cpu_model": "Intel(R) Xeon(R) 6973P-C",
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
