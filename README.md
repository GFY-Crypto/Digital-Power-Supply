# Digital-Power-Supply

数字电源 — 400V 平台 600W 隔离型双向 OBC（图腾柱 PFC + CLLLC）及其衍生模块的工程集合。

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `PFC/` | PFC 拓扑工程：图腾柱、有桥 Boost、UCC28180 400W（4 套） |
| `LLC/` | 30V/35A 半桥 LLC：原理图 / PCB、磁性元件参数、Mathcad 计算书、Simulink 仿真、`STM32/` 控制代码 |
| `BUCKBOOST/` | 300W 四开关 Buck-Boost：源码、PCB、Matlab 与开发板资料 |
| `DCAC/` | 三相逆变：控制代码与硬件资料 |
| `Code snippet/` | 通用代码片段 |

所有工程文件都放在对应模块目录内，不再依赖外部下载链接。为避免单文件体积过大，较大的工程用 **5 MB 分卷 RAR** 存放：把同一工程的全部分卷下载到同一文件夹，解压第一个分卷即可还原完整目录（缺卷会直接报错）。

LLC 的 34 MB 演示视频存放在 Releases：
https://github.com/GFY-Crypto/Digital-Power-Supply/releases/download/llc-demo-video/LLC-demo-video.mp4

## 许可 License

本项目采用 **CC BY-NC-SA 4.0**（署名—非商业性使用—相同方式共享 4.0 国际）。

- 允许：查看、下载、学习、修改、非商业性再分发。
- 要求：署名并注明来源与本仓库地址；不得用于商业用途；修改后的作品须以相同许可发布。
- 许可全文见 [LICENSE](LICENSE)；官方文本 <https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode>；中文摘要 <https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans>

商业使用请联系仓库所有者获取授权。
