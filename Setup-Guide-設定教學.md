## 重要!!!此wiki以最新版本為主(每個細節都很重要，請有耐心的看完)
## 請事先準備好1隻正版帳號，並且看完此wiki，設定bot完成後，帳號下線<br>

### 操作說明:
```
1.使用記事本軟體(notepad++或其他軟體)開啟[config.json]
2.依照下面config.json設定檔的介紹完成設定
3.使用記事本軟體(notepad++或其他軟體)開啟[settings.json]
4.依照下面settings.json設定檔的介紹開啟或關閉所需的功能
5.開啟[McHateBot]主程式(windows為exe)
----------------(以下microsoft認證須看)-------------------
6.第1次啟動[McHateBot]時，會需要認證，所以開啟後前往https://www.microsoft.com/link並登入帳戶
7.依照黑窗上面的認證碼輸入至網站
8.並點選同意後即可關閉網頁
9.應該能夠看到bot已成功登入伺服器
---------(以下可能已經microsoft認證過後的須看)-------------
6.如果黑窗沒有出現上面的連結的話，恭喜你無須再認證了，可以繼續使用
```
### 指令說明:
```
指令列表: 以下[BotID]請輸入作為bot的MinecraftID
         以下指令皆須在指令白名單內才能輸入 []中括號為可選參數

/tpa <BotID>                 將您傳送至bot旁邊
/tpahere <BotID>             將bot傳送至您的所在位置
/m <BotID> about             關於作者
/m <BotID> cmd <文字或指令>   透過bot發送訊息或指令
/m <BotID> currentlog [編號] 顯示當前時間段的統計表(於console)
/m <BotID> cancelpay         取消轉帳(僅限跨分流轉帳)
/m <BotID> equip             裝備裝備(全身護甲(鞘翅也可)+劍)
/m <BotID> exit              關閉bot
/m <BotID> exp               查詢當前bot持有經驗
/m <BotID> exchange <座標>   將bot經驗換成對應物品並丟出
                             座標:直排[A~F] 橫排[1-9] ex: [A1 ---> 海綿]
/m <BotID> fulllog           顯示所有時間的統計表(於console)
/m <BotID> help              獲取指令幫助
/m <BotID> item <座標>       查詢兌換次數
/m <BotID> money             查詢目前bot帳戶餘額
/m <BotID> pay <ID> <$> [理由] 轉帳給指定玩家
/m <BotID> payall/payAll [ID] 轉帳所有錢給指定玩家(預設為下指令的玩家)
/m <BotID> stop              停止兌換物品
/m <BotID> switch            切換宣傳文字
/m <BotID> throw             丟掉所有物品(不包含身上護甲)
/m <BotID> unequip           脫下裝備(全身護甲+劍)
/m <BotID> version           獲取當前版本號
```
### config.json:
```
注意:"雙引號"及"[]"和","缺一不可
{
  "ip": "jp.mcfallout.net",                 伺服器IP:
  "port": -1,                               port:預設為-1，表示未定義port，如需要帶入port可自行填入
  "username": "",                           Minecraft帳號:請填入任意英數字(如"auth":"offline"，則該欄為使用者名稱)
  "password": "",                           Minecraft密碼:請保持預設
  "version":"1.20.1",                       版本:請跟隨伺服器版本進行更改
  "auth": "microsoft",                      驗證方式:請保持預設，如果該伺服器有關閉正版驗證，可填 offline
  "language": "zh-tw",                      語言:
  "whitelist": [
    "白名單玩家ID(非bot本身玩家ID，看哪個玩家能夠下指令)"
  ]                             
                                            指令白名單: 誰能夠操控此bot
                                            如需開給多人權限，請輸入["ID1","ID2","ID3"....]
}
如格式已經跑掉，請複製以下文字並覆蓋config.json裡的所有內容後，重新輸入
{
  "ip": "jp.mcfallout.net",
  "port": -1,
  "username": "",
  "password": "",
  "version":"1.20.1",
  "auth": "microsoft",
  "language": "zh-tw",
  "whitelist": [
    "請填入minecraft白名單玩家ID(非bot本身玩家ID，看哪個玩家能夠下指令)"
  ]
}
```
### settings.json:
```
{
  "enable_inventory_viewer": false,                                          是否能夠透過網頁查看bot身上物品(true:啟用 false:不啟用)
                                                                             預設會開在本機port:3000上面 http://localhost:3000/
                                                                             如需使用兌換功能的，請不要開啟此功能，會造成閃退

  "enable_detect_broadcast": false,                                          是否開啟偵測領地宣傳(開:true 關:false)
                                                                             [領地主人須為白名單成員][會將宣傳內容通知至轉發ID及DC]
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_attack": true,                                                     是否開始打怪(true:啟用 false:不啟用)

  "health": false,                                                           是否在後台顯示怪物當前血量訊息(true:啟用 false:不啟用)

  "Interval_ticks": 10,                                                      打怪間隔tick數(遊戲1 tick 約等於 0.05s)

  "attack_radius": 6,                                                        攻擊範圍(最大為6)會去攻擊設定距離以內的怪物

  "mob_list": ["witch","vindicator","vex","pillager","evoker"],              預設為突襲怪物，如果要刷其他種類的塔，可自行增減
                                                                             新增格式為:["怪物小寫名稱"] ex "zombie"，如有複數個記得增加逗號(,)隔開
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_detect_interrupt": true,                                           是否偵測打怪中斷(true:啟用 false:不啟用)
                                                                             會以有沒有偵測到mob_list裡的怪物與是否有吸到經驗值來綜合判斷

  "check_raid_cycleTime": 60,                                                間隔多久時間偵測突襲是否中斷(秒為單位)
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_track":false                                                       是否偵測效率(true:啟用 false:不啟用)

  "enable_track_log":false,                                                  是否記錄效率(true:啟用 false:不啟用)

  "track_record":3600,                                                       記錄效率的最小時間(以秒為單位)

  "track_list":[                                                             要記錄的物品(要新增物品請用","分隔)
    "emerald"                                                                ex 我要新增紅石
  ]                                                                            "track_list":["emerald","redstone"]
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_discard": true,                                                    是否啟用丟垃圾(true:啟用 false:不啟用)

  "enable_discard_msg": false,                                               是否顯示丟垃圾訊息(true:啟用 false:不啟用)

  "enable_stay_totem":false,                                                 是否要保留一組圖騰(true:啟用 false:不啟用)

  "enable_auto_stack_totem":false,                                           是否自動疊加圖騰(會打腳下的方塊1.5秒)(true:啟用 false:不啟用)

  "enable_totem_notifier":false,                                             是否開啟圖騰數量警示(低於5個時與進等待室時會觸發)(true:啟用 false:不啟用)

  "discarditem_cycleTime": 10,                                               間隔多久時間丟垃圾(以秒為單位)

  "stayItem_list": ["emerald","netherite_sword","diamond_sword"],            bot身上留存的物品
                                                                             如想新增[牛排]，格式如下:
                                                                             ["XXX","XXX","XXX","cooked_beef"]
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_exchange_logs": false,                                             是否紀錄物品兌換紀錄(true:啟用 false:不啟用)

  "no_item_exchange_interval": 0.5,                                          無物品的兌換間隔(以秒為單位)

  "item_exchange_interval": 0.8,                                             有物品的兌換間隔(以秒為單位)
  --------------------------------------------------------------------------------------------------------------------------------                                             
  "enable_trade_announcement": false,                                        是否啟用交易頻道宣傳(true:啟用 false:不啟用)

  "trade_announce_cycleTime": 605,                                           宣傳間隔時間(以秒為單位)

  "enable_trade_content_cycle": true,                                        是否啟用宣傳訊息循環放送(true:啟用 false:不啟用)
                                                                             使用前提:["enable_trade_announcement":true] 

  "content_skip_count": 1,                                                   第1則訊息隔幾次放送1次，如需正常循環，請設定為1
                                                                             使用前提:["enable_trade_content_cycle":true]
 
  "trade_content": [["",""],["",""]],                                        訊息內容(記得打上前綴符號 !@$%) 
                                                                             如需新增宣傳訊息，請輸入:
                                                                             [["$/warp XXXXX 專業的花店","$/warp XXXXX 賣盒裝染料"],["$/warp XXXXX 收綠寶","$/warp XXXXX 賣村"]......]
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_pay_log":false,                                                    是否紀錄轉帳金額(開:true 關:false)
  
  "transfer_interval":15,                                                    跨分流轉帳等待時間(以秒為單位)
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_reply_msg": false,                                                 是否能夠回覆訊息(開:true 關:false)
                                                                             [設為false即無法接收指令]

  "forward_ID":"請填入要接收轉發訊息的minecraft玩家ID",                        訊息轉發對象的Minecraft ID
                                                                             [如"enable_reply_msg": true，則一定要設定]

  "clear_reply_id_delay_time": 600,                                          清除回覆訊息的ID(以秒為單位)

  "enable_auto_reply": true,                                                 是否啟用自動回覆(開:true 關:false)
                                                                             使用前提:["enable_reply_msg":true]
              
  "auto_reply_week": "1-7",                                                  自動回覆週次

  "auto_reply_time": "00:00-08:00",                                          自動回覆時間(可跨日)(數字須補0)
                                                                             ex 23:00-08:00

  "auto_reply_content": "",                                                  自動回覆的訊息
  --------------------------------------------------------------------------------------------------------------------------------
  "enable_discord_bot": false,                                               是否啟用DC機器人(開:true 關:false)

  "forward_DC_ID": "請填入要接收轉發訊息的DC使用者ID",                         訊息轉發對象的discord數字ID(需開啟discord開發者模式獲取)

  "enable_send_msg_to_channel": false,                                       是否轉發訊息至DC頻道(開:true 關:false) (true:頻道 false:私訊)

  "directly_send_msg_to_dc": false,                                          是否直接轉發訊息至DC(不偵測轉發ID是否在線)(開:true 關:false)
                                                                             使用前提:["enable_reply_msg":true 跟 "enable_disord_bot":true]

  "channel_ID": "enable_send_msg_to_channel:true 就需要填寫",                 頻道ID(需開啟discord開發者模式獲取)
  
  "enable_slash_command":false,                                              是否註冊DC應用程式(/)指令(開:true 關:false)

  "bot_application_ID":"enable_slash_command:true 就需要填寫",                bot的使用者ID(需開啟discord開發者模式獲取)

  "bot_token": "enable_discord_bot:true 就需要填寫"                           DC bot的token
}
如格式已經跑掉，請複製以下文字並覆蓋settings.json裡的所有內容後，重新輸入
{
  "enable_inventory_viewer":false,
  "enable_detect_broadcast": false,

  "enable_attack": true,
  "health": false,
  "Interval_ticks": 10,
  "attack_radius": 6,
  "mob_list": [
    "witch",
    "vindicator",
    "vex",
    "pillager",
    "evoker"
  ],

  "enable_detect_interrupt": true,
  "check_raid_cycleTime": 60,

  "enable_track":false,
  "enable_track_log":false,
  "track_record":3600,
  "track_list":[
    "emerald"
  ],

  "enable_discard": true,
  "enable_discard_msg": false,
  "enable_stay_totem":false,
  "enable_auto_stack_totem":false,
  "enable_totem_notifier":false,
  "discarditem_cycleTime": 10,
  "stayItem_list": [
    "emerald",
    "netherite_sword",
    "diamond_sword"
  ],

  "enable_exchange_logs": false,
  "no_item_exchange_interval": 0.5,
  "item_exchange_interval": 0.8,

  "enable_trade_announcement": false,
  "trade_announce_cycleTime": 605,
  "enable_trade_content_cycle": true,
  "content_skip_count": 1,
  "trade_content": [
    [
      "",
      ""
    ]
  ],

  "enable_pay_log":false,
  "transfer_interval":15,

  "enable_reply_msg": false,
  "forward_ID": "請填入要接收轉發訊息的minecraft玩家ID(enable_reply_msg:true 就需要填寫)",
  "clear_reply_id_delay_time": 600,
  "enable_auto_reply": false,
  "auto_reply_week": "1-7",
  "auto_reply_time": "00:00-08:00",
  "auto_reply_content": "",
  
  "enable_discord_bot": false,
  "forward_DC_ID": "請填入要接收轉發訊息的DC使用者ID(enable_discord_bot:true 就需要填寫)",
  "enable_send_msg_to_channel": false,
  "directly_send_msg_to_dc": false,
  "channel_ID": "enable_send_msg_to_channel:true 就需要填寫",
  "enable_slash_command":false,
  "bot_application_ID":"enable_slash_command:true 就需要填寫",
  "bot_token": "enable_discord_bot:true 就需要填寫"
}
```
### DC機器人使用說明:
```
參考連結:[Discord bot設定](https://hackmd.io/NgohCUS9SPK5obC_RASDzg)
-----
1.將"enable_discord_bot"後面的 [false] 修改為 [true]

2.將參考連結內"Discord bot 建置的第5點"取得的token，填入bot_token裡面
  (將 [enable_discord_bot:true 就需要填寫] 字串覆蓋)


3.將參考連結內"取得Discord 使用者ID(需開啟開發者模式)"取得的使用者ID，填入forward_DC_ID裡面
  (將 [請填入要接收轉發訊息的DC使用者ID(enable_discord_bot:true 就需要填寫)] 字串覆蓋)
-----
如需啟用應用程式指令，請將 enable_slash_command 後面的 [false] 修改為 [true]

1.將參考連結內"取得Discord Bot Application ID(需開啟開發者模式)"取得的Application ID，填入bot_application_ID裡面
  (將 [enable_slash_command:true 就需要填寫] 字串覆蓋)
-----
如希望將訊息轉發至文字頻道(預設為私訊)，請將 enable_send_msg_to_channel 後面的 [false] 修改為 [true]

1. 將參考連結內"取得Discord文字頻道ID(需開啟開發者模式)"取得的文字頻道 ID，填入channel_ID裡面
   (將 [enable_send_msg_to_channel:true 就需要填寫] 字串覆蓋)
-----
完成設定
```

### 免責聲明:
```
此bot不能使用在任何商業用途上，否則未來將不再繼續更新。
此bot並無任何病毒及後門，如有疑慮，可自行編譯其原始碼。
有任何bug或建議，歡迎使用github issue
或私訊DC:I-love-minecraft#2437

此bot為開源bot:https://github.com/Forever-Hate/McHateBot_raid
歡迎提供意見
```
[回首頁](https://github.com/Forever-Hate/McHateBot_raid/wiki)