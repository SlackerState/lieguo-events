# 《执印 · 列国》事件包

游戏里的随机事件都在 `events.json` 一个文件里。游戏每次打开时来看一眼，有更新的版本就换上，不用重装。

> 里面写着每件事的得失和后续，想自己玩出来的先别看。

## 换新的一包

1. 改 `events.json`，把最上面的 `version` 加一。游戏只换比手上更新的。
2. 直接在这个网页上改、提交就行。几分钟后生效；服务器每六个钟头看一回。

写坏了不要紧：坏一件只丢一件，整个文件坏了就接着用手上那份。数目写过头会被削到上限。

## 小事 `events`

```json
"salt": {"post": "fin", "about": "", "title": "盐商想包税", "why": "他先交一笔现钱，往后盐价由他定。",
  "need": ["peace"], "more": ["poor"],
  "ways": [
    {"do": "包给他", "gain": {"silver": 14, "all": -4}, "then": [{"event": "saltprice", "after": 3, "chance": 0.8}]},
    {"do": "自己收", "gain": {"silver": 7}}]}
```

- 名字（`salt`）只用小写字母、数字、下划线，不重样。
- `post` 归谁管：`head` 元首、`fin` 财政、`work` 建设、`war` 军事、`learn` 学政、`watch` 监察。
- `about` 牵涉什么：`town` 一座镇，字里用 `{镇}`；`nation` 一个国，用 `{国}`；没有就空着。
- `title` 十四个字以内，`why` 四十字上下。每件二到四种批法，`do` 十来个字。
- `then` 后续：几季以后（`after`）、有几成会来（`chance`）、接哪一件（`event`）。加 `"to": "near"` 就推给一个邻国。
- `"follow": true` 只当后续，自己不会冒出来。
- `need` 不满足就不来，`more` 满足了更容易来：`army` 有兵、`war` 在打仗、`peace` 没打仗、`poor` 国库空、`rich` 国库满、`hungry` 缺粮、`plenty` 粮多、`dear` 物价贵、`low` 民心低、`high` 民心高、`big` 三座镇以上、`tired` 兵累、`spring` `summer` `autumn` `winter`、`jobs` 有工程、`unknown` 还有没探明的地、`late` 不是头一个时代、`debt` 欠着债、`fading` 国势在衰。
- `with` 挑哪种国家：`peace` `war` `near` 挨着、`trade` 通商、`ahead` 有我们不会的科技、`cold` 交情差、`friend` 交情好。
- `at` 挑哪种镇：`coast` 海边、`hill` 山地、`valley` 河谷。

## 得失 `gain`

| 写法 | 意思 | 最多 |
|---|---|---|
| `purse` | 这位官自己账上的银（财政、监察没有，用 `silver`） | 16 |
| `silver` `grain` `iron` | 国库的银、粮、铁 | 40、30、24 |
| `lore` `fame` `all` | 学问、名声、全国民心 | 16、10、5 |
| `town` `mayor` `folk` `ruin` | 那座镇的民心、镇长的忠心、户数、毁一处工程 | 16、20、20、1 |
| `rel` `cause` | 和那国的交情、几季里对它占着理 | 20、8 |
| `men` `drill` `tired` | 兵、操练、兵累不累 | 20、1、10 |
| `court` `shake` `price` | 各官的忠心、朝局几季不稳、物价涨几成分 | 12、4、8 |
| `job` `map` `hint` `hire` | 工程慢几季、探明几处、一份图纸、添一位多大本事的人 | 2、8、1、95 |
| `luck` | 说不准：`[0.6, {成了}, {没成}]` | |
| `last` | 往后几季每季都有：`{"for": 3, "name": "盐路", "gain": {"silver": 4}}` | 8 季，每季银粮 8、民心 2 |

## 连环大事 `sagas`

从 `a` 页写起，最多走三章。批法里的 `go` 写下一页，不写就到此为止。其余和小事一样。

## 天下大事 `waves`

同时摆到各国案上，过季一起揭开。`side`：1 出力，0 只顾自己，-1 趁机捞好处。出力的国家减去半数捞好处的，够一半就算过去。`gain` 当场付，`good` `bad` 是过得去、过不去时这种选法另得的；最外面的 `good` `bad` 是各国都有的结局。
