# n8n_Line_Robot 

這是一個結合聊天功能與股票資料收集的Line聊天機器人。

主要功能如下：

AI 智慧對話解析：利用 Google Gemini 模型理解用戶訊息，並具備對話記憶功能。

即時股市數據查詢：自動辨識訊息中的股號（如 2330），並透過 API 抓取最新股價資訊。

技術指標分析：內建判斷邏輯，能自動偵測並回報「超買、超賣、起漲、起跌」等技術訊號。

Google 試算表同步：分析後的資料會自動寫入雲端 Google Sheets (範例檔案為 Rawdata.xlsx) ，方便長期追蹤與留存紀錄。

自動化訊息回報：整理分析結果與試算表連結，即時將資訊推播至用戶的 LINE 視窗。


以下為n8n工作介面：

n8n_line_robot.json

<img width="865" height="379" alt="image" src="https://github.com/user-attachments/assets/fe936b9a-14af-412e-ae0c-9a50ed3a50e5" />

stock.json

<img width="865" height="222" alt="image" src="https://github.com/user-attachments/assets/333b7ed6-e426-43f4-ae31-02805742e717" />


LINE聊天視窗：

<img width="540" height="727" alt="image" src="https://github.com/user-attachments/assets/f06d8190-8aed-44a3-a7dc-c21c2810f166" />


<img width="287" height="727" alt="image" src="https://github.com/user-attachments/assets/4ee07a68-3574-48c7-9385-fdcdb0e9cc39" />

