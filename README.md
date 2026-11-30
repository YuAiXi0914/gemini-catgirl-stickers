# Gemini猫猫娘表情包

一套收录 **166 张透明背景动态 GIF** 的猫猫娘表情包。按 15 种聊天场景整理，涵盖打招呼、点赞、投喂、发呆、犯困和工作等日常反应。提供 240×240 轻量版和 720×720 高清版，也可导入 AstrBot 的 `meme_manager`。

<p align="center">
  <img src="previews/overview.png" alt="Gemini猫猫娘表情包精选八格预览" width="760" />
</p>

[查看全部 166 张预览](previews/全部166张总览图.png) · [打开 Release 下载页](https://github.com/YuAiXi0914/gemini-catgirl-stickers/releases/latest)

## 选一个版本

| 版本 | 规格 | ZIP 大小 | 下载 |
| --- | --- | ---: | --- |
| 240Lite | 240×240，单张不超过 500 KiB | 62.2 MiB | [下载轻量版](https://github.com/YuAiXi0914/gemini-catgirl-stickers/releases/download/v2026.11.30/gemini-catgirl-stickers-gif-240-500k.zip) |
| 720HD | 720×720 | 240.1 MiB | [下载高清版](https://github.com/YuAiXi0914/gemini-catgirl-stickers/releases/download/v2026.11.30/gemini-catgirl-stickers-gif-720-hd.zip) |

两个版本包含同一套动作，ZIP 中另附透明立绘、预览图和表情清单。

## 导入 AstrBot

1. 选一个版本，将 ZIP 解压到 `data/plugin_data/meme_manager/packs/gemini-catgirl-stickers/`，确保 `manifest.json` 与 `memes/` 位于该目录下。
2. 在 AstrBot 后台或插件配置中启用 `gemini-catgirl-stickers` 并重载插件。

两版使用同一个包 ID，切换版本时请选用其中一版。若你的 `meme_manager` 支持自定义 GitHub 源，可填写本仓库地址来导入仓库根目录的轻量版。

## 15 种表情分类

生气、安慰、疑惑、娱乐、吃喝、打招呼、开心、喜欢、调皮、红包与打赏、难过、害羞、困倦、惊讶、工作。

## 制作与素材来源

- **形象来源为 ZipZipPipe。**
- 外观图层由 **Gemini 4 Neon** 调用 **ChatGPT 6.2sol** 完成，素材整理与组装由 **Gemini 4 Neon** 完成。
- 基础骨架与预设动作来自 **EmoteLab v0.7.0** 的 **CoffeeBean** 内置资源，动画由 EmoteLab 渲染导出。

[查看完整署名](LICENSE-ASSETS.md)
