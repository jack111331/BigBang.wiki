## Action ##

待做: 將定義一般從玩家看牌並抽牌的行為與定義一般從玩家隨機抽牌的行為做成一個interface來並利用亮牌來code reuse

定義一般攻擊行為

Attack(CPlayer * attacker, CPlayer * attackee, std::string dodgeByCard)

定義一般回血行為

RecoverHealth(CPlayer * target, int health)

定義一般從牌庫抽牌的行為

DrawCardFromPlague(CPlague * plague, CPlayer * drawer)

定義一般從玩家看牌並抽牌的行為

ChooseCardFromPlayer(CPlayer * chooser, CPlayer * choosee)

定義一般從玩家隨機抽牌的行為

DrawCardFromPlayer(CPlayer * drawer, CPlayer * drawee)

定義一般棄牌行為

FoldCard(CPlayer * folder, CCard * card, CPlague * DiscardPlague)