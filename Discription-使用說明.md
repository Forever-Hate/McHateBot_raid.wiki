## 重要!!!此wiki以最新版本為主
## 請事先準備好1隻正版帳號，並手拿劍，站在突襲塔打怪地點，然後下線<br>
## 重要!!!重要!!!重要!!!一定要看完此wiki
### 操作說明:
```
1.請先使用記事本軟體(notepad++或其他軟體)開啟[config.json]
2.依照上面的指示依序填入對應的資料(如不會填寫，下面有詳細介紹，記得要存檔)
3.開啟[McHateBot]
----------------(以下microsoft認證須看)-------------------
4.第1次啟動[McHateBot]時，會需要認證，所以開啟後前往https://www.microsoft.com/link並登入帳戶
5.依照黑窗上面的認證碼輸入至網站
6.並點選同意後即可關閉網頁
7.重啟McHateBot即可使用
---------(以下可能已經microsoft認證過後的須看)-------------
4.如果黑窗沒有出現上面的連結的話，恭喜你無須再認證了，可以繼續使用
```
### 指令說明:
```
指令列表: 以下[BotID]請輸入作為bot的MinecraftID
         以下指令皆須在指令白名單內才能輸入

/tpa <BotID>                 將您傳送至bot旁邊
/tpahere <BotID>             將bot傳送至您的所在位置
/m <BotID> cmd <文字或指令>   透過bot發送訊息或指令
/m <BotID> exp               查詢當前bot持有經驗
/m <BotID> exchange <數量>   將bot經驗換成對應數量界伏盒數量並丟出
                             重要!!!如需使用請事先留存在bot身上1組及1個的界伏盒
                             目前有可能因為[伺服器延遲]而被吃掉，盡量以組為單位並少量多次兌換，避免被吃
/m <BotID> switch            切換宣傳文字
/m <BotID> totem             查詢當前bot持有不死圖騰數量
/m <BotID> throw             丟棄身上垃圾
/m <BotID> about             關於作者
/m <BotID> help              獲取指令幫助
/m <BotID> version           獲取當前版本號
/m <BotID> exit              關閉bot
```
### config.json:
```
注意:"雙引號"及"[]"和","缺一不可
{
  "ip": "jp.mcfallout.net",                 伺服器IP:
  "port": "25565",                          port:
  "username": "Minecraft帳號",               Minecraft帳號:請覆蓋(Minecraft帳號)字樣，並填入您的電子郵件
  "password": "Minecraft密碼",               Minecraft密碼:請覆蓋(Minecraft密碼)字樣，並填入您的密碼
  "auth": "microsoft",                      驗證方式:還沒轉移帳號就填"mojang"
  "whitelist": ["指令白名單ID"]              指令白名單: 如需開給多人權限，請輸入["ID1","ID2","ID3"....]
}
如格式已經跑掉，請複製以下文字並覆蓋config.json裡的所有內容後，重新輸入
{
  "ip": "jp.mcfallout.net",                 
  "port": "25565",                          
  "username": "Minecraft帳號",               
  "password": "Minecraft密碼",               
  "auth": "microsoft",                      
  "whitelist": ["指令白名單ID"]             
}
```
### settings.json:
```
{
  "forward_ID":"XXX",                                                       訊息轉發的ID
  "forward_DC_ID:"XXX",                                                     當轉發的ID不在線上時會發的DC_ID
  "attack": true,                                                           是否開始打怪，原則上無需調整(true:啟用 false:不啟用)
  "health": false,                                                          是否在後台顯示怪物當前血量訊息，原則上最好不要調整(true:啟用 false:不啟用)
  "mob_list": ["witch","vindicator","vex","pillager","evoker"],             預設為突襲怪物，如果要刷其他種類的塔，可自行增減
                                                                            新增格式為:"怪物小寫名稱" ex "zombie"，如有複數個記得增加逗號(,)隔開
                                                      
  "Interval": 250,                                                           打怪循環時間(1000 = 1秒)，可以再自行測試調整
                                                                             自己測過再調低會一直被踢
  "stayItem_list": ["totem_of_undying","netherite_sword","shulker_box"],     bot身上留存的物品，如想新增"牛排"，格式如下:
                                                                             ["XXX","XXX","XXX","cooked_beef"]
  "discarditem_cycleTime": 10000,                                            間隔多久時間丟垃圾(1000 = 1秒)
  "enable_exchange_shulker_box_logs": true,                                  是否紀錄界伏盒兌換紀錄(true:啟用 false:不啟用)
  "enable_trade_announcement": true,                                         是否啟用交易頻道宣傳(true:啟用 false:不啟用)
  "trade_announce_cycleTime": 605000,                                        宣傳循環時間(1000 = 1秒)
  "enable_trade_content_cycle": true,                                        是否啟用宣傳訊息循環放送(true:啟用 false:不啟用)
  "content_skip_count": 1,                                                   第1則訊息隔幾次放送1次，如需正常循環，請設定為1
                                                                             使用前提:[開啟宣傳循環放送] 
  "trade_content": [["",""],["",""]],                                        訊息內容(記得打上[$]) 
                                                                             如需新增宣傳訊息，請輸入[["1-1","1-2"],["2-1","2-2"]]
                                                                             還是看不懂DC有更詳細的解說
   "clear_reply_id_delay_time": 600000                                       清除回覆訊息的ID(1000 = 1秒)
}
如格式已經跑掉，請複製以下文字並覆蓋settings.json裡的所有內容後，重新輸入
{
  "forward_ID":"XXX",                          
  "forward_DC_ID:"XXX",                          
  "attack": true,
  "health": false,
  "mob_list": ["witch","vindicator","vex","pillager","evoker"],
  "Interval": 250,
  "stayItem_list": ["totem_of_undying","netherite_sword","shulker_box"],
  "discarditem_cycleTime": 10000,
  "enable_exchange_shulker_box_logs": true,
  "enable_trade_announcement": true,
  "trade_announce_cycleTime": 605000,
  "enable_trade_content_cycle": true,
  "content_skip_count": 1, 
  "trade_content": [["",""],["",""]],                                        
  "clear_reply_id_delay_time": 600000
}
```
### 免責聲明:
```
此bot不能使用在任何商業用途上，否則未來將不再繼續更新。
此bot並無任何病毒及後門，如有疑慮，可自行編譯其原始碼。
有任何bug或建議，歡迎使用github issue
或私訊DC:I-love-minecraft#2437

此bot為開源bot:https://github.com/Forever-Hate/McHateBot_2
歡迎提供意見
```
[回首頁](https://github.com/Forever-Hate/McHateBot_2/wiki)