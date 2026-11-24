# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.4.0` |
| 平台 | linux |
| 主机 | b0583e35ca39 |
| 生成时间 | 2026-11-25 00:52:47 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 435599 | 6806.23 | 0 |
| ddsc | throughput | 16384 | 89019 | 1390.93 | 0 |
| shm | throughput | 262144 | 81820 | 20455.13 | 0 |
| dds | throughput | 16384 | 81293 | 1270.21 | 0 |
| shm | throughput | 1048576 | 16524 | 16524 | 0 |
| ddsc | throughput | 262144 | 11452 | 2863.13 | 0 |
| dds | throughput | 262144 | 8874 | 2218.63 | 0 |
| dds | throughput | 1048576 | 2817 | 2817.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 16.5 |
| shm | latency | 4096 | 1000 | 3.91 | 16.1 |
| shm | latency | 65536 | 1000 | 62.5 | 18 |
| shm | latency | 524288 | 1000 | 500 | 29.9 |
| shm | latency | 2097152 | 1000 | 2000 | 155.3 |
| dds | latency | 128 | 1000 | 0.12 | 28.8 |
| dds | latency | 4096 | 1000 | 3.91 | 28.1 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `7bc7a5cf24394feb2a02cc54aaa398cc24d2fd56`。_
