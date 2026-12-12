# レッドストーンブロックを置こう

### @explicitHints 1

### @activities true

### @hideDone true

## レッドストーンブロックを置こう

### 持ち物を用意しよう

ブロックを置くには、まずエージェントに持たせよう。**place** の中にある``||agent:スロットに設定させる||``を見てね。

今は、何をいくつ持つことになっているかな？

#### ~ tutorialhint

スロットは持ち物を入れる場所だよ。最初に使うのは **1番** 。個数は **1個** のままでいいよ。

### 名前でさがそう

草ブロックの絵の横にある ▼ を押そう。検索らんに **レッドストーン** と入れて、赤い立方体の **レッドストーンブロック** を選ぼう。

赤い粉とまちがえないようにね。

#### ~ tutorialhint

```blocks
player.onChat("place", function () {
    agent.setItem(REDSTONE_BLOCK, 1, 1)
})
```

### 持ってから置こう

``||agent:エージェント||``から``||agent:置かせる||``を取り出し、持ち物を決める命令の下につなごう。置く向きは **前** だよ。

緑の **▶** を押して、チャットで **place** と送ろう。

#### ~ tutorialhint

```blocks
player.onChat("place", function () {
    agent.setItem(REDSTONE_BLOCK, 1, 1)
    agent.place(FORWARD)
})
```

```template
player.onChat("place", function () {
    agent.setItem(GRASS, 1, 1)
})
```

```ghost
player.onChat("run", function () {
    agent.setItem(REDSTONE_BLOCK, 1, 1)
    agent.place(FORWARD)
})
```
