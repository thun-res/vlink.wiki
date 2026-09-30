# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.3.0` |
| 平台 | linux |
| 主机 | 13d85ffa4d21 |
| 生成时间 | 2026-09-30 18:36:08 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 353254 | 5519.59 | 0 |
| dds | throughput | 16384 | 51534 | 805.22 | 0 |
| ddsc | throughput | 16384 | 51224 | 800.38 | 0 |
| shm | throughput | 262144 | 44843 | 11210.88 | 0 |
| shm | throughput | 1048576 | 9840 | 9840 | 0 |
| ddsc | throughput | 262144 | 5409 | 1352.38 | 0 |
| dds | throughput | 262144 | 4455 | 1113.75 | 0 |
| dds | throughput | 1048576 | 1349 | 1349 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 15 |
| shm | latency | 4096 | 1000 | 3.91 | 20.7 |
| shm | latency | 65536 | 1000 | 62.5 | 38 |
| shm | latency | 524288 | 1000 | 500 | 69.8 |
| shm | latency | 2097152 | 1000 | 2000 | 484.2 |
| dds | latency | 128 | 1000 | 0.12 | 29.1 |
| dds | latency | 4096 | 1000 | 3.91 | 48.2 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `1793889979dd9b66fcdb20fba61ebadf3e5888d7`。_
