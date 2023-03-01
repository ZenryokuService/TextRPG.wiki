# プレーヤーの使用する値を動的にする
生命力(HP)などの値をConfig.xmlで定義。ユーザーがプレーヤーを作成する手順を仕組みとして定義できるようにする。
[プレーヤーの定義](https://github.com/ZenryokuService/TextRPG/blob/master/config/Player.xml)は別個行う。

## プレーヤーステータスを動的に生成する
1. Config.xmlを読み込む
2. Playerクラスをインスタンス化しConfig.xml定義をセット
3. テキストRPGのゲームが開始される

## 標準的なプロパティに関して
※[ステータスの参考サイト](https://tvgame.fun/dragon-quest3/status.html)
* HP(生命力・体力)を示す
* MP(魔法・技など特技を使うときに使用)
* 前提として記号・名前・数値を持つことになる
  HP(生命力): 10, FRC: 

| パラメータ名 | 意味 | 記号 |
| ----------- | ---- | --- |
| ちから | 攻撃力に使用 | POW |
| すばやさ | 行動順序と防御力 | AGI |
| きようさ | 何かしらの確率が上がる | DEX |
| かしこさ | MP(マジックポイント) | INT |
| うんのよさ | 敵からの状態異常にかかりにくくなる | LUK |
| 攻撃力 | 力+武器+装飾品の合計値 | ATK |
| 守備力 | 素早さ1/2+防具+装飾品の合計値 | DEF |
| アイテム所持限度 | 所持することができるアイテムの数 | BPK |
| 武器 | 武器を示す | WEP |
| 防具 | 防具を示す | AMR |
| 魔法 | 魔法を示す | MAG |
| アイテム | アイテムを示す | ITM |
| 理力 | フォース、仙人が使う不思議な力 | FRC |
| 武器攻撃力 | 武器の攻撃力 | WEV |
| 防具防御力 | 防具の防御力 | DEV |
| 熟練度 | 武器の熟練度 | JLV |
| 武器の種類(剣) | 剣・刀・短剣など | SWD |
| 武器の種類(斧) | 斧の類 | AXE |
| 武器の種類(槍) | 槍の類 | SPR |
| 武器の種類(杖) | 杖の類 | CNE |
| 武器の種類(素手) | 素手 | BAR |
| 魔法属性(火) | 火属性 | FIR |
| 魔法属性(水) | 水属性 | WAT |
| 魔法属性(風) | 風属性 | WIN |
| 魔法属性(土) | 土属性 | ETH |
| 魔法属性(回復) | 回復系の魔法を示す | MHE |
| 回復アイテム | 回復系のアイテムを示す | IHE |
| 状態異常(どく) | どくを受けた状態を示す | POI |
| 状態異常(まひ) | 麻痺を受けた状態を示す | MHI |
| 状態異常(せきか) | 石化を受けた状態を示す | MHI |
| 状態異常(ねむり) | ねむりを受けた状態を示す | SLP |
| 種族 | プレーヤーを含む生物の種族 | SPS |
| 人間族 | 生物の種族 | HMN |
| 魔族 | 生物の種族 | DHN |
| 神族 | 生物の種族 | GDS |
| 竜人族 | 生物の種族 | DHN |
| 獣人族 | 生物の種族 | BHN |

## サンプル
あくまでも、項目をセットする。
```
<?xml version="1.0"?>
<!--
 statusタグ：プレーヤーのステータスに使う項目
 anomalyタグ：状態異常を示すのに使う項目
 -->
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<player>
    <name>ゆうしゃ</name>
    <sex>MAN</sex>
    <status>
        <key>HP</key>
        <name>ヒットポイント</name>
        <value>12</value>
    </status>
    <status>
        <key>MP</key>
        <name>マジックトポイント</name>
        <value>12</value>
    </status>
    <status>
        <key>POW</key>
        <name>ちから</name>
        <value>6</value>
    </status>
    <status>
        <key>AGI</key>
        <name>すばやさ</name>
        <value>4</value>
    </status>
    <status>
        <key>INT</key>
        <name>かしこさ</name>
        <value>1</value>
    </status>
    <status>
        <key>LUK</key>
        <name>うんのよさ</name>
        <value>10</value>
    </status>
    <items>
        <formula/>
        <name>やくそう</name>
    </items>
    <items>
        <formula/>
        <name>どくそう</name>
    </items>
    <items>
        <formula/>
        <name>プロテイン</name>
    </items>
    <state>
        <key>Normal</key>
    </state>
    <wepon>
        <formula/>
        <name>どうのつるぎ</name>
        <value>12</value>
    </wepon>
    <armor>
        <formula/>
        <name>どうのよろい</name>
        <value>7</value>
    </armor>
</player>

```

※[ステータス異常の参考サイト](https://cour89.com/dq3/tips/anomaly.php)
| ステータス異常 | 意味 | 記号 |
| ----------- | ---- | --- |
| どく | 毎ターン１ダメージを受ける | POI |
| ねる | 行動できない | SLP |
| まひ | 行動できない | PRA |
| しに | ゲームオーバー | - |

