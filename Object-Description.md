
## 隊員 Member
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|姓名||name|text|
|UID|對應報名系統|uid|int|**PRIMARY INDEX**
|現金||money|int|
|生存狀態||status|int|0:死, 1:活
|分數||score|int|
|求救狀態||help_status|int|0:沒事, 1:求救中
|GPS 經度|東向為正，西半球為負|position_e|double|
|GPS 緯度|北向為正，南半球為負數|position_n|double|

## 任務 Mission
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|任務 ID||mid|int|**PRIMARY INDEX**
|名稱||title|text|
|內容說明||content|text|
|開始時間||time_start|datetime|yyyy-mm-ddThh:mm:ss.000Z
|結束時間||time_end|datetime|
|完成獎金||prize|int|
|完成線索|用 Clue ID|clue|int|
|分類|主線/支線/緊急|class|enum|MAIN/SUB/URG
|分數||score|int|
|照片 URL||url|text|
|地點經度||location_e|double|
|地點緯度||location_n|double|
|創建時間||time|datetime|

## 回報 Report
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|回報ID||rid|int|**PRIMARY INDEX**
|UID||uid|int|
|有回報的任務 ID||mid|int|
|照片 URL||url|text|
|審核狀態||status|int|0:審核中, 1:審核成功, 2:審核失敗
|回報時間||time|datetime|

## 道具 Tool
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|道具 ID||tid|int|**PRIMARY INDEX**
|名稱||title|text|
|內容說明||content|text|
|圖卡 URL||url|text|
|自爆秒數||expire|int|
|價格||price|int|

## 背包 Pack
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|背包索引 ID||pid|int|**PRIMARY INDEX**
|UID||uid|int|
|類別|道具/線索|class|enum|TOOL/CLUE
|ID||id|int|

## 線索 Clue
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|線索 ID||cid|int|**PRIMARY INDEX**
|內容||content|text|

## 認證權杖 Authencation
欄位|說明|DB Colume Name|DB Colume Type|備註
---|---|---|---|---
|權杖紀錄索引 ID||aid|int|**PRIMARY INDEX**
|使用者 ID||uid|int|	
|權杖||token|text|	
|權限等級|0~255|auth_level|int	
|認證時間||time|datetime	|

權限等級分級如下：
* 合法數值 0~255
* 小隊員: 10
* 股員: 100
* 股長或老人: 150
* 總召或系統管理人: 200
* 系統程式: 255