# 美股 Twitter 观点日报 · 2026-12-26

美东周六现金不开。抓取结束时是美东周六清晨，周五圣诞也已经休市。能分开引用的是：对周四收盘之后的周末复述、圣诞老人行情的几套句子、芯片出口法案仍被写成将签署、中国商务部的反制警告、Anthropic 回到 2 万亿美元的几套写法、英伟达丑闻之后的几套标题、霍尔木兹周六的船讯，以及黄金、比特币和利率的几套周末句子。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-26**。触发时刻约 10:05 UTC。时间线写到 **约 10:40 UTC（北京时间 18:40，美东周六 5:40）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-25 10:45 UTC** 接到这次结束。它覆盖美东周五圣诞休市后半段、周五亚洲已经收过之后的周末帖，以及周六清晨。周五和周六现金都不开。下一个现金交易日是 12 月 28 日。不要把周末复述写成新的美股收盘，也不要把周五亚洲标题写成美股已经开盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 开始后多次 500。时间线改走数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20`。必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始和结束都有词，见文末。
- 路透 133 条、经济学人 97 条、彭博商业 59 条、零对冲 39 条、The Street 60 条、南华早报 37 条、《华尔街日报》29 条、金融时报 24 条、MarketWatch 23 条、CNBC 7 条、FinancialJuice 3 条，都读穿窗口。First Squawk 线外补抓后读穿，原创 **63** 条。DeItaone 窗口内 1 条，没有指数点位。德意志银行时间线仍是 500，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。沃伦·巴菲特这次时间线返回空结果，0 不是确认沉默。Cathie Wood、高盛、美联储、Liz Ann Sonders、Nick Timiraos 的可见时间线最新帖都早于窗口，窗口内 0。Michael Burry 本人这个窗口有 1 条原创，正文是一篇 Substack 链接。Bill Ackman 窗口内 0。hmeisler、JoeWeisenthal 的资料页重试后仍是 404。Yahoo Finance 和 Robinhood 第一次资料页 404，重试后读到。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和 12-25 相同。只有一处对调：morganhousel（791,710）到 biancoresearch（790,978）前面。截止仍是 Eric Balchunas（623,844）。Morning Brew（595,185）仍在其下。Barchart（590,896）仍在线外。线外 `@garyblack00`（589,340）仍在 `@opinion`（588,681）前面。First Squawk（585,702）仍在线外。Cboe（578,318）更低。排序不代表预测准确度。59 个前 100 账号在窗口内有原创。

## 周五和周六现金都不开，没有新的美股收盘

上一份留下的周四收盘继续分开，这个窗口没有改写。First Squawk 周四非官方收盘仍是标普 7,426.32、纳斯达克综合指数 25,175.44、道指 50,491.62。综述仍是标普 +0.7%、道指 +0.9%、纳斯达克 100 +0.5%。这些都不是周五或周六的新价格。

这个窗口没有找到新的美股现金开盘帖、收盘帖或股指期货百分比。StockMKTNewz 周五 16:42 UTC：2026 年只剩 4 个交易日：[只剩 4 天](https://x.com/StockMKTNewz/status/2136502739115118796)。NYSE 周五 13:00 UTC 只发了圣诞问候，没有点位：[NYSE 圣诞](https://x.com/NYSE/status/2136446870620942657)。Robinhood 周五 19:00 UTC：市场休市，叔叔的财经观点还在：[休市](https://x.com/RobinhoodApp/status/2136537463426322666)。4 个交易日是 StockMKTNewz 的写法。下一个现金日仍是 12 月 28 日。

亚洲是另一组。Investing.com 周五 11:21 UTC：日本日经下跌，芯片股跟随美国跌幅，中国股市回落，帖面没有点位：[日经下跌](https://x.com/Investingcom/status/2136422167638118428)。这是周五亚洲标题，不是美股周五价格。上一份周五 06:34 UTC 的日经 60,245.04（-0.6%）不在这个窗口里改写。路透周五 13:00 UTC 和 17:10 UTC：阿联酋市场因美国利率预期而清淡，帖面没有点位：[阿联酋清淡](https://x.com/Reuters/status/2136447043950317903)。First Squawk 周五 13:06 UTC 写同一句：[First Squawk 阿联酋](https://x.com/FirstSquawk/status/2136448569280450966)。

位置和结构按帖留下。TrendSpider 周五 20:30 UTC：SPY 重新站上 10 月以来第一次的 50 日均线：[SPY 站上 50 日](https://x.com/TrendSpider/status/2136560110181007544)。Kobeissi 周六 00:14 UTC：2026 年收盘买 SPY、次日开盘卖，回报 +14.2%。开盘买、收盘卖，回报 -6.1%。同期持有 SPY 是 +7.3%。他说今年大部分卖压发生在常规交易时段，最大涨幅发生在隔夜：[隔夜涨幅](https://x.com/KobeissiLetter/status/2136616685658673461)。+14.2%、-6.1%、+7.3% 是他的策略回测，不是周四或周五的单日涨跌。线外 SpotGamma 周六 01:00 UTC 只发了一段做市商买入 10 万张 SPX 看跌期权之后做什么的讨论，没有新的标普点位：[10 万张看跌](https://x.com/spotgamma/status/2136628058346106929)。上一份的 7,400 看涨墙和 7,378 窗口起点，这个窗口没有重发。

## 圣诞老人行情仍是几句并列，看多和看空没有收成一个方向

季节性按账号留下。福布斯周五 13:05 UTC：圣诞老人给华尔街送什么。他的行情可能决定历史如何看待 2026 年股市，帖面没有点位：[圣诞老人给什么](https://x.com/Forbes/status/2136448150550335700)。线外零对冲周五 14:40 UTC：对冲基金正在做空圣诞老人行情，信用波动率跌到第 2 百分位：[做空圣诞行情](https://x.com/zerohedge/status/2136472074306646197)。Stocktwits 周五 17:42 UTC：周一的圣诞老人行情蜡烛：[周一蜡烛](https://x.com/Stocktwits/status/2136517986177749029)。“给华尔街送什么”、“做空圣诞老人行情”、“周一的蜡烛”，按帖留下。不要把 Stocktwits 的周一写成行情已经出现，也不要把零对冲的做空写成指数已经转跌。

其他句子按账号留下。Kobeissi 周五 17:23 UTC：美国股票科技基金 2026 年至今流入 580 亿美元，是各行业里最多的。纳斯达克 100 ETF QQQ 单独流入 280 亿美元：[科技流入 580 亿](https://x.com/KobeissiLetter/status/2136513205052514393)。周五 22:07 UTC：截至 2026 年三季度的四个季度里，ETF 买入美国股票 1.4 万亿美元。共同基金卖出 9,480 亿美元：[ETF 买入](https://x.com/KobeissiLetter/status/2136584640001458522)。周五 20:04 UTC：KBW 地区银行指数相对标普的比率降到 0.016，有记录以来最低。自 8 月中旬以来，该指数下跌 21%，进入熊市：[地区银行熊市](https://x.com/KobeissiLetter/status/2136553660024828093)。周五 14:30 UTC：半导体指数 SOX 今年有 33 个交易日涨跌至少 5%，2002 年以来最多：[SOX 33 天](https://x.com/KobeissiLetter/status/2136469545019752521)。这些是年度或季度统计，不是周末新收盘。

The Street 周五 18:20 UTC：这家银行最新的标普看法让投资者追问下一步，帖面没有点名，也没有新的点位。链接标题写的是花旗在 2027 年前重置标普目标价：[花旗目标价](https://x.com/TheStreet/status/2136527425324331209)。没有数字的目标价帖，不补点位。Bianco 周六 01:52 UTC：华尔街预期 2027 年一切都会平稳降温。他列出的三个反向风险是粘性通胀、强经济和不肯放慢的企业盈利。帖面写 5% 利率是正常的：[2027 风险](https://x.com/biancoresearch/status/2136641332693114981)。El-Erian 周五 13:02 UTC 转述《华尔街日报》：科技动荡的一年里，苹果走出了不同的策略，目前明显跑赢：[苹果跑赢](https://x.com/elerianm/status/2136447555915395228)。Raoul Pal 周五 19:06 UTC：过去两年对加密持有人很痛苦，他仍认为 2027 年市场可能会更友善：[2027 更友善](https://x.com/RaoulGMI/status/2136539020414918772)。

线外 RedDog 这个窗口没有给出新的标普点位。周五的帖是圣诞竞赛和“以防你错过周四”，没有新的指数条件：[错过周四](https://x.com/RedDogT3/status/2136519486262165898)。线外 Keith McCullough 这个窗口的原创是圣诞问候，没有新的标普或原油点位：[圣诞问候](https://x.com/KeithMcCullough/status/2136433664582132195)。上一份的波动率 33 到 12、原油四季度 -24%，这个窗口没有重发。

## 芯片法案仍被写成将签署，抓取结束时仍没有已经签字的帖

出口管制按时间留下。上一份写到特朗普将签署、今晚阅读，抓取结束时没有已经签字的帖。这个窗口句子仍停在将签署。路透周五 12:00 UTC：特朗普说他将签署限制中国获取先进人工智能芯片的法案，并问北京会不会报复：[将会签署](https://x.com/Reuters/status/2136431844186791961)。12:10 UTC：特朗普对国会通过的芯片法案说过什么：[说过什么](https://x.com/Reuters/status/2136434298869665900)。13:00 UTC：特朗普说他将签署收紧中国获取先进美国人工智能芯片的立法：[将签署立法](https://x.com/Reuters/status/2136446909619327246)。Investing.com 周五 15:07 UTC：特朗普将签署限制中国获取人工智能芯片的法案，北京威胁报复：[将签署并报复](https://x.com/Investingcom/status/2136478983617184044)。MarketWatch 周六 00:49 UTC：特朗普警告，一项全票通过的芯片出口法案可能引发大规模贸易战，并写他仍可能让法案脱轨：[仍可能脱轨](https://x.com/MarketWatch/status/2136625329066099123)。“将签署”、“将会签署”、“仍可能脱轨”，按时间留下。抓取结束前，样本账号没有发出已经签字的帖。

中国反应按帖留下。First Squawk 周五 11:55 UTC：中国商务部坚决反对美国《2026 年出口管制现代化法案》，将采取坚决反制：[坚决反对](https://x.com/FirstSquawk/status/2136430649666159041)。同一分钟：如果美国立法实施，将给全球供应链造成巨大冲击和混乱：[供应链混乱](https://x.com/FirstSquawk/status/2136430674177568792)。同一分钟：美国应为出口管制立法的后果承担全部责任：[全部责任](https://x.com/FirstSquawk/status/2136430699054018992)。FinancialJuice 周五 12:41 UTC 转述同一组商务部句子：[FinancialJuice 转述](https://x.com/financialjuice/status/2136442088824664151)。Investing.com 周五 15:36 UTC：中国警告将对新的美国芯片出口规则采取坚决反制：[坚决反制](https://x.com/Investingcom/status/2136486210277114188)。南华早报周五 13:31 UTC：如果特朗普实施芯片出口管制法案，中国警告全球供应链混乱：[南华早报](https://x.com/SCMPNews/status/2136454776552608074)。Axios 周五 21:56 UTC：如果特朗普签署芯片出口法案，中国警告混乱：[如果签署](https://x.com/axios/status/2136581758418133020)。线外零对冲周五 13:22 UTC：北京喉舌媒体警告，特朗普的英伟达芯片打压将适得其反：[将适得其反](https://x.com/zerohedge/status/2136452443151999039)。MarketWatch 周六 00:02 UTC：中国据报威胁在华盛顿限制芯片出口之后削减稀土销售：[稀土威胁](https://x.com/MarketWatch/status/2136613508443713613)。“如果实施”、“如果签署”、“据报威胁”，按帖留下。不要把稀土标题写成禁令已经执行。

其他芯片句子按帖留下。The Information 周五 16:00 UTC：美国官员调查戴尔出售的英伟达服务器是否被转运到中国，也查看了技嘉和华硕出售的服务器：[服务器转运](https://x.com/theinformation/status/2136492254357336100)。MarketWatch 周五 14:28 UTC：在英伟达领先芯片对亚洲出口受到关注时，把相当一部分收入转回美国，对这家芯片设计公司是好消息。链接标题写的是马斯克的 SpaceX 据报购买 2,500 亿美元英伟达芯片：[2,500 亿报道](https://x.com/MarketWatch/status/2136469025337057546)。2,500 亿美元是报道口径，上一份已经把它写成报道而不是已确认合同，这个窗口没有改成已确认。The Information 周五 19:30 UTC：评级机构对 SpaceX 一笔 440 亿美元英伟达芯片交易的看法不一致：[440 亿芯片交易](https://x.com/theinformation/status/2136545019322364180)。440 亿和 2,500 亿按帖留下，不要加成一笔。

## Anthropic 被写成回到 2 万亿美元，英伟达只有丑闻和目标价标题

Anthropic 按帖留下。Investing.com 周五 17:14 UTC：Anthropic 股价冲过 2 万亿美元，因为它的人工智能代理开始互相派活：[冲过 2 万亿](https://x.com/Investingcom/status/2136511002573209887)。MarketWatch 周五 23:16 UTC：这家人工智能公司回到 2 万亿美元估值。链接标题写股价上涨 10%，分析师画出 2027 年继续上涨的路径：[回到 2 万亿](https://x.com/MarketWatch/status/2136601913693024715)。2 万亿是市值写法，不是美元股价。上一份周四盘中新高 160 美元、市值 2.1 万亿，不要被“回到 2 万亿”改写成周五或周六收盘。MarketWatch 标题里的 +10% 没有出现在帖面正文，不补成收盘涨幅。unusual_whales 周五 16:01 UTC：美国股票发行超过回购，幅度是一个世纪里少见的。大约一半供给来自 Anthropic、SpaceX 和 Alphabet。Alphabet 宣布出售 800 亿美元股票，为人工智能数据中心融资：[股票供给](https://x.com/unusual_whales/status/2136492415309533635)。800 亿美元是 Alphabet 的宣布，不是 Anthropic 自己的发行额。

英伟达这个窗口没有美元价格。The Street 周五 22:40 UTC：标准普尔下调评级后，这只股票再次下滑，帖面没有点名。链接标题写的是英伟达：[评级后再下滑](https://x.com/TheStreet/status/2136592853232980112)。周六 08:30 UTC：首席执行官给员工的信发出时，英伟达股价比丑闻爆发前低 24%：[低 24%](https://x.com/TheStreet/status/2136741335696589096)。-24% 是相对丑闻前的位置，不是周五或周六单日跌幅。The Street 另外几条只有标题：富国银行重置英伟达目标价、英伟达最大多头重置 2027 年目标价，帖面都没有数字：[富国目标价](https://x.com/TheStreet/status/2136688495309541704)、[最大多头](https://x.com/TheStreet/status/2136613030922186979)。aleabitoreddit 周六 05:05 UTC：黄仁勋对 Anthropic 的反击开始了。英伟达将成为前沿模型公司，保留最新芯片的所有权并出租：[反击开始](https://x.com/aleabitoreddit/status/2136689863915397573)。这是他的判断，不是英伟达已经公布的新报价。线外零对冲周六 02:45 UTC：TD Cowen 认为芯片丑闻撕开共和党防线后，弹劾存在可信路径：[芯片丑闻](https://x.com/zerohedge/status/2136654528103518440)。丑闻按帖留下，这个窗口没有找到丑闻本身的官方调查结论。

其他被点名的名字按帖留下。Michael Burry 周五 20:12 UTC 发了一篇关于 Netflix、博通、Uber 的短评链接，帖面没有写出买卖方向：[Burry 短评](https://x.com/michaeljburry/status/2136555652642385938)。The Street 周五 16:00 UTC 和周六 01:30 UTC：Burry 最新买入的是为大型科技支出做配套的公司，链接标题写的是博通和谷歌芯片供应商：[Burry 买配套](https://x.com/TheStreet/status/2136635659179704642)。上一份 CNBC 写 Burry 买入博通。这个窗口本人没有重写买入。The Street 周六 06:30 UTC：美银对美光下一步的看法，帖面没有目标价数字：[美光下一步](https://x.com/TheStreet/status/2136711137001370084)。TrendSpider 周六 01:00 UTC：博通在阻力位正确一侧过圣诞，帖面没有价格：[博通阻力](https://x.com/TrendSpider/status/2136628060904435986)。Brian Feroldi 周五 14:45 UTC：ASML 在 1,364 美元是优秀生意、估值偏差。周五 18:47 UTC：百事在 140 美元是普通生意、估值偏好：[ASML 1,364](https://x.com/BrianFeroldi/status/2136473288104669568)、[百事 140](https://x.com/BrianFeroldi/status/2136534189147037907)。1,364 和 140 是他引用的价格，不是这个窗口的新收盘。Sawyer Merritt 周五 19:37 UTC：过去 90 天，特斯拉 Robotaxi 车队从 Waymo 的 15% 长到大约 50%。按这个速度，2027 年上半年可能超过 Waymo 的美国车队规模：[Robotaxi 车队](https://x.com/SawyerMerritt/status/2136546987633725620)。周六的特斯拉帖是 FSD V15.2 开始推送，没有股价：[FSD V15.2](https://x.com/SawyerMerritt/status/2136641370169417827)。

## 油价没有新的结算，船讯没有收成一种状态

上一份的周四结算继续分开：WTI 80.93，布伦特 90.80。这个窗口没有找到新的 WTI 或布伦特结算帖。周五和周六现金商品也没有给出新的官方结算。

油价标题按帖留下。彭博商业周五 12:00 UTC：伊朗战争曾被预期把油价推过每桶 150 美元，结果没有发生。战略石油储备被写成压住价格的原因：[150 美元没有发生](https://x.com/business/status/2136431903611777338)。150 美元是当时的预期，不是现价。Investing.com 周五 19:14 UTC：柴油价格自 7 月以来第一次跌破每加仑 5 美元，通胀担忧缓和：[柴油低于 5 美元](https://x.com/Investingcom/status/2136541118464426479)。路透周五 11:45 UTC：韩国在两艘油轮相撞后于恶劣海况中处理漏油，帖面没有说地点是霍尔木兹：[韩国漏油](https://x.com/Reuters/status/2136428011377320443)。First Squawk 周五 12:29 UTC：伊朗革命卫队寻求结束对原油出口的依赖：[结束原油依赖](https://x.com/FirstSquawk/status/2136439122327974135)。

船讯按地点留下。First Squawk 周六 09:04 UTC：伊朗说周六有一艘油轮在霍尔木兹以东触雷，来源是 Mehr：[周六一艘触雷](https://x.com/FirstSquawk/status/2136750023207772484)。First Squawk 周六 07:57 UTC：伊朗议员把通过霍尔木兹海峡挟持全球经济，说成伊斯兰共和国力量的展示：[挟持全球经济](https://x.com/FirstSquawk/status/2136733196607963418)。First Squawk 周六 06:01 UTC：伊朗说与美国不存在严肃的谈判轨道：[没有谈判轨道](https://x.com/FirstSquawk/status/2136704005317574706)。“周六一艘”、“挟持”、“没有谈判”，按帖留下。上一份周五清晨的“两艘触雷”、Bessent 的“海峡开放”、Hanke 的“海峡关闭”，不在这个窗口里改写。不要把周六这一艘和上一份的两艘加成一个总数。Hanke 这个窗口没有重写海峡开闭，他的原创是黄金、住房和伊朗战争民调。

## 利率、黄金、比特币和已经公布的其他数字

利率句子继续并列。unusual_whales 周五 13:01 UTC：瑞银预期黄金近期盘整，支撑大约在 3,500 美元，因为它认为美联储 2027 年初还会再加息两次：[再加息两次](https://x.com/unusual_whales/status/2136447116310454604)。3,500 美元是支撑预期，不是现价。两次加息是瑞银的预期，不是已经公布的决定。The Street 周五 19:00 UTC：一份新读数让华尔街追问央行明年可能做什么，帖面没有新的通胀数字。链接标题写的是通胀三年高点：[通胀读数](https://x.com/TheStreet/status/2136537540853186798)。Bianco 把 5% 利率写成正常。路透把阿联酋清淡写成美国利率预期。上一份的收益率综述 5.03%、有效联邦基金利率 4.14%、核心 PCE 3.4%，这个窗口没有重发，也不要改写。

日历按帖留下。StockMKTNewz 写 2026 年只剩 4 个交易日。12 月 28 日现金才重新开盘。这个窗口没有新的美国 PCE、非农或 CPI 发布帖。Investing.com 周五 10:52 UTC：日本 12 月东京 CPI 通胀在日本央行加息后升到 18 个月高点，帖面没有写出 3.1%：[东京 18 个月高点](https://x.com/Investingcom/status/2136414692050395601)。上一份已经分开写过核心 3.1%、预期 3.2%。18 个月高点是这个窗口的新写法，不要补一个帖面上没有的同比数字。Hanke 周五 13:45 UTC：美国 11 月新屋销售同比下降 26%，四年低点：[新屋四年低点](https://x.com/steve_hanke/status/2136458188312723782)。-26% 是同比，上一份 Kobeissi 的环比 -11.1%、年化 562,000 不要被改写。

黄金按帖留下。Kobeissi 周五 18:47 UTC：黄金 2026 年至今下跌 15.9%，可能是 2013 年以来最差年度。1 月 29 日前四周上涨 25.4%，之后下跌 33.1%，交易在 2025 年 9 月以来最低附近。白银今年至今下跌 40.4%，可能是 1981 年以来最差：[黄金 -15.9%](https://x.com/KobeissiLetter/status/2136534432320254425)。金融时报周五 14:12 UTC：华尔街银行说，年末大跌之后黄金 2027 年将恢复：[2027 恢复](https://x.com/FT/status/2136465108616323518)。First Squawk 14:14 UTC 转述同一句：[First Squawk 黄金](https://x.com/FirstSquawk/status/2136465707449872493)。Hanke 周五 10:55 UTC：黄金一直是国际货币体系的一部分，并写买入黄金：[买入黄金](https://x.com/steve_hanke/status/2136415406420271151)。-15.9%、3,500 美元支撑、2027 年恢复，按帖留下。上一份周四的 3,639.41 不要被这些句子改写。这个窗口没有找到新的黄金美元现价。

比特币按帖留下。线外 Barchart 周五 23:25 UTC：比特币回到 50,000 美元：[回到 50,000](https://x.com/Barchart/status/2136604223269728296)。Peter Schiff 周五 13:00 UTC：圣诞老人给了比特币一场上涨。不要错过在 50,000 美元上方卖出的机会：[50,000 上方卖出](https://x.com/PeterSchiff/status/2136446935104098414)。Scaramucci 周六 03:17 UTC：比特币仍在采用曲线的早期，长期看多，帖面没有价格：[长期看多](https://x.com/Scaramucci/status/2136662636783628542)。线外 Barchart 周六 04:40 UTC：贝莱德比特币 ETF 空头持仓升到历史最高：[IBIT 空头最高](https://x.com/Barchart/status/2136683460668412202)。Cramer 周五 19:35 UTC：Coinbase 被打了，对方说一切都很好，至少 Coinbase 承认了：[Coinbase 被打](https://x.com/jimcramer/status/2136546502189142226)。The Street 周五 15:00 UTC 和周六 04:30 UTC：美国最大加密交易所 Coinbase 确认漏洞利用：[确认漏洞](https://x.com/TheStreet/status/2136477136294691167)。线外零对冲周五 17:05 UTC：Coinbase 承认圣诞被盗，8,600 万美元转入 40 个钱包：[8,600 万](https://x.com/zerohedge/status/2136508562645897251)。50,000、8,600 万、空头最高，按帖留下。上一份周四综述 49,190 不要被“回到 50,000”改写成周四收盘。

其他句子按帖留下。unusual_whales 周六 04:15 UTC：一艘美国海军军舰正驶向古巴：[军舰驶向古巴](https://x.com/unusual_whales/status/2136677244558840074)。周六 02:41 UTC：19 架美国空军加油机飞向佛罗里达，许多前往坦帕 MacDill 基地。联邦航空局延长了迈阿密附近国际航班的海上改航：[加油机](https://x.com/unusual_whales/status/2136653485009502247)。线外零对冲周五 23:00 UTC：古巴附近出现美国特种作战浮动基地：[浮动基地](https://x.com/zerohedge/status/2136597904139624842)。这些是地缘句子，不是已经发生的油价或股指反应。Fox Business 写特朗普签署对无烟煤进口征收 100% 关税，理由是国家安全：[无烟煤关税](https://x.com/FoxBusiness/status/2136643216107504112)。这是煤炭关税，不是芯片法案已经签字。First Squawk 周六 08:15 UTC：Gassco 说 Troll 天然气从 12 月 26 日起有 1,200 万立方米/日不可用：[Troll 停供](https://x.com/FirstSquawk/status/2136737652171002213)。彭博商业周六 09:39 UTC：欧洲天然气库存消耗放缓，库存从冬季开始时的历史低位回到 2021 年水平：[欧洲气库存](https://x.com/business/status/2136758685363745197)。

## 要盯住的五件事

1. **周五和周六现金都不开。** 能引用的最近收盘仍是上一份的周四非官方 7,426.32 / 25,175.44 / 50,491.62。这个窗口没有新的美股期货百分比。StockMKTNewz 写 2026 年只剩 4 个交易日。下一个现金日是 12 月 28 日。
2. **圣诞老人行情没有收成一个方向。** 福布斯问圣诞老人给华尔街送什么。零对冲写对冲基金在做空这段行情。Stocktwits 只写周一的蜡烛。TrendSpider 写 SPY 重新站上 50 日均线。Kobeissi 的 +14.2% 是隔夜策略回测。
3. **芯片法案仍被写成将签署，抓取结束时仍没有已经签字的帖。** 路透、Investing.com 写将签署。MarketWatch 周六写特朗普仍可能让法案脱轨。中国商务部反对并警告供应链混乱。MarketWatch 另写稀土销售可能被削减。Anthropic 被写成回到 2 万亿美元。英伟达只有比丑闻前低 24% 和几张没有数字的目标价标题。
4. **油价没有新结算，船讯没有收成一套。** 周四结算仍是 WTI 80.93、布伦特 90.80。柴油跌破每加仑 5 美元。周六伊朗说一艘油轮在霍尔木兹以东触雷。不要和上一份的两艘加成一个总数。
5. **利率、黄金和比特币都还是几句并列。** 瑞银写 2027 年初再加息两次，黄金支撑大约 3,500 美元。Kobeissi 写黄金今年至今 -15.9%。Barchart 写比特币回到 50,000。Schiff 写趁 50,000 上方卖出。12 月 28 日现金才重新开盘。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周五和周六现金不开。周末标题、年度统计和盘后链接都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 仍是周四收盘 | 标普、纳指、道指 | 这个窗口没有新收盘。上一份非官方 7,426.32 / 25,175.44 / 50,491.62 不改写 | [只剩 4 天](https://x.com/StockMKTNewz/status/2136502739115118796) |
| 站上均线 | SPY | 重新站上 10 月以来第一次的 50 日均线。没有点位 | [SPY 站上 50 日](https://x.com/TrendSpider/status/2136560110181007544) |
| 隔夜回测 | SPY | 收盘买次日开盘卖 +14.2%。不是单日涨跌 | [隔夜涨幅](https://x.com/KobeissiLetter/status/2136616685658673461) |
| 做空季节性，线外 | 圣诞老人行情 | 对冲基金在做空。信用波动率第 2 百分位 | [做空圣诞行情](https://x.com/zerohedge/status/2136472074306646197) |
| 将签署 | 芯片法案 | 特朗普将签署。周六仍写可能脱轨。没有已经签字的帖 | [仍可能脱轨](https://x.com/MarketWatch/status/2136625329066099123) |
| 反制，线外 | 芯片法案 | 中国商务部反对，警告供应链混乱 | [坚决反对](https://x.com/FirstSquawk/status/2136430649666159041) |
| 稀土 | 芯片法案 | 据报威胁削减稀土销售 | [稀土威胁](https://x.com/MarketWatch/status/2136613508443713613) |
| 市值 | ANT | 冲过或回到 2 万亿美元。不是美元收盘价 | [冲过 2 万亿](https://x.com/Investingcom/status/2136511002573209887) |
| 相对位置 | NVDA | 比丑闻前低 24%。没有美元价格 | [低 24%](https://x.com/TheStreet/status/2136741335696589096) |
| 本人链接 | NFLX、AVGO、UBER | Burry 发了短评链接。帖面没有买卖方向 | [Burry 短评](https://x.com/michaeljburry/status/2136555652642385938) |
| 估值句子 | ASML、PEP | ASML 1,364 美元估值偏差。百事 140 美元估值偏好 | [ASML 1,364](https://x.com/BrianFeroldi/status/2136473288104669568) |
| 柴油 | 柴油 | 自 7 月以来第一次跌破每加仑 5 美元 | [柴油低于 5 美元](https://x.com/Investingcom/status/2136541118464426479) |
| 船讯分开，线外 | 霍尔木兹 | 周六一艘油轮在海峡以东触雷。不要和上一份两艘相加 | [周六一艘触雷](https://x.com/FirstSquawk/status/2136750023207772484) |
| 加息预期 | 黄金、美联储 | 瑞银看 2027 年初再加息两次。黄金支撑大约 3,500 美元 | [再加息两次](https://x.com/unusual_whales/status/2136447116310454604) |
| 年度跌幅 | 黄金、白银 | 黄金今年至今 -15.9%。白银 -40.4%。没有新的美元现价 | [黄金 -15.9%](https://x.com/KobeissiLetter/status/2136534432320254425) |
| 回到整数，线外 | 比特币 | 回到 50,000 美元。Schiff 写趁上方卖出 | [回到 50,000](https://x.com/Barchart/status/2136604223269728296) |
| 地区银行 | KBW 相对标普 | 比率 0.016。8 月中旬以来 -21%，进入熊市 | [地区银行熊市](https://x.com/KobeissiLetter/status/2136553660024828093) |
| 周五亚洲 | 日经、中国股市 | 日经下跌，芯片股跟随美国。没有点位 | [日经下跌](https://x.com/Investingcom/status/2136422167638118428) |

7,426.32 仍是周四非官方收盘。+14.2% 是年度策略回测。2 万亿是 Anthropic 市值。 -24% 是英伟达相对丑闻前的位置。3,500 美元和 150 美元是预期或支撑，不是现价。50,000 是比特币回到的整数关口。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周六清晨。现金休市。已经写下来的锚是：没有新的美股收盘；圣诞老人行情有几套句子；芯片法案仍被写成将签署；Anthropic 和英伟达的价格按帖分开；油价没有新结算；船讯没有收成一种状态。

**7,426.32 会不会被写成周五或周六收盘，4 个交易日会不会被写成行情已经走完。** 触发器是上一份周四收盘、StockMKTNewz 的只剩 4 天、NYSE 的圣诞问候、Investing.com 的日经下跌标题，仍然分开。它失败的条件，是有人把周末复述写成新的现金收盘，或者把日经下跌写成美股周六价格。

**SPY 站上 50 日会不会被写成圣诞老人行情已经确认，做空句子会不会被写成指数已经转跌。** 触发器是 TrendSpider 的 50 日、福布斯的圣诞老人、零对冲的做空、Stocktwits 的周一蜡烛、Kobeissi 的 +14.2%，仍然并列。它失败的条件，是有人把周一蜡烛写成已经出现的上涨，或者把做空写成周四收盘已经被改写。

**2 万亿会不会写成 Anthropic 收盘价，英伟达的 -24% 会不会被补成美元价。** 触发器是冲过 2 万亿、回到 2 万亿、上一份的 160 美元和 2.1 万亿、比丑闻前低 24%、没有数字的目标价标题，仍然按帖分开。它失败的条件，是有人把 2 万亿写成股价，把 -24% 写成单日跌幅，或者给英伟达补一个帖面上没有的美元收盘价。

**80.93 会不会被柴油价格改写，周六一艘会不会和上一份两艘加成一个总数。** 触发器是周四结算、柴油低于 5 美元、150 美元没有发生、周六一艘触雷、没有谈判轨道，仍然分开。它失败的条件，是有人把柴油 5 美元写成原油结算，把一艘和两艘加成一个总数，或者把“没有谈判”写成海峡已经关闭或已经重开。

**将签署会不会被写成已经签字，3,500 美元会不会被写成黄金现价。** 触发器是将签署、仍可能脱轨、商务部如果实施、稀土据报威胁、瑞银 3,500 美元支撑、黄金 -15.9%、比特币回到 50,000，仍然分开。它失败的条件，是有人把“将签署”写成“已经签字”，把 3,500 写成现价，或者把 50,000 写成周四比特币收盘。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 28 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周五圣诞休市和周六周末。周五和周六现金没有交易。

**开盘前只核对五样东西。** 指数是停在“没有新的美股收盘，周四点位仍分开”，还是有人把周末标题写成周五或周六收盘。位置是停在“SPY 站上 50 日、圣诞老人行情几句并列”，还是被收成一个方向。芯片是停在“将签署、尚未见到签字帖、Anthropic 回到 2 万亿、英伟达低 24%”，还是被写成法案已经生效。原油是停在“没有新结算、周六一艘触雷”，还是被收成海峡已经关闭或已经重开。利率是停在“瑞银再加息两次、黄金支撑 3,500、黄金今年 -15.9%”，还是被收成一个现价。五样里，芯片法案还没有签字帖。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：这个窗口没有新的美股收盘。中国商务部反对芯片法案。周六霍尔木兹以东一艘油轮触雷。伊朗说没有严肃谈判轨道。黄金 2027 年恢复是银行口径。
- StockMKTNewz：2026 年只剩 4 个交易日。
- TrendSpider：SPY 重新站上 50 日均线。博通在阻力位正确一侧，没有价格。
- Kobeissi：隔夜策略 +14.2%。科技基金流入 580 亿。地区银行进入熊市。SOX 今年 33 个大波动日。黄金今年 -15.9%。
- 福布斯：圣诞老人行情可能决定 2026 年股市如何被记住。没有点位。
- 零对冲，线外：对冲基金做空圣诞老人行情。芯片丑闻和弹劾路径是另一张标题。
- Stocktwits：周一的圣诞老人行情蜡烛。没有点位。
- 路透：特朗普将签署芯片法案。阿联酋市场因美国利率预期清淡。
- Investing.com：特朗普将签署，北京威胁报复。Anthropic 冲过 2 万亿。日经周五下跌，没有点位。柴油低于每加仑 5 美元。
- MarketWatch：芯片法案仍可能被脱轨。稀土销售据报可能被削减。Anthropic 回到 2 万亿。
- 中国商务部，经 First Squawk 和 FinancialJuice：坚决反对，实施后供应链混乱。
- Axios：如果签署，中国警告混乱。
- The Street：英伟达比丑闻前低 24%。富国、美银、花旗的目标价标题没有数字。Coinbase 确认漏洞。
- aleabitoreddit：黄仁勋对 Anthropic 的反击开始了。这是判断，不是新报价。
- Burry 本人：发出 Netflix、博通、Uber 短评链接，没有写出方向。
- The Information：官员调查英伟达服务器是否转运中国。SpaceX 440 亿美元芯片交易的评级看法不一致。
- unusual_whales：瑞银看 2027 年初再加息两次，黄金支撑大约 3,500。Alphabet 宣布 800 亿美元股票出售。古巴方向有军舰和加油机。
- Bianco：2027 年的反向风险是粘性通胀、强经济和不肯放慢的盈利。5% 利率被写成正常。
- Barchart，线外：比特币回到 50,000。贝莱德比特币 ETF 空头持仓历史最高。
- Schiff：趁比特币 50,000 上方卖出。
- Hanke：买入黄金。新屋销售同比 -26%。这个窗口没有重写海峡开闭。
- 彭博商业：150 美元油价预期没有发生。欧洲气库存回到 2021 年水平。
- SpotGamma，线外：只有 10 万张 SPX 看跌期权的讨论，没有新的标普点位。
- RedDog，线外：这个窗口没有新的标普点位。
- Keith，线外：这个窗口只有圣诞问候。
- 巴菲特、美联储、高盛、Liz Ann、Nick、Cathie 这个窗口没有原创。德意志银行和 Downtown 时间线失败。Ackman 窗口内 0。

**数据和交易日的顺序。** 12 月 28 日现金开盘前，先看有没有人把周末标题写成新的美股收盘，有没有人把 2 万亿写成 Anthropic 股价，有没有人把“将签署”写成“已经签字”。开盘后才看芯片法案有没有签字帖，以及圣诞老人行情窗口还剩几天。周五和周六休市。12 月 28 日是下一个现金日。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把周末复述写成新的美股收盘。不把日经下跌写成美股周六价格。不把 +14.2% 写成单日涨跌。不把 SPY 站上 50 日写成圣诞老人行情已经确认。不把 2 万亿写成 Anthropic 股价。不把上一份 160 美元改写成周末收盘。不把英伟达 -24% 写成单日跌幅。不给英伟达补美元价格。不把柴油 5 美元写成原油结算。不把周六一艘和上一份两艘加成一个总数。不把 3,500 写成黄金现价。不把 50,000 写成周四比特币收盘。不把“将签署”写成“已经签字”。不把稀土威胁写成禁令已经执行。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Alan Rickman、McVay、Cuba、McCain、Ryan Clark、Karlissa。结束时两边都是 Bo Nix、Seahawks、Zaire Franklin、Feliz Navidad、Santa、`#femboy`。开始和结束的名单里都没有美股代码。`Santa` 是节日词，样本帖没有把它写成圣诞老人行情已经出现。`Cuba` 对得上 unusual_whales 的军舰帖，不是一只股票。

## 帖文索引

休市和位置：[只剩 4 天](https://x.com/StockMKTNewz/status/2136502739115118796)、[SPY 站上 50 日](https://x.com/TrendSpider/status/2136560110181007544)、[隔夜涨幅](https://x.com/KobeissiLetter/status/2136616685658673461)、[做空圣诞行情](https://x.com/zerohedge/status/2136472074306646197)、[日经下跌](https://x.com/Investingcom/status/2136422167638118428)。

芯片和 Anthropic：[仍可能脱轨](https://x.com/MarketWatch/status/2136625329066099123)、[坚决反对](https://x.com/FirstSquawk/status/2136430649666159041)、[稀土威胁](https://x.com/MarketWatch/status/2136613508443713613)、[冲过 2 万亿](https://x.com/Investingcom/status/2136511002573209887)、[低 24%](https://x.com/TheStreet/status/2136741335696589096)、[Burry 短评](https://x.com/michaeljburry/status/2136555652642385938)。

原油和船讯：[柴油低于 5 美元](https://x.com/Investingcom/status/2136541118464426479)、[150 美元没有发生](https://x.com/business/status/2136431903611777338)、[周六一艘触雷](https://x.com/FirstSquawk/status/2136750023207772484)、[没有谈判轨道](https://x.com/FirstSquawk/status/2136704005317574706)。

利率和商品：[再加息两次](https://x.com/unusual_whales/status/2136447116310454604)、[黄金 -15.9%](https://x.com/KobeissiLetter/status/2136534432320254425)、[回到 50,000](https://x.com/Barchart/status/2136604223269728296)、[50,000 上方卖出](https://x.com/PeterSchiff/status/2136446935104098414)、[地区银行熊市](https://x.com/KobeissiLetter/status/2136553660024828093)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-26 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 133 条、经济学人 97 条、The Street 60 条、彭博商业 59 条、零对冲 39 条，是读穿窗口后的计数。First Squawk 线外补抓后的原创是 63。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。沃伦·巴菲特的 0 是这次时间线返回空结果。美联储、高盛、Liz Ann、Nick、Cathie 的 0 是可见时间线早于窗口。Ackman 的 0 是窗口内没有原创。Burry 的 1 条是 Substack 链接。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Hedgeye、Keith McCullough 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,467,946 | 133 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,358,616 | 97 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,295,332 | 29 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,448 | 15 |
| 5 | [@business](https://x.com/business) | 10,518,791 | 59 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,618,426 | 4 |
| 7 | [@FT](https://x.com/FT) | 7,156,632 | 24 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,281,935 | 7 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,359,130 | 16 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,746,475 | 2 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,661,429 | 23 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,471,359 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,219 | 21 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,450,072 | 2 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,441,619 | 39 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,177,720 | 0 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,065,926 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,827,093 | 6 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,637,896 | 0 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,597,880 | 3 |
| 21 | [@chamath](https://x.com/chamath) | 2,550,746 | 1 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,453,007 | 4 |
| 23 | [@BW](https://x.com/BW) | 2,288,075 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,310 | 17 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,501 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,897 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,098,179 | 3 |
| 28 | [@markets](https://x.com/markets) | 2,042,661 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,997,440 | 1 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,815,646 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,813,137 | 1 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,784 | 4 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,733,981 | 3 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,704,997 | 1 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,396 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,660,214 | 15 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,622,910 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,557,333 | 6 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,528,356 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,483,751 | 1 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,397,706 | 0 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,393,032 | 3 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,384,422 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,295,817 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,244,375 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,712 | 60 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,203,771 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,201,124 | 1 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,041 | 5 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,181,403 | 10 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,171,997 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,171,951 | 1 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,167,354 | 10 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,552 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,494 | 2 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,125,692 | 2 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,463 | 22 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,834 | 3 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,510 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,073,992 | 4 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,246 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,040,461 | 37 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,023,210 | 1 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,095 | 3 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,079 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,229 | 4 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 925,823 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 918,684 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,087 | 0 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 898,187 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,292 | 0 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,570 | 3 |
| 73 | [@axios](https://x.com/axios) | 871,439 | 4 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,009 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,537 | 16 |
| 76 | [@Citi](https://x.com/Citi) | 852,361 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,323 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,593 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 838,121 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,086 | 1 |
| 81 | [@bgurley](https://x.com/bgurley) | 817,926 | 0 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,533 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 807,978 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,518 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 791,710 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 790,978 | 1 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,852 | 0 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,809 | 3 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,118 | 0 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 751,860 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,716 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,541 | 11 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,776 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,355 | 9 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,278 | 0 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 673,128 | 1 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 651,606 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,580 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,853 | 0 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,844 | 0 |
