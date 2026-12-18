# 城序 CityForm · 从一张图，到一座能逐栋改的城市

[English](README.en.md) · **[下载 Windows 中文版](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64.exe)** · [English for Windows](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64-EN.exe) · [中英文手册与版本记录](https://github.com/chenwangyao1990/cityform/releases/tag/v1.0.0-rc.8) · [SHA-256](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/SHA256SUMS-RC8.txt)

**Windows x64 免费内测中。** 用一张彩色草图规划海岛，或从真实街区起步。道路转弯太急，可以拉开曲线。街角需要地标，可以拖入自己的模型。拿到新的楼高表，还能按编号更新建筑，保留已经做好的街景。

[![点击下载 80 秒双语宣传片。地图切换为可编辑的三维城市](guide/cityform.webp)](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-RC8-Film-2K.mp4)

**[下载 80 秒宣传片 · 2K MP4](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-RC8-Film-2K.mp4)**　中英字幕 · 英语男声

- `00:16` 飞越 **4133 号海岛**，再看一张彩色草图如何变成街区。
- `00:32` 调整弯道和桥面高度，跟着资产库里的车驶过大桥，看桥墩和路面标线。
- `00:40` 滚动浏览模型库和材质库，放大看细节。分屏对照 GLB 导入、按材质槽换色和屋顶设备摆放。
- `00:56` 从图卡复刻海岛，再并排看团队如何用 CSV 更新楼高、打包交接工程、同步到 Godot 预览。

## 复刻片中的海岛，或先试一座小岛

**无需注册、入群或模型密钥。** 打开「作品复刻」，粘贴下方任一复刻码，点「预览复刻」。也可以点击图卡保存原始 PNG，选「载入文件或图卡」。核对平面预览后，点「复刻为新项目」。请保留 PNG 原文件，聊天软件压缩图片时可能移除参数。

| 片中海岛 · 4133 | 轻量体验 · 888 |
| --- | --- |
| [<img src="guide/island-4133.png" alt="4133 号海岛复刻图卡，点击打开原始 PNG" width="225">](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-4133.png) | [<img src="guide/island-888.png" alt="888 号海岛复刻图卡，点击打开原始 PNG" width="225">](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-888.png) |
| **1,790 × 1,300 米** · 212 栋建筑、18 条道路、557 棵树。试着沿海湾选一段路，拉动曲线，再给街角换一栋地标建筑。 | **800 × 800 米** · 27 栋建筑、13 条道路、331 棵树。双击对象列表中的建筑，进入 Solo，显示半透明周边，试着把外墙换成砖材。 |

**4133 号海岛** · [保存原始 PNG](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-4133.png)

```text
CF6-9800-00G4-NQYA-544W-4RPK-ZQB7-HCK4-33EH
```

**888 号小岛** · [保存原始 PNG](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-888.png)

```text
CF6-9600-003F-0S06-838H-6MN3-9J8R-Z9AA-85MJ
```

想和朋友比方案？共享同一张图卡，各做一版。图卡和复刻码只还原初始布局。要让同事接着改，导出 `.citypack`，把手工编辑和用到的资产一起交过去。

## 从空白到街区，有三种起点

| 手头的资料 | 在城序里怎么做 |
| --- | --- |
| 一个想法 | 在「生成场景」选城市、岛屿或山地。改地图尺寸、种子、水域比例、街区间距、曲线比例、楼层和植被密度，看平面预览后生成。参数生成可离线使用。 |
| 一张分区图 | 直接画，或导入分区图。红色放建筑、黑色画路、蓝色留水、绿色种树。用灰度图控制地形起伏。 |
| 一处真实街区 | 框选 OpenStreetMap 数据，或使用支持的地区 PBF、GeoJSON。生成后可以分别选中楼、路和水面，再把自己的提案放回原有街区。 |

![左侧绘制分区，右侧同步查看建筑、道路、水面和林地的平面预览](guide/raster.jpg)

## 用模型和材质做出自己的街道

| [模型库 · 200 个内置预设](guide/gallery.jpg) | [材质库 · 100 种通用材质](guide/material.jpg) |
| --- | --- |
| ![模型库筛选与三维预览](guide/gallery.jpg) | ![独立墙面材质和纹理控制](guide/material.jpg) |
| 按类别、尺寸和来源筛选。把常用模型加星放进「我的收藏」，直接拖入场景，或点「添加」再选落点。想试另一种街区风格，先预览批量替换的对象。 | 在「材质分配」里选墙面、屋顶或玻璃，按类别和缩略图挑选。单独调整颜色、铺贴尺寸、方向、粗糙度、金属度和透明度，也可把设置复制给别的对象。 |

**把工作室的模型也放进来。** 在「资产库 → 导入模型」选择带内嵌贴图的 GLB，检查尺寸、朝向和分类。为玻璃、木饰面、基座分别命名材质槽，就能在城序里只换玻璃，保留其余表面。模型有修改时可添加新版本，再核对替换范围。[查看导入窗口](guide/upload.jpg)

![自定义服务亭按材质槽拆分，可分别替换各个部位](guide/slots.jpg)

![在桌面编辑器中选中海岛上的建筑，分别编辑各层和材质](guide/editor.jpg)

## 快速改方案，保留已经做好的部分

- **对象和图层**　双击定位，复制、锁定或隐藏。Ctrl 多选，Ctrl + G 打组，Ctrl + Shift + G 解组。Solo 里的周边白模可供吸附对齐，避免误改邻楼。
- **道路和桥梁**　双击插点，分别调整平面贝塞尔曲线与纵断面。再调车道线、路口退距、过街线、桥面高度、桥墩样式和间距。用三维预览核对转弯和接坡。
- **建筑与环境**　编辑层数、开间和立面，把屋顶设备逐件摆放、复制或旋转。用笔刷塑造地形、涂抹地表和种树，用样条排布路灯与围栏。水面可换颜色、波纹和岸边泡沫。
- **展示**　选中对象环绕查看，或选角度、尺寸和格式输出 PNG、JPEG、WebP。保存后点路径打开导出目录。

![道路节点、平面曲线和纵断面在同一窗口编辑](guide/nodes.jpg)

## 从资料更新到团队交接

**同事发来一张新楼高表，怎么改一座已经做完的城？** 在合成海岛里打开「补充资料 → 试用补录示例」。按来源 ID 匹配，检查高度单位和每条变更，确认后写入。换成自己的 CSV 前，可先下载补录模板。图纸可用 DXF 配准，GeoJSON 可追加地物，图片和文字可关联到具体对象。

[<img src="guide/csv.jpg" alt="CSV 补录预览，示例楼高从 3.25 米更新为 24 米" width="480">](guide/csv.jpg)

| 对方想做什么 | 交给对方什么 |
| --- | --- |
| 从同一布局各做一个设计 | 纯参数场景的复刻码或原始 PNG 图卡。它只包含种子和初始参数，手工编辑、真实地图和导入图像不会随码传递。 |
| 在另一台电脑继续编辑 | 便携工程包 `.citypack`。先做版本备份，再核对工程和资产是否完整、是否获准分享。 |
| 在制作工具里继续加工 | 同步到 Godot 4 独立窗口预览。使用 Blender 或 Unreal Engine 时，先导出 GLB，再手动导入并核对比例和材质。 |
| 复核一批工程 | 用「专业交付与企业批处理」检查对象、引用和问题清单，比较版本，导出 HTML 报告、CSV 或汇总 ZIP。 |

协作通过文件、数据更新和预览完成。RC8 不提供多人实时共同编辑。

## 下载和第一次运行

| Windows x64 · RC8 | 操作指南 |
| --- | --- |
| [简体中文桌面版](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64.exe) | [中文图文手册](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-zh-CN.html) |
| [English desktop](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64-EN.exe) | [English guide](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-EN.html) · [英文界面入门](README.en.md) |

两份离线手册均可切换语言，含 **22 章、67 个操作要点、39 张实机截图**。截图沿用中文界面，英文版操作示意见英文 README。

1. 准备 WebView2 运行时、支持 WebGL 2 的显卡和可写的非 C 盘本地目录。更新前请备份重要工程并验证副本。两个语言版本共用本机工作区，切换时先关闭当前程序。
2. 两个 EXE 都**未进行 Windows 代码签名**。在下载目录运行下方命令，按文件名对照[完整 SHA-256 清单](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/SHA256SUMS-RC8.txt)。摘要只核对内容，不能认证发布者。若来源可疑、摘要不符或安全策略阻止运行，请停止并保留系统保护。
3. 双击程序，阅读并同意免费测试版声明，选「免费开始创作」。同一设备的访客共用访客工作区。GitHub 自动生成的 Source code 压缩包只含公开操作资料，运行请下载 EXE。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\CityForm-1.0.0-rc.8-Windows-x64.exe
```

<details>
<summary>RC8 修复和使用边界</summary>

- 拼接分区海岸线，改善湖泊、水库和内部岛屿的识别。旧工程保留原状。要应用新版逻辑，请先备份，再重新取数并另建场景。源数据不完整时请换范围或数据包。
- 改善 Godot 同步时部分被路口、地表完全覆盖的要素缺少几何的问题。可重新同步旧工程。
- 地图覆盖、在线服务和网络速度因地区而异。部分高度和道路尺寸为估算值，重要用途请另行核实。
- 免费测试版供体验、学习和创作。未经许可不得售卖软件、收费分发或冒充官方发行。使用和分享资料前请核对授权和署名。[使用声明、数据和费用](PRIVACY.txt) · [第三方说明](THIRD-PARTY.txt)

</details>

## 把你的版本带回来

[加入企微交流群](https://c.weixin.com/g/LH1xXUY4SWeLpVnZ) · [联系作者申请新功能试用](https://work.weixin.qq.com/u/vc500507c4f976b57e?src=wx&bb=3fa6ac5306) · [提交公开反馈](https://github.com/chenwangyao1990/cityform/issues)

试试给 4133 号海岛设计一条滨海大道，或把 888 号小岛做成度假区，分享一张同角度的前后对比图。也可以只告诉我们，你在哪一步停了下来。

**智能 API 可选。** 场景助手能按对象数据查询楼栋数量和高度。自定义模型网关、本机只读 API 需要另行申请试用。私下向作者分享一份有权展示的作品，获得试用凭证后在本机管理员工作区激活。[接入示例及权限](ASSISTANT-API.md) · 第三方模型可能收费。

使用统计默认关闭。反馈可复制或保存 TXT，确认接收地址后再提交。回环地址只连接本机。请勿公开密钥、客户工程、个人信息或敏感坐标。

<sub>影片包含实机界面和基于示例数据制作的三维镜头。光照、远景、车辆运动与摄影机运镜为影片单独制作，画面不代表桌面版实时渲染性能。英语旁白由 Kokoro 在本地合成，配乐与音效为本片原创。深圳示例使用 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · Mapzen Terrain Tiles · USGS。 [中文字幕](guide/CityForm.zh-CN.srt) · [English subtitles](guide/CityForm.en.srt)</sub>
