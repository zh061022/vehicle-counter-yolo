# 基于 Ultralytics YOLO 的车辆双向计数系统

## 1. 项目说明

- 基础开源项目：Ultralytics YOLO
- 原项目地址：https://github.com/ultralytics/ultralytics
- 自主扩展：车辆类别过滤、ByteTrack 持续跟踪、有向线段越线判定、双向分类计数、轨迹与检测框可视化、事件 CSV、汇总 JSON、结果视频和运行截图导出。
- 适用输入：本地视频文件或摄像头。默认统计 COCO 中的 bicycle、car、motorcycle、bus、truck 五类目标。

本系统不是仅运行原项目示例。计数线状态机、重复计数抑制、方向与车型统计、事件记录及导出逻辑均在 `vehicle_counter.py` 中实现。

## 2. 环境配置

建议使用 Python 3.10～3.12。进入代码所在目录后执行：

```bash
pip install ultralytics==8.3.0 opencv-python numpy "lapx>=0.5.2"
```

首次使用 `yolov8n.pt` 且本地没有权重时，Ultralytics 会尝试自动下载。也可以手动下载权重并放到代码目录。

## 3. 运行方法

有图形界面的电脑可直接运行：

```bash
python vehicle_counter.py --source your_video.mp4 --model yolov8n.pt --output-dir result
```

无图形界面的环境增加 `--headless`。摄像头输入可将 `--source` 改为 `0`。预览窗口中按 `q` 退出，按空格暂停。

复现报告中的高速公路实测：

```bash
python vehicle_counter.py \
  --source motorway_input.mp4 \
  --model yolov8n.pt \
  --output-dir result \
  --conf 0.25 \
  --device cpu \
  --anchor bottom \
  --line 0.02 0.66 0.90 0.66 \
  --snapshot-frame 405 \
  --headless
```

`--line` 的四个数依次为计数线起点和终点的归一化坐标 `x1 y1 x2 y2`。更换视频后，应根据道路位置调整计数线。`--anchor` 可选 `bottom`（检测框底部中点）或 `center`（检测框中心）。

## 4. 输出文件

程序在 `--output-dir` 指定目录生成：

| 文件 | 内容 |
|---|---|
| `counted_video.mp4` | 带检测框、跟踪 ID、轨迹、计数线和统计面板的结果视频 |
| `events.csv` | 每次越线的帧号、时间、ID、车型、方向和坐标 |
| `summary.json` | 参数、处理速度、总次数、方向和车型汇总 |
| `result_snapshot.jpg` | 指定帧的运行截图 |
| `bytetrack_vehicle.yaml` | 本次应用适配后的跟踪参数 |

## 5. 核心逻辑测试

```bash
python vehicle_counter.py --self-test
```

测试包括：进入方向、离开方向、同一 ID 不重复计数、同侧运动不计数、线附近抖动不计数、车型统计。当前 4 个测试用例全部通过。

## 6. 本次真实运行结果

- 输入：960×540、30 fps、600 帧，时长 20 秒。
- 环境：AMD EPYC 双核 CPU，Ultralytics 8.3.0，YOLOv8n，ByteTrack。
- 完整处理耗时：80.261 秒，平均 7.476 帧/秒。
- 原始事件：15 次；进入 10 次，离开 5 次。
- 车型：小汽车 12 次、公交车 1 次、卡车 2 次。

这些数字是程序在指定视频和参数下的原始输出，不等同于经过人工逐车标注得到的准确率。遮挡、远处小目标、检测框跳变和 ID 切换仍可能造成漏计或重复计数。

## 7. 测试素材与许可

演示输入为 “Motorway A40 – on bridge above the traffic”（Sounds of Changes 项目）的公开片段，原素材采用 CC BY 3.0 许可。下载片段来自 TrafficLens 项目的公开素材目录：

- https://github.com/safdar-hussain1/trafficlens/tree/main/web/public/clips
- 素材原说明：https://github.com/safdar-hussain1/trafficlens

结果视频是在原片段上叠加检测与统计信息并重新编码得到的分析演示。Ultralytics 及其预训练权重的许可要求见原项目说明，公开再分发时应遵守其许可。

## 8. 发布到自己的 GitHub

先在 GitHub 网页新建空仓库 `vehicle-counter-yolo`，再在代码目录执行（将 `YOUR_NAME` 换成自己的用户名）：

```bash
git init
git add vehicle_counter.py README.md
git commit -m "Implement bidirectional vehicle counting with YOLO"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/vehicle-counter-yolo.git
git push -u origin main
```

推送后，个人项目地址为 `https://github.com/YOUR_NAME/vehicle-counter-yolo`。课程平台需要提交的是这个已实际创建并能访问的地址，而不是基础开源项目地址。
