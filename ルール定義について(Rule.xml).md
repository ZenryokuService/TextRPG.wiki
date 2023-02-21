# Rule.xmについて

## ゲームのルール
| 項目名 | 意味 | 条件 | 条件式 | ID |
| ------ | --- | ---- | ----- | -- |
| ゲームオーバー | ゲームが終了 | プレーヤーのステータスが「DEAD END」になる | Player.status.isDead = true | GAME_OVER |
| DEAD END | プレーヤーのステータス状態 | プレーヤーのHPが０以下になる | Player.HP <= 0 | DEAD_END |

## XMLの書き方

```
<?xml version="1.0"?>

<rules>
  <rule>
    <id>GAME_OVER</id>
    <name>ゲームオーバー</name>
    <conditions>Player.status.isDead == true</conditions>
  </rule>
  <rule>
    <id>DEAD_END </id>
    <name>死んで終わり</name>
    <conditions>Player.HP <= 0</conditions>
  </rule>
</rules>
```