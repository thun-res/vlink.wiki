# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.4.0` |
| 平台 | linux |
| 主机 | f0f5d27893a8 |
| 生成时间 | 2026-11-30 22:51:52 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 761279 | 11894.98 | 0 |
| shm | throughput | 262144 | 104128 | 26032 | 0 |
| dds | throughput | 16384 | 93642 | 1463.16 | 0 |
| ddsc | throughput | 16384 | 67991 | 1062.36 | 0 |
| shm | throughput | 1048576 | 23477 | 23477.5 | 0 |
| dds | throughput | 262144 | 11504 | 2876.13 | 0 |
| ddsc | throughput | 262144 | 7596 | 1899 | 0 |
| dds | throughput | 1048576 | 2755 | 2755 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 11.3 |
| shm | latency | 4096 | 1000 | 3.91 | 11.9 |
| shm | latency | 65536 | 1000 | 62.5 | 13.1 |
| shm | latency | 524288 | 1000 | 500 | 28.1 |
| shm | latency | 2097152 | 1000 | 2000 | 95.3 |
| dds | latency | 128 | 1000 | 0.12 | 17.9 |
| dds | latency | 4096 | 1000 | 3.91 | 19.3 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `0217040b4be05ebdab8c0df5e10dd1647e5e0e73`。_
