# 概要
バトラースプライトの移動距離を更新する。

# 説明
`startMove`で指定した目標移動距離`_targetOffsetX`、`_targetOffsetY`と、移動時間`_movementDuration`に合わせたフレーム単位の移動距離を算出し、それを移動距離`_offsetX`と`_offsetY`に設定する。
ここで設定された移動距離は、`updatePosition()`メソッドにて基準立ち位置と加算されて、現在立ち位置を表示する。
```
Sprite_Battler.prototype.updateMove = function() {
    if (this._movementDuration > 0) {
        var d = this._movementDuration;
        this._offsetX = (this._offsetX * (d - 1) + this._targetOffsetX) / d;
        this._offsetY = (this._offsetY * (d - 1) + this._targetOffsetY) / d;
        this._movementDuration--;
        if (this._movementDuration === 0) {
            this.onMoveEnd();
        }
    }
};
```

なお、アクタースプライトの場合は、以下のように継承される。
アクターのスプライト用画像データ`bitmap`の読み込みが完了していない場合は、移動距離は更新されない。
```
Sprite_Actor.prototype.updateMove = function() {
    var bitmap = this._mainSprite.bitmap;
    if (!bitmap || bitmap.isReady()) {
        Sprite_Battler.prototype.updateMove.call(this);
    }
};
```
# 呼出
このメソッドは、updateMain()メソッドで呼び出される。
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