# CityForm · Build a city you can edit, one street at a time

[简体中文](README.md) · **[Get CityForm for Windows in English](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64-EN.exe)** · [中文桌面版](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64.exe) · [English manual](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-EN.html) · [Release notes](https://github.com/chenwangyao1990/cityform/releases/tag/v1.0.0-rc.8) · [Checksums](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/SHA256SUMS-RC8.txt)

**Free Windows x64 beta.** Sketch an island, start from a real neighborhood, or generate a mountain town from a seed. Move a bend in the road, drop in a custom landmark and change just the glass. When a teammate sends new building heights, match them to the existing buildings by ID.

[![Download the 80-second film. A map becomes an editable 3D district.](guide/cityform.webp)](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-RC8-Film-2K.mp4)

**[Download the 80-second film · 2K MP4](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-RC8-Film-2K.mp4)** · English narration with English and Chinese captions

- `00:16` Fly over **Island 4133**, then watch a color sketch turn into a neighborhood.
- `00:32` Shape a bend, raise the bridge deck and follow a car from the asset library across the bridge for a closer look at the piers and lane markings.
- `00:40` Scroll through the model and material libraries and zoom in on the details. See GLB import, individual material slots and rooftop editing side by side.
- `00:56` Recreate the island from a remix card. A split screen shows how a team updates heights by CSV, packages the project and previews it in Godot.

## Recreate the island from the film or start small

**No registration, social post or AI key is required.** Open **Remix**, paste either code below and choose **Preview remix**. You can also click a card, save the original PNG and choose **Open file or card**. Check the layout, then choose **Remix as new project**. Keep the original PNG. Messaging apps may strip the embedded settings.

| Island 4133 · Featured in the film | Island 888 · Lightweight starter |
| --- | --- |
| [<img src="guide/island-4133-en.png" alt="Island 4133 remix card. Click for the original PNG." width="225">](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-4133-en.png) | [<img src="guide/island-888-en.png" alt="Island 888 remix card. Click for the original PNG." width="225">](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-888-en.png) |
| **1,790 × 1,300 m** · 212 buildings, 18 roads and 557 trees. Reshape a bend along the bay, then replace a corner building with a landmark. | **800 × 800 m** · 27 buildings, 13 roads and 331 trees. Double-click a building in the object list, enter Solo and show the surroundings as translucent guides. Try brick on the walls. |

**Island 4133** · [Save the original PNG](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-4133-en.png)

```text
CF6-9800-00G4-NQYA-544W-4RPK-ZQB7-HCK4-33EH
```

**Island 888** · [Save the original PNG](https://raw.githubusercontent.com/chenwangyao1990/cityform/main/guide/island-888-en.png)

```text
CF6-9600-003F-0S06-838H-6MN3-9J8R-Z9AA-85MJ
```

Send a friend the same card and compare your designs. Cards and codes recreate the starting layout only. To pass on your edits and assets, export a portable `.citypack` project.

## Three ways to start

- **An idea.** Open **Generate → Procedural**. Try a city, island or mountain landscape. Adjust the seed, water coverage, block spacing, road curvature, floors and tree density. Review the plan before creating the scene. Procedural generation works offline.
- **A site sketch.** Draw or import a [color map](guide/raster.jpg). Mark buildings in red, roads in black, water in blue and trees in green. Use a grayscale heightmap for terrain.
- **A real neighborhood.** Select a region with OpenStreetMap data, or bring in supported regional PBF or GeoJSON data. Work with individual buildings, roads and water bodies as you explore a new design.

![Procedural generation settings and plan preview in the English desktop app](guide/generate-en.jpg)

## Build a street in your own style

| [200 asset presets](guide/assets-en.jpg) | [100 reusable materials](guide/materials-en.jpg) |
| --- | --- |
| ![Searchable library in the English desktop app](guide/assets-en.jpg) | ![Material slots and texture settings in English](guide/materials-en.jpg) |
| Filter by category, size and source. Star frequent choices in Favorites. Drag a model into the scene or click **Add to scene** and pick a spot. Preview affected objects before a batch replacement. | Choose **Walls**, **Roof**, **Window glass** or another available slot. Browse thumbnails, change tile size and direction, then tune tint, roughness, metallic and opacity. Copy a finish to another object. |

**Bring your own GLB.** Open **Assets → Import models**. Embed textures, name each material slot and check units and orientation before placement. Separate glass, timber and stone slots let you restyle the windows without touching the base. Add a new version when your source model changes. [See the custom pavilion and its individual slots](guide/slots.jpg).

## Iterate without rebuilding the neighborhood

- **Objects.** Duplicate, lock or hide individual objects. Ctrl-click to select several. Ctrl + G groups them and Ctrl + Shift + G ungroups them. Snap to read-only surroundings in Solo.
- **Roads and bridges.** Double-click to insert a node. [Edit curves in plan and elevation](guide/nodes.jpg), then set lane markings, junction setbacks, crosswalks, deck lift, pier style and spacing. Review bends and grades in 3D.
- **Architecture and landscape.** Change floors and facade spacing. Position, duplicate and rotate rooftop equipment. Sculpt terrain, paint surfaces, brush trees, place lights and fences along splines, or tune water color, ripples and shoreline foam.
- **Presentation.** Orbit a selected object or export a view as PNG, JPEG or WebP. Choose the angle and dimensions, then use the output path to open the folder.

![An editable island in CityForm for Windows with the English interface](guide/editor-en.jpg)

## Bring in data and hand off the right files

**A spreadsheet arrives after you finish the streets.** Open **Data** and try the sample height update on a synthetic scene. Match the source IDs, check units and [review each change](guide/csv.jpg) before applying the CSV. You can also register DXF drawings, append GeoJSON features and attach images or notes to individual objects.

| Your teammate wants to… | Share or use |
| --- | --- |
| Explore a different design | A remix code or original PNG card for a supported procedural scene. It shares the seed and starting settings. Manual edits, imported images and real-world maps stay out of the card. |
| Continue editing elsewhere | A portable `.citypack` project with its assets. Check the backup, contents and redistribution rights before sharing. |
| Preview or refine the model | Sync a preview to Godot 4. For Blender or Unreal Engine, export a GLB and import it manually. Confirm scale and surface assignments in the destination tool. |
| Review multiple projects | Open **Pro** to check references and objects, compare versions and export reports, CSV lists or a batch ZIP. |

RC8 supports file exchange, data updates and previews. Live multi-user editing is unavailable.

## Download and start safely

| Windows x64 · RC8 | Reference |
| --- | --- |
| [English desktop](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64-EN.exe) | [English instructions](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-EN.html) |
| [简体中文桌面版](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Windows-x64.exe) | [中文图文手册](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/CityForm-1.0.0-rc.8-Guide-zh-CN.html) |

The downloadable offline manuals cover 22 chapters and 67 topics with 39 screenshots. They use Chinese interface captures with bilingual instructions. This page shows the English build.

1. Use Windows x64 with WebView2, a WebGL 2 capable GPU and a writable local drive other than C. Back up important work as a portable project and test the copy first. Both editions share a local workspace. Close one before opening the other.
2. **Both EXEs are unsigned.** In your download folder, use PowerShell to compare the file with the matching entry in the [full SHA-256 list](https://github.com/chenwangyao1990/cityform/releases/download/v1.0.0-rc.8/SHA256SUMS-RC8.txt). A checksum verifies contents only. It cannot establish publisher identity. Stop if the file differs, the source is unclear or your security policy blocks it. Keep protections enabled.
3. Open the EXE, review the Free Beta Terms and choose **Start creating for free**. Guests on the same device share a workspace. GitHub’s automatic source archives contain documentation and illustrations only.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\CityForm-1.0.0-rc.8-Windows-x64-EN.exe
```

<details>
<summary>RC8 fixes and limits</summary>

- Coastlines are joined across tiles. Lake and reservoir processing preserves interior islands. Back up existing projects and fetch data into a separate scene to use the new logic. Change the region or source if coverage is incomplete.
- Godot sync handles features covered by intersections or other ground surfaces. Sync again to refresh an older preview.
- Map availability and connection speed vary. Some elevations and road dimensions are estimates. Check source data before relying on it.
- Free beta for evaluation, learning and creative work. No unauthorized resale, paid redistribution or impersonation of an official release. Check data rights and attribution. See [data and beta terms in Chinese](PRIVACY.txt) and [third-party notices](THIRD-PARTY.txt).

</details>

## Show us your version

[Join the WeCom group](https://c.weixin.com/g/LH1xXUY4SWeLpVnZ) · [Contact the author](https://work.weixin.qq.com/u/vc500507c4f976b57e?src=wx&bb=3fa6ac5306) · [Send feedback on GitHub](https://github.com/chenwangyao1990/cityform/issues)

Design a waterfront boulevard on Island 4133 or turn Island 888 into a coastal retreat. Share a before-and-after from the same angle, or tell us where you got stuck.

**Optional assistant access.** Ask about building counts and heights using scene data. A custom model gateway and the local read-only API require a separate trial. Privately share work you have permission to show and activate the credentials from the author in your local administrator workspace. [Read the API guide](ASSISTANT-API.md#english). Provider charges may apply.

Analytics are off by default. Save feedback as text or check the destination and opt in to submit. A loopback address only reaches your own machine. Keep passwords, tokens, private coordinates and client work out of public posts.

<sub>The film combines desktop captures with 3D sequences created from sample data. Lighting, background scenery, traffic and camera moves were produced for the film. These shots do not measure real-time desktop performance. English narration synthesized locally with Kokoro. Original score and sound design. Shenzhen data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · Mapzen Terrain Tiles · USGS. [English subtitles](guide/CityForm.en.srt) · [Chinese subtitles](guide/CityForm.zh-CN.srt)</sub>
