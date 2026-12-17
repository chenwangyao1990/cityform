# 城序 CityForm　·　Windows 创作者公测版

[English](README.en.md)　|　[版本与下载](https://github.com/chenwangyao1990/cityform/releases/tag/v1.0.0-rc.8)　|　[中文图文手册](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-zh-CN.html)　|　[English guide](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-EN.html)

从一个随机种子、一张分区图或一份地图数据出发，做一座能逐栋编辑的三维城市。可在本机设计海岛街区、调整道路桥梁、替换建筑外观，再导出图片、可复刻图卡或 GLB。

**[下载 Windows x64 桌面版 · 1.0.0-rc.8](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64.exe)**　·　[下载 SHA256SUMS.txt](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/SHA256SUMS.txt)

![在海岛示例中选中建筑，左侧管理图层，右侧编辑材质和尺寸](guide/editor.jpg)

## 打开第一个工程

1. 准备 Windows x64、WebView2 运行时、支持 WebGL 2 的显卡，以及一个可写的非 C 盘本地目录。建议将 EXE 放在 D 盘或 E 盘。更新前导出并验证重要工程的 `.citypack` 副本。
2. 本版 **未进行 Windows 代码签名**。请先检查仓库地址和版本，在下载文件夹的 PowerShell 中运行下方命令。结果应与这里和校验清单中的 EXE 摘要一致。[Get-FileHash 使用说明](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)
3. 核对后双击程序，阅读并同意免费测试版声明，点击「免费开始创作」。访客可直接使用示例，无需注册、发作品或接入付费模型。访客工程在同一设备上共享。
4. 打开「生成场景」，选择参数生成，试试海岛和不同的随机种子。核对平面预览再生成。双击对象列表中的建筑聚焦，拖入一棵树，调整材质，再从「交付导出」保存图片。
5. 「作品复刻」可导出带初始布局参数的图卡。要保留后续编辑，请另存便携工程包。点击底部「导出目录」核对结果。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\CityForm-1.0.0-rc.8-Windows-x64.exe
```

**EXE SHA-256**　`8ac4acfbbf3fb7d0f63faad94c00afff9b02d54130ba1427169265a2128469b6`

摘要只用于核对文件内容，无法认证发布者身份。文件不符、来源可疑或系统安全策略阻止时请停止运行，保留安全设置。GitHub 自动生成的 Source code 压缩包仅含本仓库说明与配图，运行请下载上方 EXE。

## 从资产库开始细化

| 想做什么 | 在桌面版中操作 |
| --- | --- |
| 布置街区 | 在 200 个内置预设中按类别、尺寸和来源筛选。拖到场景，或点「添加」再单击落点。点星标加入「我的收藏」。 |
| 使用自有模型 | 「资产库 → 导入模型」选择内嵌纹理的 GLB。检查单位和朝向，保留独立材质名称。用「新版本」更新，替换前核对目标尺寸。 |
| 调整材质 | 选中资产后在「材质分配」按部位选择。外墙、玻璃等可分别使用 100 种通用材质中的不同样式。 |
| 整理和对齐 | Ctrl 多选，Ctrl + G 打组，Ctrl + Shift + G 解组。进入 Solo 可调出半透明周边进行吸附。 |
| 调道路和场地 | 编辑节点、纵断面和桥隧，再用地形及树木笔刷补充细节。 |
| 检查交付 | 先在 Godot 4 中预览。也可把 GLB 手动导入 Blender 或 Unreal Engine，核对尺寸、图层和材质。 |

![按模型原有的材质槽分别指定外观](guide/slots.jpg)

两份离线手册均含 **22 章、67 个操作要点、39 张实机截图**。下载 HTML 后即可独立阅读，支持搜索、章节跳转和图片放大。

## RC8 修复

- 合并地图分区后再拼接海岸线，识别湖泊、水库及内部岛屿。旧工程不会被自动改写，请备份后重新取数、另建场景。源数据缺边时请调整选区或更换区域包。
- 调整 Godot 同步中完全被路口或其他地表覆盖的要素，保留可定位的几何。旧场景可重新同步。
- 反馈与咨询可以复制、保存 TXT，或确认接收地址后另行提交。本机地址只连接本机服务。希望作者看到时，请通过企微发送脱敏说明。

## 智能 API 与作品交流

在「创作者社区」联系作者，私下分享一份有权公开的作品，申请限期试用账号。登录本机管理员工作区，在「模型配置 → 本机只读 API」登录并激活。可按需接入自选兼容模型或为本机助手签发只读令牌。[查看权限、费用和接入示例](ASSISTANT-API.md)

请勿公开激活密码、模型密钥、只读令牌、客户工程或个人信息。试用不包含第三方模型额度。使用统计默认关闭。[数据、费用和免费测试版使用声明](PRIVACY.txt)　·　[第三方软件声明](THIRD-PARTY.txt)

[企微交流群](https://c.weixin.com/g/LH1xXUY4SWeLpVnZ)　·　[联系作者](https://work.weixin.qq.com/u/vc500507c4f976b57e?src=wx&bb=3fa6ac5306)　·　[公开反馈](https://github.com/chenwangyao1990/cityform/issues)

本仓库提供 Windows 桌面版及操作资料。未经许可不得售卖本软件、收费分发或把二次开发版本冒充官方版本。第三方资料各自适用原许可。使用 OpenStreetMap 时请按要求保留 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) 等署名。
