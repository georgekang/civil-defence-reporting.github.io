# 紅色海灘民防指揮通訊演練 — 互動時序圖

一個單頁、純前端、可離線開啟的互動式網頁,呈現一場民防通訊演練中 **A 隊、指揮部、官方支援(警/消/救)、B 隊** 四組之間的無線電通聯時序。點擊左欄的事件圖示,會彈出視窗顯示該事件的示意圖。

> 演練教材。情境(紅色海灘／桃園觀音海岸)與所有人物、事件均為訓練用想定,全程以「演習」為前提。

## 執行

無建置步驟。直接以瀏覽器開啟 `index.html` 即可。若希望 modal 圖片穩定載入,建議用本地靜態伺服器:

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

## 抽換事件示意圖（你的 PNG）

事件示意圖放在 `img/`,以**固定檔名**對應,抽換圖片**不需修改任何程式碼**:

1. 準備你的 PNG。
2. 用對應檔名命名(見下表或彈窗內提示)。
3. 覆蓋 `img/` 內的同名佔位圖。
4. 重新整理頁面,點該事件即顯示新圖。

| 時間 | 事件 | 檔名 |
|------|------|------|
| T+0 | 海灘爆炸聲 | `img/t00_blast.png` |
| T+2 | 海灘查證 | `img/t02_recon.png` |
| T+2 | 村內發現無人機 | `img/t02_drone.png` |
| T+8 | 燃燒漁船+傷患 | `img/t08_boatfire.png` |
| T+10 | 請求支援 | `img/t10_support.png` |
| T+12 | 第二船跡證 | `img/t12_debris.png` |
| T+15 | 復燃+二次爆炸 | `img/t15_reignite.png` |
| T+16 | 可疑接應車 | `img/t16_vehicle.png` |
| T+18 | 支援抵達·接應引導 | `img/t18_guide.png` |
| T+20 | 撞見操作員 | `img/t20_operators.png` |
| T+23 | 遠方第二艘船 | `img/t23_farboat.png` |
| T+30 | 現場移交 | `img/t30_handover.png` |

目前 `img/` 內為佔位圖,會在彈窗中顯示「待替換 + 檔名」提示。

## 結構

```
index.html      主程式(SVG 時序圖 + modal + JS)
img/            事件示意圖(可抽換 PNG)
archive/        歷史版本(自含式 SVG,僅供參考)
CLAUDE.md       給 Claude Code 的專案說明(座標系統、事件對照、慣例)
CHANGELOG.md    版本紀錄
```

## 部署

純靜態,可部署於任何靜態主機(GitHub/GitLab Pages、Netlify、Cloudflare Pages),或內部伺服器/區域網路。

> 因屬演練想定,若不宜公開,建議使用 private repo 或內網部署,避免外流被誤用。

## 版本

採語意化版號,詳見 `CHANGELOG.md`。目前 `index.html` 為 **v2.0**(互動 + 外部 PNG 抽換)。
