# Packaging Handoff Check · 包装交付文件检查

A dependency-free, read-only Node.js CLI for packaging delivery checks and SHA-256 manifests.

## 项目来源

需求来自账号所有者过去的多款包装交付流程：可编辑 PSD、转曲版 PSD、高清 JPG 的文件核对与交付清单。当前代码使用 OpenAI Codex 辅助新建，不是历史商业项目源码，不声称已被原客户使用或验证。不含客户设计、商标或资料。

## 使用

需要 Node.js 22 或更高版本，无需安装第三方依赖。

```sh
node cli.js --help
node cli.js examples/delivery --expect examples/expected.json
node cli.js "D:/Delivery" --require psd,jpg --out "D:/Reports/delivery.json" --strict
npm test
```

检查相同子目录和主名的 PSD/JPG 配套、预期清单缺失项、空文件、重复内容以及命名冲突。文件以流式方式计算 SHA-256，不修改或上传源文件。报告必须保存在扫描目录之外，且不覆盖已有文件。

预期清单是相对路径组成的 JSON 数组，例如 `["tea_front.psd", "tea_front.jpg"]`。示例中的 PSD/JPG 为明确标记的文本占位，并非真实设计文件。

## 能力边界

不解析 PSD，不检查文字转曲、字体、出血、颜色模式、分辨率、条码或印刷质量。默认仅报告问题；`--strict` 发现问题时返回 1，输入或 I/O 错误返回 2。没有预期清单时，无法发现整组不存在的文件。重复内容需人工确认，不自动删除。

## 贡献

欢迎提交可复现的问题或 PR，请使用虚构或获授权的脱敏示例。后续可改进命名规则、CSV 报告和图形界面。v0.1.0 的 5 项本地测试已通过。

MIT License.
