# VisionLab 课程模型资源

这里存放 VisionLab 第七章和第九章的可选模型附件。使用课程提交的源码包运行实验。

[下载 visionlab-v1](https://github.com/hgst111/visionlab-course-models/releases/tag/visionlab-v1) · [查看模型来源和许可](https://github.com/hgst111/visionlab-course-models/releases/download/visionlab-v1/NOTICE.txt)

## 按需安装

在 Windows 上解压课程源码包，在包含 `setup.py` 的目录打开 PowerShell。使用完整版 Python 3.11 x64。只需运行需要的那一组命令。

| 实验 | 安装与下载 | 启动 |
|---|---|---|
| SAM 2.1 视频分割 | `python setup.py --lab sam_video --github hgst111/visionlab-course-models` | `.\Start.bat sam_video` |
| BLIP 视觉问答 | `python setup.py --lab vqa --github hgst111/visionlab-course-models` | `.\Start.bat vqa` |
| Qwen3-VL 多轮问答 | `python setup.py --lab vlm --github hgst111/visionlab-course-models` | `.\Start.bat vlm` |

Qwen 的两个原始权重文件各分成三卷。安装脚本按清单下载、校验、合并，首次生成时建立本机 NF4 缓存。请预留足够空间容纳分卷、还原后的模型和缓存。SAM 视频与 Qwen 需要兼容的 NVIDIA GPU。

如果已经手动下载附件，请保留文件名，把同一实验的所有附件放在同一目录，将对应命令的 `--github hgst111/visionlab-course-models` 换成 `--release-dir "D:\Release"`。下载中断可重新运行相同命令。

## 来源

- [Meta SAM 2.1 Hiera Tiny](https://github.com/facebookresearch/sam2/tree/2b90b9f5ceec907a1c18123530e92e794ad901a4) · Apache 2.0
- [Salesforce BLIP VQA Base](https://huggingface.co/Salesforce/blip-vqa-base/tree/787b3d35d57e49572baabd22884b3d5a05acf072) · BSD 3-Clause
- [Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct/tree/ebb281ec70b05090aa6165b016eac8ec08e71b17) · Apache 2.0

上游模型参数未修改。许可文件、模型卡和分卷 SHA-256 清单随 Release 提供。其他章节的资源请按源码包说明从对应来源获取。
