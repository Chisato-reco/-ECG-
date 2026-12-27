# 心安 ECG 5.3

仅供课程教学实验使用，非医疗器械，不可用于临床诊断。

| 平台 | 下载 | 运行方式 |
| --- | --- | --- |
| Android | [APK](https://github.com/Chisato-reco/-ECG-/raw/refs/heads/main/app/XinAn-ECG-v5.3.apk) | 调试签名测试包，安装后允许附近设备权限 |
| Windows | [EXE](https://github.com/Chisato-reco/-ECG-/raw/refs/heads/main/app/XinAn-ECG-v5.3.exe) | 关闭旧版本后双击，需要 Microsoft Edge 和 .NET Framework 4.x，未签名 |

可先选择模拟器。实物测试使用模拟信号源，电脑或调试器连接期间勿接人体电极。使用蓝牙时先断开其他客户端，再选择 DX32-PM1AT。设备使用 FFE0 服务、FFE2 通知、FFE1 写入。

本版支持小信号自适应显示、峰峰值与原始均值显示，并区分断开连接、等待采样与未识别心搏。电压按配置的 ADC 参考值估算，心率提示可能受噪声影响。

[文件校验值](SHA256SUMS.txt)
