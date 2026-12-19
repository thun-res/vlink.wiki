# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.5.1` |
| 平台 | linux |
| 主机 | 0429a6916261 |
| 生成时间 | 2026-12-19 23:43:27 |
| 通过 / 总用例 | 28 / 28 |
| 跳过 | 4 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 489957 | 7655.59 | 0 |
| dds | throughput | 16384 | 130251 | 2035.18 | 0 |
| ddsc | throughput | 16384 | 85340 | 1333.44 | 0 |
| shm | throughput | 262144 | 79946 | 19986.5 | 0 |
| someip | throughput | 16384 | 33691 | 526.43 | 0 |
| shm | throughput | 1048576 | 15618 | 15618.5 | 0 |
| dds | throughput | 262144 | 13796 | 3449 | 0 |
| ddsc | throughput | 262144 | 11144 | 2786.13 | 0 |
| dds | throughput | 1048576 | 3326 | 3326.5 | 0 |
| ddsc | throughput | 1048576 | 1058 | 1058 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 17.5 |
| shm | latency | 4096 | 1000 | 3.91 | 19 |
| shm | latency | 65536 | 1000 | 62.5 | 18.8 |
| shm | latency | 524288 | 1000 | 500 | 31.4 |
| shm | latency | 2097152 | 1000 | 2000 | 152.3 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `04eeb78d8dc30fb7055e30acc4f27748d2b42100`。_
