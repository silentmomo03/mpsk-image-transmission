# M-PSK Image Transmission Simulator

*Principles of Communication · 2023–2024 course project*

What does a bit error look like in a photograph? This PyQt5 simulator transmits an RGB image using M-ary phase-shift keying (M-PSK). Switch between an ideal channel, additive white Gaussian noise, and flat Rayleigh fading to see how the reconstructed image changes.

<details>
<summary><strong>中文指南 · M-PSK 图像传输仿真</strong></summary>

这是 2023–2024 学年《通信原理》课程设计。程序把 RGB 图像转换为比特流，经调制、信道传输和解调后重建图像。你可以对照原图、接收图、星座图和误码率曲线，观察不同信道对图像的影响。

#### 启动程序

建议在有桌面环境的电脑上使用 Python 3.10。进入仓库根目录，在已激活的虚拟环境中运行以下命令。程序通过 `scikit-commpy` 导入 `commpy`，因此需要额外安装这个包。

```bash
python -m pip install -r requirements.txt scikit-commpy==0.8.0
python tttest.py
```

#### 做一次对照实验

1. 点击 **上传**，选择体积较小的 [car.jpg](./car.jpg)。也可使用自己的 8 位 RGB 图片。
2. 选择 **2PSK** 和 **理想信道**，点击 **传输**，观察重建图像和发射端星座图。
3. 保持图片与调制方式不变，切换到 **AWGN信道**，再次传输。界面显示的是 5 dB 下的接收图像，误码率曲线覆盖 −10 至 4 dB。
4. 切换到 **平坦Rayleigh衰落信道**，比较补偿前后的图像。再分别尝试 **4PSK** 和 **8PSK**，观察星座点的数量和间距。

程序使用固定随机种子，衰落补偿会利用发射端已知的符号。曲线适合课堂演示。运行结果会写入当前目录，同名文件会被覆盖。需要保留对照结果时，请在下一次实验前另存文件。

**修改界面时请注意**，主程序 `tttest.py` 同时包含界面和仿真逻辑。从 `tttest.ui` 生成 Python 代码时，请输出到新文件，避免覆盖主程序。

</details>

## Quick start

Use a Python 3.10 virtual environment on a computer with a graphical desktop. The project pins [NumPy 1.21.6](https://pypi.org/project/numpy/1.21.6/), which supports Python 3.7–3.10.

```bash
git clone https://github.com/silentmomo03/mpsk-image-transmission.git
cd mpsk-image-transmission
python -m pip install -r requirements.txt scikit-commpy==0.8.0
python tttest.py
```

The install command includes [scikit-commpy](https://pypi.org/project/scikit-commpy/0.8.0/) because the app imports `commpy` for PSK modulation and demodulation. This dependency is missing from [requirements.txt](./requirements.txt).

## Run a first experiment

The interface is in Chinese. Start with a small image to keep the simulation responsive.

1. Click **上传** (Open) and select [car.jpg](./car.jpg). For your own input, use an 8-bit RGB JPEG or PNG.
2. Set **调制方式** (Modulation) to **2PSK** and **传输信道** (Channel) to **理想信道** (Ideal). Click **传输** (Transmit) to establish a baseline.
3. Keep the same image and modulation, switch to **AWGN信道**, and transmit again. Compare the recovered image with the original and inspect the bit error rate (BER) plot.
4. Restart the app for a fresh plot and try **4PSK** or **8PSK** with the same image. Select **平坦Rayleigh衰落信道** to compare the image before and after channel compensation.

Other sample images include [R-Csmall.jpg](./R-Csmall.jpg), [R-C.jpg](./R-C.jpg), and [普朗克.jpg](./普朗克.jpg).

## Reading the results

The modulation setting determines how many bits each symbol carries. **2PSK** (BPSK) carries one bit, **4PSK** (QPSK) carries two, and **8PSK** carries three. The constellation diagram shows the transmitted symbols before the channel adds noise or fading.

| Channel | What to inspect |
| --- | --- |
| Ideal | The image reconstructed directly from the transmitted symbols. This mode skips the BER sweep. |
| Additive white Gaussian noise (AWGN) | The reconstructed image at 5 dB and the BER curve over signal-to-noise ratios from −10 to 4 dB. |
| Flat Rayleigh fading | The uncorrected and compensated images at 5 dB, plus the BER curve for the uncorrected signal. |

The BER plot labels the simulated measurements `shi ji` and the reference curve `li xiang`. The simulator uses a fixed random seed and the original transmitted symbols for channel compensation. Treat the curves and compensated image as classroom demonstrations.

## Output files

The app saves results in the working directory. Copy them elsewhere before the next run if you want to compare settings.

| File | Contents |
| --- | --- |
| `2psk.jpg`, `4psk.jpg`, `8psk.jpg` | Reconstructed image for each modulation order |
| `2psk_change.jpg`, `4psk_change.jpg`, `8psk_change.jpg` | Compensated image for the Rayleigh channel |
| `planet.jpg` | Transmitted constellation |
| `BERverSNR.jpg` | BER versus signal-to-noise ratio for the AWGN and Rayleigh channels |

## Editing the interface

[tttest.py](./tttest.py) contains both the PyQt5 interface and the simulation logic. [tttest.ui](./tttest.ui) is the Qt Designer layout. [resource.qrc](./resource.qrc) lists the assets compiled into [resource_rc.py](./resource_rc.py).

> **Important**  
> If you regenerate the interface with `pyuic5`, write it to a separate file. Overwriting `tttest.py` will erase the simulation code and event handlers.

For questions or suggestions, [open an issue](https://github.com/silentmomo03/mpsk-image-transmission/issues).

© 2023–2024 [silentmomo03](https://github.com/silentmomo03)
