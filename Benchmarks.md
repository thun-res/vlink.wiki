# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.1.0` |
| 平台 | linux |
| 主机 | 23507c4c4c40 |
| 生成时间 | 2026-07-22 14:54:51 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 972872 | 15201.13 | 0 |
| dds | throughput | 16384 | 207223 | 3237.86 | 0 |
| ddsc | throughput | 16384 | 156445 | 2444.45 | 0 |
| shm | throughput | 262144 | 149430 | 37357.63 | 0 |
| dds | throughput | 262144 | 26947 | 6736.75 | 0 |
| ddsc | throughput | 262144 | 19800 | 4950.13 | 0 |
| shm | throughput | 1048576 | 12586 | 12586 | 0 |
| dds | throughput | 1048576 | 5000 | 5000 | 0 |
| ddsc | throughput | 1048576 | 1342 | 1342.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 7.7 |
| shm | latency | 4096 | 1000 | 3.91 | 7.5 |
| shm | latency | 65536 | 1000 | 62.5 | 9.4 |
| shm | latency | 524288 | 1000 | 500 | 24.6 |
| shm | latency | 2097152 | 1000 | 2000 | 152.8 |
| dds | latency | 128 | 1000 | 0.12 | 11 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `c1ae55503cf5434728ba277acc5aa83eb16cf64c`。_
