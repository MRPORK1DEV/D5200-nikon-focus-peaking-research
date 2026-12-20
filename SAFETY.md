# Safety and scope / 安全边界

## English

This is experimental reverse-engineering research on a camera. It is not a Nikon product, a supported feature, or a finished focus-peaking implementation.

**What can go wrong.** The experiment writes executable code and data into a running camera's RAM through a reverse-engineered vtable hook. A physical Nikon D5200 has already frozen its Live View display during this work. Other failures, lost frames or settings, data corruption, or hardware damage cannot be ruled out. There is no recovery guarantee. Power-cycling should discard RAM-only changes if no Flash was written, but that is not a substitute for a tested recovery procedure.

**Minimum rules for any hardware trial**

- Use only a Nikon D5200 running firmware V1.02, with the exact module `b970102.bin` identified in [04_static/REPRODUCE.md](04_static/REPRODUCE.md). Never reuse these addresses on another model or firmware.
- Use a test camera and a stable power source. Do not run this on a camera you depend on for paid or irreplaceable work.
- Read the [0.13.9 bench SOP](01_overview/diagnostic_SOP_0139.md) before touching a camera. Start with the original/N control, then the pure-tail P control, then the counted STOP control. Run A/B/C only after those controls are clean.
- Stop at the first freeze, read-back mismatch, failed identity check, failed limit/mode write, or incomplete session cleanup. Do not clear the pixel read-back latch and do not re-inject in order to get a second answer.
- Do not call unknown functions, widen the scan window, add cache-maintenance guesses, or write outside the documented whitelist. The project does not write Flash; keep it that way.
- A host test pass, a data read-back, or a normal operation count is not proof that the camera is stable. Version 0.13.9 has not been tested on a camera at all.

**Claims this project does not make:** 30 fps, a 1/3 duty cycle, 150 microseconds, 10 Hz, zero freezes, or long-term stability. A still photo cannot establish frame rate or flicker. A completed operation count cannot establish that nothing paused or that the display consumer saw valid data.

**Legal and distribution notes.** Firmware reverse engineering and RAM modification may be restricted by the law or agreements that apply to you. Use this only on hardware you are authorized to test. Do not distribute proprietary firmware, signing keys, or private logs. This repository contains short firmware excerpts for citation and interoperability research, not the full image.

## 中文

这是对相机进行的实验性逆向研究，不是 Nikon 产品、官方功能或已完成的峰值对焦实现。

**可能出什么问题。** 实验通过逆向得到的虚表钩子，把可执行代码和数据写入运行中相机的 RAM。真机 Nikon D5200 已经在测试中出现过实时取景冻结。其它故障、画面或设置丢失、数据损坏乃至硬件损坏都不能排除。项目不提供恢复保证。如果没有写 Flash，断电通常应丢弃仅存在于 RAM 的修改，但这不能代替经过验证的恢复流程。

**任何真机试验的最低规则**

- 只能使用固件 V1.02 的 Nikon D5200，以及 [04_static/REPRODUCE.md](04_static/REPRODUCE.md) 中列出的精确模块 `b970102.bin`。不要把这些地址套用到其它机型或固件。
- 使用测试机身和稳定电源。不要拿承接付费工作或不可替代拍摄任务的相机做实验。
- 上机前先阅读 [0.13.9 上机 SOP](01_overview/diagnostic_SOP_0139.md)。先运行原厂 N 对照，再运行纯尾跳 P 对照，然后运行计数 STOP 对照；三者正常后才考虑 A/B/C。
- 第一次冻结、回读不一致、身份检查失败、限额或模式写入失败、会话清理不完整，都应立即停止。不要清除像素回读锁止，不要通过重新注入来“再要一次结果”。
- 不要调用未知函数、扩大扫描范围、添加猜测性的缓存维护函数，或写入文档白名单之外的地址。本项目不写 Flash，请保持这一点。
- 主机测试通过、数据回读一致或计数正常，都不是机身稳定的证明。0.13.9 完全没有上机验证。

**本项目不作以下声明：** 30 fps、1/3 占空比、150 微秒、10 Hz、零冻结或长期稳定性。静态照片不能证明帧率或闪烁；计数完成不能证明过程没有停顿，也不能证明显示消费者读到了有效数据。

**法律与分发提示。** 固件逆向和 RAM 修改可能受到适用法律或协议限制。请只在你有权测试的设备上使用。不要分发专有固件、签名私钥或私人日志。本仓库只包含用于引用和互操作研究的短小固件片段，不包含完整固件镜像。
