# Duet · 无线耳机

一镜 14 秒，24 fps，1280 × 720。从触控圆盘走向双耳与充电盒，回看塞头、触点及磨砂内衬。

- 两个成片分别是 `07_output/Silent.mp4`（无音轨）与 `07_output/Sound.mp4`（原创非音乐音效）。声音用于广告节奏，并非产品发声记录。
- 先看 `08_preview/Preview.mp4`。首、中、尾为 1、168、336 帧。Contact.jpg 为三帧联系表，FrameMatch.jpg 左图为原序列，右图为同一显示时间的 MP4 解码图。Timeline.jpg 可检查节奏，Cover.jpg 是末帧封面。JPEG 仅供浏览。
- Blender 4.3.2 打开 `01_project/Duet.blend`。切换到渲染视图。相机 Orbit 的位置、角度与节点动画都可编辑。材质使用可编辑的反射空间光卡与柔和扫光，以法线、视角和粗糙度塑形。移动 Sweep 标记的数值节点关键帧可改变扫光时机。修改相连的明暗混合、反射颜色与表面材质可改外观。该方案是风格化棚拍模拟，不作实物光学测量。
- 完整序列在 `04_render/`。从根目录另起空目录试渲，运行 `blender -b 01_project/Duet.blend -o //../test/F_#### -f 168`。完整重渲先另存项目副本，确认 `04_render` 为空后在副本中调用 `blender -b 01_project/Duet.blend -a`，避免覆盖原始帧。
- `05_edit/Assembly.blend` 内有一条 336 帧相对路径序列和一条 48 kHz 音效轨。请保留目录关系。音效源为 `06_audio/sonic.py`，Python 3 + NumPy 可在脚本副本旁运行 `python3 sonic.py 5460` 生成 Sound.wav。已交 WAV 可直接使用，无需 Python。
- 成片由 FFmpeg 编码。仅在 07_output 为空、08_preview 中无 Preview.mp4 的副本中，于根目录运行 `sh 05_edit/encode.sh`。先生成静音画面，再复用相同视频流加入 AAC。剪辑工程用于编辑，没有另加滤镜、调速、补帧或二次压制。
- 核对文件可于根目录运行 `sha256sum -c SHA256SUMS`。技术检测详见 08_preview/Checks.json、Reopen.json 及 manifest.json。H.264 是有损输出，不能要求与 PNG 逐像素相同。
