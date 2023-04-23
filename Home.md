# Welcome to the TextRPG wiki(仕様書として使用)!
プログラミングJava言語のみを使用して、テキストRPGを作成します。
現状は、仕様作成を行っています。前回作成したものをリメイクする形ですが、ノンプログラマーのゲームブック作成者がテキストRPGを作成できるようなものにしたいと思っています。

前回作成したコマンドプロンプト上の実行

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/fhvPlw1Jxzk/0.jpg)](https://www.youtube.com/watch?v=fhvPlw1Jxzk)

### index
1. Design(設計)
2. Specification(仕様)

## Design(設計)
* [Main flow chart(テキストRPGのメイン処理フロー)](https://zenryokuservice.github.io/TextRPG/contents/b94dd1ecb320dbbb6eacb36f0e181409.html)
* [Class diagram(クラス図)](https://zenryokuservice.github.io/TextRPG/contents/a74bf0e3699da3f8e58beeb19b53e20a.html)
* Load setting flow(設定ファイル読み込み)
  - 世界観の設定読込([Worlds.xml](https://github.com/ZenryokuService/TextRPG/wiki/%E4%B8%96%E7%95%8C%E8%A6%B3%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E5%87%A6%E7%90%86%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6))  
  - ゲーム周り([Config.xml](https://github.com/ZenryokuService/TextRPG/wiki/%E3%83%97%E3%83%AC%E3%83%BC%E3%83%A4%E3%83%BC%E5%AE%9A%E7%BE%A9%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6)):  HPなどの項目名の定義
  - 計算式([Formulas.xml](https://github.com/ZenryokuService/TextRPG/wiki/%E8%A8%88%E7%AE%97%E5%BC%8F%E3%81%AE%E5%AE%9A%E7%BE%A9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)): 攻撃力＝(力 * (1.2 * 熟練度)) ＋武器攻撃力などを定義
  - ルール([Rules.xml](https://github.com/ZenryokuService/TextRPG/wiki/%E3%83%AB%E3%83%BC%E3%83%AB%E5%AE%9A%E7%BE%A9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6(Rule.xml))): 「HP０になったら死亡とする」などの定義
* load story file([ストーリー(シーン定義)ファイル(Story_XXX.xml)](https://github.com/ZenryokuService/TextRPG/wiki/%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AA%E3%83%BC%E5%AE%9A%E7%BE%A9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の読み込み)
* load items(contains wepons, armors)(アイテム(武器・防具)定義ファイル([Items.xml](https://github.com/ZenryokuService/TextRPG/blob/main/config/Items.xml))

## Specification(仕様)
各設定ファイル(XML)を読み込み、設定クラスを生成する。
設定ファイルは、基本的にID, 名前, 説明を要素として持っている。
そして、説明など内容が多くなる場合は、別途パスを指定することで別ファイルに定義することができる。
※パスは相対パスを使用し「./で開始する」
```
<discription>./details/XXX.txt</discription>
```
また、**「プレーヤーを選択する」「プレーヤーを生成する」どちらも実行することができる**ようにする。

### 設定ファイル読み込み
設定ファイルを読み込み、設定クラスを生成する。
設定クラスは、以下の４つをメインとする。以下「**※外部ファイル可能**」とあるものにはパスを指定することができる。

### 1.Story_XXX.xmlでストーリーを定義する。
「XXX」にはシーン番号が入る。

### 2.World.xmlには、世界観の定義を記述する。世界観の定義レベルは以下の通り
それぞれ、名前、ID、説明は共通して持っている

#### 国(これを基本単位にする)(Countryクラス))**※外部ファイル可能**
* 属する文明圏
* 文化
* 自然
* 国家(国家の名前がないときは国家なし)
* 国家制度(封建・民主主義・社会主義・その他)

#### 自然(Nature(クラス)) ※Masterデータ **※外部ファイル可能**
モンスターを含む動植物には食物連鎖
生息地、生物分布
地形、天候、四季(雨季と乾季など)
魔法(の類)の発動ロジック、効果、特性

#### 文明(Civilzation(クラス)) ※Masterデータ **※外部ファイル可能**
※リンク先はWikipedia

* 効果的な食料生産
* [人口](https://ja.wikipedia.org/wiki/%E4%BA%BA%E5%8F%A3)
* [職業](https://ja.wikipedia.org/wiki/%E8%81%B7%E6%A5%AD)と[階級](https://ja.wikipedia.org/wiki/%E7%A4%BE%E4%BC%9A%E9%9A%8E%E7%B4%9A)の分化
* [都市](https://ja.wikipedia.org/wiki/%E9%83%BD%E5%B8%82)
* [冶金](https://ja.wikipedia.org/wiki/%E5%86%B6%E9%87%91)術(技術・学術のこと)
* [文字](https://ja.wikipedia.org/wiki/%E6%96%87%E5%AD%97)
* 記念碑的公共建造物（[ピラミッド](https://ja.wikipedia.org/wiki/%E3%83%94%E3%83%A9%E3%83%9F%E3%83%83%E3%83%89)など）
* 合理科学の発達
* 支配的な芸術様式

#### [文化](https://ja.wikipedia.org/wiki/%E6%96%87%E5%8C%96)(Culture(クラス)) ※Masterデータ **※外部ファイル可能**
※リンク先はWikipedia

* 思考
* 感情
* 衣
* 食
* 住
* 機械(道具)
* 制度
* 言語
* 社会体制

#### 国 **※外部ファイル可能**
* 地域
* 文明
* 文化
※IDでリンクさせる

### 2. [ゲーム周り(Config.xml)](https://github.com/ZenryokuService/TextRPG/blob/main/config/Config.xml)
ゲームで使用する項目名、記号の定義

※一部抜粋
| 項目名 | 意味 | 説明 | 記号 |
| ------ | --- | ---- | ---- |
| HP | 生命力・体力 | これが０になるとゲームオーバー | HP |
| MP | マジックポイント | これを使用して技・魔法などを発動 | MP |
| その他 | 別途定義 | Config.xml参照 | - |

通貨に関しては、デフォルトの通貨はvalue=0とする
```
    <!-- 通貨単位「ニギ」がデフォルトで使用される -->
    <money>
        <key>NIG</key>
        <name>ニギ</name>
        <value>0</value>
    </money>
    <money>
        <key>GLD</key>
        <name>ゴールド</name>
        <value>1</value>
    </money>
```

### 3. [計算式(Formulas.xml)](https://github.com/ZenryokuService/TextRPG/wiki/%E8%A8%88%E7%AE%97%E5%BC%8F%E3%81%AE%E5%AE%9A%E7%BE%A9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

| 項目名 | 意味 | 説明 | 記号 |
| ------ | --- | ---- | ---- |
| ATK | 攻撃力 | 攻撃力＝(力＋(1.2 * 熟練度)) + 武器攻撃力 + 装飾品効果 | ATK = (POW + (1.2 * JLV)) + WEV + ORV |
| DEF | 防御力 | 防御力＝ゲームブック作成者が決める | ゲームブック作成者が決める |
| その他 | 別途定義 | 計算式定義参照 | - |

### 4. イベントフラグ
イベントフラグの考え方
特定のシーンに移動したときに設定したイベントフラグをTRUEに変更する。

* デフォルトでは、A～Zまでのイベントフラグが設定されている。
* シーン定義ファイルには、以下のように定義する
<eventFlg>A</eventFlg>