# CityForm · Windows Creator Beta

[中文](README.md)　|　[Windows x64 download](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64.exe)　|　[English manual](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-EN.html)　|　[Checksums](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/SHA256SUMS.txt)

Build a 3D neighborhood from a seed, a zoning image or map data. Edit individual buildings, reshape roads and bridges, paint terrain and export images, remix cards or a GLB. The desktop interface is in Chinese. The offline English manual pairs the original labels with English instructions across 22 chapters, 67 topics and 39 screenshots.

![Editing an island district in the Windows desktop app](guide/editor.jpg)

## Start with a small island

1. Use Windows x64, the WebView2 runtime, a WebGL 2 capable GPU and a writable local drive other than C for the cache. Back up important work as a portable `.citypack` and test the backup before updating.
2. **This beta is unsigned.** Download the EXE from the [RC8 release](https://github.com/chenwangyao1990/cityform/releases/tag/v1.0.0-rc.8). The automatic Source code archives contain documentation and illustrations only. Check the EXE with [PowerShell Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) in the download folder.
3. Compare the result with the hash below and in SHA256SUMS.txt. A matching hash checks file contents only. It cannot authenticate the publisher. Stop if the result differs, the source is unclear or your device policy blocks execution. Keep security protections enabled.
4. Open the EXE. Read and accept the beta terms, then choose 免费开始创作 (Start creating). Guests on the same device share a workspace. Basic editing works without registration, sharing a project or connecting an AI provider.
5. Open 生成场景 (Generate scene), try an island seed and review the plan. Double-click an object in the list to focus. Drag a tree from 资产库 (Assets) into the scene. Use 交付导出 (Export) to save an image, then 导出目录 (Export folder) to inspect it.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\CityForm-1.0.0-rc.8-Windows-x64.exe
```

**EXE SHA-256**　`8ac4acfbbf3fb7d0f63faad94c00afff9b02d54130ba1427169265a2128469b6`

## Make it your own

- **Assets and favorites** — Filter 200 presets by category, size and source. Star frequently used assets and open 我的收藏 (Favorites) to retrieve them. Drag to place, or click Add and pick a position.
- **Custom models** — Use 导入模型 (Import models) to import self-contained GLBs. Embed the textures and name each material separately. Check units and orientation, then use 新版本 (New version) to update an asset.
- **Materials** — Assign finishes by named material slot. Pick from 100 general styles to change glass, walls or other parts independently.
- **Scene editing** — Ctrl-click to multi-select. Ctrl + G groups and Ctrl + Shift + G ungroups. In Solo, show translucent neighbors to align objects. Edit road nodes and elevation profiles, then add landscaping.
- **Sharing** — A remix card recreates the supported starting layout. Save a portable project to retain manual edits. Preview with Godot 4 or import an exported GLB manually in Blender or Unreal Engine.

![Named material slots in an imported model](guide/slots.jpg)

## RC8 changes

Shorelines are joined across map tiles, and lake and reservoir relations keep interior islands. Fetch data again and generate a separate scene to apply the fix. If a source has gaps, change the bounds or try a more complete region file. Godot synchronization retains a selectable surface when an intersection or ground layer completely covers the original shape. Sync again to refresh an old preview.

## Optional assistant access and feedback

Contact the author privately through 创作者社区 (Creator community) and share a work you have permission to show. To activate a time-limited trial, sign in to your local administrator workspace, open 模型配置 (Model settings) → 本机只读 API (Local read-only API) and choose 登录并激活 (Sign in and activate). The [API guide](ASSISTANT-API.md#english) explains the custom model gateway, local read-only access, token revocation and possible provider charges.

Statistics are off by default. Feedback can be saved as text or submitted after checking the destination and giving consent. A loopback address only reaches a service on your machine. To reach the author, share a redacted description via [WeCom](https://work.weixin.qq.com/u/vc500507c4f976b57e?src=wx&bb=3fa6ac5306) or open a [public issue](https://github.com/chenwangyao1990/cityform/issues). Never share passwords, API keys, tokens, private coordinates or client files.

Free creator beta. No unauthorized resale, paid redistribution or impersonation of an official release. Third-party services may charge for requests. Check asset permissions, provider terms and outputs before use. Each party retains its legal responsibilities. See [data and beta terms in Chinese](PRIVACY.txt), [third-party notices](THIRD-PARTY.txt) and [OpenStreetMap attribution](https://www.openstreetmap.org/copyright).
