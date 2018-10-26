# アクタースプライトの立ち位置を更新する

## 概要
戦闘中にアクタースプライトが前後に移動する処理を制御するメソッド。

## 構文
```
Sprite_Actor.prototype.updateTargetPosition = function() {
    if (this._actor.isInputting() || this._actor.isActing()) {
        this.stepForward();
    } else if (this._actor.canMove() && BattleManager.isEscaped()) {
        this.retreat();
    } else if (!this.inHomePosition()) {
        this.stepBack();
    }
};
```

## 説明
アクターのゲームデータ(`$gameActor`)、アクタースプライトの立ち位置、戦闘シーンの状態から判定し、どこに立つか決める。

