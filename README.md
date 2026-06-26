# 都更大作戰：海砂屋的逆襲 🏙️

一款寓教於樂的**都市更新互動遊戲**。玩家化身與建商合作的都更專案經理，從住戶說明會、現場勘查、**海砂屋（高氯離子混凝土）氯離子檢測**，到釘子戶協商，一路闖關。

- **很容易失敗**：六道關卡，選錯任何一題就出局，要正確判斷才能完成全部都更。
- **寓教於樂**：每一步都帶入建築與海砂屋檢測的真實知識（鋼筋鏽蝕徵兆、鑽心取樣、氯離子含量標準約 0.3 kg/m³…）。
- **30 秒挑戰**：熟手可在 30 秒內通關，並挑戰「零失誤」。
- **純前端單檔**：只有一個 `index.html`，零相依套件，可直接放上網路。

---

## 🎮 本機試玩

直接用瀏覽器打開 `index.html` 即可（不需任何安裝）。

---

## 🚀 放到網路上（GitHub Pages）

1. 到 GitHub 建立一個新的 repository（例如 `urban-renewal-game`），設為 **Public**。
2. 把這個資料夾裡的 `index.html`（和 `README.md`）上傳上去。
   - 網頁版：repo 頁面 → **Add file → Upload files** → 拖曳檔案 → **Commit**。
   - 或用 Git 指令：
     ```bash
     git init
     git add index.html README.md
     git commit -m "都更大作戰：海砂屋的逆襲"
     git branch -M main
     git remote add origin https://github.com/你的帳號/urban-renewal-game.git
     git push -u origin main
     ```
3. repo 頁面 → **Settings → Pages**。
4. **Source** 選 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
5. 等約 1 分鐘，頁面上方會出現網址：
   `https://你的帳號.github.io/urban-renewal-game/`
6. 把這個網址分享給大家，就能在手機或電腦上直接玩了！🎉

> 💡 因為遊戲是單一 HTML 檔，**任何靜態網站空間**都能用：Netlify、Vercel、Cloudflare Pages，把檔案丟上去即可。

---

## 🧩 想改劇情？

打開 `index.html`，找到最上方的 `SCENES` 陣列，每個關卡長這樣：

```js
{
  scene:"關卡標題",
  text:"情境描述…",
  opts:["選項A","選項B（正解）","選項C"],
  correct:1,                 // 正解是第幾個（從 0 算起）
  edu:"答對時顯示的知識點…",
  failEdu:{ 0:"選A為何失敗…", 2:"選C為何失敗…" }
}
```

照樣複製、修改文字即可換成建商提供的正式劇本，不需要動其他程式碼。
