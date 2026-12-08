# YOLO11 烟头与按钮检测

本仓库使用 Ultralytics YOLO11 训练烟头和按钮检测模型，包含水平框检测、旋转框检测（OBB）和按钮关键点检测的脚本、数据集及训练产物。

## 快速开始

在仓库根目录创建 Python 虚拟环境并安装 Ultralytics。下面的命令使用仓库自带的按钮模型和验证集图片，在 CPU 上完成单图推理。终端会显示检测结果和保存目录。

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ultralytics

yolo detect predict \
  model=button/v1Adam_n2/weights/best.pt \
  source=yolo_dataset/val/images/1_frame_000076.jpg \
  device=cpu save=True
```

## 数据集与训练

| 任务 | 数据集配置 | 训练入口或历史记录 |
| --- | --- | --- |
| 按钮水平框检测 | [yolo_dataset/data.yaml](yolo_dataset/data.yaml) | [train.py](train.py) |
| 按钮旋转框检测 | [yolo_dataset1/data.yaml](yolo_dataset1/data.yaml) | [train_obb.py](train_obb.py) |
| 按钮关键点检测（4 个关键点） | [button10_Dataset/data.yaml](button10_Dataset/data.yaml) | [train_pose.py](train_pose.py) |
| 烟头水平框检测 | [Cigarettesbutts/data.yaml](Cigarettesbutts/data.yaml) | [Cigarette/](Cigarette/) 中的 `args.yaml` 和 `results.csv` |

训练前，将脚本中的数据配置路径改为本机路径。建议复制数据集 YAML 作为本地配置，将 `path` 设为对应数据集目录的绝对路径，再按目录的实际结构填写相对路径。按钮水平框和旋转框数据集使用 `train/images`、`val/images`、`test/images`，烟头数据集的验证目录是 `valid/images`，关键点数据集使用 `images/train` 和 `images/val`。

直接运行 `train.py` 前，还需将权重名 `yyolo11n.pt` 改为仓库中的 `yolo11n.pt`。三个训练脚本均设置为 300 轮、批量大小 8，可按设备资源调整。烟头数据集的来源和 CC BY 4.0 许可见 [数据集说明](Cigarettesbutts/README.dataset.txt)。

如需处理新采集的关键点数据，[分割.py](%E5%88%86%E5%89%B2.py) 用于划分训练集和验证集，[labelme_to_yolo_keypoint.py](labelme_to_yolo_keypoint.py) 用于把 Labelme JSON 转成 YOLO 关键点标签。请在数据副本上运行转换脚本，它会删除工作数据集中的 `labelme_jsons` 目录。

## 权重与部署

- [button/](button/) 和 [Cigarette/](Cigarette/) 按实验保存训练参数、指标曲线和权重。可从按钮实验的 [评估曲线](button/v1Adam_n2/results.png) 或烟头实验的 [评估曲线](Cigarette/v1Adam_n/results.png) 开始查看。
- [predict.py](predict.py) 演示使用 TensorRT `.engine` 推理。使用前更新图片路径，并确认引擎与目标设备及 TensorRT 版本兼容。需要在目标环境重新导出时，可参考 [pt_To_engine.py](pt_To_engine.py) 并更新其中的权重路径。
- 相机标定、关键点数据准备和 Jetson 部署说明见 [配套技术文档](https://github.com/xiaohe3360/README)。
