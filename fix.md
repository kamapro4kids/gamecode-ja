# 右にブロックがあるときだけこわそう

### @explicitHints 1

### @activities true

### @hideDone true

## 右にブロックがあるときだけこわそう

### こわすかどうかを決めよう

今度は、右にブロックがあるときだけこわしたいね。

``||logic:もし||``は、ある約束に当てはまるときだけ、中の命令を動かすよ。この約束を **条件** というよ。

#### ~ tutorialhint

「右にブロックがある？」の答えは「はい」か「いいえ」だね。条件のブロックは両はしがとがっているよ。

### 条件をはめよう

``||logic:論理||``の``||logic:もし||``を、**fix** の``||loops:くりかえし||``の中に入れよう。

``||agent:エージェント||``から``||agent:ブロックがある||``を取り出し、``||logic:もし||``のとがったわくにはめよう。

#### ~ tutorialhint

```blocks
player.onChat("fix", function () {
    for (let index = 0; index < 12; index++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
        }
    }
})
```

### 調べる向きを変えよう

``||agent:ブロックがある||``の向きを **前** から **右** に変えよう。

自分から見た右かな？ エージェントが向いている方を前にして、右をたしかめよう。回数は **12** のままだよ。

#### ~ tutorialhint

```blocks
player.onChat("fix", function () {
    for (let index = 0; index < 12; index++) {
        if (agent.detect(AgentDetection.Block, RIGHT)) {
           
        }
        
    }
})
```

### 進む命令はどこかな？

``||logic:もし||``の中に``||agent:破壊させる||``を入れ、向きを **右** にしよう。

ブロックがなくても前に進むよ。``||logic:もし||``の外、``||loops:くりかえし||``の中に``||agent:移動させる||``をつなぎ、**前に1マス** 進ませよう。

#### ~ tutorialhint

```blocks
player.onChat("fix", function () {
    for (let index = 0; index < 12; index++) {
        if (agent.detect(AgentDetection.Block, RIGHT)) {
            agent.destroy(RIGHT)
        }
        agent.move(FORWARD, 1)
    }
})
```

### とびとびのブロックをこわそう

緑の **▶** を押して、チャットで **fix** と送ろう。

右にブロックがあるときだけこわして、何もないときも前に進めたかな？

#### ~ tutorialhint

```blocks
player.onChat("fix", function () {
    for (let index = 0; index < 12; index++) {
        if (agent.detect(AgentDetection.Block, RIGHT)) {
            agent.destroy(RIGHT)
        }
        agent.move(FORWARD, 1)
    }
})
```

```template
player.onChat("fix", function () {
    for (let index = 0; index < 12; index++) {
    }
})
```

```ghost
player.onChat("run", function () {
    for (let index = 0; index < 12; index++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
            agent.move(FORWARD, 1)
        }
    }
})
```
