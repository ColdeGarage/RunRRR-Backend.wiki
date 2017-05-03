
## 隊員
欄位|說明|DB Colume Name|DB Colume Type|
---|---|---|---
|姓名||name|text|
member|UID|對應報名系統|uid|int|PRIMARY INDEX
|現金||money|int|
|生存狀態||status|bool|0:死, 1:活
|GPS 經度|東向為正，西半球為負|position_e|double|
|GPS 緯度|北向為正，南半球為負數|position_n|double|
|分數||score|int|

## 任務
欄位|說明|DB Colume Name|DB Colume Type|
---|---|---|---
|任務 ID||mid|int|PRIMARY INDEX
mission|名稱||title|text|
|內容說明||content|text|
|開始時間||time_start|datetime|yyyy-mm-ddThh:mm:ss.000Z
|結束時間||time_end|datetime|
|完成獎金||prize|int|
|完成線索|用 Clue ID|clue|int|
|分類|主線/支線/緊急|class|enum|
|分數||score|int|
|地點經度||location_e|double|
|地點緯度||location_n|double|

## 回報
欄位|說明|DB Colume Name|DB Colume Type|
---|---|---|---
|回報ID||rid|int|PRIMARY INDEX
report|UID||uid|int|
|有回報的任務 ID||mid|int|
|照片 URL||url|text|
|審核狀態||status|int|0:審核中, 1:審核成功, 2:審核失敗
|回報時間||time|datetime|

## 道具
欄位|說明|DB Colume Name|DB Colume Type|
---|---|---|---
|道具 ID||tid|int|PRIMARY INDEX
tool|名稱||title|text|
|內容說明||content|text|
|圖卡 URL||url|text|
|自爆秒數||expire|int|
|價格||price|int|

## 背包
欄位|說明|DB Colume Name|DB Colume Type|
---|---|---|---
|背包索引 ID||pid|int|PRIMARY INDEX
pack|UID||uid|int|
|類別|tool/clue|class|enum|
|ID||id|int|

## 線索
欄位|說明|DB Colume Name|DB Colume Type|
---|---|---|---
|線索 ID||cid|int|PRIMARY INDEX
clue|內容||content|text|
