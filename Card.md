## 卡牌 Card ##

有一個CCard類別 用來管理該卡片的屬性與行為

利用下面這個函數來使用子類別卡片的功能

UseCardEffect(CRoom * room, CPlayer * myself, CPlayer * target)

在子類別會繼承3種不同的卡牌, 分別是:

   武器卡   ,      裝備卡    ,   效果卡

Weapon Card , Equipment Card, Prop Card

在新增卡牌類別, 並繼承上述其一卡後, 需要寫本卡在父類別(抽象類別)呼叫UseCardEffect時的行為