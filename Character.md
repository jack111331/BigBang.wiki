## 角色 Character ##

在Character資料夾裡面都要寫個別角色的功能

基本上在Character.cpp裡面是定義每個角色基本行為, 而在Character資料夾裡面則是需要定義該角色的特定行為

在寫角色個別功能的時候可以參考

[Action](https://github.com/jack111331/BigBang/wiki/Action), [Room](https://github.com/jack111331/BigBang/wiki/Room)

比如你可以透過room->GetPlayerList()來取得所有玩家

或用NSAction::Attack()來一般攻擊敵人

用來初始化角色屬性

InitCharacter()

以下是當Player在呼叫DrawCard或Attack時的一般行為

讓玩家從牌庫抽2張牌(感覺不需要CPlayer * target..)

DrawCard(CRoom * room, CPlayer * myself, CPlayer * target)

讓玩家攻擊其他玩家

Attack(CRoom * room, CPlayer * myself, CPlayer * target)

|Character|Tested|Description|
|-|-|
|El Gringo|Yes|Work Fine|