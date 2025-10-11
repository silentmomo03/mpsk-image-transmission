# 通信原理课程设计（2023-2024）

本仓库为2023-2024学年《通信原理》课程设计项目，全部代码采用 Python 语言编写。

## 项目简介

本项目旨在实现和演示通信原理相关的基础理论与算法，包括但不限于调制解调、信号处理、误码率分析等内容。项目内容覆盖了通信原理课程中的核心知识点，适合相关专业的同学学习和参考。

## 主要功能

- 各类调制方式的实现（如BPSK、QPSK等）
- 基带信号的生成与分析
- 加噪声仿真，误码率（BER）统计
- 信道建模与仿真
- 信号可视化（波形、星座图等）

> 注：具体实现功能请根据你的项目实际内容进行调整。

## 环境依赖

- Python 3.7 及以上
- NumPy
- Matplotlib
- 其他依赖库请参考 `requirements.txt`

## 使用方法

1. 克隆仓库：

   ```bash
   git clone https://github.com/silentmomo03/MPSK-.git
   cd MPSK-
   ```

2. 安装依赖：

   ```bash
   pip install -r requirements.txt
   ```

3. 运行示例脚本：

   ```bash
   python main.py
   ```

   具体脚本和使用方法请参考项目中的各个 `.py` 文件注释。

## 目录结构

```
.
├── main.py              # 主程序入口
├── modulation.py        # 调制解调相关代码
├── channel.py           # 信道仿真
├── utils.py             # 工具函数
├── requirements.txt     # 依赖库列表
└── README.md            # 项目说明文件
```

> 请根据实际文件结构进行修改和补充。

## 参考资料

- 《通信原理》教材
- NumPy 官方文档
- Matplotlib 官方文档

## 联系方式

如有问题或建议，欢迎通过 Issues 反馈或邮件联系作者。

---

**版权所有 © 2023-2024 silentmomo03**

