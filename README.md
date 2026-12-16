# 香港大学张江基地3D建模

简称「香港大学3D建模」。这是独立的校园建模项目，非香港大学官方发布。

这里仅保存校园建模源码、运行时建模贴图和静态 GLB。没有游戏页面、任务、人物、控制、音频、原始照片或录屏。主游戏仓库不受影响。

## 直接使用

- `models/HKU-Shanghai-Campus.glb`：全校总模型，包括建筑、道路、南草坪、连廊、球场和场地景观。
- `models/buildings/B01.glb` 至 `B07.glb`：各建筑的独立模型。文件以建筑局部原点导出；在 GLB 的额外字段中保留校园摆位。
- `models/*.glb`：分开的阶梯休息区、CDS-1 大厅、13 楼、键盘墙、翻墙走廊、环形展示空间等室内模型。
- `models/B06-Principal-Office-and-Lift.glb`：从游戏版本额外提取的静态办公室、走廊与电梯快照，不包含剧情或角色；不属于本仓导出脚本的输出。

Blender：**File → Import → glTF 2.0**。Three.js 可使用 `GLTFLoader`。模型单位为米、Y 轴向上；这是视觉复原，不是测绘成果。

## 调整模型并重新导出

```sh
npm ci
npm run export:glb
```

入口在 `src/model/buildSite.ts`，建筑尺寸与布置在 `src/model/campusParameters.ts`，地面和草坪分别在 `src/model/groundLayout.ts` 与 `src/model/lawn.ts`。导出脚本会重新载入 GLB，检查几何尺寸、三角面数量和全校场景编号。可执行 `npm run export:glb -- /tmp/campus-model-export` 将输出写到其他目录。

源自游戏建模快照 `1ad801a`。校徽、招牌与裁切贴图仅用于这套模型；本仓没有对校园模型另行授予开源许可。外部草坪贴图与字形来源见 `THIRD-PARTY-NOTICES.md`。
