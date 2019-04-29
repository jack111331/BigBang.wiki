## 玩家 Player ##

裡面存放玩家的各種資訊, 包括

|-|-|-|
| 屬性名稱 | 屬性說明 | 屬性性質 |
| Name | 玩家名稱 | string |
| Identity | 玩家身分 | 自訂義 Team |
|-|-|-|
...


遊戲動作 他會透過delegation或使用action的內容來做出不同角色的動作

DrawCard(CRoom * room, CPlayer * target)

Attack(CRoom * room, CPlayer * target)

UseCard(CRoom * room, CCard * card, CPlayer * target)

FoldCard(CRoom * room, CCard * card)