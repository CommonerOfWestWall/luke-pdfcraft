# 2.2.1 源码交付

[下载冻结的产品源码 ZIP](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/download/v2.2.1/Luke-PDF-Editor-2.2.1-source.zip)，并用同一 Release 的 `SHA256SUMS.txt` 校验。逐文件清单另见 `source-manifest.json`（覆盖归档内除自身以外的每个条目），导出范围见压缩包内 `SOURCE-SNAPSHOT.md`。[上一版 2.2.0 快照](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.2.0)、2.1.1 及更早的独立保留，不覆盖。

## 它对应什么

- 上游：[storytold/pdfcraft](https://github.com/storytold/pdfcraft)，基线标签 `v0.23.2`（`1955e563`，「Merge pull request #8927 from storytold/hotfix/pdfcraft-0.23.2-candidate」）。
- 产品：鲁科 PDF 编辑器 2.2，构建/安装版本 2.2.1。本版不换基座，仍基于上游 `v0.23.2`；改动集中在补齐简体中文界面（`crates/ui-egui/src/i18n/luke.tsv` 追加 1,684 条、`luke-override.tsv` 新增 3 条，覆盖报告 `0 missing / 25 kept in English`）。
- 二进制由干净工作树的产品树提交 `6a7e21ba5` 构建（`build-info.json` 记录 `dirtyWorkingTree false`）；源码 ZIP 是验收时冻结的产品工作树（产品树 HEAD `75e39cde2`），比构建提交多一条测试断言修正 `crates/ui-egui/tests/it/look_review.rs`（不在安装包载荷内），其余与构建输入同源；它不是本渠道仓库某次提交的构建产物。
- 未声称字节级可复现构建。渠道 `v2.2.1` 标签只固定发行说明与索引，不是产品源码提交。GitHub 自动生成的 “Source code” 仅含渠道文件；**编译请取上述显式 source.zip 资产**。

## 包含与排除

保留产品代码、测试、Cargo 清单/锁文件、打包脚本和所需许可/资产。排除 Git 元数据、本机配置、运行日志、私有验收材料、用户文件及构建产物；不包含旧版 AGPL 实现。上游 CI 不会因本渠道发布而自动运行。归档共 2,003 条目（含 `source-manifest.json` 自身），逐文件 SHA-256 见 `source-manifest.json`。导出扫描的结构检查全为 0：缺引用的 include/path/workspace 0 处、缺归因的 `ATTRIBUTION` 路径 0 处、重解析点 0 处、未知凭据/私钥 0 处；由 Cargo 依赖自带的 `[[bundled]]` 条目 24 条（上游 Cargo 清单直接引入的字体、ICC 等文件本来就不在仓库里，按清单条目识别而不误报为缺失）。上游测试与 vendor 示例中的 `/Users/…` 之类路径是占位字符串，不是用户数据。

## 依赖变化

本版不换基座，依赖与 2.2.0 相同：`craft-libs` rev `9888a58`，`craft-i18n` 语料按 `craft-i18n.rev`（`866aff71`）取得。锁文件随源码包一并交付。

构建遵循源码中的 Cargo 工具链及打包说明。完整发行还依赖固定版本的开放字体输入、craft-i18n 语料目录（`CRAFT_I18N_DIR`，缺失会直接构建失败而不是打出纯英文界面）和本机 Windows/WiX 构建环境；不会把系统字体复制进源码包。离线 OCR 模型的获取/许可见打包文档和归因表。源码归档不等于完整依赖离线镜像。

## 校验的边界

SHA-256 用于确认下载完整性，不能替代代码签名，也不能防御发布账号被攻破。产品尚未签名，预览状态和未关闭验收项在 Release 中明确保留。
