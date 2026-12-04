# 共用雨棚的现场核定与使用安排

设备联调使用 Node.js 22.23.4 与标准库。运行 `npm test` 检查 TCP 设备传输。启动本机接收端后，用 `node lab/replay.mjs <端口> fixtures/device-events.jsonl` 连接设备并发送模拟观测。

`fixtures/inventory.json` 给出现场与设备配置。联调脚本支持同一时段多路连接。报文共同字段为 device、boot、seq 和 tick_ms，分别表示设备、开机代号、序号和本机时钟。hello 携带本次连接所知的时钟误差，不表示一次新的开机。expect 动作按 match 中的标量字段等待一条接收端发来的 JSON 回复。其余动作分别为 open、send 和 close，发送原始来件。

## 设备报文

gust 使用 m/s，sample_start_ms 与 period_ms 提供局部阵风时间范围。驱动仅据行程编码器报 extension_mm，张力另经 tension 帧测得（N）。驱动系和风速杆声明安装点。inventory 给出本机模拟设备的伸出范围、台架互斥几何与测试条件，全部数值只供模拟。
