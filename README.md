# 民族管弦乐舞台 v10 —— 颤音琴移到马林巴正后方

v10 在 v9 基础上按最新要求修改；v1–v9 目录与旧链接保持不动。

**新的 3D 预览（可直接发微信）：**
<https://lwl-xjtu.github.io/minyue-stage-v10-preview/>

二维码：[share/qr-public.png](share/qr-public.png)

## 1. 本版改动：颤音琴移到马林巴后面

- 马林巴位置不变：琴体中心 `(-8.60,-0.40) m`，缩小尺寸保持 0.62 宽 × 0.80 高，无椅。
- 颤音琴从原来的 `(-7.10,-0.40)`（马林巴右侧并行）移到马林巴**正后方**：
  - 琴体中心 `(-8.60,+0.40) m`，与马林巴同一 x、向舞台后方（+Y）退 0.80 m。
  - 两架琴前后之间留约 0.33 m 净距；与钢片琴、定音鼓、左侧弦乐均无碰撞。
  - 颤音琴的谱架跟随移到 `(-7.86,+0.30) m`，麦架跟随移到 `(-7.80,+0.72) m`；两者都在颤音琴右侧、无碰撞。
- 颤音琴仍无演奏椅（按 v9 的“打击乐椅子只留定音鼓和小军鼓”执行）。

## 2. 那把椅子：D7 大提琴椅（无需再搬）

- 你确认的“那把需要跟过来的椅子”是 **D7 大提琴椅**；它已经位于 **左弦乐前排 `(-3.35,-0.70) m`**，与 D5、E5 等前排大提琴同排、旋转 +90°侧向面朝指挥台。
- 同列的**空预备椅 EX-01** 在内排 `(-3.35,+0.15) m`；左侧弦乐仍为10张椅子（9位演奏员+1张空椅）。
- 本版未改动任何弦乐椅子。

## 3. 保持 v9 的全部其他设置

- **古筝 ↔ 马林巴/颤音琴区域互换**：古筝 O5/O6 压缩0.82，改为+90°侧向（面向中心），椅子在 `(-6.65,-1.29)`、`(-6.65,+0.16)`；琴体在椅子前方(+X)0.55m，谱架/麦架在(+X)前方。
- **左右弦乐各10张椅子**：左侧9位+1张空预备椅；右侧保留 J/K/L 二胡、M 高胡、N 中胡共10人（原最外列两把低音提琴C5/C6已撤出）。
- **打击乐椅子只留定音鼓和小军鼓**：其余8站保留乐器、谱架、麦架但无椅。
- **两侧弦乐麦克风在两把椅子中间**：y=-0.275 m，x=各列中心。
- **无钢琴**：钢琴、钢琴手和钢琴椅均已删除。
- **无多余说明文字**：页面仅保留“扬琴×2、左侧弦乐、右侧弦乐、古筝×2”四个简单标签；说明面板只留统计、操作、技术说明。

## 4. 数量

| 项目 | 数量 |
|---|---:|
| 演奏员 | **67** |
| 椅子 | **60**（含1张空预备椅；8个打击乐站无椅） |
| 音乐谱架 | **58 + 1**（含1个指挥谱架） |
| 电容麦架 | **36** |

## 5. 碰撞与页面测试

- Blender 低层（0.30 m）几何审计：椅子×椅子0、椅子×乐器0、乐器×乐器0、乐器×谱架0、乐器×麦架0、谱架×谱架0、谱架×麦架0、麦架×麦架0。
- 颤音琴与马林巴前后净距约 0.33 m；颤音琴、谱架、麦架与钢片琴、古筝、左侧弦乐均无碰撞。
- 手机视口（390×844）公网页面已测：加载、拖动、缩放、机位、说明面板正常，无 JS 错误。

## 6. 文件与重建

```powershell
& 'D:\Softwares\Blender\5.3.1\blender.exe' --background --factory-startup --python scripts\build_scene.py
& 'D:\Softwares\Blender\5.3.1\blender.exe' --background --factory-startup minyue-stage-v10.blend --python web3d\export_scene.py
& 'C:\Users\Administrator\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe' web3d\build_page.py
```

- 公网链接：<https://lwl-xjtu.github.io/minyue-stage-v10-preview/>
- 二维码：[share/qr-public.png](share/qr-public.png)
- 单文件 3D 页面：[share/index.html](share/index.html)
- 可编辑场景：[minyue-stage-v10.blend](minyue-stage-v10.blend)
- 数据：[data/seating.csv](data/seating.csv)、[data/extra_chairs.csv](data/extra_chairs.csv)、[data/layout.json](data/layout.json)、[data/music_stands.csv](data/music_stands.csv)、[data/microphones.csv](data/microphones.csv)、[data/percussion_stations.csv](data/percussion_stations.csv)

本轮优先交付 3D 互动页和二维码；v10 的静态 PDF/座位图/视频未重新导出。
