# 基因體親緣動力學 Genomic Phylodynamics

單一自包含 `index.html`（零外部相依）的互動模擬：從合成病毒序列的突變累積重建傳播樹並估計有效族群大小 Ne(t)。

## 功能
- Kingman coalescent 向後模擬（異時採樣、時變 Ne(t)：恆定／成長／衰退／瓶頸情境），合併速率 C(k,2)/Ne(t)，以累積風險積分反演等待時間。
- JC69 模型沿樹演化合成序列；Hamming 距離與 JC69 校正距離。
- Root-to-tip 分子鐘迴歸：估計突變率 μ̂、R² 與 tMRCA，並與真實值對照。
- 鄰接法（Neighbor-Joining）重建樹，以 Robinson–Foulds 距離與真樹比較。
- Coalescent skyline 估計 Ne(t)（N̂e = 總 pair-time / 合併事件數），與真實 Ne(t) 疊圖。
- 隨機種子可重現；傳播樹、迴歸、skyline 三張 canvas 圖。

## 免責聲明
非營利教育用途。序列、傳播樹與參數全為合成示意資料／示意參數，非真實病原基因體、非官方預測，不構成疫情研判建議。簡化假設：無重組、無選擇、嚴格分子鐘。
