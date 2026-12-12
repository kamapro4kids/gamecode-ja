# エージェントを動かそう

### @explicitHints 1

### @activities true

### @hideDone true

## エージェントを動かそう

### チャットで合図を送ろう

``||player:チャットコマンドを入力した時||``の中の命令は、合言葉を送ると動くよ。

緑の **▶** を押そう。**T** キーかチャットのマークでチャットを開き、半角の小文字で **move** と送ろう。エージェントが前に1マス進めば成功！

#### ~ tutorialhint

```blocks
player.onChat("move", function () {
    agent.move(FORWARD, 1)
})
```

```template
player.onChat("move", function () {
    agent.move(FORWARD, 1)
})
```
