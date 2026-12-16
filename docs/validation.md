# 打包检查记录

本次本地打包检查日期：2026-12-16。原模型、候选包和 PV 素材保留；未上传或对外发布。

## 文件来源

- 两份 GLB 和 `BlueMaid.vrm` 与 `BlueMaid-Release/candidate` 对应文件的 SHA-256 完全一致。保留候选 VRM 已修正的权限与署名，不使用原 dist 中旧权限的导出覆盖。
- 高精度 GLB 与 PV 实际加载的 `BlueMaid-PV/revision-06.2/source/BlueMaid.glb` 对比，除 asset 署名和来源元数据外，模型 JSON 与二进制载荷一致；见 [PV 来源比对](../checks/pv-provenance.json)。
- 建模母版来自候选包；VRM 配置工程来自 `BlueMaid-Rig/revision-06.2/dist/BlueMaid-VRM.blend` 的副本。本次只更新工程说明、相对贴图路径及 VRM 元数据。
- 两份工程保存前后对比网格、UV、形态键、权重、骨骼和动作关键帧摘要均一致；VRM 的人形骨、表情及弹簧配置保持一致，见 [工程检查](../checks/projects.json)。

## 格式与工程检查

| 文件 | 检查结果 |
| --- | --- |
| BlueMaid.glb | glTF Validator：0 错误、0 警告；195,266 个三角面、108 根骨骼、17 个网格、七段动作。 |
| BlueMaid-Lite.glb | glTF Validator：0 错误、0 警告；101,667 个三角面、108 根骨骼、17 个网格、七段动作。 |
| BlueMaid.vrm | glTF Validator：0 错误、2 条 MULTIPLE_EXTENSIONS 警告；分别来自两份材质同时使用 MToon 和 KHR_materials_unlit，与原定稿一致。 |
| BlueMaid.blend | Blender 4.5.6 LTS 在未启用 VRM 插件时可打开；17 个网格、108 根骨骼、七段动作；两张内嵌贴图完整，无未打包外部依赖。 |
| BlueMaid-VRM.blend | Blender 4.5.6 LTS + VRM Add-on 4.10.5 可打开；108 根骨骼、54 个标准映射、14 条弹簧链、15 个碰撞球；两张贴图内嵌。 |

VRM 工程的署名、出处和许可字段已与候选 VRM 对齐；通过插件试导出后回读，也保留了这些字段及 54 个映射、14 条弹簧链、15 个碰撞球。试导出仅用于检查，不替换包内 VRM。见 [工程回读和试导出](../checks/native-preflight.json)。

三个导出文件的贴图均内嵌，独立 PNG 与对应内嵌字节一致。高精度/VRM 的 Satin 与轻量版的 Satin-Lite 分开附带，避免混用。

## 解压验收

逐文件 SHA-256 记录在 `SHA256.txt`（不包含清单自身）。最终 ZIP 要经过 CRC 检查、解压到独立目录、逐项 SHA-256 比对，并在该目录重新打开两份 Blender 工程；完整验收报告与 ZIP 的 SHA-256 在 ZIP 旁单独交付，以避免自引用校验。

归档采用显式文件清单，只收入角色模型、两份 Blender 工程、图集、说明和检查记录，不含成片、WeftCut、声音、音乐、私有素材、依赖安装包或构建缓存。

## 检查范围

此处的格式检查不等同于所有软件的兼容性认证。未在第三方直播软件实机测试，未穷举多表情混合。VRM 材质扩展警告仍保留，目标软件显示可能有差异。本次技术检查不新增或确认第三方角色设定等权利的授权，详见 `LICENSE.md`。
