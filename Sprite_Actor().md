# 概要
アクター用のバトラースプライトクラス。

# 説明
`Sprite_Battler`クラスを親にもつアクター用のスプライトクラス。
戦闘開始時に`new Sprite_Actor()`を実行して生成され、主にサイドビュー戦闘のアクターの動きやアニメーション、ダメージポップアップの表示部分を制御する。

# 変数
## _actor
パーティーのゲームデータ`$gameParty.members()[n]`を参照している。
`setBattler()`にゲームデータを入力するまでは、参照できない。

## _homeX/_homeY
スプライトの基準立ち位置。

# 呼出
このクラスは`Spriteset_Battle`クラスの`createActors()`メソッド内で実行される。
```
Spriteset_Battle.prototype.createActors = function() {
    this._actorSprites = [];
    for (var i = 0; i < $gameParty.maxBattleMembers(); i++) {
        this._actorSprites[i] = new Sprite_Actor();
        this._battleField.addChild(this._actorSprites[i]);
    }
};
```

# 参照
ゲーム中にこのクラスオブジェクトを参照する場合には、戦闘シーンで以下のスプライトを実行する。
`n`はアクターのパーティー内での並び順(先頭が0)。
```
BattleManager._spriteset._actorSprites[n]
```
