# 鲁科 PDF 编辑器 2.2

基于 [PdfCraft](https://github.com/storytold/pdfcraft) 的中文、离线优先定制版，面向 Windows，并与鲁科 Look 的离线审读产物配合使用。

## 下载 2.2.0 公开预览版

**这是未签名预览版，不是稳定版。** 2.2.0 把整棵产品树从官方 PdfCraft `v0.21.1` 抬到 `v0.23.2`——两版之间上游走完 1,739 个提交，这不是挑几个补丁移植，而是换基座。用户能直接看到的变化：阅读区滚动条改为悬浮式，整数倍缩放时页面不再漂移；打印按每一次打印任务独立保留驱动设置，纸张列表改用打印机自带尺寸；批注时间戳改用 PDF 文件自己的日期，不再被本机时区写错；新增「空间审计」，按行列出文件里谁占地方；自动打标签按字号与字重共同判定标题层级；希腊文/西里尔文的新增文本改用自带 `Inter` 面绘制，不再出现问号或方块；文档标签很多时可用滚轮翻动溢出部分；另有一批读写正确性修复（孤立负号不再 panic、测量工具读得懂复合与分数数字格式、优化器对同一目标名的多个引用只复制一次，涂黑/签名/渲染/表单各若干）。中文界面按上游 11 月新语料重补 159 条译文，覆盖报告对简体中文是 **`0 missing` / 23 kept in English**（其中 20 条是上游自己写成英文的行，另 3 条是 `X`、`Y`、`DPI`）。

产品显示版本 2.2，开始菜单与快捷方式名称同步到 2.2；安装/更新版本是 2.2.0，可执行文件版本资源 2.2.0.0。安装目录仍是独立的 `Luke PDF Editor 2`，安装/升级标识不变，可从任何旧版（含 2.1.1、2.1.0、2.0.9 及更早）直接升级；保留中文、鲁科图标、独立安装身份与 2.0.3–2.1.1 的既有修复。包比上一版大一截（MSI 71 MB → 100 MB），这是基座本身变大：上游自己的 `v0.23.2` 包也从 95 MB 涨到 124 MB，我们始终是同版上游的 80% 左右。**本轮未在本机实测安装/升级/卸载与缩略图生命周期**（构建环境不允许提权启动安装程序，须由你在自己的终端执行）；Windows 可能显示未知发布者或信誉提示；不要关闭系统防护，无法确认来源时不要运行。请备份重要 PDF，先用副本试用。中文 OCR 精度不作保证。

- [2.2.0 版本说明与全部下载](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.2.0)
- [Windows x64 安装版 MSI](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/download/v2.2.0/Luke-PDF-Editor-2.2.0-x64.msi)
- [Windows x64 免安装版 ZIP](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/download/v2.2.0/Luke-PDF-Editor-2.2.0-portable-x64.zip)
- [源码快照与构建说明](SOURCE.md)
- [完整性校验文件](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/download/v2.2.0/SHA256SUMS.txt)
- [保留的 2.1.1 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.1.1)
- [保留的 2.1.0 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.1.0)
- [保留的 2.0.9 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.0.9)
- [保留的 2.0.8 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.0.8)
- [保留的 2.0.7 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.0.7)
- [保留的 2.0.6 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.0.6)
- [保留的 2.0.4 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.0.4)
- [保留的 2.0.3 历史版本](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases/tag/v2.0.3)

安装版需要管理员权限，可选择父目录，程序使用其下独立的 `Luke PDF Editor 2` 文件夹。再次打开同一 MSI 可修复或卸载，也可从 Windows 已安装应用及开始菜单卸载。免安装版应完整解压到可写目录后运行 `pdfcraft.exe`，不要只复制一个 EXE。两种方式均不强改默认 PDF 应用。

后续版本集中放在 Releases，无需逐人索取安装包。**已安装的 2.0.9 及之后的版本：网络可达时，在软件中点“检查更新”可以看到 2.2.0 并点“下载”**。已安装的 2.0.7 或 2.0.8 也可以被发现，但那两版的检查更新仍是 5 秒总超时、不读系统代理，失败时请从本页手动下载。2.0.3/2.0.4 的旧检查更新界面无法自行发现新版，请从本页手动下载。2.2.0 显示已是最新；将来通过同一渠道发布的新预览版也可被发现。程序不会自动下载安装。

**手动更新步骤**：软件内“检查更新”→“下载”→选择 2.2.0 MSI（安装用户）或 ZIP（免安装用户）→核对 `SHA256SUMS.txt`→备份重要文档、保存并退出旧版→运行 MSI 按向导更新，或将 ZIP 完整解压至新文件夹运行。不要把免安装 ZIP 覆盖安装目录，不要同时运行两个版本。旧版免安装配置不要删除；升级前保留原包，安装失败时停止操作并保留系统日志。软件内下载按钮打开本仓库的对应版本页面，由用户选择下载和安装，不会静默执行安装器。即使检查更新失败，离线 PDF 功能不受影响。

- [鲁科版本下载页](https://github.com/CommonerOfWestWall/luke-pdfcraft/releases)
- [Windows x64 公开预览更新索引](https://raw.githubusercontent.com/CommonerOfWestWall/luke-pdfcraft/main/updates/windows-x86_64.json)
- [索引与后续更新规则](UPDATES.md)

更新索引现包含已验收的公开预览版。为兼容已安装客户端，JSON 中 `channel: stable` 仅保留为旧协议字段，**不代表稳定版认证**；版本仍明确标为未签名公开预览。GitHub `/releases/latest` 可能返回 404，软件不依赖该稳定版接口。不要下载 PdfCraft 上游包替代鲁科，也不要把旧版鲁科 0.x 包当成 2.0。GitHub 在大陆的可达性取决于用户网络。

## 项目边界

- 这里是鲁科定制版，不是 PdfCraft 官方发行渠道；不使用上游安装/升级标识冒充官方。
- 旧版 [luke-pdf-editor](https://github.com/CommonerOfWestWall/luke-pdf-editor) 及其 AGPL 历史独立保留；旧版代码不移入本项目。
- 基础代码沿用 PdfCraft 的 MIT OR Apache-2.0 授权，并保留上游版权与归因。图标、字体、模型和依赖另按各自许可分发。源码快照保留归因与许可文件。本仓库的 Git 历史是发行渠道文档；产品源码以单独冻结快照交付，不将渠道提交冒充二进制构建提交。
- 不默认开启遥测、云上传或自动安装；将来有可用更新时应由用户确认下载/安装。离线 PDF 功能不因联网检查失败而失效。
- 未关闭全部发布条件前不承诺生产可用；预览版验收不等于全部安装、升级、卸载与资源管理器集成验收完成。
