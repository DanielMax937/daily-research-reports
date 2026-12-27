# 美股 Twitter 观点日报 · 2026-12-27

美东周日现金不开。抓取结束时是美东周日清晨，周六现金也已经休市。能分开引用的是：对上周现金交易日的周末复述、圣诞老人行情的几套句子、大型股重新站上 50 日均线的位置、Anthropic 的市值写法、英伟达的几张没有美元价格的标题、霍尔木兹周六的几套船讯、古巴方向的军事调动，以及黄金、比特币、通胀和中国工业利润的几套周末句子。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-27**。触发时刻约 10:03 UTC。时间线写到 **约 10:32 UTC（北京时间 18:32，美东周日 5:32）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-26 10:40 UTC** 接到这次结束。它覆盖美东周六后半段、周六夜里，以及周日清晨。周六和周日现金都不开。股指期货要到美东周日 18:00 才开，这个窗口里没有周日晚间期货。下一个现金交易日是 12 月 28 日。不要把周末复述写成新的美股收盘，也不要把周日清晨的标题写成美股已经开盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 开始后多次 500 或 404。时间线改走数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20`。必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始是 Josh Allen、Rams、Werwulf、Communism、DJ Moore、Kwanzaa。结束时两边都是 Bengals、Anthony Richardson、Kwanzaa、Vikings、Snape、Harry Potter。见文末。
- 路透 149 条、经济学人 100 条、彭博商业 62 条、The Street 48 条、南华早报 40 条、零对冲 39 条、《华尔街日报》27 条、MarketWatch 22 条、福布斯 20 条、unusual_whales 18 条、金融时报 16 条、CNBC 10 条，都读穿窗口。First Squawk 线外补抓后读穿，原创 **83** 条。DeItaone 窗口内 6 条，没有指数点位。德意志银行时间线仍是 500，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。沃伦·巴菲特这次时间线可读，窗口内 0。Cathie Wood、高盛、美联储、Liz Ann Sonders、El-Erian、Cramer 的可见时间线最新帖都早于窗口，或窗口内没有原创。Michael Burry 本人这个窗口有 1 条原创。Bill Ackman 窗口内 5 条，都不是美股点位。hmeisler、JoeWeisenthal、BloombergMarkets 的资料页重试后仍是 404。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-26 相同，没有对调。截止仍是 Eric Balchunas（623,871）。Morning Brew（595,146）仍在其下。Barchart（590,958）仍在线外。线外 `@garyblack00`（589,432）仍在 `@opinion`（588,717）前面。First Squawk（585,717）仍在线外。Cboe（578,324）更低。排序不代表预测准确度。57 个前 100 账号在窗口内有原创。

## 周六和周日现金都不开，没有新的美股收盘

上一份留下的周四收盘继续分开，这个窗口没有改写。First Squawk 周四非官方收盘仍是标普 7,426.32、纳斯达克综合指数 25,175.44、道指 50,491.62。综述仍是标普 +0.7%、道指 +0.9%、纳斯达克 100 +0.5%。这些都不是周六或周日的新价格。

这个窗口没有找到新的美股现金开盘帖、收盘帖或股指期货百分比。StockMKTNewz 周六 13:59 UTC 复述上周：标普周一 +0.56%、周二 -0.38%、周三 +0.79%、周四 +0.79%。他说周三和周四涨幅正好相同：[上周复述](https://x.com/StockMKTNewz/status/2136824343569301653)。这些百分比是对已经收过的现金日的复述，不是周末新收盘。不要用 +0.79% 去改上一份周四非官方收盘的 +0.65%。WOLF Financial 周六 12:40 UTC 写纳斯达克 100 今年只剩 4 个交易日：[只剩 4 天](https://x.com/WOLF_Financial/status/2136804314052255970)。4 个交易日是他的写法。下一个现金日仍是 12 月 28 日。

位置按帖留下。线外 Bespoke 周六 14:27 UTC：大型股指数 ETF 在圣诞前夕重新站上 50 日均线：[站上 50 日](https://x.com/bespokeinvest/status/2136831295384682986)。周六 14:30 UTC：纳斯达克 100 的 QQQ 现在是各市值关键美国指数 ETF 里高于 50 日均线最多的：[QQQ 最远](https://x.com/bespokeinvest/status/2136831975684194466)。TrendSpider 周六 19:15 UTC：QQQ 的云层终于在散开：[QQQ 云层](https://x.com/TrendSpider/status/2136903623204634727)。上一份 TrendSpider 写 SPY 重新站上 10 月以来第一次的 50 日均线。这个窗口的“圣诞前夕站上 50 日”是 Bespoke 的写法，不要收成同一个时点。StockMKTNewz 周六 15:15 UTC：全球市值最大的 10 只股票合计 28.21 万亿美元，上周是 27.63 万亿：[十大市值](https://x.com/StockMKTNewz/status/2136843270474899497)。28.21 万亿是周末统计，不是周日价格。

## 圣诞老人行情仍是几句并列，看多和看空没有收成一个方向

季节性按账号留下。MarketWatch 周日 00:59 UTC：跟着看年度圣诞老人阶段开始后的市场进展，帖面没有点位：[圣诞阶段开始](https://x.com/MarketWatch/status/2136990197858390240)。Stocktwits 周六 20:27 UTC：圣诞老人试图在对华人工智能芯片销售禁令、伊朗战争、潜在的古巴战争、持续通胀、创纪录国债、就业放缓、人工智能泡沫担忧，以及散户用 Klarna 抄底的背景下送出一段上涨：[圣诞老人逆风](https://x.com/Stocktwits/status/2136921869341376799)。“阶段开始”、“试图送出上涨”，按帖留下。不要把 MarketWatch 的阶段开始写成行情已经出现，也不要把 Stocktwits 的禁令写成这个窗口已经找到签字帖。

其他句子按账号留下。金融时报周日 05:33 UTC：华尔街价值股以几十年来最大优势跑赢成长股，帖面没有百分比：[价值跑赢](https://x.com/FT/status/2137059153927373310)。《华尔街日报》市场账号周日 02:02 UTC：大型科技股重新回到顶部，只是不要再叫它们七巨头：[不要叫七巨头](https://x.com/WSJmarkets/status/2137006072384618852)。MarketWatch 周六 13:44 UTC：英伟达和美光有望再支撑标普一年的利润增长，之后才是更难的问题：[利润靠英伟达美光](https://x.com/MarketWatch/status/2136820551880433901)。周六 14:15 UTC：投资者常犯赌徒谬误，帖面没有赔率。链接标题写历史给股市 2027 年再涨的机会是 74 比 1：[74 比 1](https://x.com/MarketWatch/status/2136828169445351688)。74 比 1 是链接标题，不是已经发生的涨幅。周六 15:57 UTC：有作者写自己在 VIX 升破 30 时买入股票，即使警告信号显示还有下跌空间：[VIX 升破 30 买入](https://x.com/MarketWatch/status/2136853808382701971)。这是个人方法，这个窗口没有找到 VIX 的周末读数。周六 16:32 UTC：投资者涌入这些复杂产品，寻找另类收入来源。链接标题写今年有创纪录的 640 亿美元流入衍生收益 ETF：[640 亿收益 ETF](https://x.com/MarketWatch/status/2136862745052016697)。640 亿是链接标题，帖面正文没有这个数字。CNBC 周六 14:02 UTC：高盛说这些股票在 2027 年好到不能忽视，帖面没有点名，也没有目标价：[高盛 2027](https://x.com/CNBC/status/2136824941009920031)。First Squawk 周六 16:11 UTC 转述同一标题：[First Squawk 转述](https://x.com/FirstSquawk/status/2136857501459173874)。没有名字的名单，不补股票代码。

零对冲周六 18:30 UTC：摩根士丹利的 2027 年投资主题，连邮轮都被写成人工智能交易：[大摩 2027](https://x.com/zerohedge/status/2136892412211368370)。周六 22:12 UTC：摩根士丹利 2027 年主题摘要，并列出看多和看空名字，帖面没有展开名单：[主题摘要](https://x.com/zerohedge/status/2136948227710779659)。周六 15:30 UTC：摩根大通画出大型科技现金流 9,300 亿美元的缺口：[9,300 亿缺口](https://x.com/zerohedge/status/2136847042961952820)。9,300 亿是标题口径，不是已经发生的现金流失。周六 18:00 UTC：2027 年可能冲击市场的日期清单，其中两个日期已经移动：[2027 雷区](https://x.com/zerohedge/status/2136884861457641936)。周六 23:45 UTC：TD Cowen 的数据中心反抗交易，问建不成的时候谁会赚钱：[数据中心反抗](https://x.com/zerohedge/status/2136971615443321231)。Michael Burry 周日 06:00 UTC：以 10 月 6 日创纪录那天为准，标普成分股被分成三类：距离 10 年高点不到 10% 的 Leaders，离开顶部 20% 到 40% 的 Broken，以及离开顶部超过 40% 的 Busted。帖面没有给出买卖方向：[三类成分股](https://x.com/michaeljburry/status/2137066015817351596)。

线外 RedDog 这个窗口没有给出新的标普点位。周六 13:23 UTC：中国相关名字大多很难看，也许这里有一月效应，外加周末新闻：[中国名字](https://x.com/RedDogT3/status/2136815162481086488)。线外 Keith McCullough 周六 19:31 UTC：他们的英伟达信号抓住了这段下跌的 84%：[抓住 84%](https://x.com/KeithMcCullough/status/2136907766019059947)。84% 是他的信号复盘，不是英伟达周末跌幅。线外 SpotGamma 这个窗口原创 0。上一份的 7,400 看涨墙和 10 万张看跌期权，这个窗口没有重发。

## 芯片句子停在禁令标题和调查完成，抓取结束时仍没有新的签字帖

出口管制按帖留下。上一份写到特朗普将签署、周六仍可能脱轨，抓取结束时没有已经签字的帖。这个窗口样本账号没有重发“将签署”，也没有发出已经签字的帖。Stocktwits 把“对华人工智能芯片销售禁令”写成圣诞老人行情面对的逆风之一。这是 Stocktwits 的写法，不要把它改成这个窗口已经确认法案生效。The Street 周日 09:00 UTC：英特尔已经有大买家感兴趣，链接标题写英特尔想要英伟达在中国的位置，帖面没有价格：[英特尔想要中国位置](https://x.com/TheStreet/status/2137111290740957289)。The Information 周六 16:00 UTC 再次写出官员调查戴尔出售的英伟达服务器是否被转运到中国：[服务器转运](https://x.com/theinformation/status/2136854605208121728)。这是上一份已经引用过的调查句，这个窗口是重发，不是新的调查结论。

中国反应按帖留下。DeItaone 周日 10:07 UTC：中国商务部说，已经完成两项针对美国贸易做法的调查，北京认为这些做法扰乱全球供应链、限制绿色技术贸易。结论已经作出，但结果还没有公布。北京说将适时宣布结果。帖面写没有宣布报复措施：[调查完成](https://x.com/DeItaone/status/2137128213033730453)。“完成调查”、“结果未公布”、“没有宣布报复”，按帖留下。不要把调查完成写成稀土禁令已经执行，也不要把它写成芯片法案已经签字。

其他芯片和存储句子按帖留下。路透周日 00:35 UTC：SK 海力士开始 HBM4E 芯片生产，和三星的竞争加剧：[HBM4E](https://x.com/Reuters/status/2136984184434332159)。FinancialJuice 周六 23:33 UTC 写同一句：[FinancialJuice HBM4E](https://x.com/financialjuice/status/2136968780173701340)。The Street 周六 22:30 UTC：首席执行官最新评论提供了美光动能的另一个信号，帖面没有目标价。链接标题写美光首席执行官说数据中心需求强于公司原先预测：[美光需求](https://x.com/TheStreet/status/2136952736482492612)。周日 04:30 UTC：一次下调目标价反而回击空头，链接标题写五星分析师下调美光目标价，帖面仍没有数字：[美光目标价](https://x.com/TheStreet/status/2137043337249001780)。没有数字的目标价帖，不补点位。aleabitoreddit 周六 20:26 UTC：连续波激光芯片目前供不应求，他把它写成对 $SIVE、Furukawa 等商家激光厂商偏多，帖面没有这些股票的价格：[激光芯片短缺](https://x.com/aleabitoreddit/status/2136921672200679919)。这是他的判断，不是已经公布的新报价。

## Anthropic 被写成 2.100 万亿美元，英伟达只有没有美元价格的标题

Anthropic 按帖留下。TrendSpider 周日 02:45 UTC：一家人工智能公司的市值超过甲骨文、英特尔、Netflix 等 11 家公司合计。帖面写 Anthropic 2.100 万亿美元，11 家合计大约 2 万亿：[2.100 万亿](https://x.com/TrendSpider/status/2137016870029152516)。2.100 万亿是市值写法，不是美元股价。上一份周四盘中新高 160 美元、市值 2.1 万亿，以及“回到 2 万亿”，不要被 2.100 万亿改写成周末收盘。unusual_whales 周六 23:01 UTC：Anthropic 说 10 月内部同时运行大约 43,000 个智能代理，员工大约 5,300 人，大约 8 比 1。代理现在写出超过 90% 的已合并代码改动：[8 比 1](https://x.com/unusual_whales/status/2136960498675462594)。The Information 周六 15:00 UTC：研究人员说员工正在应付一个规模大约 10 倍、速度更快的代理“影子公司”：[影子公司](https://x.com/theinformation/status/2136839548114002357)。彭博商业周六 15:00 UTC：Anthropic 的 IPO 受到关注，帖面没有发行价：[IPO 关注](https://x.com/business/status/2136839489557250131)。

英伟达这个窗口没有美元价格。MarketWatch 周六 19:38 UTC：帖面写过去两年的股价走势和关键事件，没有跌幅数字。链接标题写英伟达如何从美国市值最高的公司位置上掉下来：[掉下市值第一](https://x.com/MarketWatch/status/2136909457728634897)。TrendSpider 周六 20:30 UTC：连英伟达自己都跟不上英伟达的开支：[开支标题](https://x.com/TrendSpider/status/2136922498822222053)。The Street 周日 05:30 UTC：两位知名投资人研究同一次下跌，48 小时内做了相反交易。链接标题写 Burry 在 Cathie Wood 卖出 4,800 万美元之后押注英伟达：[相反交易](https://x.com/TheStreet/status/2137058444242759758)。4,800 万美元是标题口径。Burry 本人这个窗口没有重写买入英伟达。Cathie Wood 本人这个窗口没有原创。The Street 周日 07:30 UTC：一个绿色交易日没有消除更深的疑虑，链接标题写 Cramer 把英伟达和 AMD 分开：[分开写](https://x.com/TheStreet/status/2137088630933844345)。Cramer 本人这个窗口没有原创。上一份英伟达比丑闻前低 24%，这个窗口没有重发，也不要补美元价格。

其他被点名的名字按帖留下。WOLF Financial 周六 12:40 UTC 的纳斯达克 100 年內涨幅：Moderna +751%、Sandisk +195%、Palo Alto +172%、美光 +166%、Fortinet +155%、AMD +125%：[年內涨幅](https://x.com/WOLF_Financial/status/2136804314052255970)。这些是年內统计，不是周末涨跌。The Street 周日 02:30 UTC：一个安静的担忧刚刚震动了一只正在上涨的赢家，链接标题写五星分析师重置 Sandisk 目标价，帖面没有数字：[Sandisk 目标价](https://x.com/TheStreet/status/2137013143859548247)。The Street 周六 18:00 UTC：甲骨文有 6,380 亿美元已签合同，未来六个月的一个现金目标可能决定股价，帖面没有股价：[甲骨文合同](https://x.com/TheStreet/status/2136884832600772911)。6,380 亿是合同额，不是市值。The Information 周六 19:30 UTC：评级机构对 SpaceX 一笔 440 亿美元英伟达芯片交易的看法仍不一致：[440 亿芯片交易](https://x.com/theinformation/status/2136907409004113949)。440 亿是上一份已经分开写过的交易，这个窗口没有改成已确认结算。MarketWatch 周六 20:27 UTC：Jefferies 认为 SpaceX 的大额开支是重新带动电力股的关键：[电力股](https://x.com/MarketWatch/status/2136921773710979198)。The Street 周六 22:00 UTC：美银对 SpaceX 下一步的看法，帖面没有目标价。链接标题写美银下调 SpaceX 股票预测：[美银下调](https://x.com/TheStreet/status/2136945202778509542)。The Street 周日 06:00 UTC：一份新的 SEC 文件显示伯克希尔最新的航空投资，链接标题写达美航空，并写股价下跌 15%：[伯克希尔航空](https://x.com/TheStreet/status/2137065998918332883)。-15% 是标题口径，这个窗口没有找到达美的美元价格。Brian Feroldi 周六 15:00 UTC：SoFi 在 13 美元是普通生意、估值合理：[SoFi 13](https://x.com/BrianFeroldi/status/2136839452278313127)。周六 21:09 UTC：Airbnb 在 185 美元是扎实生意、估值偏好：[Airbnb 185](https://x.com/BrianFeroldi/status/2136932312290140177)。13 和 185 是他引用的价格，不是这个窗口的新收盘。Sawyer Merritt 周六 21:09 UTC：到下周末，特斯拉将至少向非员工私人客户交付四辆 Cybercab。Robotaxi 车队已经接近 Waymo 的一半：[四辆 Cybercab](https://x.com/SawyerMerritt/status/2136932457563738126)。上一份写过去 90 天车队从 Waymo 的 15% 长到大约 50%。“接近一半”和“大约 50%”按帖留下。

## 油价没有新的结算，船讯没有收成一种状态

上一份的周四结算继续分开：WTI 80.93，布伦特 90.80。这个窗口没有找到新的 WTI 或布伦特结算帖。周六和周日现金商品也没有给出新的官方结算。

油价标题按帖留下。MarketWatch 周六 21:57 UTC：美国柴油零售价回落，汽油和柴油库存上升。链接标题写柴油跌破每加仑 5 美元，是夏季以来第一次：[柴油低于 5 美元](https://x.com/MarketWatch/status/2136944405713953013)。5 美元是链接标题，帖面正文没有这个数字。上一份 Investing.com 已经写过柴油跌破 5 美元。这个窗口是 MarketWatch 的重述，不是新的原油结算。零对冲周六 12:20 UTC：美国导弹短缺把油价压在 150 美元下方，帖面没有现价：[150 美元下方](https://x.com/zerohedge/status/2136799229779578896)。150 美元是标题里的上限写法，不是现价。彭博商业周六 15:06 UTC：厄瓜多尔国家石油公司周五暂停该国最大炼厂，原因是厄尔尼诺洪水：[厄瓜多尔炼厂](https://x.com/business/status/2136840976563871923)。线外 WOLF 周六 14:09 UTC：原油供应恢复之后，炼油可能还要 6 到 7 个月才能回到正常：[炼油 6 到 7 个月](https://x.com/WOLF_Financial/status/2136826634602737881)。

船讯按地点留下。DeItaone 周六 11:06 UTC：伊朗军方说周六有四艘油轮在霍尔木兹海峡附近触雷起火，来源是国家媒体：[四艘触雷](https://x.com/DeItaone/status/2136780797038518575)。Investing.com 周六 12:16 UTC 转述同一句：[Investing.com 四艘](https://x.com/Investingcom/status/2136798229555470467)。First Squawk 周六 11:27 UTC：伊朗革命卫队海军说，两艘不服从的油轮今早在霍尔木兹海峡以西触雷爆炸：[两艘以西](https://x.com/FirstSquawk/status/2136785946792378818)。Hanke 周六 19:02 UTC：就实际效果而言，霍尔木兹海峡仍然危险，并且功能上关闭：[功能上关闭](https://x.com/steve_hanke/status/2136900535169278296)。“四艘”、“两艘以西”、“功能上关闭”，按帖留下。上一份周六清晨的“一艘在海峡以东触雷”，不在这个窗口里改写。不要把四艘、两艘和上一份的一艘加成一个总数，也不要把“功能上关闭”写成海峡已经正式封锁或已经重开。

古巴是另一组地缘句子，不是已经发生的油价或股指反应。CNBC 周六 16:57 UTC：美国海军军舰出现在古巴附近，打击担忧上升：[军舰](https://x.com/CNBC/status/2136868965741736180)。Kobeissi 周六 18:14 UTC：美国向佛罗里达部署了十几架以上加油机，特朗普在权衡对古巴的“军事行动”：[加油机](https://x.com/KobeissiLetter/status/2136888333326266739)。unusual_whales 周日 06:14 UTC：过去一天美军把至少 22 架加油机从全国调到佛罗里达：[22 架](https://x.com/unusual_whales/status/2137069466097680406)。Kobeissi 周日 02:01 UTC：美国和多米尼加扣下一船运往古巴的 70,200 加仑柴油：[扣柴油](https://x.com/KobeissiLetter/status/2137005984522358821)。unusual_whales 周日 03:57 UTC 写同一船，并写价值大约 51.6 万美元：[51.6 万](https://x.com/unusual_whales/status/2137035186034626878)。“十几架”、“至少 22 架”，按帖留下。Stocktwits 把潜在的古巴战争写成圣诞老人行情的逆风。这些都不是已经发生的现金价格。

## 利率、黄金、比特币和已经公布的其他数字

利率和通胀句子继续并列。Kobeissi 周六 15:55 UTC：达拉斯联储截尾均值 PCE 里，11 月有 56% 的商品和服务同比涨幅至少 3%，2023 年中以来最高。他说底层通胀在朝错误方向走：[56% 涨超 3%](https://x.com/KobeissiLetter/status/2136853291942510679)。56% 是占比，不是核心 PCE 同比。上一份的核心 PCE 3.4% 这个窗口没有重发。Nick Timiraos 周六 14:05 UTC：美联储 2027 年面对的通胀风险不在劳动力市场，而在产品市场。如果企业继续提价，通胀可能停在靠近 3% 而不是 2%：[靠近 3%](https://x.com/NickTimiraos/status/2136825735897612674)。Bianco 周六 13:15 UTC：商品通胀将重新变成真正的通胀，2% 也许已经是偏乐观的一边：[商品通胀](https://x.com/biancoresearch/status/2136813065312018730)。unusual_whales 周六 18:01 UTC：美国首席财务官预期 2027 年提价 4.4%，年初时的预期是 3.6%：[CFO 4.4%](https://x.com/unusual_whales/status/2136885000888803622)。MarketWatch 周六 18:52 UTC：美联储转向鸽派的时间会早于市场想法，这对贵金属偏多：[鸽派更早](https://x.com/MarketWatch/status/2136897879511887943)。线外 Robin Brooks 周日 09:59 UTC：2026 年的全球债市冲击还没有结束。法国 10 年期对 10 年远期收益率在圣诞前收到 2026 年高点：[法国远期](https://x.com/robin_j_brooks/status/2137126326104621367)。MarketWatch 周六 21:04 UTC：利率几个月来停在窄幅区间、高于 7%。链接标题写抵押贷款利率：[房贷 7% 上方](https://x.com/MarketWatch/status/2136931062404035023)。4.4%、靠近 3%、7% 上方，按帖留下。上一份的收益率综述 5.03%、有效联邦基金利率 4.14%，这个窗口没有重发。

日历按帖留下。WOLF 写纳斯达克 100 今年只剩 4 个交易日。12 月 28 日现金才重新开盘。这个窗口没有新的美国 PCE、非农或 CPI 发布帖。Kobeissi 周六 22:54 UTC：美国 M2 11 月增加 910 亿美元，到创纪录的 23.62 万亿美元，同比 +6.2%：[M2 23.62 万亿](https://x.com/KobeissiLetter/status/2136958941519052909)。周六 20:10 UTC：美国联邦债务四季度至今增加 6,930 亿美元，到创纪录的 40.87 万亿美元：[债务 40.87 万亿](https://x.com/KobeissiLetter/status/2136917535555547434)。周六 14:53 UTC：中国投资者 2026 年前 10 个月买入美国股票 120 亿美元，持仓 10 月为 3,960 亿美元；同期中国持有的美国国债减少 1,260 亿美元，到 5,590 亿美元：[中国买美股](https://x.com/KobeissiLetter/status/2136837891141541895)。

中国数据按帖留下，都不是美股价格。路透周日 01:50 UTC：中国 1 到 11 月工业利润增长 14.8%：[利润 +14.8%](https://x.com/Reuters/status/2137003055484670048)。彭博商业周日 02:57 UTC 写同一组数字。链接标题写需求仍来自人工智能：[彭博 14.8%](https://x.com/business/status/2137019904767242440)。路透周日 06:00 UTC：中国 11 月工业利润增速降到三个月低点，需求仍弱：[三个月低点](https://x.com/Reuters/status/2137065987417461139)。《华尔街日报》周日 01:59 UTC：中国 11 月工业利润增长放缓：[WSJ 放缓](https://x.com/WSJ/status/2137005308710994415)。1 到 11 月的 14.8% 和“11 月放缓”按帖留下，不要收成同一个月的增速。Fortune 周六 23:06 UTC：中国 10 年期收益率上周跌破 1.5%，2000 年以来第一次：[中国 10 年破 1.5%](https://x.com/FortuneMagazine/status/2136961759495754205)。

黄金按帖留下。unusual_whales 周六 15:01 UTC：瑞银看 2027 年黄金在 3,500 到 6,000 美元之间，取决于情景。白银区间是 50 到 120 美元：[瑞银区间](https://x.com/unusual_whales/status/2136839703915639231)。线外 Barchart 周日 02:50 UTC：瑞银预计黄金明年年底到 5,000 美元，最高可能到 6,000 美元：[5,000 到 6,000](https://x.com/Barchart/status/2137018359921115218)。3,500、5,000、6,000 是预期，不是现价。上一份瑞银黄金支撑大约 3,500 美元，这个窗口改成了区间下限，不要写成现价已经到 3,500。Kobeissi 周六 17:00 UTC：实物黄金 ETF GLD 相对 20 年以上国债 ETF TLT 的比率降到 4.17，接近 2025 年 10 月以来最低。1 月 29 日高点以来，GLD 下跌 33%，TLT 下跌 9.1%：[GLD 对 TLT](https://x.com/KobeissiLetter/status/2136869664907022775)。-33% 是 1 月高点以来的 GLD 跌幅。上一份写黄金 2026 年至今下跌 15.9%，两句不要收成同一个跌幅。这个窗口没有找到新的黄金美元现价。上一份周四的 3,639.41 不要被这些句子改写。

比特币按帖留下。Investing.com 周六 15:41 UTC：比特币周末交易回落，圣诞反弹停滞，12 月有望下跌 17%：[12 月 -17%](https://x.com/Investingcom/status/2136849782651957639)。-17% 是月度路径，帖面没有美元价格。上一份线外 Barchart 写比特币回到 50,000，这个窗口没有重发，也不要把 -17% 写成已经收在某个美元价。The Street 周日 03:00 UTC：Jake Paul 说明为什么卖掉全部比特币，帖面没有价格：[卖掉比特币](https://x.com/TheStreet/status/2137020720978751958)。Fox Business 周日 04:30 UTC：Coinbase 说黑客利用平台漏洞偷走“一小笔”公司现金：[Coinbase 漏洞](https://x.com/FoxBusiness/status/2137043312322216193)。上一份写 8,600 万美元转入 40 个钱包，这个窗口的“一小笔”不要改写上一份的金额。

其他句子按帖留下。彭博商业周日 07:39 UTC：胡塞武装周六对利雅得的袭击造成两人死亡、二十多人受伤：[利雅得遇袭](https://x.com/business/status/2137090873686982797)。First Squawk 周六 11:29 UTC：沙特领导的联军说拦截了一枚瞄准利雅得的巡航导弹：[拦截导弹](https://x.com/FirstSquawk/status/2136786437085483425)。经济学人周日 05:20 UTC：伊朗战争表明，中国实际上可以在许多个月里单独稳定全球石油市场：[中国稳油市](https://x.com/TheEconomist/status/2137055900074390014)。这是评论口径，不是新的原油结算。Bessent 周六 17:42 UTC：2027 年 1 月 1 日起欧盟将全面禁止俄罗斯液化天然气，改用美国供应：[俄气禁令](https://x.com/SecScottBessent/status/2136880357995593995)。这是天然气句子，不是霍尔木兹已经重开。

## 要盯住的五件事

1. **周六和周日现金都不开。** 能引用的最近收盘仍是上一份的周四非官方 7,426.32 / 25,175.44 / 50,491.62。这个窗口没有新的美股期货百分比。StockMKTNewz 复述上周四个现金日的标普涨跌。WOLF 写纳斯达克 100 今年只剩 4 个交易日。下一个现金日是 12 月 28 日。周日晚间期货不在这个窗口里。
2. **圣诞老人行情没有收成一个方向。** MarketWatch 写圣诞老人阶段开始。Stocktwits 写圣诞老人试图在一串逆风里送出上涨。Bespoke 写大型股 ETF 在圣诞前夕重新站上 50 日均线，QQQ 高于 50 日最多。金融时报写价值股以几十年来最大优势跑赢成长股。《华尔街日报》写大型科技重新回到顶部。
3. **芯片法案这个窗口仍没有新的签字帖。** 样本账号没有重发“将签署”，也没有发出已经签字的帖。Stocktwits 把对华人工智能芯片销售禁令写成逆风。中国商务部完成两项对美贸易调查，结果未公布，没有宣布报复。Anthropic 被写成 2.100 万亿美元。英伟达只有没有美元价格的标题。
4. **油价没有新结算，船讯没有收成一套。** 周四结算仍是 WTI 80.93、布伦特 90.80。MarketWatch 帖面写柴油零售价回落，链接标题写跌破每加仑 5 美元。伊朗军方写四艘油轮触雷，革命卫队写两艘在海峡以西爆炸。Hanke 仍写功能上关闭。不要和上一份的一艘加成一个总数。
5. **利率、黄金和比特币都还是几句并列。** 截尾均值 PCE 里 56% 的项目涨超 3%。Timiraos 写通胀可能靠近 3%。瑞银黄金区间 3,500 到 6,000 美元。比特币 12 月有望下跌 17%，没有美元价格。古巴方向有军舰、加油机和柴油扣押。12 月 28 日现金才重新开盘。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周六和周日现金不开。周末标题、年度统计和盘后链接都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 仍是周四收盘 | 标普、纳指、道指 | 这个窗口没有新收盘。上一份非官方 7,426.32 / 25,175.44 / 50,491.62 不改写 | [上周复述](https://x.com/StockMKTNewz/status/2136824343569301653) |
| 站上均线，线外 | 大型股 ETF、QQQ | 圣诞前夕重新站上 50 日。QQQ 高于 50 日最多 | [站上 50 日](https://x.com/bespokeinvest/status/2136831295384682986) |
| 季节性 | 圣诞老人行情 | 阶段开始。另一帖写试图在逆风里送出上涨 | [圣诞阶段开始](https://x.com/MarketWatch/status/2136990197858390240) |
| 风格 | 价值股、成长股 | 价值股以几十年来最大优势跑赢成长股。没有百分比 | [价值跑赢](https://x.com/FT/status/2137059153927373310) |
| 调查完成 | 中美贸易 | 两项调查完成，结果未公布，没有宣布报复 | [调查完成](https://x.com/DeItaone/status/2137128213033730453) |
| 禁令写法 | 芯片 | Stocktwits 写成对华人工智能芯片销售禁令。这个窗口没有签字帖 | [圣诞老人逆风](https://x.com/Stocktwits/status/2136921869341376799) |
| 市值 | ANT | 2.100 万亿美元。不是美元收盘价 | [2.100 万亿](https://x.com/TrendSpider/status/2137016870029152516) |
| 无美元价 | NVDA | 链接标题写从市值第一掉下来。信号复盘抓住 84% 跌幅。没有美元价格 | [掉下市值第一](https://x.com/MarketWatch/status/2136909457728634897) |
| 年內涨幅，线外 | MU、AMD、SNDK | 美光 +166%，AMD +125%，Sandisk +195%。不是周末涨跌 | [年內涨幅](https://x.com/WOLF_Financial/status/2136804314052255970) |
| 合同额 | ORCL | 已签合同 6,380 亿美元。没有股价 | [甲骨文合同](https://x.com/TheStreet/status/2136884832600772911) |
| 估值句子 | SOFI、ABNB | SoFi 13 美元估值合理。Airbnb 185 美元估值偏好 | [SoFi 13](https://x.com/BrianFeroldi/status/2136839452278313127) |
| 柴油 | 柴油 | 帖面写零售价回落。链接标题写跌破每加仑 5 美元。不是原油结算 | [柴油低于 5 美元](https://x.com/MarketWatch/status/2136944405713953013) |
| 船讯分开 | 霍尔木兹 | 四艘触雷、两艘以西爆炸。不要和上一份一艘相加 | [四艘触雷](https://x.com/DeItaone/status/2136780797038518575) |
| 功能关闭 | 霍尔木兹 | Hanke 仍写危险且功能上关闭 | [功能上关闭](https://x.com/steve_hanke/status/2136900535169278296) |
| 预期区间 | 黄金、白银 | 瑞银 2027 年黄金 3,500 到 6,000。不是现价 | [瑞银区间](https://x.com/unusual_whales/status/2136839703915639231) |
| 相对国债 | GLD、TLT | 比率 4.17。1 月高点以来 GLD -33% | [GLD 对 TLT](https://x.com/KobeissiLetter/status/2136869664907022775) |
| 月度路径 | 比特币 | 12 月有望下跌 17%。没有美元价格 | [12 月 -17%](https://x.com/Investingcom/status/2136849782651957639) |
| 通胀占比 | 截尾均值 PCE | 56% 的项目同比涨幅至少 3% | [56% 涨超 3%](https://x.com/KobeissiLetter/status/2136853291942510679) |
| 中国数据 | 工业利润 | 1 到 11 月 +14.8%。11 月增速三个月低点 | [利润 +14.8%](https://x.com/Reuters/status/2137003055484670048) |
| 地缘 | 古巴 | 军舰、至少 22 架加油机、扣押柴油。不是股指反应 | [22 架](https://x.com/unusual_whales/status/2137069466097680406) |

7,426.32 仍是周四非官方收盘。+0.79% 是 StockMKTNewz 对上周现金日的复述。2.100 万亿是 Anthropic 市值。3,500 到 6,000 美元是黄金预期区间。-17% 是比特币 12 月路径。56% 是通胀项目占比。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周日清晨。现金休市。已经写下来的锚是：没有新的美股收盘；圣诞老人行情有几套句子；芯片法案仍没有新的签字帖；Anthropic 和英伟达的价格按帖分开；油价没有新结算；船讯没有收成一种状态。

**7,426.32 会不会被写成周六或周日收盘，4 个交易日会不会被写成行情已经走完。** 触发器是上一份周四收盘、StockMKTNewz 的上周复述、WOLF 的只剩 4 天、MarketWatch 的圣诞阶段开始，仍然分开。它失败的条件，是有人把周末复述写成新的现金收盘，或者把“阶段开始”写成周日已经出现上涨。

**站上 50 日会不会被写成圣诞老人行情已经确认，价值跑赢会不会被写成成长股已经结束。** 触发器是 Bespoke 的 50 日、QQQ 离均线最远、TrendSpider 的云层散开、金融时报的价值跑赢、《华尔街日报》的大型科技回到顶部，仍然并列。它失败的条件，是有人把站上 50 日写成行情已经确认，或者把价值跑赢写成大型科技周末已经转跌。

**2.100 万亿会不会写成 Anthropic 收盘价，英伟达的 84% 会不会被补成美元价。** 触发器是 2.100 万亿、上一份的 160 美元和 2.1 万亿、掉下市值第一、Keith 的 84%、没有数字的目标价标题，仍然按帖分开。它失败的条件，是有人把 2.100 万亿写成股价，把 84% 写成周末跌幅，或者给英伟达补一个帖面上没有的美元收盘价。

**80.93 会不会被柴油价格改写，四艘会不会和两艘、上一份一艘加成一个总数。** 触发器是周四结算、柴油低于 5 美元、150 美元下方、四艘触雷、两艘以西、功能上关闭，仍然分开。它失败的条件，是有人把柴油 5 美元写成原油结算，把几套艘数加成一个总数，或者把“功能上关闭”写成海峡已经正式封锁或已经重开。

**调查完成会不会被写成报复已经开始，3,500 美元会不会被写成黄金现价。** 触发器是调查完成、结果未公布、没有宣布报复、Stocktwits 的禁令写法、瑞银 3,500 到 6,000、GLD 高点以来 -33%、比特币 12 月 -17%，仍然分开。它失败的条件，是有人把“调查完成”写成“已经报复”，把 3,500 写成现价，或者把 -17% 写成比特币已经收在某个美元价。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 28 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周六和周日休市。周六和周日现金没有交易。周日晚间期货还没有开。

**开盘前只核对五样东西。** 指数是停在“没有新的美股收盘，周四点位仍分开”，还是有人把周末标题写成周六或周日收盘。位置是停在“大型股站上 50 日、圣诞老人行情几句并列”，还是被收成一个方向。芯片是停在“没有新的签字帖、调查完成但结果未公布、Anthropic 2.100 万亿、英伟达没有美元价”，还是被写成法案已经生效或报复已经开始。原油是停在“没有新结算、四艘和两艘分开”，还是被收成海峡已经关闭或已经重开。利率是停在“56% 的项目涨超 3%、黄金区间 3,500 到 6,000、比特币 12 月 -17%”，还是被收成一个现价。五样里，芯片法案这个窗口仍然没有新的签字帖。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：这个窗口没有新的美股收盘。革命卫队写两艘油轮在霍尔木兹以西触雷爆炸。高盛 2027 年股票名单被转述，没有点名。联军拦截瞄准利雅得的巡航导弹。
- StockMKTNewz：复述上周标普四个现金日涨跌。十大市值合计 28.21 万亿。
- Bespoke，线外：大型股 ETF 圣诞前夕重新站上 50 日。QQQ 高于 50 日最多。
- TrendSpider：QQQ 云层散开。Anthropic 2.100 万亿。英伟达开支标题，没有价格。
- WOLF Financial，线外：纳斯达克 100 只剩 4 个交易日。年內涨幅名单。炼油恢复可能要 6 到 7 个月。
- MarketWatch：圣诞老人阶段开始。英伟达和美光支撑标普利润。链接标题写 2027 年再涨 74 比 1。链接标题写柴油低于 5 美元。美联储可能更早转鸽。
- Stocktwits：圣诞老人试图在芯片禁令、伊朗、古巴、通胀等逆风里送出上涨。
- 金融时报：价值股以几十年来最大优势跑赢成长股。
- 《华尔街日报》市场账号：大型科技重新回到顶部，不要再叫七巨头。
- 零对冲：大摩 2027 主题。摩根大通 9,300 亿美元现金流缺口。油价被导弹短缺压在 150 美元下方。
- Burry 本人：把标普成分股分成 Leaders、Broken、Busted。没有写出买卖方向。
- The Street：英伟达、美光、Sandisk、SpaceX、达美的标题大多没有数字。Burry 与 Cathie 相反交易是标题口径。
- DeItaone：伊朗军方写四艘油轮触雷。中国商务部完成两项调查，没有宣布报复。
- Investing.com：转述四艘触雷。比特币 12 月有望下跌 17%。
- Kobeissi：中国买美股 120 亿。截尾均值 PCE 56%。GLD 对 TLT。M2 和联邦债务新高。古巴柴油和加油机。
- unusual_whales：瑞银黄金 3,500 到 6,000。CFO 2027 年提价 4.4%。Anthropic 代理 8 比 1。至少 22 架加油机调往佛罗里达。
- Nick Timiraos，线外：2027 年通胀风险在产品市场，可能靠近 3%。
- Bianco：商品通胀回来，2% 也许偏乐观。
- Hanke：霍尔木兹功能上关闭。
- Keith，线外：英伟达信号抓住 84% 的下跌。
- RedDog，线外：这个窗口没有新的标普点位。中国名字大多很难看。
- Barchart，线外：瑞银看黄金明年年底 5,000，最高可能 6,000。
- Brooks，线外：全球债市冲击没有结束。法国远期收益率在 2026 年高点。
- 路透、彭博：中国 1 到 11 月工业利润 +14.8%。11 月增速三个月低点。SK 海力士开始 HBM4E。
- SpotGamma，线外：这个窗口原创 0。
- 巴菲特、美联储、高盛、Liz Ann、Cathie、Cramer、El-Erian 这个窗口没有原创。德意志银行和 Downtown 时间线失败。Ackman 的 5 条不是美股点位。

**数据和交易日的顺序。** 12 月 28 日现金开盘前，先看有没有人把周末标题写成新的美股收盘，有没有人把 2.100 万亿写成 Anthropic 股价，有没有人把调查完成写成报复已经开始。周日晚间期货开出之后，才有这个窗口之后的第一组风险偏好读数。开盘后才看芯片法案有没有新的签字帖，以及圣诞老人行情窗口还剩几天。周六和周日休市。12 月 28 日是下一个现金日。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把周末复述写成新的美股收盘。不把 StockMKTNewz 的 +0.79% 改写成周四非官方涨幅。不把站上 50 日写成圣诞老人行情已经确认。不把 2.100 万亿写成 Anthropic 股价。不把上一份 160 美元改写成周末收盘。不给英伟达补美元价格。不把 84% 写成周末跌幅。不把柴油 5 美元写成原油结算。不把四艘、两艘和上一份一艘加成一个总数。不把 3,500 写成黄金现价。不把 -17% 写成比特币美元收盘价。不把 Stocktwits 的禁令写成这个窗口已经确认签字。不把调查完成写成报复已经执行。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Josh Allen、Rams、Werwulf、Communism、DJ Moore、Kwanzaa。结束时两边都是 Bengals、Anthony Richardson、Kwanzaa、Vikings、Snape、Harry Potter。开始和结束的名单里都没有美股代码。`Kwanzaa` 是节日词，样本帖没有把它写成美股行情。体育词和影视词也不是股票代码。

## 帖文索引

休市和位置：[上周复述](https://x.com/StockMKTNewz/status/2136824343569301653)、[只剩 4 天](https://x.com/WOLF_Financial/status/2136804314052255970)、[站上 50 日](https://x.com/bespokeinvest/status/2136831295384682986)、[QQQ 最远](https://x.com/bespokeinvest/status/2136831975684194466)、[圣诞阶段开始](https://x.com/MarketWatch/status/2136990197858390240)、[圣诞老人逆风](https://x.com/Stocktwits/status/2136921869341376799)、[价值跑赢](https://x.com/FT/status/2137059153927373310)。

芯片和 Anthropic：[调查完成](https://x.com/DeItaone/status/2137128213033730453)、[2.100 万亿](https://x.com/TrendSpider/status/2137016870029152516)、[掉下市值第一](https://x.com/MarketWatch/status/2136909457728634897)、[三类成分股](https://x.com/michaeljburry/status/2137066015817351596)、[HBM4E](https://x.com/Reuters/status/2136984184434332159)、[相反交易](https://x.com/TheStreet/status/2137058444242759758)。

原油和船讯：[柴油低于 5 美元](https://x.com/MarketWatch/status/2136944405713953013)、[150 美元下方](https://x.com/zerohedge/status/2136799229779578896)、[四艘触雷](https://x.com/DeItaone/status/2136780797038518575)、[两艘以西](https://x.com/FirstSquawk/status/2136785946792378818)、[功能上关闭](https://x.com/steve_hanke/status/2136900535169278296)、[22 架](https://x.com/unusual_whales/status/2137069466097680406)。

利率和商品：[56% 涨超 3%](https://x.com/KobeissiLetter/status/2136853291942510679)、[靠近 3%](https://x.com/NickTimiraos/status/2136825735897612674)、[瑞银区间](https://x.com/unusual_whales/status/2136839703915639231)、[GLD 对 TLT](https://x.com/KobeissiLetter/status/2136869664907022775)、[12 月 -17%](https://x.com/Investingcom/status/2136849782651957639)、[利润 +14.8%](https://x.com/Reuters/status/2137003055484670048)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-27 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 149 条、经济学人 100 条、The Street 48 条、彭博商业 62 条、零对冲 39 条，是读穿窗口后的计数。First Squawk 线外补抓后的原创是 83。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。沃伦·巴菲特的 0 是这次时间线可读但窗口内没有原创。美联储、高盛、Liz Ann、Cathie、Cramer、El-Erian 的 0 是可见时间线早于窗口，或窗口内没有原创。Ackman 的 5 条不是美股点位。Burry 的 1 条是标普成分股分类。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Hedgeye、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,468,862 | 149 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,359,495 | 100 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,296,179 | 27 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,439 | 20 |
| 5 | [@business](https://x.com/business) | 10,519,362 | 62 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,619,704 | 0 |
| 7 | [@FT](https://x.com/FT) | 7,157,565 | 16 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,282,448 | 10 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,359,109 | 18 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,749,650 | 2 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,661,738 | 22 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,472,547 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,218 | 15 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,450,590 | 2 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,441,948 | 39 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,179,598 | 5 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,067,691 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,827,776 | 9 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,639,526 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,599,319 | 0 |
| 21 | [@chamath](https://x.com/chamath) | 2,552,246 | 2 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,453,473 | 4 |
| 23 | [@BW](https://x.com/BW) | 2,288,105 | 1 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,319 | 31 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,470 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,966 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,098,437 | 1 |
| 28 | [@markets](https://x.com/markets) | 2,042,627 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,997,700 | 6 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,815,806 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,813,757 | 2 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,883 | 2 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,734,869 | 3 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,005 | 0 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,362 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,661,213 | 13 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,623,302 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,557,631 | 4 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,528,791 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,484,041 | 1 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,398,845 | 0 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,393,128 | 3 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,384,957 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,296,801 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,245,621 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,796 | 48 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,204,071 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,201,320 | 2 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,033 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,181,577 | 6 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,208 | 4 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,031 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,167,669 | 9 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,602 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,562 | 0 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,125,863 | 0 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,514 | 14 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,841 | 1 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,525 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,241 | 2 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,218 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,040,549 | 40 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,023,383 | 1 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,177 | 7 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,053 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,253 | 6 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 927,364 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 918,787 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,103 | 0 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 898,342 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,468 | 0 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,572 | 2 |
| 73 | [@axios](https://x.com/axios) | 871,472 | 6 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,086 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,473 | 10 |
| 76 | [@Citi](https://x.com/Citi) | 852,342 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,268 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,579 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 838,174 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,088 | 1 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,053 | 0 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,519 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,077 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,454 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 792,988 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,017 | 2 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,867 | 0 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,783 | 2 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,164 | 0 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 752,884 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,674 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,644 | 12 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,861 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,405 | 8 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,228 | 1 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 673,091 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 651,766 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,566 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,844 | 1 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,871 | 4 |
