# 🚀 性能基准

> 数据来自最近一次发布的 `vlink-bench` 运行（`quick` 预设）

🔗 完整交互式报告（图表、评分热力图、逐用例明细）——**[在 GitHub Pages 查看](https://thun-res.github.io/vlink/bench/)**

## 🧾 运行概览

| 字段 | 值 |
| --- | --- |
| 版本 | `2.3.0` |
| 平台 | linux |
| 主机 | 9ea1a73794cc |
| 生成时间 | 2026-09-26 23:38:07 |
| 通过 / 总用例 | 24 / 24 |
| 跳过 | 0 |

## 📈 吞吐 Top 结果

| 传输后端 | 套件 | 负载 (B) | 接收 msg/s | 接收 MB/s | p50 时延 (µs) |
| --- | --- | ---: | ---: | ---: | ---: |
| shm | throughput | 16384 | 308923 | 4826.92 | 0 |
| dds | throughput | 16384 | 73855 | 1153.98 | 0 |
| ddsc | throughput | 16384 | 53523 | 836.3 | 0 |
| shm | throughput | 262144 | 47264 | 11816.13 | 0 |
| shm | throughput | 1048576 | 8731 | 8731.5 | 0 |
| dds | throughput | 262144 | 8129 | 2032.38 | 0 |
| ddsc | throughput | 262144 | 5888 | 1472 | 0 |
| dds | throughput | 1048576 | 1944 | 1944.5 | 0 |
| shm | latency | 128 | 1000 | 0.12 | 15.2 |
| shm | latency | 4096 | 1000 | 3.91 | 17 |
| shm | latency | 65536 | 1000 | 62.5 | 20 |
| shm | latency | 524288 | 1000 | 500 | 46 |
| shm | latency | 2097152 | 1000 | 2000 | 240.1 |
| dds | latency | 128 | 1000 | 0.12 | 25.8 |
| dds | latency | 4096 | 1000 | 3.91 | 30.3 |

完整 HTML 报告发布于 GitHub Pages 并随发布版本附带；本页仅汇总核心指标。

---

_🕒 更新于 `1a5fa7f68555a7e2c77abcfdd577759052b75b75`。_
