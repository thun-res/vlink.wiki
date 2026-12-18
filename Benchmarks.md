# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.5.0` |
| 平台 | linux |
| 主机 | 2e2ef95d0bce |
| 生成时间 | 2026-12-19 01:09:30 |
| 通过 / 总用例 | 28 / 28 |
| 跳过 | 4 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 494953 | 7733.64 | 0 |
| dds | throughput | 16384 | 137562 | 2149.41 | 0 |
| ddsc | throughput | 16384 | 93412 | 1459.57 | 0 |
| shm | throughput | 262144 | 91032 | 22758 | 0 |
| someip | throughput | 16384 | 36764 | 574.45 | 0 |
| shm | throughput | 1048576 | 16330 | 16330 | 0 |
| dds | throughput | 262144 | 14709 | 3677.38 | 0 |
| ddsc | throughput | 262144 | 11578 | 2894.5 | 0 |
| dds | throughput | 1048576 | 3522 | 3522 | 0 |
| ddsc | throughput | 1048576 | 1157 | 1157 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 15.4 |
| shm | latency | 4096 | 1000 | 3.91 | 14.6 |
| shm | latency | 65536 | 1000 | 62.5 | 15.6 |
| shm | latency | 524288 | 1000 | 500 | 29.6 |
| shm | latency | 2097152 | 1000 | 2000 | 143.3 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `3852fa1be899e56f500136441809ffff76f7105c`。_
