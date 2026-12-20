# Nikon D5200 机身 LCD 峰值对焦研究

**一项尚未完成、只修改 RAM 的探索：尝试在 Nikon D5200 的机身 LCD 上为手动镜头提供峰值对焦提示。**

[English](README.md) · [开放问题](01_overview/OPEN_QUESTIONS.zh-CN.md) · [安全边界](SAFETY.md) · [脱敏说明](REDACTION_NOTES.md)

> **请先看现状**
>
> - 最后一版在真机上测试过的构建是 **0.13.7**。它的三个对照臂都达到了 180/180 次计数操作，但每个臂第一次打开机身实时取景（LV）时画面都冻结了；关闭 LV 再打开可以恢复。冻结根因尚未确定。
> - **0.13.9** 增加了虚表前导字检查、保守的原厂对象状态门，以及 N/P/S 对照。它**尚未在相机上测试**。234 项主机侧检查和 A32 软件模型通过，不代表真机稳定。
> - 本仓库没有成品峰值对焦功能，也没有确认帧率、占空比、耗时数字或“冻结已修复”。

## 这是什么

目标是一个**机身侧**的叠加层：手机或电脑只负责前期准备，随后拔掉 USB。相机自己扫描实时取景缓冲，并在机身 LCD 上标出对焦边缘。写入只落在白名单 RAM 区域，本项目不写 Flash。

Android 研究应用叫 **GT8 Monitor**（包名 `com.gt8.monitor`），承担准备、注入、控制和日志记录。手机端 GPU 峰值是另一个课题，不在这个仓库中。版本号和包名沿用原构建，因为源码、APK 和验证记录都与它们绑定。

研究已经收敛到几个具体问题：显示缓冲的所有权、实时取景状态交接、指令缓存可见性，以及原厂 OSD 路径。仓库公开，是希望这些问题能被接触过 D5200 或 EXPEED 3 显示链路的人看到。负面结果和纠错同样是研究记录的一部分。

## 已经观察到什么

- 一个实时取景图像描述符按 **640×426、stride 1280** 被验证过。对 U/V 字节的写入可以在**机身 LCD** 上看到标记；缓冲基址会随会话变化。几何参数依赖描述符和会话，不是固定绝对地址。
- 较早的 0.13.6 留下了两张机身 LCD 照片，画面中有红色标记。它们只能证明方法能到达 LCD，不能说明时序、帧率或完整轮廓。
- 0.13.7 的实机测试把工作拆成三个匹配的对照臂，避免把“扫描”和“色度写入”混在一起：
  - **A**：扫描 16 行（1,232 对 Y 样本），不写任何图像字节。
  - **B**：不扫描；写 16 个固定 8×3 色度块，并且每次写入都必须回读。
  - **C**：A 的扫描加 B 的固定写入。
- 三个臂第一次打开机身 LV 时都冻结了；关闭再开 LV 可以恢复。期间没有重新注入，也没有重启相机。日志记录每臂 180 次开始、180 次完成，但没有冻结瞬间的 RAM、物理 LV 开关时间戳或总线测量。共享钩子和 LV 状态转换仍是候选方向，测试没有把 DMA、缓存、调度或某一条指令单独隔离出来。
- 静态分析已经追踪到克隆对象的虚表槽 28（`0x502280D9`）、原厂状态 getter 及其四字节状态数组、一条以 10 字节矩形记录驱动的逐行字节填充路径，以及一条 PL330 兼容 DMA 命令流的启动链。除非明确标注，这些都属于静态观察。

## 当前研究版本：0.13.9

0.13.9 是围绕冻结问题的诊断修订，不是已完成的峰值对焦功能。

- A32 载荷为 **1,016 字节**，加载到 `0x10144000`，共 **254 条指令**；原虚表的 8 个负偏移字节保留在克隆虚表之前。
- 原厂对象状态门读取保护字（`0x10120540` 的 bit 0）、受范围限制的索引，以及原厂状态数组中的一个字节（`0x103AA0B0..0x103AA0B3`）。对象未初始化、索引越界或状态未就绪时，跳过图像工作并尾调原函数；不会调用 lazy getter。
- 新增对照：**N**（原厂）、**P**（纯尾跳：只读模式、保存现场、尾调原函数，不访问图像，不记录工作计数）、**S**（计数 STOP，不访问图像）。公开测试顺序是 N/P/S；如果这些对照正常，才轮到 A/B/C。出现异常就停止；不要用重新注入掩盖第一次结果。
- 每次试验最多 180 轮，每臂累计最多 360 轮，各臂独立计数。全局像素回读锁止保留，App 不提供清除。
- 前导字、状态门和遥测一起进入这个版本。将来若行为改善，不能单独归因于其中一项。
- **检查**：7 组主机检查共 234 项（其中 65 项对照检查，见验证记录），另有一个 A32 软件模型。模型只验证整数运算、控制流和有界访存；不模拟真实缓存、DMA、RTOS、中断或 LCD。APK 使用本地生成的测试密钥签名。构建细节见[软件验证](05_software_validation/VALIDATION_README.md)。

另见 [0.13.9 修订说明](04_static/reports/REVISION_NOTES_0139.md) 和 [0.13.9 上机 SOP](01_overview/diagnostic_SOP_0139.md)。

<img src="02_hardware/photos/lcd_marks_01.jpg" alt="Nikon D5200 机身 LCD 上的诊断标记" width="560">

*0.13.6 的机身 LCD 照片之一。红线可见，大红框是相机原厂界面。静态照片不能说明闪烁、帧率或占空比。公开副本已去掉全部 JPEG 元数据。*

## 版本与证据

| 版本 | 内容 | 实机证据 |
|---|---|---|
| 0.13.6 | 早期机身 LCD 照片 | 两张静态照片；未绑定 run ID，不是 0.13.9 的结果 |
| 0.13.7 / 53 | 上机源码、880 字节载荷、测试日志 | 三臂测试；首次 LV 冻结；每臂达到 180/180 次计数操作 |
| 0.13.8 / 54 | 每臂独立预算和控制软件检查 | 没有新的实机验证；只有后端模型与 A32 测试 |
| 0.13.9 / 55 | 源码、1,016 字节载荷、可选 APK、234 项主机检查 | **尚未上机** |

完整对照见[版本与证据](01_overview/VERSIONS_AND_EVIDENCE.md)。0.13.7 的操作过程与脱敏日志见[实机过程](02_hardware/REPRO_AND_PROVENANCE.md)。

## 还缺什么

缓冲所有权与生命周期、`CDPCNLCDCtrl` 槽 28 附近的有效访问窗口、可信的指令缓存维护、OSD 位图的真实基址/stride/刷新路径、任务创建 ABI，以及可信的 LV 帧/会话身份都还没有解决。[08_missing_evidence.md](08_missing_evidence.md) 列出了这些缺口。已经撤回或尚未证实的 OSD、后台任务方案保留在[07_optional_architecture](07_optional_architecture)，作为候选假设，不是现有能力。

## 仓库结构

| 路径 | 内容 |
|---|---|
| [01_overview](01_overview) | 开放问题、0.13.9 上机 SOP、版本与证据表 |
| [02_hardware](02_hardware) | 机身 LCD 照片和脱敏的 0.13.7 报告/会话日志 |
| [03_source/gt8_0137](03_source/gt8_0137) | 0.13.7 Android 源码、主机测试和构建入口 |
| [03_source/gt8_0139](03_source/gt8_0139) | 0.13.9 Android 源码、主机测试、生成器与构建入口 |
| [04_static](04_static) | 有界 ROM 片段、离线分析脚本和报告 |
| [05_software_validation](05_software_validation) | 主机测试日志、验证记录、0.13.8 预算检查 |
| [06_optional_apk](06_optional_apk) | 可选的 0.13.9 测试签名诊断 APK |
| [07_optional_architecture](07_optional_architecture) | 分片扫描、坐标缓存重绘和机身放大研究笔记 |
| [08_missing_evidence.md](08_missing_evidence.md) | 明确的未完成证据清单 |

[04_static/reports](04_static/reports) 和 [07_optional_architecture](07_optional_architecture) 的深入分析保留中文，作为主要实验记录。英文入口是 [README.md](README.md) 和 [开放问题](01_overview/OPEN_QUESTIONS.md)；0.13.9 修订说明与主要源码/构建说明为英文。

## 运行检查

主机测试需要 Python 3.10+、`capstone` Python 包（以 5.0.7 测试）和 JDK 21，不会打开相机。

```bash
pip install "capstone>=5.0.7,<6"
python 03_source/gt8_0139/tests/run_host_tests.py --jdk <JDK-21-directory> --work .build/host-0139
```

0.13.9 原始基线记录了 7 组共 234 项主机检查。命令会打印 PASS 行；这是主机侧约束检查，不是硬件验收。较早的源码快照：

```bash
python 03_source/gt8_0137/tests/run_host_tests.py --jdk <JDK-21-directory> --work .build/host-0137
```

构建脚本需要 Android API 35 的 `android.jar`、Android Build Tools（`aapt2`、`zipalign`、`lib/d8.jar` 和 `lib/apksigner.jar`）以及 JDK 17/21。按本机路径调整：

```bash
python 03_source/gt8_0139/build.py \
  --tools <android-build-tools-dir> \
  --android-jar <android-api-35.jar> \
  --jdk <jdk-dir> \
  --output build/GT8-Monitor-0.13.9.apk
```

仓库不包含签名私钥。缺少原密钥时，构建会生成或使用本地测试密钥，因此新 APK 不能直接覆盖升级已发布的测试签名 APK。关于 `javac` 与 Android jar 的 ZipFS 关闭异常的说明保留在[软件验证](05_software_validation/VALIDATION_README.md)。

## 复现静态分析

仓库**不包含**完整 Nikon 固件。运行离线脚本前，需要自备精确的 D5200 V1.02 模块 `b970102.bin`（22,661,386 字节，SHA-256 `de5fc2c02a0286d8c1565270617c2a698e8a6b6ca77586f5ea64c669908aab83`）。脚本会先校验该哈希。[firmware_slices](04_static/firmware_slices) 中只保留了便于定位的有界片段。

```bash
python 04_static/state_gate/reproduce_f1_f3.py --firmware /path/to/b970102.bin
python 04_static/osd_dma/reproduce.py --firmware /path/to/b970102.bin
python 04_static/gdi/gdi_trace.py --firmware /path/to/b970102.bin
```

每个脚本会在自己所在目录重新生成证据，均不连接相机。先阅读 [04_static/REPRODUCE.md](04_static/REPRODUCE.md) 中关于 Thumb/ARM 和有界片段的说明。

## 如何参与

如果你了解这台相机、这一代 EXPEED 显示硬件、Nikon PTP 状态，或者愿意复现实验，建议从详细的[开放问题](01_overview/OPEN_QUESTIONS.zh-CN.md)开始。简版：

1. 结束 PTP 远程会话后，第一次打开机身 LV 需要怎样的状态交接？
2. 实时取景显示缓冲的获取/提交/释放边界在哪里？CPU 写入者如何确认自己处在有效窗口？
3. D5200/EXPEED 3 是否有已知的、把代码写入 RAM 后保持指令缓存一致的方法？
4. 原厂 OSD 矩形路径实际传入的对象、base 和 stride 是什么？何时可以合法调用？
5. `0x1014xxxx` 中哪一段 RAM 不会被 LV 初始化、堆复用或显示设置覆盖？
6. 这套固件是否存在可靠的 LV 会话代次、帧完成事件或单调时钟？

有用的回复会注明机型和固件、证据是静态字节还是真机测量、精确的符号或地址，以及结论的边界。如果本仓库某条判断是错的，具体反例比赞同更有价值。不需要安装 APK 才能提供帮助。

## 安全与范围

这不是 Nikon 官方功能。实验通过逆向钩子把可执行代码和数据写入运行中的相机 RAM，已经在真机上造成实时取景冻结。请使用可以承受损坏的测试机身，阅读 [SAFETY.md](SAFETY.md)，并遵守 [0.13.9 SOP](01_overview/diagnostic_SOP_0139.md)。不要把地址套用到其他固件或机型。只修改 RAM，禁止写 Flash。

## 隐私与发布卫生

这份公开副本去掉了工作机路径、内部审查/工作流引用、设备标签、USB 总线位置，以及原包的来源映射清单。日志保留技术复核所需的协议值、RAM 地址、顺序和时间。两张 JPEG 已去掉全部非像素元数据（包括 EXIF、XMP、MPF 和原来的嵌入色彩配置）；解码后的 RGB 样本不变，因此颜色显示可能略有差异。APK 和 Java 应用源码保持验证构建的字节不变，只对构建/测试入口做了便携性调整。细节见 [REDACTION_NOTES.md](REDACTION_NOTES.md)。

仓库不包含完整 Nikon 固件、签名私钥、构建缓存或原始手机日志。第三方署名保留在源码目录中。

## 许可

本快照尚未选定开源许可证。当前声明见 [LICENSE.md](LICENSE.md)；其中也列出第三方组件和固件权利说明。如需复用，请先阅读该文件。

