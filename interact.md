# レバーを動かそう

### @explicitHints 1

### @activities true

### @hideDone true

## レバーを動かそう

### 順番を考えよう

**interact** の中には``||agent:移動させる||``があるね。まず1マス進んで、それからレバーを動かしたい。どこに命令を足せばいいかな？

#### ~ tutorialhint

命令は上から順番に動くよ。次の手順で、レバーを動かす命令をさがそう。

### レバーにさわろう

``||agent:エージェント||``から``||agent:インタラクトさせる||``を取り出そう。**interact** の中で、``||agent:移動させる||``のすぐ下につなごう。

向きはどちらも **前** だよ。インタラクトは、レバーやボタンを使う動きだよ。

#### ~ tutorialhint

```blocks
player.onChat("interact", function () {
    agent.move(FORWARD, 1)
    agent.interact(FORWARD)
})
```

### 順番に動かそう

緑の **▶** を押して、チャットで **interact** と送ろう。エージェントが1マス進んでから、レバーを動かせたかな？

#### ~ tutorialhint

```blocks
player.onChat("interact", function () {
    agent.move(FORWARD, 1)
    agent.interact(FORWARD)
})
```

```template
player.onChat("interact", function () {
    agent.move(FORWARD, 1)
})
```
