# Contributing / 参与方式

## English

Corrections, negative results, replications, documentation fixes and relevant references are welcome. Use GitHub Issues for research leads and corrections; the repository includes a [research report template](.github/ISSUE_TEMPLATE/research.yml).

### What makes a useful report

- Camera model, exact firmware version and module hash when available.
- Whether the claim comes from ROM bytes, a static script, a software model, or a measurement on hardware.
- Exact function/object address, symbol, call convention, and what was actually observed.
- The limits: what the observation does not prove.
- If you tested on hardware, state whether the hook was injected once, whether the camera was rebooted, and whether Live View was re-opened.

### Privacy and safety

- Do not upload full Nikon firmware, signing keys, or private keys.
- Remove serial numbers, account identifiers, phone identifiers, IMEI/MEID, local file paths, USB bus locations, chat screenshots and personal data from logs before posting.
- Use the [safety rules](SAFETY.md) and [0.13.9 SOP](01_overview/diagnostic_SOP_0139.md) for any hardware run. Do not ask contributors to test an unvalidated payload on a camera they rely on.
- New write ranges, MMIO accesses, unknown-function calls or cache-maintenance calls need a static-evidence argument and a bounded test plan first. Widening a whitelist is not a documentation fix.

### Code and documentation

- Host-test changes should keep the N/P/S control semantics, per-arm budgets and read-back latch intact.
- Run the host suite before opening a pull request. Add or update a focused test for any behaviour change.
- If you change repository-facing documentation, update the English and Chinese entry points together when the change affects both.
- English and Chinese are both fine for issues and pull requests.

## 中文

欢迎纠错、负面结果、独立复现、文档修正和相关资料线索。研究线索与纠错建议使用 GitHub Issues；仓库提供了[研究报告模板](.github/ISSUE_TEMPLATE/research.yml)。

### 什么样的报告有用

- 机型、精确固件版本，以及能提供时的模块哈希。
- 结论来自 ROM 字节、静态脚本、软件模型，还是真机测量。
- 精确的函数/对象地址、符号、调用约定，以及实际观察到了什么。
- 观察的边界：它不能证明什么。
- 如果做了真机测试，请说明钩子是否只注入一次、相机是否重启、LV 是否重新打开。

### 隐私与安全

- 不要上传完整 Nikon 固件、签名密钥或私钥。
- 发布日志前请移除序列号、账号标识、手机标识、IMEI/MEID、本机文件路径、USB 总线位置、聊天截图和个人信息。
- 任何真机测试都请遵守[安全边界](SAFETY.md)和 [0.13.9 上机 SOP](01_overview/diagnostic_SOP_0139.md)。不要要求其他贡献者在他们依赖的相机上测试尚未验证的载荷。
- 新增写入范围、MMIO 访问、未知函数调用或缓存维护调用，需要先给出静态证据论证和有界测试计划。放宽白名单不是文档修复。

### 代码与文档

- 修改主机测试时，应保留 N/P/S 对照语义、每臂预算和回读锁止。
- 提交前运行主机检查。行为变更请补充或更新针对性测试。
- 如果修改的是面向读者的入口文档，且中英文都受影响，请同步更新两种语言的入口。
- Issue 和 Pull Request 使用中文或英文均可。
