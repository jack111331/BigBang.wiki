## 卡牌生成工廠 CardGenFactory ##

用來專門生成卡牌的類別

如果你有新增卡牌, 則可以修改這個function來讓別人方便新增卡牌

createCard(std::string Cardname)

比如我外部呼叫:

NSCardGenFactory::createCard("Winchester")馬上就可以生成Winchester這個卡並回傳