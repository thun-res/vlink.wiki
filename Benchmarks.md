# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.1.0` |
| 平台 | linux |
| 主机 | 5c6b8eec7c6f |
| 生成时间 | 2026-07-22 13:47:39 |
| 通过 / 总用例 | 23 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 372699 | 5823.43 | 0 |
| dds | throughput | 16384 | 71773 | 1121.45 | 0 |
| ddsc | throughput | 16384 | 60422 | 944.09 | 0 |
| shm | throughput | 262144 | 41455 | 10363.88 | 0 |
| ddsc | throughput | 262144 | 5290 | 1322.63 | 0 |
| dds | throughput | 262144 | 3998 | 999.5 | 0 |
| dds | throughput | 1048576 | 1380 | 1380.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 20.4 |
| shm | latency | 4096 | 1000 | 3.91 | 15 |
| shm | latency | 65536 | 1000 | 62.5 | 27 |
| shm | latency | 524288 | 1000 | 500 | 72.4 |
| shm | latency | 2097152 | 1000 | 2000 | 715.1 |
| dds | latency | 128 | 1000 | 0.12 | 44.7 |
| dds | latency | 4096 | 1000 | 3.91 | 38 |
| dds | latency | 65536 | 1000 | 62.5 | 60.3 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `1b77c0c69bbdb6bd1cf77ecb55005b0b3eed564c`。_
