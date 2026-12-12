# 目の前のブロックをこわそう

### @explicitHints 1

### @activities true

### @hideDone true

## 目の前のブロックをこわそう

### 道をあけよう

``||agent:エージェント||``から``||agent:破壊させる||``を取り出し、**destroy** のチャットコマンドの中にはめよう。向きは **前** だよ。

緑の **▶** を押して、チャットで **destroy** と送ろう。目の前のブロックは消えたかな？

#### ~ tutorialhint

```blocks
player.onChat("destroy", function () {
    agent.destroy(FORWARD)
})
```

```template
player.onChat("destroy", function () {
	
})
```
