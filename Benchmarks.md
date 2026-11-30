# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.4.0` |
| 平台 | linux |
| 主机 | a5fbe582c689 |
| 生成时间 | 2026-11-30 12:30:25 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 519899 | 8123.42 | 0 |
| dds | throughput | 16384 | 136801 | 2137.52 | 0 |
| shm | throughput | 262144 | 90131 | 22532.75 | 0 |
| ddsc | throughput | 16384 | 88895 | 1388.99 | 0 |
| shm | throughput | 1048576 | 16778 | 16778.5 | 0 |
| dds | throughput | 262144 | 14251 | 3562.88 | 0 |
| ddsc | throughput | 262144 | 11345 | 2836.25 | 0 |
| dds | throughput | 1048576 | 3509 | 3509 | 0 |
| ddsc | throughput | 1048576 | 1073 | 1073.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 17.8 |
| shm | latency | 4096 | 1000 | 3.91 | 16.7 |
| shm | latency | 65536 | 1000 | 62.5 | 17.8 |
| shm | latency | 524288 | 1000 | 500 | 29.8 |
| shm | latency | 2097152 | 1000 | 2000 | 147.3 |
| dds | latency | 128 | 1000 | 0.12 | 25.8 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `0c43d5712c7f812b3afb1638efabeab1113a49c7`。_
