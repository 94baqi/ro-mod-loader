RO Survivors MOD 載入器（modloader）
一個專門載入 MOD 的小程式。不用改 index.html、不覆蓋任何遊戲檔案，只「新增」檔案；
MOD 可以疊加；哪個 MOD 有問題會直接告訴你，其他 MOD 與遊戲照常運作。
已對照 Unknown-ai-game/ro-survivors-github-page main（a12409f，2026-12-14）測試。

══ 安裝（GitHub 網頁，約 2 分鐘）══
把這個包裡的檔案，上傳到「遊戲資料夾」（與 index.html 同一層，例如 ro-survivors-frontend-2026-12-02/）：
    mod-loader.html
    modloader.js
    mods/manifest.json
    mods/p2p-mod.js
    mods/ench-mod.js
Add file → Upload files，把 mods 資料夾整個拖進去即可。

══ 使用 ══
玩家用這個網址進入遊戲（原本的網址照樣是原版，不受影響）：
    https://你的網站/…/mod-loader.html
進入後左下角會出現小標籤：
    綠色「MOD 2 個已啟用」→ 5 秒後自動消失
    紅色「⚠ MOD N 個失敗」→ 一直留著，點它會列出每個 MOD 的狀態與原因
Console（F12）輸入 ROMODS.state 或 ROMODS.status 可查看詳細。

══ 內建兩個 MOD ══
- P2P 連線（p2p-mod.js）：純網頁連線碼組隊，畫面不顯示 IP。
- 附魔師（ench-mod.js）：廣場鐵匠旁 NPC，給紅色武器加第 7 條技能加成（花 200 Kafra 點數，可重骰；數值比照關卡技能卡）。

══ 增減 MOD ══
編輯 mods/manifest.json：{"mods":["p2p-mod.js","ench-mod.js"]}
不要某個 MOD → 把檔名拿掉；新增 MOD → 把檔案放進 mods/ 並加檔名。自己寫 MOD 見 mods/README-寫自己的MOD.txt。
臨時測試：網址加 ?mods=a-mod.js,b-mod.js（只載入指定的）。

══ 關閉／疑難排解 ══
?nomods=1 全部關閉｜?nomod=p2p,ench 關指定 MOD｜mod-loader.html 打不開就用原本的網址（index.html）。
若啟用 MOD 後遊戲載入失敗，本次工作階段（關閉分頁前）會自動改用原版並在標籤說明當時啟用了哪些 MOD。
上游更新遊戲後如果某 MOD 的補丁對不上：標籤會寫出是哪個 MOD、哪個補丁、找不到什麼片段，該 MOD 被略過；
這時需要更新那個 MOD 檔（找 MOD 作者要新版）。

══ 為什麼玩家要開 mod-loader.html？ ══
網站只有 index.html 是原本的入口，不改它就沒辦法自動載入 MOD。mod-loader.html 是新增的另一個入口，
它自己讀 index.html、套上 MOD 再交給遊戲，所以原版入口完全不受影響。

══ 已知限制 ══
- 只在 Chromium 實測；Firefox／Safari 未測。
- 玩家得用 mod-loader.html 這個網址進入（書籤即可）。
- 沒有在別人的 GitHub Pages 上實跑；請先在自己的網站開一次確認標籤顯示綠色。
- 附魔存檔匯出／匯入是否保留，尚未驗證；戰鬥中附魔的實際傷害加成沒有逐一實測。
- 目前 P2P「隊長出發進戰鬥」那段沒有完整自動測試。
