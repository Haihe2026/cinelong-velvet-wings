# 银幕蝶影 · Velvet Wings

![蝴蝶从月下的银幕中飞出来，停在兔子放映员的爪尖。](preview.gif)

[看 15 秒有声短片](demo.mp4) · [下载离线练习](https://github.com/Haihe2026/cinelong-velvet-wings/archive/refs/heads/main.zip) · [English](README.md)

深夜，兔子放映员为一排排空座椅开了场电影。先看看桌上的票根。到第四个镜头，你能认出光束里的蝴蝶吗？

## 试着剪出两种破绽

解压后用浏览器打开 `index.html`，无需安装、登录或联网。互动版默认静音。

1. **让细节接不上。** 点 **Screen** 看月亮前的琥珀色翅膀。点 **Return** 回到放映室，再点 **Same wings** 切到蓝色结尾 **Blue ending**。回到 **Booth** 看票根。爪尖还是票上那只蝴蝶吗？
2. **让声音接不上。** 点 **Sound off** 打开声音，用舒适的音量按 **Replay** 重播。注意切到观众席时，放映机的声音变远了。再把 **Continuous sound** 切到 **Sound gaps** 重播，听听每次切镜少了哪一小段声音。
3. 横拖画面或拉动进度条，点 **Save PNG** 保存当前画面。蓝色结尾也能单独保存。

在 [Teruns 双图工作台](https://teruns.com/before-after-studio?utm_source=github&utm_medium=velvet_wings&utm_campaign=before-after-studio) 选入包里的[开场](before.png)和[结尾](after.png)，选 **Side by side** 左右并排后导出。对比兔子的表情和爪子。声音衔接请在离线版体验。

[分镜节奏与双语提示词](prompts.md) · [更多动画练习](https://github.com/Haihe2026/awesome-ai-motion-examples)

## 为什么把颜色和声音分开？

[CineLong](https://huggingface.co/onevfall/CineLong) 在生成多镜头长片时，能参考较早的画面和声音，也保留上一段末尾的视听信息。详见[论文](https://huggingface.co/papers/2612.48799)与[作者代码](https://github.com/onevfall/CineLong)。研究流程另需 MiniMax-H3 FL2VA 基础模型、CineLong 适配器和相应运行环境，使用时需遵守各自的许可。

本片以原创 Canvas 绘图、编排好的动作和自行合成的音效演示两种剪辑选择，未运行或评测模型。[MIT 许可](LICENSE)覆盖本项目的原创文件，包内没有外部影片、音频采样、第三方代码或模型权重。
