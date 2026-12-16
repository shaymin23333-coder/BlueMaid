# 使用与依赖

## 软件版本

| 内容 | 本次检查环境 | 获取/说明 |
| --- | --- | --- |
| 建模母版 `BlueMaid.blend` | Blender 4.5.6 LTS | https://www.blender.org/download/lts/4-5/ |
| VRM 工程的配置编辑、MToon 与 VRM 导入导出 | Blender 4.5.6 LTS + VRM Add-on for Blender 4.10.5 | https://github.com/saturday06/VRM-Addon-for-Blender/releases/tag/v4.10.5 |
| GLB 使用 | 支持 glTF 2.0、蒙皮、形态键及动画的软件 | 此包材质使用 KHR_materials_unlit；以目标软件显示为准。 |
| VRM 使用 | 支持 VRM 1.0 的软件 | 以目标软件对 MToon、表情、弹簧骨和追踪的支持为准。 |

插件文档：https://vrm-addon-for-blender.info/ 。通过 Blender 的扩展/插件安装界面安装官方插件并启用“VRM format”，再打开 VRM 工程。本包不附 Blender、插件安装包或本机专用启动器。其他版本未作验证。

## 编辑建模母版

1. 完整解压，打开 `BlueMaid.blend`。网格、UV、材质、权重、形态键和动作都在工程内，无需 VRM 插件即可编辑。
2. 选中 `BlueMaid • Humanoid` 骨架，在 Dope Sheet 的 Action Editor 中切换 Portrait、Idle、Wave、Walk、Run、TailSwing、Talk。场景为 30 fps，请按动作长度调整播放范围。
3. 眼口和手掌形态由骨架自定义属性驱动，通常在 0–1 范围调节。动作也可能给这些属性设置关键帧；手动调整前先取消当前动作的影响。
4. 编辑 T 姿时，取消活动动作，清除姿势变换并将骨架形态属性重置为 0。`portraitHair` 用于歪头站姿发型，走、跑、挥手时为 0。
5. 长发回弹在母版动作中已烘焙到骨链。右上角打开叠加层可查看骨骼；如看不到贴图，切换到材质预览。渲染效果与 GLB/VRM 的实时材质可能不同。

## 编辑与重新导出 VRM

1. 先启用 VRM 插件，再打开 `BlueMaid-VRM.blend`。选中 `Armature` 骨架，通过插件的 VRM 1.0 面板编辑元数据、人形骨映射、表情和 Spring Bone。
2. 此工程保留 T-Pose，包含 54 个标准人形骨映射、14 条弹簧链和 15 个球形碰撞体；总骨骼数仍为 108。母版的七段动作不在此工程中。
3. 原包 `BlueMaid.vrm` 是已修正元数据的候选导出，本次原样保留。修改后请用插件导出到新文件，再核对署名、出处、许可链接、54 个映射、表情和弹簧配置。
4. 插件重新导出会重写文件结构或材质数据，结果不保证与随包 VRM 字节一致。使用普通 glTF 导出器不能保留全部 VRM 扩展配置。
5. 导入直播/追踪软件后自行配置摄像头、追踪、表情和物理参数；本包未在第三方直播软件实机测试。

## 贴图

两份 Blender 工程和三个导出文件均各内嵌两张 2048×2048 PNG 图集。`Textures/Portrait.png` 为共用的眼口/面部图集；`Textures/Satin.png` 为母版、高精度 GLB 和 VRM 的衣料/头发/配饰图集；轻量 GLB 的第二张图集与其网格烘焙对应，独立副本为 `Textures/Satin-Lite.png`，请勿与高精度图集混用。母版图片数据块 `Pearl` 与 `Ultramarine` 分别对应 Portrait 与 Satin。

打包工程内的图片路径已改为相对的 `//Textures/...`，且仍保留内嵌数据。修改外部 PNG 后，需要在 Blender 中明确重新载入/替换并重新打包贴图，再保存和导出；只替换外部文件不会自动更新内嵌副本。

## 包的范围与验证

本包是可编辑工程交付，不包含原始程序化生成脚本、历史版本和完整重建环境。仅编辑和使用这些工程不依赖 Node.js、Python 的额外包或原工作区绝对路径。

`SHA256.txt` 记录除其自身外所有文件的 SHA-256；可用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 逐项比对。检查范围和已知限制见 `CHECKS.md`。遇到材质差异时，先对照所用软件是否支持对应的 unlit/MToon 扩展。
