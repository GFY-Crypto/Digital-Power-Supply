# Digital-Power-Supply

数字电源 — 400V 平台 600W 隔离型双向 OBC（图腾柱 PFC + CLLLC）及其衍生模块的工程集合。

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `PFC/` | PFC 拓扑工程：图腾柱、有桥 Boost、UCC28180 400W 等 |
| `LLC/` | 30V/35A 半桥 LLC 工程：原理图 / PCB、磁性元件参数、Mathcad 计算书、Simulink 仿真、STM32 代码 |
| `BUCKBOOST/` | 300W 四开关 Buck-Boost：源码、PCB、Matlab 与开发板资料 |
| `DCAC/` | 三相逆变：控制代码与硬件资料 |
| `Code snippet/` | 通用代码片段 |

源码归档、PCB 工程、演示视频等大文件超出仓库单文件限制，存放在 **Releases** 中，各目录的 README 里有对应下载链接（分卷需全部下载后解压第一个分卷）。

## 许可 License

本项目采用 **CC BY-NC-SA 4.0**（署名—非商业性使用—相同方式共享 4.0 国际）。

- 允许：查看、下载、学习、修改、非商业性再分发。
- 要求：署名并注明来源与本仓库地址；不得用于商业用途；修改后的作品须以相同许可发布。
- 许可全文见 [LICENSE](LICENSE)；官方文本 <https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode>；中文摘要 <https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans>

商业使用请联系仓库所有者获取授权。
