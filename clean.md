# くりかえして道をそうじしよう

### @explicitHints 1

### @activities true

### @hideDone true

## くりかえして道をそうじしよう

### くりかえす動きを見つけよう

**clean** の中には「前をこわす」「前に1マス進む」の2つの命令があるね。

この2つを何度も動かすには、まとめて``||loops:くりかえし||``の中に入れるといいよ。

#### ~ tutorialhint

同じ命令を何度も書かずにすむよ。下の見本で、2つの命令を入れる場所を見つけよう。

```blocks
player.onChat("clean", function () {
    for (let index = 0; index < 4; index++) {
    	
    }
})
```

### 2つの命令をまとめよう

``||loops:ループ||``から``||loops:くりかえし||``を取り出して、**clean** の中にはめよう。

その内側に、``||agent:破壊させる||``、``||agent:移動させる||``の順に入れよう。

#### ~ tutorialhint

```blocks
player.onChat("clean", function () {
    for (let index = 0; index < 4; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```

### 何回くりかえすかな？

1回で1マス分をそうじできるね。道は全部で **12マス** あるよ。

``||loops:くりかえし||``の数字を **4** から **12** に変えよう。

#### ~ tutorialhint

```blocks
player.onChat("clean", function () {
    for (let index = 0; index < 12; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```

### 道の先まで進もう

緑の **▶** を押して、チャットで **clean** と送ろう。

「こわす」「進む」がセットで12回動いたかな？ 途中で止まったら、2つともくりかえしの中にあるか見てみよう。

#### ~ tutorialhint

```blocks
player.onChat("clean", function () {
    for (let index = 0; index < 12; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```

```template
player.onChat("clean", function () {
    agent.destroy(FORWARD)
    agent.move(FORWARD, 1)
})
```

```ghost
player.onChat("run", function () {
    for (let index = 0; index < 4; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```
