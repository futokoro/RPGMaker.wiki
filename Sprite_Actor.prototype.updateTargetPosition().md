# アクタースプライトの立ち位置を更新する

## 概要
戦闘中にアクタースプライトが前後に移動する処理を制御するメソッド。

## 説明
アクターのゲームデータ(`$gameActor`)、アクタースプライトの立ち位置、戦闘シーンの状態から判定し、どこに立つか決める。

## 呼出
* `Scene_Battle`クラスの`update()`
    * `Spriteset_Battle`クラスの`update()`
        * `Sprite_Actor`クラスの`update()`
            * `Sprite_Actor`クラスの`updateMain()`
                * `Sprite_Actor`クラスの`updateTargetPosition()`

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