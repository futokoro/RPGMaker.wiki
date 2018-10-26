# アクタースプライトの立ち位置を更新する

## 概要
戦闘中にアクタースプライトが前後に移動する処理を制御するメソッド。

## 説明
アクターのゲームデータ(`$gameActor`)、アクタースプライトの立ち位置、戦闘シーンの状態から判定し、どこに立つか決める。

アクターデータを参照し、アクターの行動ステートが`inputting`か`acting`なら一歩前進
アクターが行動可能で、逃走フラグが立っている場合は、画面外右に
一歩前進でも退却でもなく基準立ち位置に居ない場合は、基準立ち位置に戻るように移動する。

## 呼出
このメソッドは`updateMain()`メソッドの中で呼び出される。
すでにアクタースプライトが移動中でなければ、このメソッドを実行する。

```
Sprite_Actor.prototype.updateMain = function() {
    Sprite_Battler.prototype.updateMain.call(this);
    if (this._actor.isSpriteVisible() && !this.isMoving()) {
        this.updateTargetPosition();
    }
};
```

## コード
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