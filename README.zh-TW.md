# pixel98

[English](README.md) | [繁體中文](README.zh-TW.md)

仿 Windows 98 風格的影像解析度模擬器。可在瀏覽器中視覺化比較 **140p–1080p**，也可上傳自己的圖片即時體驗解析度差異——無需安裝、無需後端。

## 功能

- 模擬垂直解析度：140p、240p、360p、480p、720p、1080p
- 以 Canvas 全螢幕像素放大預覽
- 上傳本機圖片（處理全程在瀏覽器內完成）
- 多語介面：繁體中文、簡體中文、English、日本語、Deutsch、Français
- 可拖曳的 Win98 風格說明視窗（最小化／最大化）

## 快速開始

在專案根目錄用任一靜態檔案伺服器開啟：

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

然後在瀏覽器開啟 `http://localhost:8080`。

> 直接以 `file://` 開啟 `index.html` 通常也能載入本地預設圖，但仍建議使用本機 HTTP 伺服器。

## 運作原理

1. 將原圖以 object-cover 畫入低解析度離屏 canvas（高度為所選的「p」值）。
2. 以最近鄰取樣放大到視窗大小（`imageSmoothingEnabled = false`）。
3. 藉此近似「同一張圖以較低垂直解析度繪製後再拉滿螢幕」的視覺效果。

## 專案結構

```
pixel98/
├── index.html                 # 應用程式（HTML / CSS / JS）
├── assets/morella-castle.jpg  # 預設圖片（本地）
├── README.md                  # English
├── README.zh-TW.md            # 繁體中文
└── LICENSE                    # GPL-3.0
```

## 預設圖片

預設圖為西班牙 Morella 的中世紀城堡，來自 [Wikimedia Commons](https://commons.wikimedia.org/)，授權為 **CC0 1.0**，已存放於本地 `assets/morella-castle.jpg`。

## 授權

[GNU General Public License v3.0](LICENSE)
