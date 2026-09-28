# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.3.0` |
| 平台 | linux |
| 主机 | 5accf3fecfc6 |
| 生成时间 | 2026-09-28 19:37:44 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 368863 | 5763.48 | 0 |
| ddsc | throughput | 16384 | 100630 | 1572.35 | 0 |
| dds | throughput | 16384 | 76236 | 1191.2 | 0 |
| shm | throughput | 262144 | 55365 | 13841.38 | 0 |
| dds | throughput | 262144 | 13757 | 3439.25 | 0 |
| ddsc | throughput | 262144 | 11031 | 2757.75 | 0 |
| shm | throughput | 1048576 | 8348 | 8348 | 0 |
| dds | throughput | 1048576 | 2378 | 2378.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 15.3 |
| shm | latency | 4096 | 1000 | 3.91 | 15.6 |
| shm | latency | 65536 | 1000 | 62.5 | 18.4 |
| shm | latency | 524288 | 1000 | 500 | 44 |
| shm | latency | 2097152 | 1000 | 2000 | 308.6 |
| dds | latency | 128 | 1000 | 0.12 | 23.4 |
| dds | latency | 4096 | 1000 | 3.91 | 25.4 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `8f75f2f846986df028dd5c5a85512a995dcbae71`。_
