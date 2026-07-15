# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.0.0` |
| 平台 | linux |
| 主机 | 8e7ae96c7c7a |
| 生成时间 | 2026-07-15 12:55:49 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 350565 | 5477.59 | 0 |
| dds | throughput | 16384 | 70258 | 1097.79 | 0 |
| ddsc | throughput | 16384 | 68281 | 1066.9 | 0 |
| shm | throughput | 262144 | 44343 | 11085.88 | 0 |
| shm | throughput | 1048576 | 9815 | 9815 | 0 |
| ddsc | throughput | 262144 | 4809 | 1202.38 | 0 |
| dds | throughput | 262144 | 4083 | 1020.88 | 0 |
| dds | throughput | 1048576 | 1462 | 1462.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 15.5 |
| shm | latency | 4096 | 1000 | 3.91 | 15.2 |
| shm | latency | 65536 | 1000 | 62.5 | 18.5 |
| shm | latency | 524288 | 1000 | 500 | 70.7 |
| shm | latency | 2097152 | 1000 | 2000 | 456.9 |
| dds | latency | 128 | 1000 | 0.12 | 44.7 |
| dds | latency | 4096 | 1000 | 3.91 | 43.8 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `3a587cd90a88da816c95730ac7db856b0b61bc2d`。_
