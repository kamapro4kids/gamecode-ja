# 右のもようを左に写そう

### @explicitHints 1

### @activities true

### @hideDone true

## 右のもようを左に写そう

### いつまでくりかえす？

道の長さがわからなくても、足元が丸石の間だけ進むことはできるよ。

**copy** の中の``||loops:もし～ならくりかえし||``は、毎回、動く前に条件を調べるよ。

#### ~ tutorialhint

条件に合えば中の命令を動かし、もう一度条件を調べるよ。合わなくなったら、くりかえしはおしまい。

### 右にあるのは何ブロック？

``||agent:エージェントの右のブロック||``は、右にあるブロックの種類を教えてくれるよ。こうして受け取る情報を **値（あたい）** というよ。

丸いブロックが、持ち物を決める命令の中に入っているね。

#### ~ tutorialhint

右と同じ種類のブロックを1番のスロットに入れ、左に置き、前へ進むよ。今ある3つの命令はそのまま使おう。

### 足元と丸石をくらべよう

``||logic:論理||``の``||logic:0 ＝ 0||``を、くりかえしの **偽** のところにはめよう。

**左の0** に``||agent:エージェントの前のブロック||``を入れ、向きを **下** に変えよう。

**右の0** に``||blocks:ブロック||``から草ブロックの絵を入れ、▼ で **丸石** を選ぼう。

#### ~ tutorialhint

```blocks
player.onChat("copy", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) == COBBLESTONE) {
        agent.setItem(agent.inspect(AgentInspection.Block, RIGHT), 1, 1)
        agent.place(LEFT)
        agent.move(FORWARD, 1)
    }
})
```

### もようを見くらべよう

足元を調べる向きは **下** 。中の3つの命令は上から **右・左・前** だよ。

緑の **▶** を押し、チャットで **copy** と送ろう。

右と左のもようがそろったかな？ 足元が丸石でなくなったところで止まるか見てみよう。

#### ~ tutorialhint

```blocks
player.onChat("copy", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) == COBBLESTONE) {
        agent.setItem(agent.inspect(AgentInspection.Block, RIGHT), 1, 1)
        agent.place(LEFT)
        agent.move(FORWARD, 1)
    }
})
```

```template
player.onChat("copy", function () {
    while (false) {
        agent.setItem(agent.inspect(AgentInspection.Block, RIGHT), 1, 1)
        agent.place(LEFT)
        agent.move(FORWARD, 1)
    }
})
```

```ghost

player.onChat("copy", function () {
    while (agent.inspect(AgentInspection.Block, FORWARD) == COBBLESTONE) {
        agent.setItem(agent.inspect(AgentInspection.Block, FORWARD), 1, 1)
        agent.place(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```
