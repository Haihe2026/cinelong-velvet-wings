# Velvet Wings · 银幕蝶影

![A butterfly leaves a moonlit cinema screen and alights on a rabbit projectionist’s paw.](preview.gif)

[15-second film with sound](demo.mp4) · [Offline editing exercise](https://github.com/Haihe2026/cinelong-velvet-wings/archive/refs/heads/main.zip) · [中文版](README.zh-CN.md)

A rabbit starts a late show for an empty house. Look closely at the ticket on the counter. By the fourth shot, can you tell which butterfly came out of the light?

## Make two continuity mistakes

Unzip the download and open `index.html` in a browser. No installation, account or network required. The interactive player starts muted.

1. **Lose a detail.** Select **Screen** and study the amber wings against the moon. Select **Return**, then press **Same wings** to switch to **Blue ending**. Jump back to **Booth**. Does the ticket still belong to the butterfly on the paw?
2. **Lose a sound.** Press **Sound off** to enable audio at a comfortable volume and press **Replay**. The motor gets quieter in the auditorium. Now switch **Continuous sound** to **Sound gaps** and replay. Listen for the missing fraction of a second when the picture cuts.
3. Drag the picture or use the slider to stop anywhere. **Save PNG** captures the current frame, including your chosen ending.

For a two-picture exercise, open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=velvet_wings&utm_campaign=before-after-studio). Pick [before.png](before.png) and [after.png](after.png), choose **Side by side** and export the comparison. Find what changed in the rabbit’s face and paw. The interactive sound comparison lives in the offline player.

[Shot prompts and timing](prompts.md) · [More motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

## Why these controls?

[CineLong](https://huggingface.co/onevfall/CineLong) combines selected earlier references with recent audiovisual context for long multi-shot generation. Read the [paper](https://huggingface.co/papers/2612.48799) and [authors’ implementation](https://github.com/onevfall/CineLong). Running that research pipeline requires the MiniMax-H3 FL2VA base, the CineLong adapter and a compatible environment under the applicable licenses.

This short uses independent Canvas drawings, a programmed timeline and original synthesized effects. The switches illustrate two editing choices. No model was run or evaluated. [MIT](LICENSE) applies to these original project files. No outside footage, audio samples, code or weights are bundled.
