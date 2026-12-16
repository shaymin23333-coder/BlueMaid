# 大肥鱼 6.2 | BlueMaid

可编辑 Blender 工程、GLB 与 VRM 1.0 角色模型配布。

![大肥鱼 6.2 正面、斜侧和侧面预览](assets/portrait.png)

她有了能动的手指、会甩的尾巴。接下来去哪里，交给你。

## 下载

**[前往 v6.2 发布页下载完整模型包](https://github.com/shaymin23333-coder/BlueMaid/releases/tag/v6.2)**

在发布页的 **Assets** 中下载 `BlueMaid-6.2.zip`（32.66 MB）和 `BlueMaid-6.2.zip.sha256`。

完整模型与 Blender 工程在该模型 ZIP 中。GitHub 自动生成的 `Source code (zip)` / `Source code (tar.gz)` 只包含此仓库的文档与预览图，不包含模型包。

网盘镜像将在可用后补充；当前以 GitHub Release 附件为准。

## 包内有什么

| 文件 | 内容 |
| --- | --- |
| `BlueMaid.blend` | 可编辑建模母版，保留网格、UV、材质、权重、形态键、108 根骨骼和七段动作。 |
| `BlueMaid-VRM.blend` | VRM 1.0 配置工程：108 根骨骼、54 个标准人形骨映射、表情、14 条弹簧链、15 个碰撞球。 |
| `BlueMaid.glb` | 高精度通用导出，195,266 个三角面、108 根骨骼、七段动作。 |
| `BlueMaid-Lite.glb` | 轻量通用导出，101,667 个三角面、108 根骨骼、七段动作。 |
| `BlueMaid.vrm` | VRM 1.0 角色，含人形骨、表情与弹簧骨配置。 |
| `Textures/` | 2048×2048 PNG 图集：Portrait、Satin 与轻量版专用 Satin-Lite。工程和导出文件中也已内嵌贴图。 |
| 使用说明与检查记录 | 依赖、署名、许可、逐文件 SHA-256 和打包检查说明。 |

母版及两档 GLB 的动作：Portrait、Idle、Wave、Walk、Run、TailSwing、Talk。VRM 配置工程保留 T-Pose，不包含母版七段动作。

## 从哪里开始

1. 完整解压模型 ZIP，用 **Blender 4.5.6 LTS** 打开 `BlueMaid.blend`，即可继续编辑，无需 VRM 插件。
2. 选中骨架，在 Action Editor 切换动作；通过骨架自定义属性调整眼口与手掌形态。
3. 编辑 VRM 配置时，先安装并启用 **VRM Add-on for Blender**，再打开 `BlueMaid-VRM.blend`；本次检查使用插件 **4.10.5**。
4. 使用虚拟形象时，将 `BlueMaid.vrm` 导入支持 VRM 1.0 的软件，并自行配置追踪、表情及物理参数。

详细步骤见 **[使用与依赖](docs/usage.md)**；包内也附有同一份说明。

## 6.2 的改动

本版精修了侧脸轮廓和两侧鬓发，沿用完整的骨架、动作与表情。高精度模型与本次 PV 实际使用的 6.2 文件直接比对，除补充的署名与来源元数据外，模型结构和二进制载荷一致。

<details>
<summary>查看 6.1 / 6.2 同机位对照</summary>

![上排为 6.1，下排为 6.2](assets/profile-comparison.png)

</details>

## 兼容性与范围

- 两份 GLB 的格式校验均为 0 错误、0 警告；VRM 为 0 错误，保留两条原有 MToon/unlit 材质扩展兼容性警告。
- 两份 Blender 工程均通过重新打开检查。VRM 工程也通过试导出，保留署名、许可、人形骨映射和弹簧配置。
- 未在第三方直播软件实机测试，未穷举多表情混合；不同软件的实时材质显示可能有差异。
- 本次公开模型、贴图与可编辑工程；程序化生成脚本、完整重建环境、视频工程、配音、音乐及片中演示软件/场景不在本包内。

检查详情：[验证说明](docs/validation.md) · [模型统计](checks/models.json) · [PV 来源比对](checks/pv-provenance.json)。

## 创作、出处与许可

**原型「溟月」@上善无形 / 女仆鲸鱼娘设计 @ZipZipPipe / 3D 建模与绑定 BlueMaid。**

- [原型出处](https://www.bilibili.com/opus/1231977657712771073)
- [女仆设计出处](https://www.bilibili.com/video/BV1tE9XBbErS/)
- [设计者相关说明](https://www.bilibili.com/opus/1247156596114456581)

沿用项目的 **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)** 许可说明：保留署名、出处和许可链接，非商业使用；分享改编时说明改动并沿用相同许可。许可适用范围与第三方权利说明见 **[LICENSE.md](LICENSE.md)**。

社区同人作品，与 DeepSeek 官方无隶属或背书关系。本次发布不新增或确认第三方角色设定、商标等权利的授权。

## 校验下载

在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 -LiteralPath './BlueMaid-6.2.zip'`，结果应为：

```text
9950d1e4bed98a04a3f2a493592db5b5809f288dd8824e981ea868713615f50d
```

ZIP 中另附 `SHA256.txt`，可核对解压后的各文件。报告问题时，请写明模型版本、软件/插件版本、所用文件和复现步骤，并附截图。

## English

BlueMaid 6.2 is a community fan-made character model distribution with editable Blender projects, high/low-detail GLB exports, VRM 1.0, and packed textures. Download **BlueMaid-6.2.zip** from the [v6.2 release](https://github.com/shaymin23333-coder/BlueMaid/releases/tag/v6.2), rather than GitHub's generated source archives. Tested with Blender 4.5.6 LTS and VRM Add-on for Blender 4.10.5. Third-party tracking/live-streaming applications have not been tested. Noncommercial sharing under the project's CC BY-NC-SA 4.0 notice; retain credits and review [LICENSE.md](LICENSE.md) for scope and third-party rights.
