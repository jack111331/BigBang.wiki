## GameEventObserver ##

主要是用來監聽遊戲時的事件

有分三種

1. 當某玩家攻擊其他玩家

2. 當某玩家死亡

3. 當某玩家抽卡

我大概只講三種函數使用, 分別是register, call, unregister

register是把某A函數加到監聽列表

call是等該動作被監聽到執行時會呼叫A函數

unregister是把某A函數從監聽列表移除

詳情可以看/Character/BlackJack.cpp