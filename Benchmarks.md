# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.5.1` |
| 平台 | linux |
| 主机 | 37425ba4dc37 |
| 生成时间 | 2026-12-20 00:39:37 |
| 通过 / 总用例 | 28 / 28 |
| 跳过 | 4 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 1159213 | 18112.7 | 0 |
| shm | throughput | 262144 | 246184 | 61546.13 | 0 |
| dds | throughput | 16384 | 234643 | 3666.3 | 0 |
| ddsc | throughput | 16384 | 142128 | 2220.75 | 0 |
| someip | throughput | 16384 | 64307 | 1004.8 | 0 |
| shm | throughput | 1048576 | 35140 | 35140.5 | 0 |
| dds | throughput | 262144 | 32696 | 8174 | 0 |
| ddsc | throughput | 262144 | 17563 | 4390.88 | 0 |
| dds | throughput | 1048576 | 6752 | 6752 | 0 |
| ddsc | throughput | 1048576 | 2249 | 2249 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 7.6 |
| shm | latency | 4096 | 1000 | 3.91 | 7.3 |
| shm | latency | 65536 | 1000 | 62.5 | 8.7 |
| shm | latency | 524288 | 1000 | 500 | 13.7 |
| shm | latency | 2097152 | 1000 | 2000 | 54.8 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `d292b2996db687026951a79f9ec2ed6f11fdbe90`。_
