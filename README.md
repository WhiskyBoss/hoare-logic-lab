# Hoare 邏輯實驗室 Hoare Logic Lab

單檔、零外部相依的 Hoare 邏輯工具（zh-Hant，mobile-first）。

- 小型命令式語言：賦值、陣列定點更新、if/else、while + invariant、assert、skip
- 最弱前置條件（WP）產生：代換（含陣列 if-then-else 代換）、分支、迴圈不變量側 VC
- VC discharge：線性整數算術，DNF + Fourier–Motzkin 消去，整數收緊；反駁時搜尋小整數反例
- 具體執行器與狀態軌跡圖，對照規格

誠實標示：不變量需手寫；非線性項與陣列讀取為不透明原子、量詞回報未知；只證部分正確性，不證終止性。

免責聲明：非營利教育用途，僅供學習。
