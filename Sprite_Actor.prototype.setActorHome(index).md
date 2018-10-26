# 概要
アクタースプライトの基準立ち位置を設定する。

# 説明
サイドビュー戦闘でのアクタースプライトの立ち位置を設定しているメソッド。
パーティーの並び順にこのメソッドを実行し、パーティー先頭の立ち位置(600, 480)を基準に
一つ後ろになるごとにXを+32、Yを+48ずらしながら、立ち位置を変える。

このメソッドで設定された立ち位置は基準立ち位置になり、戦闘中この値は変更されることはない。
戦闘中、アクタースプライトが動く場合には、移動距離用の変数が変動し、この基準立ち位置と加算することで、現在立ち位置を表示している。
現在立ち位置の処理は`updatePosition()`を参照のこと。

# 呼出
このメソッドは`setBattler()`内で呼び出される。
アクタースプライトにセットされたバトラーデータ`battler`が更新された場合に、このメソッドを実行する。
```
Sprite_Actor.prototype.setBattler = function(battler) {
    Sprite_Battler.prototype.setBattler.call(this, battler);
    var changed = (battler !== this._actor);
    if (changed) {
        this._actor = battler;
        if (battler) {
            this.setActorHome(battler.index());
        }
        this.startEntryMotion();
        this._stateSprite.setup(battler);
    }
};
```

# コード
```
Sprite_Actor.prototype.setActorHome = function(index) {
    this.setHome(600 + index * 32, 280 + index * 48);
};
```