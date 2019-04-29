## Character ##

在Character資料夾裡面都要寫個別角色的功能

InitCharacter() --- 用來初始化角色屬性

DrawCard(CRoom * room, CPlayer * myself) --- 用來讓玩家從牌庫抽牌(感覺不需要CPlayer * target..)
基本上在Character.cpp是定義每個角色抽牌的基本行為 在Character資料夾裡面的character則是可以定義該角色的特定抽牌行為



用來讓玩家攻擊其他玩家

CRoom裡面放房間的所有資訊, 詳見[Room](https://github.com/jack111331/BigBang/wiki/Room)

Attack(CRoom * room, CPlayer * myself, CPlayer * target)

基本上在Character.cpp是定義每個角色攻擊的基本行為 在Character資料夾裡面的character則是可以定義該角色的特定攻擊行為

