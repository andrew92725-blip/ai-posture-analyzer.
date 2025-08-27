# AI 姿勢分析網站（Next.js + TensorFlow.js MoveNet）

這是可直接部署到 Vercel 的最小可用版本（MVP）。

## 本地開發
```bash
npm install
npm run dev
# 打開 http://localhost:3000
```

## 部署到 Vercel
1. 建立 GitHub 倉庫，推送本專案。
2. 到 https://vercel.com 使用 GitHub 登入。
3. New Project → 匯入你的倉庫 → Deploy。
4. 完成後會得到一個網址（例如 https://ai-posture-analyzer.vercel.app）。

## 功能
- 以瀏覽器啟動相機或上傳圖片
- 使用 MoveNet 進行單人體骨架偵測（前端推論）
- 簡單姿勢規則：肩膀高低、骨盆傾斜、頭部前傾、膝內夾
- 視覺化骨架覆疊到影像上

> 免責聲明：僅供教育與健身參考，非醫療建議。