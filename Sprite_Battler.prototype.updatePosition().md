# 概要
バトラースプライトの現在立ち位置を更新する。

# 説明
`updateMove()`メソッドで設定した`_offsetX`と`_offsetY`を、基準立ち位置`_homeX`と`_homeY`に足すことで、現在位置を更新する。
```
Sprite_Battler.prototype.updatePosition = function() {
    this.x = this._homeX + this._offsetX;
    this.y = this._homeY + this._offsetY;
};
```

なお、エネミースプライトの場合は、以下のように継承される。
X方向に、さらに揺れ量`_shake`が加算される。
```
Sprite_Enemy.prototype.updatePosition = function() {
    Sprite_Battler.prototype.updatePosition.call(this);
    this.x += this._shake;
};
```

# 呼出
このメソッドは、`updateMain()`メソッドで呼び出される。
```
Sprite_Battler.prototype.updateMain = function() {
    if (this._battler.isSpriteVisible()) {
        this.updateBitmap();
        this.updateFrame();
    }
    this.updateMove();
    this.updatePosition();
};
```
