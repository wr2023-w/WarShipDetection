# 基于 YOLOv8 的海上船舶目标检测系统

## 项目简介
本项目基于 YOLOv8 实现海上船舶目标检测，针对海面背景复杂、船舶尺度差异大、光照与天气变化明显等问题，完成了数据处理、模型训练、推理测试以及可视化界面开发。

## 技术栈
- Python
- YOLOv8
- OpenCV
- PyQt5

## 功能介绍
- 支持图片目标检测
- 支持视频目标检测
- 支持摄像头实时检测
- 支持检测结果可视化展示
- 支持图形化界面操作

## 项目结构
- `MainProgram.py`：主程序入口
- `models/`：模型相关代码
- `UIProgram/`：界面程序
- `detect_tools.py`：检测工具函数
- `train.py`：训练脚本
- `imgTest.py`：图片检测测试
- `VideoTest.py`：视频检测测试
- `CameraTest.py`：摄像头检测测试
- `Config.py`：项目配置文件

## 我的工作
- 完成海上船舶场景数据集整理与训练流程搭建
- 基于 YOLOv8 完成模型训练、测试与效果分析
- 实现图片、视频、摄像头三类检测功能
- 基于 PyQt5 完成检测系统可视化界面开发
- 针对复杂海面背景、小目标漏检等问题进行了调优

## 运行方式
```bash
pip install -r requirements.txt
python MainProgram.py