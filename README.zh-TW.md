# Globe Custom Layers

**在 3D 地球上畫自己的效果：發光的點、航線弧線、衛星軌道環，以及數千條移動的軌跡。**

這裡是 Mapbox 和 MapLibre 的實作範例，你可以閱讀、複製和修改。每個範例都能單獨執行。

### [▶ 試玩示範](https://mini-globe-layers-demo.itsmigu.com/)

只是看看的話，不需要 Mapbox 金鑰。

[English](README.md) · **繁體中文** · [所有範例](examples/README.md) · [參與貢獻](CONTRIBUTING.md) · [回報問題](https://github.com/ianlkl11234s/globe-custom-layers/issues)

[![示範網站，地球上的點是機場](site/screenshots/atlas-en-light.png)](https://mini-globe-layers-demo.itsmigu.com/)

除了這一頁，其他文件都是英文。

## 它解決什麼問題

你在網頁地圖上加了一個 Three.js 圖層，看起來很正常。但縮小到地圖變成地球時，你的點和線會留在地球旁邊的平面上，或直接消失。

- **Mapbox GL JS** 說明它的地球[還不支援自訂圖層](https://docs.mapbox.com/mapbox-gl-js/guides/globe/)。但其實做得到，方法是使用 Mapbox 有傳出、卻沒寫進文件的數值。
- **MapLibre GL JS** [正式支援](https://maplibre.org/maplibre-gl-js/docs/examples/add-a-simple-custom-layer-on-a-globe/)，但做法不同。

這個 repo 說明兩邊各要怎麼做，以及過程中會遇到哪些問題。多數範例使用 Mapbox，示範網站也有 MapLibre 版本。

## 可以做出什麼

| 元素 | 示範內容 | 繪製方式 |
|---|---|---|
| 點 | 全球 1,174 座機場 | 地圖內建圖層 |
| 線 | 北大西洋的海底電纜 | 地圖內建圖層 |
| 面 | 依 2023 年 GDP 上色的歐洲 | 地圖內建圖層 |
| 光點 | 像火花一樣發光的機場 | Three.js |
| 弧線 | 虛構的航線 | Three.js |
| 移動軌跡 | 同時顯示數千條軌跡（虛構資料） | Three.js |
| 衛星軌道環 | 三條簡化的軌道 | Three.js |
| 立牆 | 簡化的台灣防空識別區 | Three.js |

**請先看內建圖層夠不夠用。** 它們比較簡單，也會幫你處理點選。[決策樹](docs/00-start-here/decision-tree.md)可以協助你選擇。

## 執行一個範例

你需要 [Node.js](https://nodejs.org) 22 以上版本，以及自己的公開 [Mapbox 金鑰](https://account.mapbox.com/access-tokens/)。

```bash
git clone --depth 1 https://github.com/ianlkl11234s/globe-custom-layers.git
cd globe-custom-layers/examples/01-points-on-globe
npm ci
cp .env.example .env      # 填入你的 Mapbox 金鑰
npm run dev
```

這不是要安裝的套件。請把範例資料夾複製到你的專案，保留裡面的 `LICENSE` 檔，再改成你要的樣子。[範例清單](examples/README.md)說明每個範例教什麼。

## 搭配 AI 使用

讓你的 AI 助手讀取這個 repo，再從[英文版的提示詞](README.md#use-it-with-an-ai-agent)開始。示範網站也替每個元素準備了現成的提示詞。

請一定要在真的瀏覽器裡測試結果。測試通過，不代表新的互動能正常運作。

## 深入文件

| 主題 | 內容 |
|---|---|
| 貼合地球 | [Mapbox](docs/01-hugging-the-globe/mapbox.md)、[MapLibre](docs/01-hugging-the-globe/maplibre.md)、[兩者互轉](docs/01-hugging-the-globe/porting.md) |
| 效果 | [發光的點](docs/02-effects/spark-points.md) |
| 大量資料 | [批次軌跡](docs/03-scaling-up/batched-trails.md)、[大量物件](docs/03-scaling-up/instanced-tracks.md)、[風和海流](docs/03-scaling-up/vector-field-particles.md)、[找出變慢的原因](docs/03-scaling-up/debugging-performance.md) |
| 避免日後出錯 | [隨縮放調整大小](docs/04-discipline/zoom-adaptive-sizing.md)、[深度和混色](docs/04-discipline/depth-and-blending.md)、[共用繪圖環境](docs/04-discipline/shared-gl-context.md)、[GLSL 陷阱](docs/04-discipline/glsl-gotchas.md) |

每篇文件都標明驗證到什麼程度，標記的意思請看[驗證狀態](README.md#verification-status)。

## 授權

這個 repo 的程式碼採用 [MIT 授權](LICENSE)。

- **Mapbox GL JS 不是開放原始碼。** 你需要 Mapbox 帳號，並遵守它的[授權條款](https://raw.githubusercontent.com/mapbox/mapbox-gl-js/main/LICENSE.txt)。
- **MapLibre GL JS** 採用 BSD-3-Clause 授權，不需要帳號。
- **範例資料有各自的授權**，請看[資料來源](docs/data-sources.md)。

---

Migu 的個人專案，內容來自 [Flight Arc](https://github.com/ianlkl11234s/flight-arc-graph) 和 [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse) 的開發經驗。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
