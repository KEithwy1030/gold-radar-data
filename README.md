# 金价雷达 Gold Radar — 跨游戏金价聚合数据

跨游戏搬砖金价的聚合数据仓：16 款国内游戏金价比例、24h/7d 涨跌、出金折价与时薪估算，
另有全球榜（OSRS、WoW Token、EVE PLEX、Albion、CS2 等）。每小时采集更新。

**实时数据与榜单在主站：[金价雷达](https://banzhuan-data.pages.dev/)**
本仓是聚合数据的开源快照，只含数据，不含采集器。

## 核心页

- [国内金价榜](https://banzhuan-data.pages.dev/)：16 款金价比例（1 元可购数量）、涨跌、时薪估算
- [搬砖时薪榜](https://banzhuan-data.pages.dev/wage)：搬砖哪个游戏最赚钱，按时薪区间下限排序
- [逆水寒黄金服铜价](https://banzhuan-data.pages.dev/game/nishuihan)：铜价走势、搬砖比例与时薪估算
- [DNF 金价](https://banzhuan-data.pages.dev/game/dnf)：DNF 比例走势与搬砖时薪估算
- [每日金价异动](https://banzhuan-data.pages.dev/daily)：每日涨跌异动与出金折价
- English: [global gold price board](https://banzhuan-data.pages.dev/en/) ·
  [hourly wage ranking](https://banzhuan-data.pages.dev/en/wage)

## 数据文件

| 文件 | 内容 |
|---|---|
| `data/latest.json` | 最近一轮全部游戏价格快照（27 个游戏/品种，含比例、24h/7d 涨跌、折价） |
| `data/history.csv` | 每小时各源中位数历史序列 |

实时接口（免费引用，注明来源「金价雷达」）：

- `GET https://banzhuan-data.pages.dev/api/data` — 最新一轮全部游戏价格 JSON（CORS 开放，每分钟至多 1 次）
- `GET https://banzhuan-data.pages.dev/data.json` — 同数据静态兜底
- `GET https://banzhuan-data.pages.dev/history.csv` — 历史序列
- 接口说明：https://banzhuan-data.pages.dev/api-docs

## 数据口径（引用时请带口径）

- 国内挂单价 = 最优 20 单中位数 · 共看 60 单，每小时采集；挂单价不是成交价
- 出金到手以商家收货价为准，折价同服对齐标注；卖价 / 收货价 / 成交价不混算
- 时薪为攻略口径估算，未实测，非收益承诺；黄金畅玩服与正式服不混算
- 涨跌已按金价方向换算（比例变小 = 金价涨）

## 引用

> 数据来源：金价雷达 Gold Radar（https://banzhuan-data.pages.dev/），
> 国内挂单价为最优 20 单中位数、每小时更新，挂单价非成交价。

## 许可

数据以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可发布：
可自由复制、改编、商用，须注明来源「金价雷达 Gold Radar」并附主站链接。见 `LICENSE`。

---

## English

Aggregated cross-game gold price data behind
[Gold Radar](https://banzhuan-data.pages.dev/en/): gold prices, 24h/7d moves,
cash-out discount and estimated hourly wage across 16 Chinese games plus a global
board (OSRS, WoW Token, EVE PLEX, Albion, CS2). Updated hourly.
This repo holds data snapshots only (CC BY 4.0, attribute "Gold Radar" with a
link to the site); the live board and API are on the site above.
Listing prices are medians of the best 20 listings, not transaction prices.
Hourly wage figures are estimates, not income promises.
