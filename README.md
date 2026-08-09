# 這是誰？寶可夢猜謎

一個純前端（單一 `index.html`，零建置工具、零相依套件）的寶可夢猜謎遊戲，圖片、動畫、叫聲與圖鑑資料全部即時向 [PokéAPI](https://pokeapi.co/) 取得，**不需要事先下載或打包任何素材**。

## 五種猜謎模式

在「🎧 猜謎模式」面板中切換，選擇會存進 `localStorage`：

| # | 模式 | 畫面 | 聲音 | 點畫面的行為 |
|---|---|---|---|---|
| 1 | 2D 剪影 | 官方美術圖去色 | — | 解答 |
| 2 | 純叫聲 | 只有一顆寶貝球 | 出題時播放 | 重新播放叫聲 |
| 3 | 2D 剪影 ＋ 叫聲 | 官方美術圖去色 | 出題時播放 | 重新播放叫聲 |
| 4 | 3D 動畫剪影 | 會動的 GIF 去色 | — | 解答 |
| 5 | 3D 動畫剪影 ＋ 叫聲 | 會動的 GIF 去色 | 出題時播放 | 重新播放叫聲 |

切換模式時不會換題，只會用新的呈現方式重新播放同一隻。純叫聲模式按下解答後，會直接把彩色的官方美術圖亮出來當作揭曉。

### 關於「3D 動畫」

動畫來源是 PokéAPI sprites 倉庫裡的 Showdown 動態圖：

- 第六世代以後是用**遊戲 3D 模型算出來的動畫 GIF**
- 第一～五世代是**像素動畫**（黑白版動態圖那一套）
- 目前 #0001–#1021 都有，#1022–#1025 還沒有，會自動退回靜態美術圖

也就是說不是瀏覽器裡跑的即時 3D，而是預先算好的動態圖 —— 但視覺上就是會動的剪影，猜謎效果一樣。剪影用 `image-rendering: pixelated` 放大，邊緣保持銳利比較好猜。

### 關於叫聲

PokéAPI 的叫聲只有 `.ogg` 一種格式，這在 Safari 上有版本限制（Safari 18.4 起才原生支援 Ogg Vorbis），所以做了兩層：

1. 用 `canPlayType` 偵測，支援就直接放 PokéAPI 的 ogg
2. 不支援（iOS 18.3 以下）就改抓 Showdown 的 mp3（依 species slug 去掉符號組出檔名，例如 `mr-mime` → `mrmime.mp3`）

行動裝置的自動播放限制：頁面剛開時第一次還沒有使用者手勢，瀏覽器會擋掉，此時畫面下方會出現「🔈 點一下畫面播放叫聲」；點過一次之後，後續每題都會自動播。

## 其他功能

- 解答顯示全國圖鑑編號、英文名稱、中文名稱
- **詳細資料**（解答後出現）：分類、屬性（中文＋官方屬性色）、身高、體重、捕獲率、世代、稀有度、特性（含隱藏特性與中文說明）、種族值長條圖與總和、中文圖鑑說明，另有一顆叫聲播放鈕
- **世代篩選**，含「全選 / 取消全選」（有半選中間態）：

  | 世代 | 地區 | 編號範圍 |
  |---|---|---|
  | 1 | 關都 | #0001–#0151 |
  | 2 | 城都 | #0152–#0251 |
  | 3 | 豐緣 | #0252–#0386 |
  | 4 | 神奧 | #0387–#0493 |
  | 5 | 合眾 | #0494–#0649 |
  | 6 | 卡洛斯 | #0650–#0721 |
  | 7 | 阿羅拉 | #0722–#0809 |
  | 8 | 伽勒爾／洗翠 | #0810–#0905 |
  | 9 | 帕底亞 | #0906–#1025 |

- 收合世代面板時依新範圍**自動重抽**，挑戰題數不歸零
- 鍵盤：`空白鍵 / Enter` 解答與下一題、`D` 開關詳細資料、`R` 重播叫聲

## 版面自動偵測

| 環境 | 判斷方式 | 版面 |
|---|---|---|
| iPhone | UA 含 `iPhone`，或觸控且短邊 < 600px | 直式單欄、`max-width: 430px`、按鈕列吸底、safe-area 處理 |
| iPad | UA 含 `iPad`，或觸控且短邊 ≥ 600px | 雙欄（左畫面／右答案按鈕）、`max-width: 940px`、兩個設定面板並排、種族值兩欄 |
| 桌機 | 非觸控裝置 | 同 iPad 雙欄，另有鍵盤快捷鍵 |

頁尾會顯示目前判定結果。JS 若失效還有 `@media (min-width: 760px)` 的純 CSS 後援。

## 中文名稱

PokéAPI 的語言代碼是**全小寫的 `zh-hant`**，不是 BCP 47 慣用的 `zh-Hant`，所以直接用 `=== "zh-Hant"` 比對會永遠失敗。現在的做法是三層：

1. 一律 `.toLowerCase()` 後取 `zh-hant`
2. 缺資料時改用內嵌在 `index.html` 的 1025 筆繁中名稱表（約 6 KB，索引 = 編號 − 1）
3. 再不行才退到 `zh-hans`

分類、特性名稱與圖鑑說明也用同一套比對。

## 最佳化

- **雙來源容錯**：先打 `pokeapi.co`，失敗才改用 GitHub 靜態鏡像 `PokeAPI/api-data`
- **預抓下一題**：圖片、資料與叫聲都會提前暖機
- **請求去重與快取**：同一支 API 只會打一次
- **素材多層退回**：動畫 GIF → 黑白版動態圖 → 官方美術圖 → HOME 圖 → 一般精靈圖
- **競態保護**：連點下一題時用 token 丟棄過期回應；叫聲另有獨立 token，不會疊音
- 不重複抽到上一隻、`prefers-reduced-motion` 停用動畫、鍵盤焦點外框、`touch-action: manipulation`
- 可加到 iOS 主畫面全螢幕執行

## 檔案結構

```
.
├── index.html   # 全部功能（HTML + CSS + JS + 中文名稱表）
└── README.md
```

## 放到 GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Add Pokémon quiz"
git branch -M main
git remote add origin https://github.com/<你的帳號>/poke-silhouette-quiz.git
git push -u origin main
```

到 repo 的 **Settings → Pages**，Source 選 `Deploy from a branch`，Branch 選 `main` / `root`，儲存後等一兩分鐘即可用手機或平板開啟。

## 資料來源

- 名稱／分類／圖鑑說明：`https://pokeapi.co/api/v2/pokemon-species/{id}`
- 屬性／身高／體重／特性／種族值：`https://pokeapi.co/api/v2/pokemon/{id}`
- 特性中文名與說明：`https://pokeapi.co/api/v2/ability/{id}`
- 靜態圖：`.../PokeAPI/sprites/.../other/official-artwork/{id}.png`
- 動畫圖：`.../PokeAPI/sprites/.../other/showdown/{id}.gif`
- 叫聲：`.../PokeAPI/cries/main/cries/pokemon/latest/{id}.ogg`（mp3 備援來自 Showdown）
- API 鏡像備援：`.../PokeAPI/api-data/master/data/api/v2/{path}/index.json`
- 內嵌繁中名稱表：整理自 [sindresorhus/pokemon](https://github.com/sindresorhus/pokemon)（MIT）

---

寶可夢相關版權屬 Nintendo / Creatures Inc. / GAME FREAK inc.，本專案僅為非商業性的粉絲練習專案。
