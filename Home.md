# Welcome to the TextRPG wiki(仕様書として使用)!
### index
1. [Design(設計)](https://github.com/ZenryokuService/TextRPG/wiki/Home/_edit#design%E8%A8%AD%E8%A8%88)
2. [Specification(仕様)](https://github.com/ZenryokuService/TextRPG/wiki/Home/_edit#specification%E4%BB%95%E6%A7%98)

## Design(設計)
* [Main flow chart(テキストRPGのメイン処理フロー)](https://zenryokuservice.github.io/TextRPG/contents/b94dd1ecb320dbbb6eacb36f0e181409.html)
* [Class diagram(クラス図)](https://zenryokuservice.github.io/TextRPG/contents/a74bf0e3699da3f8e58beeb19b53e20a.html)
* [Load setting flow(設定ファイル読み込み)]()

## Specification(仕様)
### 1.Story_XXX.xmlでストーリーを定義する。
「XXX」にはシーン番号が入る。

### 2.World.xmlには、世界観の定義を記述する。世界観の定義レベルは以下の通り
それぞれ、名前、ID、説明は共通して持っている

#### 国(これを基本単位にする)(Countryクラス))
* 属する文明圏
* 文化
* 自然
* 国家(国家の名前がないときは国家なし)
* 国家制度(封建・民主主義・社会主義・その他)

#### 自然(Nature(クラス)) ※Masterデータ
モンスターを含む動植物には食物連鎖
生息地、生物分布
地形、天候、四季(雨季と乾季など)
魔法(の類)の発動ロジック、効果、特性

#### 文明(Civilzation(クラス)) ※Masterデータ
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

#### [文化](https://ja.wikipedia.org/wiki/%E6%96%87%E5%8C%96)(Culture(クラス)) ※Masterデータ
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

#### 国
* 地域
* 文明
* 文化
※IDでリンクさせる

