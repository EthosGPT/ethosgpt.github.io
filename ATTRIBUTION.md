# Graphics and Reuse Notices | 图形与再使用声明

**Map source and reuse basis.** Made with Natural Earth, 1:110m land polygons. Natural Earth identifies its vector and raster map data as public domain in its [official Terms of Use](https://www.naturalearthdata.com/about/terms-of-use/). Source: [ne_110m_land.geojson](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_110m_land.geojson); source file Git blob SHA: `04811d72fff2701ec67587e30ad8942675b511e3` (retrieved 2026-12-31).

**Adaptations.** Land outlines were projected to an equirectangular layout, cropped to remove Antarctica, recolored and rescaled. No political boundary layer or country labels are included. The dialogue bubbles, color palette, typography, logo composition, interactive overview, and layout were designed for EthosGPT; no third-party icon pack or trademark artwork was incorporated. Dialogue markers and colors are conceptual illustrations, not measured values, verified community locations, or classifications. The map is used for cultural dialogue, not territorial claims.

**Rights and tools.** The public-domain status applies to the Natural Earth map data. It does not automatically apply to the new EthosGPT identity or other repository content. No additional open-source or artwork reuse license is granted by this notice. Editable graphics use SVG; geometry was prepared with JavaScript and Python, and PNG previews were exported using Inkscape (GNU GPL). No font binaries are bundled. Software licenses apply to the tools themselves, not automatically to the graphic outputs.

**地图来源与授权。** 基于 Natural Earth 1:110m 陆地地理矢量数据；该数据依据 [官方使用条款](https://www.naturalearthdata.com/about/terms-of-use/) 属于公共领域。原始文件、版本指纹及访问日期见上文。进行了等经纬投影、裁切、缩放和配色调整，未采用政治边界图层，也未标注国家名称。彩色对话气泡是 EthosGPT 原创概念插画，不代表实测文化数值、已验证社群位置或文化分类。地图不用于表达领土主张。

**权利与工具。** Natural Earth 的公共领域声明仅适用于相关底图数据，不自动扩展到 EthosGPT 新设计或其他仓库内容。本声明不额外授权他人复用原创品牌资产。图形以可编辑 SVG 制作，并使用 JavaScript/Python 整理几何数据、Inkscape 导出 PNG，未附带字体文件。

## Artwork register | 素材来源登记

| Asset | Third-party material | License / reuse basis | Adaptation |
|---|---|---|---|
| Logo | Natural Earth land polygons | Public domain | Cropped, projected, scaled, recolored; original speech frame |
| Desktop and mobile banners | Natural Earth land polygons | Public domain | Same base; original labels and conceptual dialogue markers |
| Website cultural map | Natural Earth land polygons | Public domain | Same base; original conceptual dialogue markers |
| Interactive map questions | None | Original conceptual prompts; no dataset | Questions are not assigned to cultures or geographic locations |


## 3D globe and design inspiration | 三维地球与设计参考

The WebGL globe is original JavaScript/GLSL and uses an equirectangular land-mask SVG derived from the same Natural Earth public-domain 1:110m land polygons, including Antarctica in the 3D texture. No political boundaries, external 3D model, texture pack, font binary, icon library or third-party animation code are distributed. The map's lighting and animation are conceptual design elements. The 2D map is retained for accessibility and device compatibility.

Design references only (no artwork, code, data, screenshots, brands, or specific layouts reproduced):
- [Language Explorer — 2026 Webby Awards recognition](https://winners.webbyawards.com/2026/websites-and-mobile-sites/features-design/best-visual-design-aesthetic/364609/language-explorer) and [Hook design case study](https://byhook.com/activity/hook-celebrates-three-webby-wins-for-site-design): a globe can make global diversity approachable through exploration.
- [Planet Earth: Habitat Explorer — Powster case study](https://powster.com/case-study/planet-earth-habitat-explorer/): geographic immersion through a WebGL globe.
- [Awwwards mobile excellence guidance](https://www.awwwards.com/mobile-excellence-guidelines.pdf): clarity, responsiveness, and mobile performance.

设计参考仅限交互理念、动效原则与可用性。未复制任何获奖作品的代码、图片、模型或标识，不暗示合作、授权或获奖。三维纹理仍源于 Natural Earth 的公共领域地理底图；原始 WebGL 实现无需第三方库，二维版本作为可访问的备用模式。


## Eight cultural regions layer | 八大文化区域图层

The layer uses eight historical, project-defined category labels inspired by the Inglehart–Welzel cultural-map framework. It presents **33 selected concordant geographic examples**, not a comprehensive classification. Names/group assignments were checked against both public EthosGPT source tables: [source A](https://github.com/sunshineluyao/EthosGPT/blob/d9d15ab588a8159f0913de5e656d8f9d76bef05a/data/indices.csv) (Git blob `66aae5906323e5ea90e566b674289be84a19cf30`) and [source B](https://github.com/sunshineluyao/culture-indices-map/blob/a27783eaf06e5afc69a03143668cabbe8759db8d/data/updated_merged_data.csv) (Git blob `2e8e60cacc7f548a62e6c6bde242e6c3bfb96bdd`). Only examples with agreeing labels were chosen. The tables are not identical and their category labels are not asserted to be the definitive official WVS grouping.

- Geographic marker coordinates: Natural Earth [1:110m Admin 0 Countries](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_110m_admin_0_countries.geojson), Git blob `1e6ab74c7042f97013be69ceec798be8e1aff27d` (public domain). Only label points are used; no political boundary layer is drawn. These label points are approximate geographic anchors, not survey sites.
- Original framework: Inglehart, R. & Welzel, C. (2005), *Modernization, Cultural Change, and Democracy: The Human Development Sequence*. Cambridge University Press. [WVS overview](https://worldvaluessurvey.org/WVSContents.jsp?CMSID=Findings).
- WVS [data use terms](https://www.worldvaluessurvey.org/AJDocumentationSmpl.jsp?CndWAVE=-1&INID=&SAID=-1) prohibit redistributing original survey datasets. No respondent-level data, survey scores, or original WVS figure are embedded or redistributed here. Only selected existing project labels and open geographic label points are visualized. Colors and numbers are purely categorical (not rank, score, or value judgments). The original map is a value-space similarity framework rather than a political/geographic taxonomy; cultural diversity within and across societies is not captured by one label.

中文说明：八类名称源自既有项目采用的 Inglehart–Welzel 文化地图框架；仅显示两个公开历史版本中分类一致的33个示例地理标记，并非完整、现时或官方国家文化分类。资料之间存在分类差异，因此不将未经核实的标签铺满地理地图。坐标采用 Natural Earth 公共领域的地图标注点，不代表调查地点。未转载 WVS 原始数据、指数数值或原图。颜色及数字仅是分类识别，不构成排序或价值判断，不代表个体价值观，也不表达领土主张。


## Cultural arts layer | 文化艺术图层

**Acknowledgments & rights.** With gratitude to the communities and practitioners sustaining these living traditions, UNESCO's Intangible Cultural Heritage programme and the Smithsonian Institution for documenting cultural heritage. The eight selectable glyphs are original, generic SVG illustrations inspired by the descriptions below; they are NOT official emblems, totems, reproductions of heritage objects, or representative symbols of an entire cultural region. No third-party photos, logos, audio, footage, source artwork, costumes, sacred motifs, or dataset scores are copied. Source pages are linked for reading; their respective rights and terms remain applicable. No endorsement is implied. Coordinates are approximate geographic anchors from the previously documented Natural Earth label points, not actual locations of practitioners or sites.

**致谢与权利说明。** 感谢传承这些技艺与艺术的本土社群及实践者，并感谢联合国教科文组织非遗项目与 Smithsonian 对文化遗产的记录。以下八项仅为有出处的具体传统案例，图标为原创通用矢量意象，不是官方图腾、区域文化代表或原始非遗图案。不转载第三方图片、音视频、标志或原始作品，不暗示相关机构认可。各来源的权利与使用条款独立适用。

| Historical region | Local example / 本土案例 | Source / 来源 |
|---|---|---|
| African-Islamic | Engraved metal (Algeria) / 金属雕刻（阿尔及利亚） | [UNESCO · Metal engraving](https://ich.unesco.org/en/RL/arts-skills-and-practices-associated-with-engraving-on-metals-gold-silver-and-copper-01951) |
| Confucian | Brush calligraphy (China) / 毛笔书法（中国） | [UNESCO · Chinese calligraphy](https://ich.unesco.org/en/RL/chinese-calligraphy-00216) |
| Latin America | Taquile weaving (Peru) / 塔基莱纺织（秘鲁） | [UNESCO · Taquile textile art](https://ich.unesco.org/en/RL/textile-art-of-taquile-00166) |
| Catholic Europe | Glass bead craft (Italy & France) / 玻璃珠工艺（意大利与法国） | [UNESCO · Art of glass beads](https://ich.unesco.org/en/RL/art-of-glass-beads-01591) |
| English-Speaking | Jazz tradition (United States) / 爵士乐传统（美国） | [Smithsonian · Jazz](https://music.si.edu/story/jazz) |
| Orthodox Europe | Altiță embroidery (Romania & Moldova) / 肩部刺绣（罗马尼亚与摩尔多瓦） | [UNESCO · Altiță embroidery](https://ich.unesco.org/en/RL/the-art-of-the-traditional-blouse-with-embroidery-on-the-shoulder-alti-an-element-of-cultural-identity-in-romania-and-the-republic-of-moldova-01861) |
| Protestant Europe | Windmill craft (Netherlands) / 风车工艺（荷兰） | [UNESCO · Miller’s craft](https://ich.unesco.org/en/RL/craft-of-the-miller-operating-windmills-and-watermills-01265) |
| West & South Asia | Batik wax-resist craft (Indonesia, Southeast Asia) / 巴迪克蜡染（印度尼西亚，东南亚） | [UNESCO · Indonesian batik](https://ich.unesco.org/en/RL/batik-of-indonesia-a-living-tradition-00170) |

The interactive arts gallery repeats the same eight original glyphs as navigation controls (not additional geospatial markers). Indonesia is geographically in Southeast Asia; its historical grouping in the separate culture classification comes from the earlier project taxonomy and does not indicate geography.
