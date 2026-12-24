# 美股 Twitter 观点日报 · 2026-12-24

美东周四现金还没开。抓取结束时是美东周四清晨，周三现金已经收过。能分开引用的是：周三的几套开盘和收盘写法、周三 8:30 的 PCE、GDP、初请和耐用品、芯片出口法案仍未签字之后的几套反应、中美贸易休战延长六个月、原油的周三结算、霍尔木兹的几套船讯，以及周四提前收盘前的几套期货写法。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-24**。触发时刻约 10:00 UTC。时间线写到 **约 10:48 UTC（北京时间 18:48，美东周四 5:48）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-23 10:21 UTC** 接到这次结束。它覆盖美东周三盘前、周三现金交易、周三收盘、周三盘后，以及周四现金开盘以前。周四现金要到美东 9:30 才开，并且 13:00 提前收盘。不要把周四期货写成周四已经开盘，也不要把周三收盘写成周四的新收盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次可读。数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20` 作为补抓。必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始和结束都有词，见文末。
- First Squawk 第一次停在周三 19:47 UTC，原创 160 条是下限。补抓后读穿窗口，原创 **267** 条。路透第一次停在周三 13:00 UTC，原创 218 条是下限。补抓后读穿，原创 **255** 条。彭博商业 224 条、经济学人 82 条、《华尔街日报》40 条、金融时报 57 条、CNBC 50 条、零对冲 104 条、The Street 73 条、南华早报 57 条、FinancialJuice 54 条、LiveSquawk 44 条，都读穿窗口。DeItaone 窗口内 6 条，有 PCE 细项和贸易休战，没有指数收盘点位。德意志银行时间线仍是 500，0 不是确认沉默。Cathie Wood 窗口内可见 1 条，原创 0。高盛窗口内 1 条。美联储可见时间线最新帖早于窗口，窗口内 0。Nick Timiraos 这次有原创。沃伦·巴菲特的可见时间线最新帖仍在 2016 年。Michael Burry 本人这个窗口没有原创。hmeisler、JoeWeisenthal 的资料页重试后仍是 404。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和 12-23 相同。只有一处对调：Nouriel（750,212）到 CNBCnow（749,770）前面。截止仍是 Eric Balchunas（623,864）。Morning Brew（595,242）仍在其下。Barchart（590,717）仍在线外。线外 `@garyblack00`（589,123）仍在 `@opinion`（588,584）前面。First Squawk（585,420）仍在线外。Cboe（578,323）更低。排序不代表预测准确度。71 个前 100 账号在窗口内有原创。

## 周三已经收盘，周四期货有几套写法

上一份留下的周三期货继续分开。First Squawk 周三 09:03 UTC 是标普电子盘 +0.1%、纳斯达克 100 持平、道指期货 +0.2%。这些都不是周三开盘，也不在这个窗口里改写。

周三盘前按帖留下。线外 Gary Black 11:50 UTC：美国股指期货小幅上涨，标普 +0.2%，纳斯达克 100 +0.1%。10 年期停在 5.02%。布伦特下跌 3.5% 到 91 美元。比特币下跌 1.6% 到 4.73 万美元：[盘前](https://x.com/garyblack00/status/2135704713202970741)。彭博商业 13:03 UTC：美国股指期货在通胀数据前走高，标普合约在纽约时间早上 7:53 上涨 0.2%：[7:53 期货](https://x.com/business/status/2135722860454805844)。零对冲 13:16 UTC 的盘前名单写英伟达 +0.4%：[盘前名单](https://x.com/zerohedge/status/2135726137191854121)。+0.2% / +0.1%、7:53 的 +0.2%、英伟达 +0.4%，按帖留下。91 美元是盘前，不是结算。

周三开盘按帖留下。First Squawk 14:32 UTC：道指开盘后上涨 66.33 点，或 0.13%，报 49,847.56。标普下跌 9.26 点，或 0.13%，报 7,308.81。纳斯达克下跌 51.36 点，或 0.21%，报 24,694.62：[开盘](https://x.com/FirstSquawk/status/2135745315936592145)。14:49 UTC：纳斯达克 100 上涨 0.5%，到当日高点。标普上涨 0.4%：[盘中转涨](https://x.com/FirstSquawk/status/2135749568520487340)。15:23 UTC：标普吐回盘中涨幅：[吐回涨幅](https://x.com/FirstSquawk/status/2135758193783640272)。18:29 UTC：标普涨幅扩大到 0.5%：[涨幅 0.5%](https://x.com/FirstSquawk/status/2135805009275261353)。开盘点位、+0.5%、盘中转涨，按时间留下。不要用开盘点数去改上一份周二非官方收盘 7,316.52 / 24,752.10 / 49,775.30。

周三收盘按账号留下，都不是周四价格。First Squawk 21:06 UTC 写的是非官方收盘：道指上涨 307.67 点，或 0.62%，收在 50,088.90：[道指 50,088.90](https://x.com/FirstSquawk/status/2135844451818110990)。同一分钟：标普上涨 58.02 点，或 0.79%，收在 7,376.09：[标普 7,376.09](https://x.com/FirstSquawk/status/2135844475155222569)。同一分钟：纳斯达克综合指数上涨 275.95 点，或 1.12%，收在 25,021.93：[纳指 25,021.93](https://x.com/FirstSquawk/status/2135844495795290254)。Kobeissi 21:04 UTC：纳斯达克 100 上涨 1.1%，标普创 12 月 3 日以来最高收盘，人工智能股反弹。美国股票当天市值增加 7,000 亿美元：[最高收盘](https://x.com/KobeissiLetter/status/2135844027501056008)。路透 20:30 UTC 的标题是华尔街随英伟达上涨，但通胀数据让交易变得反复，帖面没有点位：[盘中反复](https://x.com/Reuters/status/2135835387775828198)。路透周四 01:15 UTC：美国主要指数收高，芯片股上涨、英伟达领先，最新通胀读数强化了美联储明年继续收紧的押注：[收高](https://x.com/Reuters/status/2135907057287221349)。First Squawk 周四 00:32 UTC 的亚洲前瞻写标普上涨 0.8%，纳斯达克 100 上涨 1.2%：[亚洲前瞻](https://x.com/FirstSquawk/status/2135896445417103677)。7,376.09、+0.79%、+0.8%、纳斯达克综指 +1.12%、纳斯达克 100 +1.1% 和 +1.2%，按帖留下。不要用这些百分比去改点位，也不要把纳斯达克综指和纳斯达克 100 收成同一个涨幅。

周四期货按时间留下，都不是现金开盘。CNBC 周三 23:21 UTC：股指期货走高，芯片股和贸易协议延长支撑年底反弹，帖面没有百分比：[期货走高](https://x.com/CNBC/status/2135878416893157612)。First Squawk 周四 09:02 UTC：美国股指期货小幅走高，标普 500 电子盘 +0.17%，纳斯达克 100 期货 +0.15%，道指期货 +0.26%：[09:02 期货](https://x.com/FirstSquawk/status/2136024728372711689)。《华尔街日报》市场账号 09:56 UTC：股指期货在中美延长贸易休战后小幅走高，帖面没有百分比：[休战后走高](https://x.com/WSJmarkets/status/2136038305523196376)。线外 RedDog 10:03 UTC：标普期货 +18。昨天的强度又多了一点上行。SPY 守住 724 美元并越过 733 美元。他写今天减仓并上移止损，上方下一个位置大约 740 美元：[期货 +18](https://x.com/RedDogT3/status/2136040173721075866)。“期货走高”、+0.17% / +0.15% / +0.26%、“小幅走高”、+18，按帖留下。09:02 的百分比不是开盘，也不是收盘。724 美元和 733 美元是 RedDog 写的 SPY 位置，不是周三指数收盘。

亚洲是另一组。First Squawk 周四 00:32 UTC 写亚洲股市准备上涨。02:32 UTC：日经早盘收在 60,517.11，上涨 0.5%：[日经早盘](https://x.com/FirstSquawk/status/2135926478231703680)。同一分钟：东证上涨 0.4%，到 3,915：[东证](https://x.com/FirstSquawk/status/2135926467662102916)。《华尔街日报》市场账号 01:01 UTC：日经上涨 1.1%，芯片相关股票领先：[日经 +1.1%](https://x.com/WSJmarkets/status/2135903679865634861)。01:51 UTC：亚洲股市上涨，押注特朗普会否决芯片出口法案：[否决预期](https://x.com/WSJmarkets/status/2135916135975395616)。+0.5% 和 +1.1% 按时间留下，不要收成一个日经涨幅。

## PCE 出来之后，看多和看空仍是几句并列

线外 RedDog 周三 13:36 UTC：全球市场涨跌不一，标普在确认上周双底。守住 7,277 可以增加信心，7,366 仍是关键阻力。他看这轮反弹能不能撑到年底：[7,277 和 7,366](https://x.com/RedDogT3/status/2135731150496686355)。19:29 UTC 的午盘：SPY 732.38 美元，区间 726.94 到 733.07 美元。QQQ 674.35 美元。SMH 446.12 美元。10 年期大约 5.02%，一月加息概率大约 85%。稀土涨得最多。图表上要先越过 733.50 美元，再看 741 美元：[午盘](https://x.com/RedDogT3/status/2135820013411926335)。7,277、7,366、732.38 美元、733.50 美元，按时间留下。周三非官方收盘 7,376.09 已经高于 7,366。

线外 SpotGamma 周三 13:10 UTC：Anthropic 昨天跌 7%，是纳入纳斯达克 100 之后连续第二天回撤：[昨天 -7%](https://x.com/spotgamma/status/2135724705453604914)。-7% 是周二，不要写成周三。15:27 UTC：标普过去 21 个交易日里有 10 天波动超过 1%。TRACE 上交易商净空 4.3 万张 7,250 看跌期权。这些期权衰减时，交易商买入会支撑标普。12 月 31 日到期后，这层支撑会减弱：[7,250](https://x.com/spotgamma/status/2135759313431888034)。23:50 UTC：VIX 收在 15.68，是 10 月 16 日以来最低。过去 36 年里有 25 年标普在圣诞前上涨，有 20 年在圣诞后下跌：[VIX 15.68](https://x.com/spotgamma/status/2135885902841040979)。7,250 是条件带，不是现价。15.68 是 SpotGamma 写的收盘，这个窗口没有找到 First Squawk 的 VIX 收盘帖。

线外 leadlagreport 13:33 UTC 把问题写成两句：粘性通胀让利率更高更久，或者通胀降温。帖面没有给出站队：[两套故事](https://x.com/leadlagreport/status/2135730410571108509)。Kobeissi 15:08 UTC：美国股指期货非交易商净多头升到创纪录的 3,710 亿美元：[净多头 3,710 亿](https://x.com/KobeissiLetter/status/2135754301100167416)。3,710 亿是仓位，不是指数点位。线外 Bespoke 21:06 UTC：标普日涨跌线连续六天高于 +100。上一次是 2025 年 1 月 13 日到 21 日：[六天 +100](https://x.com/bespokeinvest/status/2135844637982273999)。

线外 Keith McCullough 周三仍把半导体放在崩跌框架里。14:47 UTC：三倍半导体 SOXL 又跌 14%，崩跌扩大到 -87%：[SOXL -87%](https://x.com/KeithMcCullough/status/2135749248138506242)。线外 Hedgeye 19:05 UTC 转述 Keith：不要做多英伟达。英伟达风险区间是 111 美元到 141 美元。收盘要上 156 美元才转成看涨交易：[风险区间](https://x.com/Hedgeye/status/2135813943834882280)。111、141、156 是条件，不是现价。CNBC 19:03 UTC 的标题是标普和英伟达可能走向新低，帖面没有点位：[新低标题](https://x.com/CNBC/status/2135813643207893482)。The Street 转述 Osaic 的 Phil Blancato：标普 2027 年可以上涨 10% 到 15%：[2027 年 10% 到 15%](https://x.com/TheStreet/status/2135807303110508700)。10% 到 15% 是预期，不是已经发生的涨幅。

## 本周先看数据和假期，利率句子没有收成一条

日历按账号留下。StockMKTNewz 周三 14:20 UTC：周四 12 月 24 日股票 13:00 提前收盘，债券 14:00。周五 12 月 25 日圣诞休市。12 月 28 日到 30 日正常交易。12 月 31 日股票全天交易，债券 14:00 收盘。1 月 1 日休市：[假期日历](https://x.com/StockMKTNewz/status/2135742266417324312)。线外 Bespoke 22:30 UTC 也写周四 13:00 提前收盘：[提前收盘](https://x.com/bespokeinvest/status/2135865537527787964)。MarketWatch 21:55 UTC：圣诞前夕华尔街提前收工，帖面没有新的点位：[提前收工](https://x.com/MarketWatch/status/2135856785214869784)。Liz Ann Sonders 12:47 UTC：年底前基本离开 X，新年再回来：[年底离开](https://x.com/LizAnnSonders/status/2135718928462868966)。

已经公布的数据按帖留下。PCE 在周三 13:30 UTC 附近出来。LiveSquawk 13:32 UTC：核心 PCE 环比 0.2%，预期 0.2%，前值 0.3%。核心同比 3.4%，预期 3.3%，前值 3.3%。总体环比 0.1%，预期 0.0%，前值 0.3%。总体同比 3.8%，预期 3.7%，前值 3.8%：[LiveSquawk PCE](https://x.com/LiveSquawk/status/2135730265842409868)。FinancialJuice 13:34 UTC 的同比和环比相同，并写出消费支出环比 0.4%，预期 0.3%，前值 0.3%：[FinancialJuice PCE](https://x.com/financialjuice/status/2135730648035868901)。First Squawk 只写了环比：核心 0.2%，总体 0.1%，预期 0%：[First Squawk 环比](https://x.com/FirstSquawk/status/2135729936233349425)。零对冲 13:30 UTC 的写法与 LiveSquawk 相同：[零对冲 PCE](https://x.com/zerohedge/status/2135729765734584515)。DeItaone 13:54 UTC：总体环比 0.1%，预期 0.1%，前值 0.3%。总体同比 3.8%，前值 3.9%。核心同比 3.4%，前值 3.3%：[DeItaone PCE](https://x.com/DeItaone/status/2135735893574942752)。CNBC 15:27 UTC：总体 3.8%，道琼斯调查预期 3.7%：[CNBC 3.8%](https://x.com/CNBC/status/2135759097471344884)。预期 0.0% 和 0.1%、前值 3.8% 和 3.9%，按帖留下。

细项按帖留下。LiveSquawk 13:39 UTC：超级核心环比 0.362%，前值 0.270%。同比 3.845%，前值 3.638%：[超级核心](https://x.com/LiveSquawk/status/2135732148829389047)。13:41 UTC：总体未四舍五入环比 0.056%，同比 3.750%。核心未四舍五入环比 0.246%，同比 3.413%：[未四舍五入](https://x.com/LiveSquawk/status/2135732439561408653)。Nick Timiraos 13:39 UTC：核心环比 0.25%，折年率 3%，同比 3.4%，三年高点。核心商品 -0.03%。住房 +0.25%。核心服务除住房 +0.36%，同比 3.8%：[Nick 细项](https://x.com/NickTimiraos/status/2135732062552560042)。零对冲 13:41 UTC：核心同比 3.4%，未四舍五入 3.41%，预期 3.3%，2023 年 11 月以来最高，也是连续第四个月上升。10 月核心修正到 3.32%。超级核心同比 3.8%，2024 年 3 月以来最高。储蓄率从 4.3% 降到 4.2%：[零对冲细项](https://x.com/zerohedge/status/2135732618842845687)。Kobeissi 13:33 UTC：总体 3.8%，是 2023 年 4 月以来第二高。核心 3.4%，2023 年 10 月以来最高：[Kobeissi PCE](https://x.com/KobeissiLetter/status/2135730539675996460)。WOLF Financial 13:32 UTC 写成 2023 年以来最高：[WOLF 核心](https://x.com/WOLF_Financial/status/2135730360201679098)。Charlie Bilello 14:27 UTC：核心 3.4%，三年来最高，连续第 69 个月高于 2%。他认为一月很可能再加 25 个基点，利率到 4.25%–4.50%：[Charlie 加息](https://x.com/charliebilello/status/2135743998417379615)。“2023 年 10 月以来最高”“2023 年 11 月以来最高”“三年来最高”，按账号留下。

其他数据按帖留下。First Squawk 13:30 UTC：三季度 GDP 终值年化 4.3%，预期 4.3%：[GDP 4.3%](https://x.com/FirstSquawk/status/2135729840313753927)。同一分钟：截至 12 月 19 日当周初请 181,000，预期 188,000：[初请 188K](https://x.com/FirstSquawk/status/2135729858743570706)。FinancialJuice 13:38 UTC：初请 181k，预期 180k，前值 181k。续请 1.652M，预期 1.68M，前值 1.683M：[初请 180k](https://x.com/financialjuice/status/2135731656963080573)。零对冲 13:32 UTC：初请 181K，预期 188K。续请 1652K，预期 1680K：[续请 1680K](https://x.com/zerohedge/status/2135730144719610247)。180k 和 188K 不要收成一个预期。LiveSquawk 13:33 UTC：11 月耐用品初值环比 -1.6%，预期 -0.7%，前值 0.2%，修正 0.1%。除运输 -0.2%，预期 0.4%。核心资本品订单 -1.5%，预期 0.7%：[耐用品](https://x.com/LiveSquawk/status/2135730628318413194)。WOLF 15:25 UTC：11 月新屋销售年化 562,000，预期 650,000，2022 年 9 月以来最慢。同比 -26%，环比 -11%。中位价 411,800 美元：[新屋 562,000](https://x.com/WOLF_Financial/status/2135758585950830637)。LiveSquawk 18:37 UTC：亚特兰大联储 GDPNow 四季度 0.78%，前值 1.47%：[GDPNow](https://x.com/LiveSquawk/status/2135807143437799585)。El-Erian 13:43 UTC：核心 PCE 符合预期，总体略热。就业和消费仍稳。耐用品开始明显转弱。新屋销售降幅在加快：[El-Erian](https://x.com/elerianm/status/2135733117952438341)。席夫同日转述的核心 3.4% 帖，状态页作者是 Charlie Bilello，这里按 Charlie 引用。Hanke 15:25 UTC：总体 PCE 3.8%，接近美联储目标的两倍：[Hanke 3.8%](https://x.com/steve_hanke/status/2135758591126605890)。

利率句子继续并列。Gary 盘前写 10 年期 5.02%。零对冲 15:01 UTC：10 年期当日高点 5.03%：[5.03%](https://x.com/zerohedge/status/2135752651044520258)。RedDog 午盘写大约 5.02%。First Squawk 黄金帖写收益率接近 5%。CNBC 周四 08:43 UTC：国债收益率走低，帖面没有新的百分比：[收益率走低](https://x.com/CNBC/status/2136019821611364850)。FinancialJuice 18:06 UTC：5 年期 TIPS 拍卖最高收益率 2.712%，投标倍数 2.62，发行 240 亿美元：[TIPS 2.712%](https://x.com/financialjuice/status/2135799125354693068)。DeItaone 写数据公布前一月加息概率 82.7%，当前利率 4.00%–4.25%。Gary 写超过 80%。RedDog 写大约 85%。5.02%、5.03%、接近 5%、82.7%、超过 80%、大约 85%，按帖留下。2.712% 是 TIPS，不是 10 年期。

## 芯片法案仍未签字，英伟达和 Anthropic 周三反弹要按时间读

出口管制按时间留下。上一份写到法案仍未签字。这个窗口仍没有签字帖。DeItaone 周三 10:40 UTC：特朗普反对全面限制对华人工智能芯片出口，只应限制英伟达 Blackwell 和未来顶级芯片。法案仍在等他签字：[只限顶级芯片](https://x.com/DeItaone/status/2135686950996652134)。unusual_whales 16:01 UTC：特朗普凌晨两点后给《华尔街日报》发短信，说这项法案“很可能引发大规模贸易战，甚至更糟”：[贸易战短信](https://x.com/unusual_whales/status/2135767643928117523)。彭博商业 17:03 UTC：特朗普暗示倾向否决限制中国获取人工智能半导体和先进设备的法案：[倾向否决](https://x.com/business/status/2135783258407235668)。22:54 UTC：尽管国会可能推翻否决，特朗普仍在暗示会否决：[仍暗示否决](https://x.com/business/status/2135871588901826657)。First Squawk 15:54 UTC：Jeffries 敦促特朗普签署限制先进芯片出口的法案：[敦促签字](https://x.com/FirstSquawk/status/2135765981951918169)。21:50 UTC：特朗普说美国芯片出口会略低一些：[出口略低](https://x.com/FirstSquawk/status/2135855585258352817)。“只限顶级芯片”“倾向否决”“敦促签字”“出口略低”，按帖留下。Gary 盘前写特朗普必须在年底前决定是否否决，否则几乎肯定会被国会推翻。这是他的判断，不是已经发生的否决。

休战和稀土按帖留下。First Squawk 20:52 UTC：财长 Bessent 说美中同意把釜山协议延长六个月，到 2027 年 7 月 10 日：[休战到 7 月 10 日](https://x.com/FirstSquawk/status/2135841077693383021)。23:56 UTC：NBC 援引白宫官员，芯片出口法案不是这次休战延长的因素：[不是休战因素](https://x.com/FirstSquawk/status/2135887288223797653)。路透 15:35 UTC 的独家是中国在考虑更广的稀土出口限制：[稀土限制](https://x.com/Reuters/status/2135761110259105889)。DeItaone 10:42 UTC 写成可能包括全面禁令：[可能禁令](https://x.com/DeItaone/status/2135687521656877238)。路透周四 00:20 UTC：美国稀土矿商在这篇报道后上涨：[矿商上涨](https://x.com/Reuters/status/2135893278901912026)。彭博商业周四 03:24 UTC：休战延长后，稀土相关股票回落：[稀土回落](https://x.com/business/status/2135939537251524645)。First Squawk 09:09 UTC：盘前美国上市稀土矿商下跌：[盘前下跌](https://x.com/FirstSquawk/status/2136026361877995625)。“可能禁令”“更广的限制”、周三上涨、周四回落，按时间留下。

英伟达这个窗口没有单独的周三美元收盘价。零对冲盘前是 +0.4%。unusual_whales 18:56 UTC：英伟达当天上涨 3.0%，报 139.01 美元：[139.01 美元](https://x.com/unusual_whales/status/2135811896653578452)。线外 WOLF 周四 00:08 UTC：芯片反弹，英伟达 +4.4%，前一天跌 4.6%。AMD +2.5%，博通 +2.8%。戴尔 +3.5%，西部数据 +3.2%，希捷 +2.9%：[收盘地图](https://x.com/WOLF_Financial/status/2135890271779053571)。+0.4%、+3.0% 到 139.01 美元、+4.4%，按时间留下。+4.4% 是收盘地图，这个窗口没有找到英伟达的官方美元收盘价。139.01 美元是盘中，不是收盘。

其他被点名的名字按帖留下。Kobeissi 15:45 UTC：Anthropic 大涨将近 10%，SpaceX 上涨超过 6%：[将近 +10%](https://x.com/KobeissiLetter/status/2135763611784225106)。unusual_whales 19:21 UTC：Anthropic 当天上涨 10.2%，报 151.84 美元，开盘大约 139 美元：[151.84 美元](https://x.com/unusual_whales/status/2135818218199548392)。MarketWatch 21:03 UTC：Anthropic 大涨 10%，2 万亿美元市值重新回到视野：[回到 2 万亿视野](https://x.com/MarketWatch/status/2135843770369192108)。将近 +10%、+10.2% 到 151.84 美元、+10%，按帖留下。151.84 美元是盘中。上一份 FT 的 1.8 万亿这个窗口没有被改写成收盘市值。RedDog 午盘：CRML +32.2%，USAR +19.5% 到 +22.7%，MP +9% 以上。HUBG -17.7%，ASTS -5.2%。这些是午盘，不是收盘。TrendSpider 16:54 UTC：MP 五天上涨 35%：[MP 五天 +35%](https://x.com/TrendSpider/status/2135781173578379502)。Barchart 20:53 UTC：USA Rare Earth 董事长买入 280 万美元股票：[USAR 内部人买入](https://x.com/Barchart/status/2135841335060160856)。

观点按账号留下。克拉默 15:47 UTC：英伟达很少见，几乎人人都有税务亏损，公司没有谈业务，首席执行官也没有很好面对：[税务亏损](https://x.com/jimcramer/status/2135764295506071979)。19:54 UTC：他问英伟达上涨是因为总统和习近平在立法前达成交易，还是因为 Anthropic 走强后 OpenAI 更可能上市、从而偿还英伟达：[上涨原因](https://x.com/jimcramer/status/2135826316792643584)。WOLF 18:39 UTC 转述 Brad Gerstner：英伟达已经便宜到不能忽视，他也重新买入 CoreWeave：[便宜到不能忽视](https://x.com/WOLF_Financial/status/2135807506253271319)。El-Erian 18:30 UTC：标普下调英伟达评级，会削弱它继续充当“人工智能央行”的意愿和能力：[评级余波](https://x.com/elerianm/status/2135805370060677271)。StockMKTNewz 10:54 UTC：Dan Ives 把 SpaceX 目标价从 225 美元上调到 250 美元：[SpaceX 250 美元](https://x.com/StockMKTNewz/status/2135690427093364841)。11:26 UTC：Dan Ives 给 Anthropic 设立 200 美元牛市目标价：[Anthropic 200 美元](https://x.com/StockMKTNewz/status/2135698530517795150)。250 美元和 200 美元是目标价，不是现价。上一份 SpaceX 采购 2,500 亿美元芯片的报道，这个窗口被 DeItaone、StockMKTNewz 和 Investing.com 再次转发，仍不是已确认合同。

## 油价有周三结算，船讯没有收成一种状态

上一份的周二结算继续分开：WTI 84.34，布伦特 93.90。上一份周三布伦特 90.90 不是结算。

周三结算按帖留下。First Squawk 19:32 UTC：美国原油期货结算下跌 3.05 美元，或 3.62%，到 81.29 美元：[WTI 81.29](https://x.com/FirstSquawk/status/2135820847575372169)。FinancialJuice 19:36 UTC 的结算相同：[FinancialJuice WTI](https://x.com/financialjuice/status/2135821855433130103)。First Squawk 19:47 UTC：布伦特结算下跌 3.25 美元，或 3.46%，到 90.65 美元：[布伦特 90.65](https://x.com/FirstSquawk/status/2135824725700145370)。FinancialJuice 19:43 UTC 的结算相同：[FinancialJuice 布伦特](https://x.com/financialjuice/status/2135823514158690643)。Gary 盘前的 91 美元不是结算。Keith 10:29 UTC 写 WTI 被打出 -3.5%，并写成从 9 月高点崩跌 23%：[Keith 原油](https://x.com/KeithMcCullough/status/2135684137092534337)。-3.5% 是他当时的句子，不要改结算的 -3.62%。

库存按帖留下。First Squawk 15:30 UTC：美国原油库存增加 828,000 桶：[库存 +828,000](https://x.com/FirstSquawk/status/2135759921169981543)。LiveSquawk 15:30 UTC：原油 +828K，预期 -1.000M，前值 -2.074M。馏分油 +1.661M。库欣 +1.218M：[库存细项](https://x.com/LiveSquawk/status/2135760031219855416)。零对冲 15:36 UTC 的原油、馏分油和库欣数字相同，并写战略储备再减少 370 万桶，到 2.59 亿桶：[战略储备](https://x.com/zerohedge/status/2135761420914450849)。

周四油价标题按帖留下。路透 07:00 UTC：油价下跌，特朗普表示不会立即对伊朗采取行动，帖面没有价格：[油价下跌](https://x.com/Reuters/status/2135994001228488823)。《华尔街日报》市场账号 02:00 UTC：油价涨跌不一，美国表示不会立即对伊朗采取行动：[涨跌不一](https://x.com/WSJmarkets/status/2135918394054500536)。“下跌”和“涨跌不一”按账号留下。First Squawk 21:50 UTC 转述特朗普：经霍尔木兹出口的石油比战前更多：[出口更多](https://x.com/FirstSquawk/status/2135855691290321134)。这和船讯不是同一句。

船讯按地点留下。First Squawk 周三 11:16 UTC：伊朗军方称当天又有 3 艘油轮在霍尔木兹触雷，来源是 Fars：[又有 3 艘](https://x.com/FirstSquawk/status/2135696164184052146)。12:19 UTC：英国海上贸易行动办公室说，一艘液化天然气船据报被不明抛射物击中：[LNG 船](https://x.com/FirstSquawk/status/2135711890181693441)。13:25 UTC：伊拉克国家通讯社说巴士拉港外两艘油轮遇袭：[巴士拉两艘](https://x.com/FirstSquawk/status/2135728473788612692)。FinancialJuice 16:27 UTC：消息人士说伊拉克巴士拉港外第三艘油轮遇袭：[第三艘](https://x.com/financialjuice/status/2135774430051918328)。路透 20:00 UTC 的标题是巴士拉港外三艘油轮遇袭：[三艘](https://x.com/Reuters/status/2135827820546810169)。LiveSquawk 17:14 UTC：革命卫队称霍尔木兹附近四艘从事未经授权石油转运的油轮触雷起火：[四艘起火](https://x.com/LiveSquawk/status/2135786223809806810)。Hanke 16:06 UTC：当天 3 艘油轮在霍尔木兹触雷起火。过去 24 小时里，霍尔木兹东部和阿曼湾西部共有 6 艘触雷。就所有实际目的而言，海峡仍然危险，并且在功能上关闭：[功能上关闭](https://x.com/steve_hanke/status/2135768896535921112)。First Squawk 周四 06:30 UTC：革命卫队海军称在霍尔木兹摧毁一艘美国无人水面艇：[无人艇](https://x.com/FirstSquawk/status/2135986560818675811)。09:24 UTC：革命卫队称周四霍尔木兹附近三艘油轮触雷：[周四三艘](https://x.com/FirstSquawk/status/2136030227579150833)。08:22 UTC：英国海上贸易行动办公室说 12 月 24 日一艘油轮在锚地被抛射物击中：[锚地油轮](https://x.com/FirstSquawk/status/2136014669307662655)。10:09 UTC：该机构确认阿曼 Shinas 附近的油轮没有被击中：[油轮未被击中](https://x.com/FirstSquawk/status/2136041453864579581)。10:10 UTC：被击中的是拖船，不是油轮：[拖船](https://x.com/FirstSquawk/status/2136041841141375078)。3 艘、LNG 船、巴士拉两艘、第三艘、三艘、四艘、6 艘、周四三艘、油轮未被击中、拖船，按帖留下，不要加成一个艘数。First Squawk 18:21 UTC：伊拉克 11 月原油出口 380 万桶/日，副油长说港口油轮遇袭正在影响石油收入：[出口 380 万](https://x.com/FirstSquawk/status/2135802944746557746)。出口仍在进行，和功能上关闭按帖并列。

## 黄金、比特币、美元和已经公布的其他数字

黄金按帖留下。First Squawk 23:35 UTC：黄金上涨 0.7%，到 3,623.36 美元。帖面把消费走强和“核心通胀降温”写成互相冲突的信号，并写收益率接近 5%、市场预期进一步紧缩，继续压制黄金。黄金仍朝着 2013 年以来最差的年度表现前进：[3,623.36](https://x.com/FirstSquawk/status/2135882048271458601)。“核心通胀降温”是这张帖的写法，不要改其他账号的核心同比 3.4%。路透周四 08:00 UTC：美元涨势暂停，黄金小幅走高，帖面没有价格：[黄金小涨](https://x.com/Reuters/status/2136009077159285099)。《华尔街日报》市场账号 02:31 UTC：黄金下跌，高收益率可能继续压制价格：[黄金下跌](https://x.com/WSJmarkets/status/2135926335100837994)。3,623.36、小幅走高、黄金下跌，按时间留下。上一份的 3,599.51 不要被 3,623.36 改写。

比特币按帖留下。Gary 盘前是下跌 1.6% 到 4.73 万美元。Kobeissi 17:15 UTC：比特币四季度至今下跌 43%，有望成为 2022 年二季度以来最差的一个季度。三季度曾上涨 43%：[四季度 -43%](https://x.com/KobeissiLetter/status/2135786262237987205)。CNBC 20:37 UTC：比特币正走向有记录以来第一次连续年度下跌：[连续年度下跌](https://x.com/CNBC/status/2135837162629198008)。4.73 万美元是盘前。这个窗口没有找到比特币的周三美元收盘价。上一份的 47,580 不要被 4.73 万改写。

其他句子按帖留下。Kobeissi 18:15 UTC：七巨头 ETF MAGS 四季度跑输等权标普 RSP 9.5 个百分点：[MAGS -9.5](https://x.com/KobeissiLetter/status/2135801361346535581)。unusual_whales 14:17 UTC：美银调查里，59% 的基金经理预期加息在 2027 年一季度结束，85% 预期在 7 月前结束。做多美元是最拥挤的交易：[基金经理调查](https://x.com/unusual_whales/status/2135741465846530106)。14:37 UTC：高盛把 12 个月衰退概率从 15% 上调到 20%：[衰退 20%](https://x.com/unusual_whales/status/2135746499208176046)。彭博商业周四 04:54 UTC：新加坡检方起诉芯片走私案中的 Megaspeed：[Megaspeed](https://x.com/business/status/2135962186098856385)。StockMKTNewz 13:50 UTC：Carl Icahn 的财富从 260 亿美元降到 9.32 亿美元。IEP 今年下跌将近 69%，到 2.35 美元：[IEP 2.35 美元](https://x.com/StockMKTNewz/status/2135734675465257465)。

## 要盯住的五件事

1. **周四现金还没开，而且提前收盘。** 周三已经收盘。能引用的收盘是 First Squawk 的非官方 7,376.09 / 25,021.93 / 50,088.90，Kobeissi 的纳斯达克 100 +1.1%，以及 First Squawk 亚洲前瞻的 +0.8% / +1.2%。周四期货是 CNBC 的“期货走高”、First Squawk 09:02 的 +0.17% / +0.15% / +0.26%、WSJ 的“小幅走高”，以及 RedDog 的 +18。不要把 09:02 写成周四开盘。
2. **7,376.09 已经高于 7,366，7,250 仍是条件带。** RedDog 把 7,277 和 7,366 分开写，周四又写 SPY 越过 733 美元、上方大约 740 美元。SpotGamma 把 7,250 写成 12 月 31 日前的看跌支撑。Blancato 的 2027 年 +10% 到 15%、SpotGamma 的圣诞前后季节性，不要收成一个年底方向。
3. **芯片法案仍未签字，英伟达周三没有美元收盘价。** 特朗普被写成反对全面限制、倾向否决。Jeffries 敦促签字。中美休战延长到 2027 年 7 月 10 日。中国被写成考虑稀土限制。英伟达盘中有 139.01 美元和 +3.0%，收盘地图是 +4.4%。Anthropic 盘中有 151.84 美元和 +10.2%。
4. **油价和船讯没有收成一套。** 周三结算是 WTI 81.29、布伦特 90.65。Gary 盘前的 91 美元不是结算。周四只有“下跌”和“涨跌不一”，没有新结算。3 艘、巴士拉三艘、四艘起火、6 艘、周四三艘、油轮未被击中、拖船按帖留下。Hanke 写海峡功能上关闭。特朗普被写成霍尔木兹出口比战前更多。
5. **核心 PCE 的几套“最高”没有收成一句。** 总体同比 3.8%，核心同比 3.4%。Kobeissi 写 2023 年 10 月以来最高，零对冲写 2023 年 11 月以来最高。初请预期有 180k 和 188K。10 年期有 5.02%、5.03% 和接近 5%。周四提前收盘，周五休市。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周四现金未开。期货、盘前涨跌和盘中价格都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周三非官方收盘，线外 | 标普、纳指、道指 | 7,376.09（+0.79%），25,021.93（+1.12%），50,088.90（+0.62%） | [标普 7,376.09](https://x.com/FirstSquawk/status/2135844475155222569) |
| 收盘综述 | 标普、纳指 100 | 纳斯达克 100 +1.1%。标普为 12 月 3 日以来最高收盘。没有点位 | [最高收盘](https://x.com/KobeissiLetter/status/2135844027501056008) |
| 周三开盘，线外 | 标普、纳指、道指 | 7,308.81（-0.13%），24,694.62（-0.21%），49,847.56（+0.13%） | [开盘](https://x.com/FirstSquawk/status/2135745315936592145) |
| 09:02 期货，线外 | 标普、纳指、道指 | +0.17% / +0.15% / +0.26%。不是开盘 | [09:02 期货](https://x.com/FirstSquawk/status/2136024728372711689) |
| 期货点数，线外 | 标普、SPY | 期货 +18。SPY 守住 724 并越过 733。上方大约 740 | [期货 +18](https://x.com/RedDogT3/status/2136040173721075866) |
| 条件带，线外 | 标普 | 交易商净空 4.3 万张 7,250 看跌。支撑看到 12 月 31 日 | [7,250](https://x.com/spotgamma/status/2135759313431888034) |
| 阻力，线外 | 标普 | 守住 7,277。7,366 是阻力。收盘 7,376.09 已高于 7,366 | [7,277 和 7,366](https://x.com/RedDogT3/status/2135731150496686355) |
| 盘中，线外 | NVDA | 18:56 UTC +3.0% 到 139.01 美元。收盘地图 +4.4%。没有美元收盘价 | [139.01 美元](https://x.com/unusual_whales/status/2135811896653578452) |
| 收盘地图，线外 | NVDA、AMD、AVGO | +4.4% / +2.5% / +2.8%。前一天英伟达 -4.6% | [收盘地图](https://x.com/WOLF_Financial/status/2135890271779053571) |
| 盘中，线外 | ANT | +10.2% 到 151.84 美元。开盘大约 139 美元 | [151.84 美元](https://x.com/unusual_whales/status/2135818218199548392) |
| 市值说法 | ANT | 大涨 10%，2 万亿市值重新回到视野。不是收盘市值 | [回到 2 万亿视野](https://x.com/MarketWatch/status/2135843770369192108) |
| 午盘，线外 | CRML、USAR、MP | +32.2% / +19.5% 到 +22.7% / +9% 以上。不是收盘 | [午盘](https://x.com/RedDogT3/status/2135820013411926335) |
| 出口管制 | 芯片法案 | 倾向否决。仍未签字。Jeffries 敦促签字 | [倾向否决](https://x.com/business/status/2135783258407235668) |
| 休战 | 中美贸易 | 延长六个月，到 2027 年 7 月 10 日 | [休战到 7 月 10 日](https://x.com/FirstSquawk/status/2135841077693383021) |
| 报复选项 | 稀土 | 中国考虑更广的稀土出口限制，另有可能禁令的写法 | [稀土限制](https://x.com/Reuters/status/2135761110259105889) |
| 周三结算，线外 | 原油 | WTI 81.29（-3.62%）。布伦特 90.65（-3.46%） | [WTI 81.29](https://x.com/FirstSquawk/status/2135820847575372169) |
| 船讯分开 | 霍尔木兹、巴士拉、阿曼 | 3 艘、三艘、四艘、周四三艘、油轮未被击中、拖船。按帖留下 | [功能上关闭](https://x.com/steve_hanke/status/2135768896535921112) |
| 已公布数据 | PCE | 总体同比 3.8%。核心同比 3.4%。预期和前值按账号分开 | [LiveSquawk PCE](https://x.com/LiveSquawk/status/2135730265842409868) |
| 已公布数据 | GDP、初请、耐用品 | GDP 4.3%。初请 181,000。耐用品 -1.6% | [GDP 4.3%](https://x.com/FirstSquawk/status/2135729840313753927) |
| 已公布数据 | 新屋销售，线外 | 年化 562,000，预期 650,000 | [新屋 562,000](https://x.com/WOLF_Financial/status/2135758585950830637) |
| 收益率分开 | 10 年期、TIPS | 盘前 5.02%。当日高点 5.03%。TIPS 拍卖 2.712% | [5.03%](https://x.com/zerohedge/status/2135752651044520258) |
| 黄金 | 黄金，线外 | 上涨 0.7% 到 3,623.36 美元。周四另有小涨和下跌 | [3,623.36](https://x.com/FirstSquawk/status/2135882048271458601) |
| 比特币 | 比特币，线外 | 盘前 -1.6% 到 4.73 万美元。四季度至今 -43% | [四季度 -43%](https://x.com/KobeissiLetter/status/2135786262237987205) |
| 风险区间，线外 | NVDA | 111 到 141 美元。上 156 美元才转看涨交易 | [风险区间](https://x.com/Hedgeye/status/2135813943834882280) |

7,376.09 是周三非官方收盘。+0.17% 和 +18 是周四期货。139.01 美元和 +4.4% 是不同时点。151.84 美元是 Anthropic 盘中。81.29 和 90.65 是周三结算。250 美元、200 美元、156 美元和 740 美元是目标或条件，不是现价。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周四清晨。现金还没有交易。已经写下来的锚是：周三收盘有几套写法；周四期货有几套写法；7,250 仍是条件带；芯片法案仍未签字；英伟达和 Anthropic 的涨幅按时间分开；油价有结算；船讯没有收成一种状态。

**7,376.09 会不会被改成 +0.8%，09:02 的 +0.17% 会不会被写成开盘。** 触发器是 First Squawk 的点位和百分比、Kobeissi 的 +1.1%、First Squawk 的 +0.17% / +0.15% / +0.26%、RedDog 的 +18，仍然分开。它失败的条件，是有人把纳斯达克综指 +1.12% 写成纳斯达克 100 的收盘，用 +0.8% 倒推点位，或者把 09:02 的期货写成周四现金开盘。

**7,250 会不会被写成现价，7,366 会不会被写成还没越过。** 触发器是 SpotGamma 的 7,250、RedDog 的 7,277 和 7,366、周三收盘 7,376.09、周四 SPY 733 和 740，仍然并列。它失败的条件，是有人把 7,250 写成周四期货点位，把 7,366 写成收盘后仍未到达，或者把周二的 7,316.52 写成周三收盘。

**139.01 美元会不会盖掉 +4.4%，Anthropic 的 151.84 美元会不会写成收盘。** 触发器是盘前 +0.4%、盘中 139.01 美元和 +3.0%、收盘地图 +4.4%、Anthropic 的 151.84 美元和 +10.2%、MarketWatch 的 2 万亿视野，仍然按时间分开。它失败的条件，是有人把 139.01 美元写成周三收盘，把 +10.2% 写成收盘涨幅，或者把 2 万亿写成已经重新站上的收盘市值。

**81.29 会不会被 91 美元改写，几套船讯会不会收成一个艘数。** 触发器是 WTI 81.29、布伦特 90.65、盘前 91 美元、周四“下跌”和“涨跌不一”、3 艘、巴士拉三艘、四艘起火、6 艘、周四三艘、油轮未被击中、拖船、Hanke 的功能上关闭，仍然分开。它失败的条件，是有人把 91 美元写成结算，把 10:09 的“油轮未被击中”写成“被击中的不是油轮”，把拖船写成油轮，或者把 3 艘和 6 艘加成一个总数。

**5.02% 会不会被写成唯一的收益率，3.4% 会不会被写成核心已经降温。** 触发器是 5.02%、5.03%、接近 5%、核心 3.4%、Kobeissi 的 2023 年 10 月、零对冲的 2023 年 11 月、First Squawk 黄金帖里的“核心通胀降温”，仍然分开。它失败的条件，是有人把 2.712% 写成 10 年期，把 3.4% 写成低于预期，或者把 4.73 万美元写成周三收盘。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照周四现金开盘。它不决定仓位大小。这个窗口已经发生的是周三现金收盘、周三盘后和周四盘前。现金还没有交易。周四 13:00 提前收盘。

**开盘前只核对五样东西。** 指数是停在“周三收盘几套写法分开，周四期货几套写法分开”，还是有人把 +0.17% 写成开盘。位置是停在“7,376.09 是收盘，7,250 是条件，740 美元是 SPY 上方位置”，还是被收成一个方向。芯片是停在“139.01 美元、收盘地图 +4.4%、Anthropic 151.84 美元”，还是被写成新的收盘。原油是停在“81.29 和 90.65 是结算，船讯分开”，还是被收成海峡已经关闭或已经重开。利率是停在“5.02%、5.03%、接近 5%”，还是被收成一个收益率。五样里，芯片法案还没有签字帖。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周三非官方收盘 7,376.09 / 25,021.93 / 50,088.90。开盘 7,308.81 / 24,694.62 / 49,847.56。WTI 结算 81.29，布伦特结算 90.65。周四 09:02 期货 +0.17% / +0.15% / +0.26%。黄金 3,623.36。
- RedDog，线外：周三看 7,277 和 7,366。午盘 SPY 732.38。周四期货 +18。SPY 守住 724 并越过 733。今天减仓并上移止损，上方大约 740。
- SpotGamma，线外：7,250 看跌是 12 月 31 日前的支撑。VIX 收在 15.68。
- Gary Black，线外：周三盘前标普 +0.2%，10 年期 5.02%，布伦特 91 美元，比特币 4.73 万美元。
- Kobeissi：核心 PCE 3.4%。纳斯达克 100 收盘 +1.1%。Anthropic 盘中将近 +10%。比特币四季度 -43%。
- unusual_whales：英伟达盘中 139.01 美元。Anthropic 盘中 151.84 美元。
- WOLF Financial，线外：英伟达收盘地图 +4.4%。新屋销售 562,000。Gerstner 买回英伟达和 CoreWeave。
- 路透：周三收高。芯片法案仍待签字、否决或搁置。稀土矿商先涨。
- 彭博商业：特朗普倾向否决芯片法案。休战延长六个月。周四稀土股回落。
- CNBC：PCE 3.8%，高于预期。期货走高。另有标普和英伟达可能新低的标题。
- 彭博商业和《华尔街日报》：亚洲上涨，WSJ 写成押注否决芯片法案。
- 克拉默：英伟达税务亏损。他问上涨是交易还是 Anthropic。
- Keith McCullough 和 Hedgeye，线外：不要做多英伟达。风险区间 111 到 141 美元。SOXL 崩跌 -87%。
- Bespoke，线外：标普广度连续六天高于 +100。周四提前收盘。
- Nick Timiraos：核心环比 0.25%，同比 3.4%。
- El-Erian：核心符合预期，总体略热。耐用品转弱。新屋销售降幅加快。
- Charlie Bilello：一月很可能再加 25 个基点，到 4.25%–4.50%。
- Hanke：总体 PCE 3.8%。霍尔木兹功能上关闭。
- DeItaone：PCE 细项。特朗普只限顶级芯片。休战到 2027 年 7 月。
- LiveSquawk，线外：PCE、耐用品、库存、GDPNow。
- FinancialJuice：PCE、初请预期 180k、WTI 和布伦特结算、TIPS 2.712%。
- 零对冲：核心 2023 年 11 月以来最高。10 年期高点 5.03%。库存增加。
- Investing.com：PCE、GDP、初请的快讯与零对冲相同。
- MarketWatch：Anthropic 上涨 10%，2 万亿重新回到视野。
- Cathie Wood、美联储这个窗口没有原创。德意志银行时间线仍失败。Burry 本人没有发帖。Liz Ann 写明年底前基本离开。

**数据和交易日的顺序。** 周四现金开盘前，先看有没有人把 +0.17% 写成开盘，有没有人把 139.01 美元写成英伟达收盘，有没有人把 91 美元写成结算。开盘后才看芯片反弹有没有延续。周四 13:00 提前收盘。周五休市。特朗普是否签署或否决芯片法案，这个窗口还没有结果。FinancialJuice 16:01 UTC 写 12 月 28 日将发行 700 亿美元 5 年期国债：[5 年期拍卖](https://x.com/financialjuice/status/2135767702115418427)。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把 +0.17% 写成周四开盘。不把 +0.8% 改成 7,376.09。不把纳斯达克综指和纳斯达克 100 收成同一个涨幅。不把 7,250 写成现价。不把 7,366 写成还没越过。不把 139.01 美元写成周三收盘。不把 151.84 美元写成 Anthropic 收盘。不把 91 美元写成结算。不把几套船讯加成一个艘数。不把 10:09 的“油轮未被击中”写成“被击中的不是油轮”。不把拖船写成油轮。不把 3,623.36 改成上一份的 3,599.51。不把 4.73 万美元写成周三收盘。不把 2.712% 写成 10 年期。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是同一份：Clint Eastwood、rip legend、Ganondorf、`#virginiatwt`、The Outlaw Josey Wales、Opus 5.6。结束时两边都是 Clint Eastwood、`#virginiatwt`、Opus 5.6、Pale Rider、Happy Holidays、Red Cross。开始和结束的名单里都没有美股代码。Clint Eastwood 延续上一份的去世话题，不是一只股票。

## 帖文索引

收盘和期货：[标普 7,376.09](https://x.com/FirstSquawk/status/2135844475155222569)、[纳指 25,021.93](https://x.com/FirstSquawk/status/2135844495795290254)、[道指 50,088.90](https://x.com/FirstSquawk/status/2135844451818110990)、[开盘](https://x.com/FirstSquawk/status/2135745315936592145)、[09:02 期货](https://x.com/FirstSquawk/status/2136024728372711689)、[期货 +18](https://x.com/RedDogT3/status/2136040173721075866)。

位置和预期：[7,250](https://x.com/spotgamma/status/2135759313431888034)、[7,277 和 7,366](https://x.com/RedDogT3/status/2135731150496686355)、[VIX 15.68](https://x.com/spotgamma/status/2135885902841040979)、[午盘](https://x.com/RedDogT3/status/2135820013411926335)。

芯片和 Anthropic：[139.01 美元](https://x.com/unusual_whales/status/2135811896653578452)、[151.84 美元](https://x.com/unusual_whales/status/2135818218199548392)、[收盘地图](https://x.com/WOLF_Financial/status/2135890271779053571)、[倾向否决](https://x.com/business/status/2135783258407235668)、[休战到 7 月 10 日](https://x.com/FirstSquawk/status/2135841077693383021)。

原油和船讯：[WTI 81.29](https://x.com/FirstSquawk/status/2135820847575372169)、[布伦特 90.65](https://x.com/FirstSquawk/status/2135824725700145370)、[功能上关闭](https://x.com/steve_hanke/status/2135768896535921112)、[油轮未被击中](https://x.com/FirstSquawk/status/2136041453864579581)、[拖船](https://x.com/FirstSquawk/status/2136041841141375078)、[出口 380 万](https://x.com/FirstSquawk/status/2135802944746557746)。

数据和利率：[LiveSquawk PCE](https://x.com/LiveSquawk/status/2135730265842409868)、[GDP 4.3%](https://x.com/FirstSquawk/status/2135729840313753927)、[耐用品](https://x.com/LiveSquawk/status/2135730628318413194)、[5.03%](https://x.com/zerohedge/status/2135752651044520258)、[假期日历](https://x.com/StockMKTNewz/status/2135742266417324312)、[3,623.36](https://x.com/FirstSquawk/status/2135882048271458601)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-24 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 255 条、彭博商业 224 条、经济学人 82 条、零对冲 104 条、The Street 73 条，是读穿窗口后的计数。First Squawk 线外补抓后的原创是 267。德意志银行的 0 不是确认没发帖，时间线仍是 500。沃伦·巴菲特的 0 是可见时间线停在 2016 年。美联储的 0 是可见时间线早于窗口。Cathie Wood 的 0 是窗口内可见帖没有被算成原创。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Hedgeye、Keith McCullough 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,466,411 | 255 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,357,021 | 82 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,293,477 | 40 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,184 | 35 |
| 5 | [@business](https://x.com/business) | 10,517,406 | 224 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,616,060 | 2 |
| 7 | [@FT](https://x.com/FT) | 7,155,005 | 57 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,280,759 | 50 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,359,083 | 34 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,740,286 | 3 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,660,746 | 23 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,469,360 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,053 | 31 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,449,095 | 15 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,441,245 | 104 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,174,456 | 3 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,062,954 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,826,162 | 12 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,635,168 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,595,453 | 6 |
| 21 | [@chamath](https://x.com/chamath) | 2,548,036 | 3 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,452,252 | 5 |
| 23 | [@BW](https://x.com/BW) | 2,287,973 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,185 | 17 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,606 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,341 | 0 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,097,540 | 23 |
| 28 | [@markets](https://x.com/markets) | 2,042,724 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,997,043 | 6 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,815,280 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,812,185 | 4 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,635 | 17 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,732,450 | 3 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,704,910 | 11 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,461 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,658,358 | 22 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,622,351 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,556,773 | 16 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,527,350 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,483,225 | 12 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,395,967 | 3 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,393,024 | 5 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,383,449 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,294,137 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,242,409 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,682 | 73 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,203,208 | 3 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,200,830 | 3 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,030 | 5 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,180,932 | 32 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,171,936 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,171,784 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,166,634 | 19 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,434 | 1 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,457 | 0 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,125,362 | 5 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,458 | 25 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,650 | 4 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,408 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,073,332 | 0 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,272 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,040,263 | 57 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,022,332 | 2 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,003 | 54 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,085 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,081 | 13 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 923,375 | 1 |
| 68 | [@tradingview](https://x.com/tradingview) | 918,456 | 1 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,011 | 13 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 897,937 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 880,959 | 1 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,506 | 15 |
| 73 | [@axios](https://x.com/axios) | 871,276 | 11 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 866,847 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,371 | 37 |
| 76 | [@Citi](https://x.com/Citi) | 852,363 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,410 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,606 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 837,976 | 2 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,051 | 4 |
| 81 | [@bgurley](https://x.com/bgurley) | 817,552 | 0 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,482 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 807,840 | 1 |
| 84 | [@economics](https://x.com/economics) | 803,567 | 0 |
| 85 | [@biancoresearch](https://x.com/biancoresearch) | 790,877 | 2 |
| 86 | [@morganhousel](https://x.com/morganhousel) | 789,668 | 0 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,792 | 4 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,815 | 7 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,044 | 1 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 750,212 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,770 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,391 | 14 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,699 | 2 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,295 | 9 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,261 | 0 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 673,140 | 1 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 651,349 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,610 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,861 | 3 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,864 | 7 |
