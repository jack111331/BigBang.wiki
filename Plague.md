## Plague 牌庫 ##

牌庫存的是目前這場遊戲中, 這個牌庫的所有卡牌

初始化牌庫, 會利用[CardGenFactory](https://github.com/jack111331/BigBang/wiki/CardGenFactory)製造牌進牌堆裡

InitPlague()

得到牌堆裡目前有幾張牌

GetPlagueCardAmount()

從牌堆隨機抽一張

ChooseRandomCard()

從牌堆頂端抽一張

ChooseTopCard()

將牌移往牌堆最上方

InsertCardToPlague(CCard * card)

從牌堆刪掉牌

RemoveCardFromPlague(const CCard * card)