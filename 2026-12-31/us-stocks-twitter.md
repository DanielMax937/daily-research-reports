# 美股 Twitter 观点日报 · 2026-12-31

美东周四现金还没开。抓取结束时是美东周四清晨，周三现金已经收过。能分开引用的是：周三开盘、盘中和收盘的几套写法、鹰派美联储纪要、芯片和网络安全的收盘地图、伊朗打击传闻和霍尔木兹船讯、铜关税、原油结算和周四油价、黄金和 10 年期的几套报价，以及今天还没公布的初请失业金。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-31**。触发时刻约 10:01 UTC。时间线写到 **约 11:02 UTC（北京时间 19:02，美东周四 6:02）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-30 11:10 UTC** 接到这次结束。它覆盖美东周三现金全天、收盘、盘后，以及周四现金开盘以前。周四现金要到美东 9:30 才开。周四是 2026 年最后一个交易日。周五 1 月 1 日休市。周四期货、盘前和周三收盘分开写。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次可以读，随后又间歇 404 或 500。必须带浏览器 User-Agent，并加 `?_={ns}`，`Connection: close`。空的 404 或 500 要原请求重试。分页参数是 URL 编码的 `cursor.bottom`。时间线不是严格倒序，最老一条早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503。`/2/trends` 和美国地区 `id=23424977` 开始是空列表。结束时两边都是 Happy New Year's Eve、BANGKOK、per cnn、Good Thursday、Communist Control Act of 1954、Heisman。见文末。
- 路透补抓后原创 220 条，状态是部分完成，220 是下限。彭博商业补抓后 190 条，也是下限。经济学人 128 条。零对冲 105 条。The Street 补抓后 74 条。金融时报 58 条。CNBC 第一次不完整，重试后读穿，原创 48 条。南华早报 47 条。Investing.com 40 条。《华尔街日报》36 条。unusual_whales 第一次失败，重试后读穿，原创 35 条。StockMKTNewz 30 条。FinancialJuice 读穿后 77 条。DeItaone 窗口内 6 条。First Squawk 线外读穿后原创 183 条，补抓状态是部分完成，183 按合并后的窗口原创留下。德意志银行时间线失败，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。LiveSquawk 可见时间线最新帖早于窗口，窗口内 0 不是确认沉默。BBC Business 可见时间线仍停在 2024 年。CNN Business 仍停在更早年份。CNBCnow 仍停在 2024 年。沃伦·巴菲特可见时间线仍停在更早年份。Cathie Wood、高盛、Liz Ann Sonders、Charlie Bilello 的可见时间线最新帖都早于窗口，或窗口内没有原创。美联储这个窗口有 1 条原创，是 12 月 8 日至 9 日会议纪要链接。Michael Burry 本人这个窗口有 1 条原创，是音乐视频，没有买卖方向。Bill Ackman 窗口内 6 条，没有点位。Luke Gromen 窗口内 1 条，有黄金死亡交叉和标普死亡交叉的句子，没有指数点位。Gary Black 线外窗口内 1 条，是周四盘前。hmeisler 资料页是停用。JoeWeisenthal、BloombergMarkets 的资料页重试后仍失败。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-30 相同，没有对调。截止仍是 Eric Balchunas（623,803）。Morning Brew（594,960）仍在其下。Barchart（591,689）仍在线外。线外 `@garyblack00`（589,732）仍在 `@opinion`（588,886）前面。First Squawk（586,565）仍在线外。Cboe（578,356）更低。排序不代表预测准确度。66 个前 100 账号在窗口内有原创。

## 周三现金已经收过，周四现金还没开

上一份留下的周二收盘继续分开。线外 RedDog 周二收盘铃仍是标普 7,393.40、纳斯达克综合指数 24,936.33、道指 50,455.94。SPY 736.27，QQQ 674.72，SMH 444.03。这些都不是周三的新价格。

周三开盘按帖留下。线外 First Squawk 周三 14:31 UTC：标普涨 5.83 点，或 0.08%，到 7,399.23。纳斯达克涨 52.92 点，或 0.21%，到 24,989.25。道指跌 18.27 点，或 0.04%，到 50,437.67：[周三开盘](https://x.com/FirstSquawk/status/2138281899567284599)。点数加回去对上上一份 RedDog 的周二收盘。线外 FinancialJuice 开盘失衡：标普 -1,000 万，纳斯达克 100 -800 万，道指 -300 万，七巨头 -300 万：[开盘失衡](https://x.com/financialjuice/status/2138283485890744385)。线外 First Squawk 周三 12:12 UTC：纳斯达克 100 期货涨到当日高点 0.5%：[期货高点](https://x.com/FirstSquawk/status/2138246726112989445)。Investing.com 周三 13:33 UTC：美国股指期货小幅走高，VIX 回落，投资者等待美联储纪要。帖面没有点位：[期货小幅走高](https://x.com/Investingcom/status/2138267117665280437)。零对冲周三 13:30 UTC 标题：期货持平，等待纪要，谷歌失窃抬升网络安全股，油价下滑：[期货持平](https://x.com/zerohedge/status/2138266397889208729)。这些开盘和盘前句子都不是收盘。

周三盘中按帖留下。线外 First Squawk 周三 16:16 UTC：标普和纳斯达克 100 跌 0.5%：[盘中跌 0.5%](https://x.com/FirstSquawk/status/2138308330485645357)。周三 17:54 UTC：标普和纳斯达克 100 跌幅扩大到最多 0.9%：[盘中最多 0.9%](https://x.com/FirstSquawk/status/2138333010156298666)。Investing.com 周三 18:00 UTC：道指跌超 400 点，纳斯达克跌 1%，科技股走弱。帖面没有收盘点位：[道指跌超 400](https://x.com/Investingcom/status/2138334309048090723)。路透周三 16:50 UTC：华尔街交投清淡，大型科技和芯片股在纪要前反复：[交投清淡](https://x.com/Reuters/status/2138316734658429049)。路透周三 19:49 UTC：美国股市周三下午下跌，SpaceX 秘密使用 Anthropic 模型的报道让人工智能交易的持续性再次受到质疑，投资者同时消化美联储纪要：[周三下午下跌](https://x.com/Reuters/status/2138361868225757293)。线外 First Squawk 周三 19:10 UTC：纪要后美股维持跌幅，标普跌 0.96%：[纪要后 0.96%](https://x.com/FirstSquawk/status/2138352103341125689)。线外 RedDog 周三 19:34 UTC 午盘：SPY 727.73，区间 727.23 到 736.98，低于周二收盘 736.27，较高点低 6.9%。QQQ 666.51，区间 665.87 到 677.92。SMH 435.04，区间 434.90 到 447.84。芝加哥 PMI 53.9，对照预期 56.2。10 年期大约 5.05% 到 5.08%：[周三午盘](https://x.com/RedDogT3/status/2138358117184524302)。727.73、666.51、435.04 是午盘位置，不是收盘。线外 SpotGamma 周三 19:34 UTC：标普跌破隐含一日波动低点 7,339，现在就在 7,300 看跌墙上方。HIRO 从 +4 亿美元转到 -17 亿美元。最显眼的行权价是 7,250。季末到期在周四：[7,339 和 7,300](https://x.com/spotgamma/status/2138358160960393264)。7,339、7,300、7,250 是期权位置，不是收盘点位。

周三收盘按帖留下。线外 First Squawk 周三 21:03 UTC：标普非官方收跌 61.76 点，或 0.84%，到 7,331.64：[标普收盘](https://x.com/FirstSquawk/status/2138380568287158382)。同一分钟：道指非官方收跌 494.98 点，或 0.98%，到 49,960.96：[道指收盘](https://x.com/FirstSquawk/status/2138380410262548647)。周三 21:04 UTC：纳斯达克非官方收跌 218.39 点，或 0.88%，到 24,717.95：[纳指收盘](https://x.com/FirstSquawk/status/2138380650919141780)。点数加回去对上上一份 RedDog 的周二收盘。线外 First Squawk 周三 21:23 UTC 综述：标普跌 0.8%，纳斯达克 100 跌 0.7%，道指跌 1%。英伟达跌 2.5%。10 年期几乎不变，在 5.06%。美元指数升 0.2%，靠近 21 个月高点：[收盘综述](https://x.com/FirstSquawk/status/2138385624260653087)。0.8%、0.7%、1% 是综述，7,331.64、24,717.95、49,960.96 是非官方收盘点位。纳斯达克 100 的 -0.7% 和综合指数的 -0.88% 分开。Kobeissi 周三 21:05 UTC：标普收跌 0.9%，市值蒸发 6,000 亿美元，年末获利了结：[标普 -0.9%](https://x.com/KobeissiLetter/status/2138380891735081305)。-0.9% 和 -0.84%、-0.8% 按帖留下。Investing.com 周三 21:06 UTC：道指跌近 500 点，VIX 上升，鹰派纪要后股市下跌：[道指近 500](https://x.com/Investingcom/status/2138381233218265574)。周三 23:41 UTC：华尔街因 SpaceX 和鹰派纪要收低，圣诞老人行情受到威胁。帖面没有点位：[收低标题](https://x.com/Investingcom/status/2138420177129943477)。《华尔街日报》市场账号周三 21:25 UTC：美国股市扩大跌幅，年末反弹希望消退。帖面没有点位：[反弹希望消退](https://x.com/WSJmarkets/status/2138385940510888297)。路透周四 00:55 UTC：美国股市下跌，SpaceX 秘密使用 Anthropic 模型的报道加深了对人工智能交易的怀疑，投资者同时权衡纪要：[股市下跌](https://x.com/Reuters/status/2138438738711920819)。线外 FinancialJuice 收盘失衡：标普 +47.02 亿，纳斯达克 100 +18.48 亿，道指 +17.19 亿，七巨头 +12.49 亿：[收盘失衡](https://x.com/financialjuice/status/2138377240823922789)。线外 RedDog 周四早报写 SPY 周三收 729.61，较高点低 6.7%，区间 726.93 到 736.98。QQQ 收 669.63，较高点低 12.2%。SMH 收 437.14，较高点低 34.9%：[周四早报](https://x.com/RedDogT3/status/2138579592147357861)。这个窗口没有找到线外 RedDog 的周三指数收盘点位。指数点位改引 First Squawk 非官方收盘。

收盘地图按帖留下。线外 WOLF 周三 21:32 UTC：多数股票收跌。网络安全连续第二天上涨，CrowdStrike +3.4%，Fortinet +3.3%，Palo Alto +3.0%。Abbott 领涨地图，+4.2%。英伟达 -2.5%，Meta -2.4%。拉姆研究跌幅最大，-3.0%：[WOLF 收盘](https://x.com/WOLF_Financial/status/2138387680274919640)。unusual_whales 周三 20:42 UTC：英伟达当天跌 2.7%。期权净看跌权利金 +840 万美元，净看涨权利金 -2,870 万美元：[NVDA -2.7%](https://x.com/unusual_whales/status/2138375292553167169)。-2.5% 和 -2.7% 按帖留下。线外 TrendSpider 周三 21:01 UTC：美光连续第八天下跌，是 2015 年以来最长连跌：[美光八连跌](https://x.com/TrendSpider/status/2138379982267449818)。周四 00:00 UTC：人工智能新云股当天受挫，TeraWulf -7.5%，IREN -10%，CoreWeave -5%：[新云股](https://x.com/TrendSpider/status/2138424912544944383)。StockMKTNewz 周三 20:23 UTC 列出当天一度创 52 周新高的名字，包括 Palantir、Palo Alto、Cloudflare、CrowdStrike 同类的网络安全股，以及 Visa、Cisco：[52 周新高](https://x.com/StockMKTNewz/status/2138371812610211978)。周三 20:43 UTC 列出当天一度创 52 周新低的名字，包括 Lennar、D.R. Horton、Zillow、百度：[52 周新低](https://x.com/StockMKTNewz/status/2138375376560636240)。没有收盘价的新高和新低名单，不补点位。StockMKTNewz 周三 15:46 UTC 和 19:55 UTC 分别写 Palantir、Palo Alto 当天创历史新高：[PLTR 新高](https://x.com/StockMKTNewz/status/2138300653890134524)、[PANW 新高](https://x.com/StockMKTNewz/status/2138363284550000688)。

周四清晨继续分开。线外 First Squawk 周四 04:32 UTC：标普期货跌 0.1%。同一帖写布伦特涨 3.7% 到 87.47，伦敦铜最多涨 8.5% 到每吨 13,029.50 美元，比特币涨近 5%，升破 51,000：[周四亚洲综述](https://x.com/FirstSquawk/status/2138493423707729955)。周四 08:55 UTC：标普和纳斯达克 100 期货跌幅扩大到 0.5%：[期货 -0.5%](https://x.com/FirstSquawk/status/2138559537057874407)。线外 RedDog 周四 10:14 UTC，截至美东 3:54：道指期货 -0.53%，标普期货 -0.50%，纳斯达克期货 -0.51%。同一帖写 SPY 盘前 727.22，QQQ 667.36，SMH 433.99。WTI 到 79.85，布伦特 87.85，10 年期 5.139%：[周四早报](https://x.com/RedDogT3/status/2138579592147357861)。线外 Gary 周四 10:32 UTC：美国股指期货跌 0.4%。10 年期升到 5.14%。布伦特涨 5.6% 到 89 美元。英伟达 -0.6%，博通 -0.9%。特斯拉 -0.4% 到 386 美元：[周四盘前](https://x.com/garyblack00/status/2138584150420369436)。CNBC 周三 23:07 UTC：股指期货持平，交易员走进 2026 年最后一个交易日。帖面没有百分比：[期货持平](https://x.com/CNBC/status/2138411808364917084)。《华尔街日报》市场账号周四 09:47 UTC：股指期货和国债走弱，油价在 2026 年最后一天上涨。帖面没有百分比：[期货走弱](https://x.com/WSJmarkets/status/2138572802726715861)。-0.1%、-0.5%、-0.53% / -0.50% / -0.51%、-0.4%、持平，都是期货或盘前，不是周四现金收盘。

亚洲和欧洲按帖留下。线外 First Squawk 周四 00:37 UTC：亚洲股市在清淡的年末交易中跌 0.1%。美股连续第三个交易日下跌：[亚洲 -0.1%](https://x.com/FirstSquawk/status/2138434217059262525)。《华尔街日报》市场账号周四 04:10 UTC：亚洲股市下跌，油价上涨，特朗普考虑对伊朗的打击：[亚洲下跌](https://x.com/WSJmarkets/status/2138487879441469718)。Investing.com 周四 10:23 UTC：亚太市场在 2026 年最后一个交易日多数收高。帖面没有点位：[亚太收高](https://x.com/Investingcom/status/2138581719896723748)。线外 RedDog 早报写日本和韩国今天休市，恒生周三上涨，韩国综合指数在最后一个交易日下跌。欧洲周三走高，斯托克 600 连续第九天上涨。线外 First Squawk 周四 08:05 UTC：法国 CAC 40 跌 0.45%，西班牙 IBEX 跌 0.46%：[欧洲盘中](https://x.com/FirstSquawk/status/2138547113168634223)。这些都不是美股价格。

位置按帖留下。线外 RedDog 周三 13:01 UTC：标普在到达 7,436 之后盘整。他看 7,376 是关键支撑，如果新年有新买盘，7,499 是上方阻力：[周三支撑](https://x.com/RedDogT3/status/2138259164027552248)。周三 14:19 UTC：SPY 从 688 涨到 740，连续七个交易日上涨。他希望守住 734。Blood 账户已经把在场资金降到大约 25%。即使回到 727，回撤也还浅。734 守住并越过 740，他能看到 750，再往上有 760。QQQ 先看 683，守住 672 比较容易留下波段。21 日均线大约 663。特斯拉看 379：[2027 第一周](https://x.com/RedDogT3/status/2138273109081747523)。周三 15:42 UTC：SPY 跌破昨天低点 734.55，触发一部分止损：[跌破 734.55](https://x.com/RedDogT3/status/2138299787334345013)。周四早报把 SPY 的参照改成：734.50 旗形跌破和 731.50 都没有守住，盘中跌穿 727 后收回。上方 740.37，再往上大约 750。QQQ 看 672.19、669、663.50、683.40。线外 TrendSpider 周四 01:30 UTC：英伟达第三次在十年里走到 200 周均线：[NVDA 200 周](https://x.com/TrendSpider/status/2138447549463740508)。没有美元价格的均线帖，不补点位。

## 纪要、芯片、人工智能和网络安全同时出现

纪要按帖留下。美联储周三 19:01 UTC 发了 12 月 8 日至 9 日会议纪要链接：[纪要链接](https://x.com/federalreserve/status/2138349777398256080)。线外 First Squawk 周三 19:02 UTC：全体与会者支持 12 月加息 25 个基点。几乎所有与会者认为，在基线展望下进一步加息可能合适。多数人认为朝 2% 通胀目标的进展已经停滞。少数人说，如果通胀不能令人信服地回到 2%，可能需要超过 25 个基点的加息：[纪要要点](https://x.com/FirstSquawk/status/2138350137336578144)。Kobeissi 周三 19:17 UTC：几乎所有官员认为 2027 年进一步加息可能合适。两名官员认为 12 月加 50 个基点有道理：[几乎所有官员](https://x.com/KobeissiLetter/status/2138353830999851290)。DeItaone 周三 13:22 UTC：市场定价 1 月再加息概率 85%，当时纪要还没公布：[纪要前 85%](https://x.com/DeItaone/status/2138264459793604733)。线外 WOLF 写同一组纪要，并写 Kalshi 交易员看 1 月再加息概率 87%。利率区间仍是 4% 到 4.25%：[Kalshi 87%](https://x.com/WOLF_Financial/status/2138350780579033307)。零对冲周三 20:14 UTC：纪要后利率决定概率几乎没变，1 月加息 25 个基点仍是 89% 的最可能结果，维持不变只有 12%：[89%](https://x.com/zerohedge/status/2138368249045926065)。线外 RedDog 午盘写 1 月加息概率超过 80%，2027 年大约再定价 60 个基点。El-Erian 周三 20:17 UTC：纪要里几乎没有迹象表明美联储会在 1 月停止加息。除非通胀路径和劳动力市场数据都出现有意义的变化，再加息仍是明确的基准情形：[暂停门槛很高](https://x.com/elerianm/status/2138368942515376141)。85%、87%、89%、超过 80%，按帖留下。MarketWatch 周三 16:43 UTC：Tom Lee 预计美联储 2027 年先回到中性，再开始放松。帖面没有点位：[Tom Lee 中性](https://x.com/MarketWatch/status/2138315061181460888)。这是他的预期，不是纪要结论。

芯片和人工智能句子按帖留下。StockMKTNewz 周三 13:27 UTC：彭博口径是，全面的美国芯片限制这个周末生效时，中国可能先采取小步骤报复，更大的反制留作备用：[周末生效](https://x.com/StockMKTNewz/status/2138265647855304976)。线外 First Squawk 周四 00:13 UTC：新的对华芯片出口限制 1 月 2 日生效时，中国可能先做有限报复，包括调整美国农产品采购和收紧关键材料出口：[1 月 2 日](https://x.com/FirstSquawk/status/2138428297612771337)。线外 RedDog 周四早报写芯片管制 1 月 1 日生效。“这个周末”、“1 月 2 日”、“1 月 1 日”，按帖留下。线外 First Squawk 周四 07:00 UTC：中国考虑用稀土出口限制回应特朗普的人工智能芯片限制：[稀土限制](https://x.com/FirstSquawk/status/2138530745639665774)。这是考虑中的回应，不是已经执行的禁令。路透周三 12:20 UTC：SK 海力士将向 ASML 购买价值 69 亿美元的 DUV 设备：[69 亿](https://x.com/Reuters/status/2138248790112936280)。StockMKTNewz 写将近 70 亿美元，总额 69.4 亿美元：[69.4 亿](https://x.com/StockMKTNewz/status/2138245920491733488)。Investing.com 写 70 亿美元：[70 亿](https://x.com/Investingcom/status/2138256961678323837)。线外 WOLF 也写 70 亿美元。69 亿、69.4 亿、70 亿按帖留下。Investing.com 周三 12:14 UTC：报道称甲骨文最多从博通获得 157 亿美元，用于 OpenAI 的 Jalapeño 芯片：[157 亿](https://x.com/Investingcom/status/2138247329756959078)。StockMKTNewz 写同一上限 157 亿。零对冲标题写成甲骨文向博通借款 157 亿美元。上一份的 160 亿这个窗口没有再作为主写法出现。

SpaceX 和 Anthropic 按帖留下。Investing.com 周三 16:08 UTC：《纽约时报》口径是 SpaceX 秘密使用 Anthropic 人工智能训练 Grok，Anthropic 上个月切断了 SpaceX 和特斯拉的模型访问：[时报口径](https://x.com/Investingcom/status/2138306349599449551)。StockMKTNewz 周三 18:21 UTC 转发马斯克帖：是他因为所谓“受污染数据”短暂切断了 SpaceX 和特斯拉对 Anthropic 的使用。对方没有切断他们。争议很快解决，访问在几天内恢复。特斯拉上周和 Anthropic 签了长期使用协议：[马斯克口径](https://x.com/StockMKTNewz/status/2138339608811258126)。“Anthropic 切断”和“马斯克自己切断”，按帖留下。StockMKTNewz 周三 15:25 UTC：Anthropic 在 Claude 桌面应用里秘密放入追踪代码，批评者称之为间谍软件。运行时间是 12 月 15 日到 27 日。Anthropic 说覆盖不到 10% 的免费和付费账户，没有读取聊天或文件，正在删除数据：[追踪代码](https://x.com/StockMKTNewz/status/2138295401434292245)。Ackman 周四 00:16 UTC 要求 Anthropic 解释为何在用户电脑上植入间谍软件。这是他的指责，不是价格。chamath 周三 19:07 UTC：Anthropic 需要证明这些软件没有把企业和政府用户的敏感数据带出去。这是他的判断，不是点位。

网络安全按帖留下。DeItaone 周三 12:02 UTC：OpenAI 和 Anthropic 模型发现的密码学弱点，正在加快转向后量子加密，并推动网络安全支出：[密码学弱点](https://x.com/DeItaone/status/2138244276840513886)。CNBC 周三 17:25 UTC：谷歌说 Gemini 失窃构成重大事件，但还没有说明原因。帖面没有百分比：[重大事件](https://x.com/CNBC/status/2138325698573992212)。unusual_whales 周三 15:57 UTC：谷歌说黑客利用员工凭证漏洞，在 12 月 24 日和 25 日偷走 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码：[Gemini 代码](https://x.com/unusual_whales/status/2138303346629112032)。WOLF 收盘写网络安全连续第二天上涨。MarketWatch 周三 23:24 UTC：Palo Alto 和 CrowdStrike 今年涨了三位数百分比，Okta 几乎涨了两倍。这是年度路径，不是周三涨幅：[年度网络安全](https://x.com/MarketWatch/status/2138415856686154196)。StockMKTNewz 周四 10:59 UTC 转发 Dan Ives：他预计网络安全 2027 年继续领涨科技，三个主题是保护智能体本身、后量子迁移、以及市场顶部的整合：[Ives 网络安全](https://x.com/StockMKTNewz/status/2138590964193054821)。

死亡交叉按帖留下。StockMKTNewz 周三 14:26 UTC：标普昨天出现 2025 年 4 月以来第一次死亡交叉。上一次几乎标在 2025 年回撤的底部。他同时写这个指标向后看，并不意味着现在已经见底：[死亡交叉向后看](https://x.com/StockMKTNewz/status/2138280642072682899)。Luke Gromen 周三 17:18 UTC：黄金在 2026 年 7 月 1 日出现死亡交叉，六个月后标普闪出两年来第一次死亡交叉：[黄金和标普死亡交叉](https://x.com/LukeGromen/status/2138323920054821260)。线外 Bespoke 周三 20:05 UTC：标普 200 日均线从 2025 年 5 月起连续 418 个交易日上升，是 1940 年以来第 11 长的连续上升：[200 日均线连升](https://x.com/bespokeinvest/status/2138365952056066548)。“上一次标出底部”、“向后看”、“200 日均线仍在上升”，按帖留下。

## 古巴后续、伊朗打击传闻和霍尔木兹船讯

古巴打击本身发生在更早的窗口。这个窗口继续留下后续句子。

古巴口径按帖留下。Investing.com 周三 12:32 UTC：特朗普说对“古巴独裁政权”的耐心不是无限的：[耐心不是无限](https://x.com/Investingcom/status/2138251842798719100)。线外 First Squawk 周三 12:50 UTC：古巴国家主席说美国打击之后他不会“向帝国下跪”：[不会下跪](https://x.com/FirstSquawk/status/2138256464951312414)。周三 16:49 UTC：古巴联合国代表说没有与美国进行谈判：[没有谈判](https://x.com/FirstSquawk/status/2138316667839246648)。周三 16:50 UTC：Soberon Guzman 说古巴不会在压力下与美国谈判：[不在压力下谈判](https://x.com/FirstSquawk/status/2138316696360550662)。Investing.com 周三 18:56 UTC 写同一组句子。线外 First Squawk 周三 17:39 UTC：特朗普暗示古巴领导层可能很快变化。官员尚未找到愿意与华盛顿合作的古巴领导人。鲁比奥据报和劳尔·卡斯特罗的孙子通过电话：[领导层变化](https://x.com/FirstSquawk/status/2138329226411663781)。unusual_whales 周三 23:43 UTC：CNN 口径是，近期中央情报局评估认为古巴自制无人机到不了美国本土：[无人机评估](https://x.com/unusual_whales/status/2138420777393570010)。路透周四 09:40 UTC：消息人士说，美国情报没有发现古巴正在开发特朗普所说的导弹：[没有发现导弹](https://x.com/Reuters/status/2138570895450915088)。路透周四 10:50 UTC：特朗普的古巴打击打开了新篇章，终局并不清楚：[终局不清楚](https://x.com/Reuters/status/2138588506842628416)。“耐心不是无限”、“没有谈判”、“不会下跪”、“终局不清楚”，按帖留下。

伊朗传闻按帖留下。彭博商业周四 04:33 UTC：《纽约时报》援引未具名的美国和以色列官员，特朗普正在考虑对伊朗发动新一轮重大打击：[考虑新打击](https://x.com/business/status/2138493614875402709)。unusual_whales 周四 01:34 UTC 写同一报道。零对冲周四 02:17 UTC 标题：油价跳涨，特朗普认真考虑对伊朗的重大新打击，距离轰炸古巴只隔两天：[油价跳涨](https://x.com/zerohedge/status/2138459424670773413)。路透周四 02:30 UTC：特朗普助手开会讨论伊朗下一步，也可能讨论古巴：[伊朗下一步](https://x.com/Reuters/status/2138462752989421984)。CNBC 周四 08:43 UTC：油价因特朗普考虑对伊朗重大新打击的报道上涨，有望录得五年来最大年度涨幅。帖面没有油价：[油价上涨标题](https://x.com/CNBC/status/2138556625786933693)。线外 First Squawk 周四 04:32 UTC 写同一报道，并写最终决定还没有做出。线外 FinancialJuice 周四 07:52 UTC：伊朗外长说伊朗比以往任何时候都更准备好战争：[更准备好战争](https://x.com/financialjuice/status/2138543887517995156)。周四 09:38 UTC：阿拉格齐说，如果美国愿意并且认真，结束战争的路径是存在的：[结束战争的路径](https://x.com/financialjuice/status/2138570417614766265)。彭博商业周四 09:30 UTC：以色列最高安全官员周四开会，担心与伊朗的战斗可能恢复：[以色列安全内阁](https://x.com/business/status/2138568371138376098)。“考虑打击”、“最终决定还没有做出”、“更准备好战争”、“结束战争的路径”，按帖留下。

船讯按帖留下。线外 First Squawk 周四 06:20 UTC：伊朗军方说，自周三 23:30 以来，七艘油轮在霍尔木兹海峡触雷后起火，官媒报道：[七艘触雷](https://x.com/FirstSquawk/status/2138520536762478637)。线外 FinancialJuice 写同一句。这是伊朗军方和官媒的说法。上一份的“四艘触雷”继续分开，不加成一个总数。彭博商业周三 16:21 UTC：尽管本月伊朗对油轮的袭击最猛烈，中东石油的隐蔽转运仍在扩大：[隐蔽转运](https://x.com/business/status/2138309403510018104)。

## 油价、铜、黄金、比特币和利率的几套写法

原油按时间留下。上一份的周二结算继续分开：WTI 78.93，布伦特 89.37。这个窗口有了周三结算。

线外 First Squawk 周三 19:32 UTC：WTI 原油期货结算 76.36 美元，跌 2.57 美元，或 3.26%：[WTI 结算](https://x.com/FirstSquawk/status/2138357698173563151)。周三 19:47 UTC：布伦特结算 87.03 美元，跌 2.34 美元，或 2.62%：[布伦特结算](https://x.com/FirstSquawk/status/2138361322396135482)。线外 FinancialJuice 写同一组 WTI 结算。收盘综述另写布伦特跌 2.6%，WTI 跌 2.3%，这是连续第五个交易日下跌。76.36 和综述 2.3% 按帖留下。Kobeissi 周三 14:49 UTC：美国油价跌破 77 美元，过去五个交易日跌 10%，较伊朗战争高点跌 36%：[跌破 77](https://x.com/KobeissiLetter/status/2138286423526736122)。跌破 77 是盘中，不是结算。

周三库存按帖留下。线外 First Squawk 周三 15:33 UTC：美国原油库存增加 496 万桶：[EIA +4.96M](https://x.com/FirstSquawk/status/2138297339509174361)。周三 15:49 UTC：四周平均原油产量升到纪录高位：[产量纪录](https://x.com/FirstSquawk/status/2138301410135757300)。《华尔街日报》市场账号周三 16:12 UTC：美国原油库存出现大幅周度增加。帖面没有桶数：[库存大增标题](https://x.com/WSJmarkets/status/2138307237923676203)。这个窗口没有找到 EIA 预期帖。不要补一个没有出现的预期数字。

周四油价继续分开。线外 First Squawk 周四 04:32 UTC：布伦特涨 3.7% 到 87.47。周四 09:07 UTC：布伦特涨超 5%，到 88.69 美元：[布伦特 88.69](https://x.com/FirstSquawk/status/2138562786859114619)。周四 10:21 UTC：布伦特涨 6%，到 89.42 美元：[布伦特 89.42](https://x.com/FirstSquawk/status/2138581214995075524)。路透周四 05:30 UTC：油价涨近 4%，此前有报道说美国在考虑新的伊朗打击：[涨近 4%](https://x.com/Reuters/status/2138508034896810164)。周四 09:35 UTC：油价涨 5%：[涨 5%](https://x.com/Reuters/status/2138569616599253388)。《华尔街日报》市场账号周四 08:11 UTC：油价涨超 4%：[涨超 4%](https://x.com/WSJmarkets/status/2138548495434850800)。Kobeissi 周四 10:10 UTC：美国油价涨 6%，升破 80 美元：[升破 80](https://x.com/KobeissiLetter/status/2138578526458843603)。线外 RedDog 早报写 WTI 79.85，布伦特 87.85。线外 Gary 写布伦特涨 5.6% 到 89 美元。线外 Keith 周四 10:34 UTC：油价出现 6% 的逆势反弹，此前从通胀周期高点跌了 27%：[Keith 油价 +6%](https://x.com/KeithMcCullough/status/2138584600138097141)。87.47、88.69、89.42、79.85、87.85、89 美元、升破 80，按帖留下。这些都不是新的结算。线外 WOLF 周四 10:56 UTC：油价今年上涨 46%，是 2021 年以来最好的一年：[油价今年 +46%](https://x.com/WOLF_Financial/status/2138590206747930647)。线外 TrendSpider 周三 20:00 UTC 写油价今年 +50%：[油价今年 +50%](https://x.com/TrendSpider/status/2138364507588014320)。+46% 和 +50% 按帖留下。

铜按帖留下。线外 First Squawk 周四 02:42 UTC：美国将对精炼铜征收 15% 关税，从 2027 年 1 月 1 日开始：[15% 关税](https://x.com/FirstSquawk/status/2138465677971456214)。同一分钟：特朗普计划从 2028 年 1 月 1 日起把精炼铜关税提高到 30%：[30% 关税](https://x.com/FirstSquawk/status/2138465703296704778)。周四 02:48 UTC：伦敦铜在关税公布后上涨 5%：[伦敦铜 +5%](https://x.com/FirstSquawk/status/2138467202043154773)。周四 03:18 UTC 综述：伦敦铜最多涨 8.1%，到每吨 12,974.50 美元，随后回到大约 12,788 美元：[最多 +8.1%](https://x.com/FirstSquawk/status/2138474741468180981)。周四 03:23 UTC：COMEX 铜期货因进口关税最多涨 18%：[COMEX +18%](https://x.com/FirstSquawk/status/2138476181687247235)。周四 04:32 UTC 另写伦敦铜最多涨 8.5%，到 13,029.50 美元。线外 Barchart 周四 06:06 UTC：铜价飙升 15%，有望录得历史上最大涨幅：[铜价飙升 15%](https://x.com/Barchart/status/2138517147332555106)。线外 RedDog 早报写自由港麦克莫兰、Ivanhoe Electric、哈德湾盘前各涨大约 11.7%。+5%、+8.1%、+8.5%、+18%、+15%、+11.7%，按帖留下。路透周四 11:00 UTC：特朗普对精炼铜进口征收 15% 关税：[路透铜关税](https://x.com/Reuters/status/2138591092845019164)。

黄金按帖留下。DeItaone 周三 13:22 UTC：黄金跌 0.4%，到每盎司 3,528.40 美元，为 11 月 25 日以来最低。美元靠近 22 个月高点。黄金今年跌超 17%：[3,528.40](https://x.com/DeItaone/status/2138264459793604733)。线外 First Squawk 周三 19:10 UTC：纪要后现货黄金跌 0.4%，到 3,527.53 美元：[3,527.53](https://x.com/FirstSquawk/status/2138352142511677922)。收盘综述另写黄金跌 0.7%，靠近 16 个月低点。线外 First Squawk 周四 03:02 UTC：现货黄金涨近 1%，到 3,558.83 美元：[3,558.83](https://x.com/FirstSquawk/status/2138470827272413598)。彭博商业周四 00:33 UTC：黄金有望录得 2013 年以来最大年度跌幅：[2013 年以来最差](https://x.com/business/status/2138433216591610275)。路透周四 04:30 UTC 写同一年度路径。线外 WOLF 写黄金今年跌 17%。线外 TrendSpider 写黄金今年 -18%。3,528.40、3,527.53、综述靠近 16 个月低点、3,558.83、跌超 17%、-17%、-18%，按帖留下。上一份周三清晨的 3,558 不要被这些报价改写成周三收盘。

比特币按帖留下。收盘综述写比特币涨 0.3%，到 48,246。以太坊涨 1.1%，到 1,557。Kobeissi 周四 00:29 UTC：比特币升破 50,000 美元，60 分钟内有 2.3 亿美元杠杆仓位被清算：[升破 50,000](https://x.com/KobeissiLetter/status/2138432352967598203)。StockMKTNewz 周四 00:40 UTC：比特币重新站上 50,000：[重新站上 50K](https://x.com/StockMKTNewz/status/2138435052165902588)。线外 Bespoke 周四 01:23 UTC：比特币大幅反弹，重新站上 51,000：[站上 51k](https://x.com/bespokeinvest/status/2138445983893827706)。零对冲周四 01:35 UTC：比特币升破 51,000，竞争开发者就量子修复达成一致：[升破 51,000](https://x.com/zerohedge/status/2138448852822733137)。线外 First Squawk 周四 09:08 UTC：加密相关股票盘前上涨，比特币涨 4.4%：[比特币 +4.4%](https://x.com/FirstSquawk/status/2138562810988966358)。线外 WOLF 写比特币今年跌 42%，是 2022 年以来最差。48,246、升破 50,000、站上 51,000、+4.4%、今年 -42%，按时间留下。

利率按帖留下。上一份周三清晨的 10 年期 5.08% 和 5.07% 继续分开。Investing.com 周三 14:20 UTC：10 年期有望录得 2001 年以来第一次在 5% 上方结束一年。2026 年开始时是 4.2%，现在是 5.07%：[5.07%](https://x.com/Investingcom/status/2138279116109402261)。收盘综述写 10 年期几乎不变，在 5.06%。线外 RedDog 午盘写大约 5.05% 到 5.08%。线外 FinancialJuice 周四 07:02 UTC：欧洲交易开始时，美国 10 年期收益率升 6 个基点，到 5.13%：[5.13%](https://x.com/financialjuice/status/2138531275694915685)。CNBC 周四 09:03 UTC：10 年期收益率升破 5.1%，油价因伊朗报道上涨。帖面没有更细的点位：[升破 5.1%](https://x.com/CNBC/status/2138561568321290347)。线外 RedDog 早报写 5.139%。线外 Gary 写升到 5.14%。线外 First Squawk 周四 10:33 UTC：美国国债基准收益率今年将收在 5% 上方，这是 2001 年以来第一次：[收在 5% 上方](https://x.com/FirstSquawk/status/2138584421486014623)。彭博商业周四 10:30 UTC 写同一年度路径。5.07%、5.06%、5.05% 到 5.08%、5.13%、升破 5.1%、5.139%、5.14%，按帖留下。Kobeissi 周三 17:00 UTC：30 年期收益率已经连续 10 个交易日收高，升到 5.48%：[30 年期 5.48%](https://x.com/KobeissiLetter/status/2138319218412253662)。线外 Barchart 周三 19:43 UTC：美元指数升到 107，为 2025 年 3 月以来第一次：[美元指数 107](https://x.com/Barchart/status/2138360370347569497)。周四 08:22 UTC：美元指数升到 2025 年 3 月以来最高：[美元指数新高](https://x.com/Barchart/status/2138551263025389581)。El-Erian 周三 13:40 UTC：美元指数当时在 107：[DXY 107](https://x.com/elerianm/status/2138269106528981131)。

## 周三数据、周四日历和被点名的其他名字

周三数据按帖留下。上一份写到抓取结束时芝加哥 PMI、EIA 库存和美联储纪要都还没有结果。这个窗口有了结果。

线外 First Squawk 周三 14:46 UTC：美国 12 月芝加哥商业晴雨表 53.9，预期 56.0：[芝加哥 PMI 56.0](https://x.com/FirstSquawk/status/2138285619390615630)。线外 FinancialJuice 写实际 53.9，预期 56，前值 57.4：[预期 56](https://x.com/financialjuice/status/2138285270361374974)。Investing.com 写 53.9，共识 56.2：[共识 56.2](https://x.com/Investingcom/status/2138285640663888351)。线外 RedDog 午盘也写预期 56.2。53.9、56.0、56、56.2、57.4，按帖留下。EIA 库存见上文。纪要见上文。

中国数据按帖留下。线外 First Squawk 周四 01:32 UTC：中国 12 月制造业 PMI 49.5，前值 49.4，预期 49.5。非制造业 PMI 50.0，前值 49.7，预期 49.7。综合 PMI 50.4，前值 50.0：[中国 PMI](https://x.com/FirstSquawk/status/2138448102537502956)。CNBC 周四 01:41 UTC：中国工厂活动连续第三个月收缩。帖面没有点位：[连续第三个月](https://x.com/CNBC/status/2138450511758065944)。彭博商业写同一标题。

周四日历按帖留下。线外 RedDog 早报写：每周初请失业金美东 8:30，共识靠近 190,000，前一周 181,000。这是今天唯一重要的预定数据。今天是完整的最后一个股票交易日。债市美东下午 2:00 提前收盘。周五 1 月 1 日休市。没有重大财报，交投清淡，分批进入，不要在强势里加仓。抓取结束时是美东周四 6:02，初请还没有结果帖。StockMKTNewz 周四 10:44 UTC：今天是 2026 年最后一个交易日：[最后交易日](https://x.com/StockMKTNewz/status/2138586964895105311)。线外 WOLF 写股票市场照常在美东下午 4:00 收盘，周五因元旦休市。

其他被点名的名字按帖留下。线外 First Squawk 收盘综述：特斯拉周三上涨 0.8%，但仍有望录得 2022 年以来第一次年度下跌。Snap 同意支付最多 5 亿美元，并增加安全措施，以了结 36 个以上美国州提出的儿童安全索赔。Investing.com 周三 13:27 UTC：花旗把美国银行目标价从 60 美元下调到 57 美元：[美银目标价 57](https://x.com/Investingcom/status/2138265656395207079)。线外 RedDog 早报：杰富瑞给予 SpaceX 买入评级，目标价 210 美元。罗森布拉特把 Shopify 目标价上调到 190 美元，把 Anthropic 上调到 165 美元，均为买入。华泰把 GE Vernova 下调到卖出，目标价从 975 美元降到 498 美元。StoneX 把 Palo Alto 从买入下调到持有。Freedom Broker 把百事下调到持有，目标价 147 美元。Kobeissi 周四 03:18 UTC：路透口径是特朗普已经签署立法，至少到 2042 年禁止中国汽车进入美国：[中国汽车禁令](https://x.com/KobeissiLetter/status/2138474834686324784)。CNBC 周四 05:12 UTC 写同一法案。线外 Bespoke 周三 18:05 UTC：大型科技今年表现分化。截至 12 月 29 日，苹果有望以 26% 的涨幅结束一年，英伟达跌幅最大，为 -24.9%：[苹果 +26%，英伟达 -24.9%](https://x.com/bespokeinvest/status/2138337237783675054)。这是截至 12 月 29 日的年度路径，不是周三涨跌。线外 WOLF 写芯片股今年上涨 34%，纳斯达克 100 上涨 9%，标普上涨 7%，道指上涨 4%。这些是进入最后交易日之前的年度路径。The Street 周四 11:00 UTC：Jed Ellerbroek 认为标普有 10% 到 15% 的上行空间，并正在买入亚马逊、Alphabet、微软、博通、高盛和嘉信：[10%–15% 上行](https://x.com/TheStreet/status/2138591066802544813)。这是他的预期，不是点位。线外 Barchart 周四 01:03 UTC：房地产投资者 Grant Cardone 警告标普最多可能下跌 80%：[最多下跌 80%](https://x.com/Barchart/status/2138440789285867689)。这是他的警告，不是预测共识。Kobeissi 周三 22:20 UTC：纳斯达克 100 ETF QQQ 的空头仓位升到流通股的 11%，为 2023 年以来最高。他认为年初出现空头回补的背景更有利：[QQQ 空头 11%](https://x.com/KobeissiLetter/status/2138399943987445855)。线外 Keith 继续写 Quad4：周三把英伟达写成从人工智能泡沫高点下跌 43%，把 DRAM 写成从 6 月高点下跌 52%。周四写台湾股市从人工智能泡沫高点下跌 22%。这些是他的周期路径，不是单日涨跌。线外 SpotGamma 周四 00:35 UTC：按收盘计算，标普在 7,330 的伽马是 -117 亿美元，在 7,250 是 -199 亿美元。周四收盘后这些都会消失：[收盘伽马](https://x.com/spotgamma/status/2138433801802170819)。

## 要盯住的五件事

1. **周四现金还没开。** 能引用的最近现金收盘点位是线外 First Squawk 周三非官方收盘 7,331.64 / 24,717.95 / 49,960.96。综述另写标普 -0.8%、纳斯达克 100 -0.7%、道指 -1%。Kobeissi 另写标普 -0.9%。周四 3:54 期货是 -0.50% / -0.51% / -0.53%。08:55 是标普和纳斯达克 100 期货 -0.5%。Gary 10:32 是期货 -0.4%。这些都是周四现金开盘前的价格。
2. **鹰派纪要和 1 月加息概率还要分开看。** 几乎所有官员认为进一步加息可能合适。两名官员看到 12 月加 50 个基点的道理。El-Erian 写暂停的门槛很高。1 月加息概率有纪要前 85%，以及纪要后的 87%、89%、超过 80%。Tom Lee 的 2027 年回到中性是另一套预期。
3. **芯片限制的生效日期还没有收成一天。** StockMKTNewz 写这个周末。First Squawk 写 1 月 2 日。RedDog 写 1 月 1 日。中国被写成可能先做有限报复，稀土限制仍是考虑中。英伟达周三有 -2.5% 和 -2.7% 两套。美光八连跌。网络安全收盘上涨。
4. **伊朗打击仍停在“考虑中”。** 时报和彭博写特朗普考虑新一轮重大打击。First Squawk 写最终决定还没有做出。伊朗外长一边说更准备好战争，一边说结束战争的路径存在。霍尔木兹七艘触雷是伊朗军方和官媒的说法，和上一份的四艘分开。
5. **油价、铜、黄金、利率和今天的数据还要分开看。** 周三结算 WTI 76.36、布伦特 87.03。周四另有布伦特 87.47、88.69、89.42、87.85、89 美元，以及 WTI 79.85、升破 80。铜有 +5%、+8.1%、+8.5%、COMEX +18%、Barchart +15%。黄金有 3,528.40、3,527.53、3,558.83。10 年期有 5.06%、5.07%、5.13%、5.139%、5.14%。今天 8:30 的初请失业金，抓取结束时还没有结果。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周四现金未开。期货、盘前、ETF、年度统计都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周三收盘，线外 | 标普、纳指、道指 | 7,331.64 / 24,717.95 / 49,960.96。综述另有 -0.8% / 纳指 100 -0.7% / -1%。Kobeissi 另有标普 -0.9% | [标普收盘](https://x.com/FirstSquawk/status/2138380568287158382) |
| 周三开盘，线外 | 标普、纳指、道指 | 7,399.23 / 24,989.25 / 50,437.67 | [周三开盘](https://x.com/FirstSquawk/status/2138281899567284599) |
| ETF，线外 | SPY、QQQ、SMH | 收盘 729.61 / 669.63 / 437.14。盘前另有 727.22 / 667.36 / 433.99 | [周四早报](https://x.com/RedDogT3/status/2138579592147357861) |
| 周四期货，线外 | 纳指、标普、道指 | 3:54 是 -0.51% / -0.50% / -0.53%。08:55 标普和纳指 100 期货 -0.5%。Gary 写 -0.4% | [期货 -0.5%](https://x.com/FirstSquawk/status/2138559537057874407) |
| 收盘地图，线外 | CRWD、FTNT、PANW、ABT | 网络安全 +3.4% / +3.3% / +3.0%。Abbott +4.2% | [WOLF 收盘](https://x.com/WOLF_Financial/status/2138387680274919640) |
| 芯片，线外 | NVDA、META、LRCX、MU | 英伟达 -2.5%，Meta -2.4%，拉姆研究 -3.0%。unusual_whales 另写英伟达 -2.7%。美光八连跌 | [NVDA -2.7%](https://x.com/unusual_whales/status/2138375292553167169) |
| 新云，线外 | WULF、IREN、CRWV | -7.5% / -10% / -5% | [新云股](https://x.com/TrendSpider/status/2138424912544944383) |
| 盘前，线外 | FCX、IE、HBM | 铜关税后盘前各涨大约 11.7% | [周四早报](https://x.com/RedDogT3/status/2138579592147357861) |
| 盘前，线外 | NVDA、AVGO、TSLA | Gary 写 -0.6% / -0.9% / -0.4% 到 386 美元 | [周四盘前](https://x.com/garyblack00/status/2138584150420369436) |
| 位置，线外 | SPY、QQQ、TSLA | SPY 看 727、740.37、750。QQQ 看 669、663.50、683.40。TSLA 看 379 | [2027 第一周](https://x.com/RedDogT3/status/2138273109081747523) |
| 期权，线外 | 标普 | 盘中跌破 7,339，靠近 7,300。7,250 是显眼行权价。季末到期在周四 | [7,339 和 7,300](https://x.com/spotgamma/status/2138358160960393264) |
| 设备 | SK 海力士、ASML | 金额有 69 亿、69.4 亿、70 亿三套 | [69 亿](https://x.com/Reuters/status/2138248790112936280) |
| 融资 | ORCL、AVGO | 借款上限 157 亿 | [157 亿](https://x.com/Investingcom/status/2138247329756959078) |
| 生效日 | 对华芯片限制 | 周末、1 月 2 日、1 月 1 日三套。稀土限制仍是考虑中 | [1 月 2 日](https://x.com/FirstSquawk/status/2138428297612771337) |
| 打击传闻 | 伊朗 | 考虑新一轮重大打击。最终决定还没有做出 | [考虑新打击](https://x.com/business/status/2138493614875402709) |
| 船讯，线外 | 霍尔木兹 | 伊朗军方说七艘油轮触雷后起火 | [七艘触雷](https://x.com/FirstSquawk/status/2138520536762478637) |
| 结算，线外 | WTI、布伦特 | 76.36 / 87.03。周四另有布伦特 88.69、89.42 和 89 美元 | [WTI 结算](https://x.com/FirstSquawk/status/2138357698173563151) |
| 关税，线外 | 铜 | 2027 年 1 月 1 日起 15%，2028 年升到 30%。涨幅有 +5%、+8.1%、+8.5%、+18%、+15% | [COMEX +18%](https://x.com/FirstSquawk/status/2138476181687247235) |
| 现货，线外 | 黄金 | 3,528.40、3,527.53、周四 3,558.83 | [3,558.83](https://x.com/FirstSquawk/status/2138470827272413598) |
| 关口，线外 | 比特币 | 综述 48,246。后来升破 50,000 和 51,000 | [升破 50,000](https://x.com/KobeissiLetter/status/2138432352967598203) |
| 收益率 | 10 年期 | 有 5.06%、5.07%、5.13%、5.139%、5.14% | [5.13%](https://x.com/financialjuice/status/2138531275694915685) |
| 加息概率 | 1 月会议 | 纪要前 DeItaone 85%。纪要后 Kalshi 87%，零对冲 89%，RedDog 和 Gary 超过 80% | [89%](https://x.com/zerohedge/status/2138368249045926065) |
| 数据，线外 | 芝加哥 PMI、中国 PMI | 芝加哥 53.9。预期有 56.0、56、56.2。中国制造业 49.5 | [芝加哥 PMI 56.0](https://x.com/FirstSquawk/status/2138285619390615630) |
| 日历，线外 | 本周 | 今天初请，共识靠近 190,000。债市下午 2:00 提前收盘。周五休市 | [周四早报](https://x.com/RedDogT3/status/2138579592147357861) |

7,331.64 是周三非官方收盘点位。729.61 是 SPY。76.36 是周三 WTI 结算。3,558.83 是周四清晨黄金。5.139% 是周四早报的 10 年期。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周四清晨。现金未开。已经写下来的锚是：周三第三次收低；周四期货走弱；鹰派纪要之后 1 月加息仍是基准；芯片限制的生效日期还没有收成一天；伊朗打击仍停在考虑中；油价从周三结算 76.36 走到周四的几套上涨写法。

**7,331.64 会不会被周四期货改写，729.61 会不会被收成指数收盘。** 触发器是周三非官方收盘、综述 -0.8%、Kobeissi -0.9%、RedDog 的 SPY 729.61、3:54 期货 -0.50% / -0.51% / -0.53%、08:55 的 -0.5%、Gary 的 -0.4%、SPY 727、QQQ 669，仍然分开。它失败的条件，是有人把期货或 SPY 写成周四现金收盘，或者用 729.61 替换 7,331.64。

**“暂停门槛很高”会不会被写成 1 月已经决定加息，85%、87%、89%、超过 80% 会不会被收成同一个概率。** 触发器是几乎所有官员、两名官员的 50 个基点、El-Erian 的基准情形、纪要前 85%、Kalshi 87%、零对冲 89%、RedDog 超过 80%、Tom Lee 的 2027 年中性，仍然按帖分开。它失败的条件，是有人把纪要写成 1 月会议已经投票，或者把这几套概率收成一个数。

**“1 月 2 日”会不会被写成已经执行，“考虑稀土限制”会不会被写成禁令已经落地。** 触发器是周末生效、1 月 2 日、1 月 1 日、有限报复、稀土限制仍在考虑、英伟达 -2.5% 和 -2.7%、美光八连跌、网络安全上涨，仍然分开。它失败的条件，是有人把尚未到生效日的限制写成已经执行，或者把考虑中的稀土限制写成已经实施。

**“考虑打击”会不会被写成打击已经开始，“七艘触雷”会不会和上一份的四艘加成一个总数。** 触发器是考虑新一轮重大打击、最终决定还没有做出、更准备好战争、结束战争的路径、七艘触雷、古巴没有谈判、终局不清楚，仍然并列。它失败的条件，是有人把考虑中的打击写成已经发生，或者把七艘和四艘加成一个艘数。

**76.36 会不会被 89.42 改写成新结算，几套铜价涨幅会不会被收成一个数。** 触发器是周三结算 76.36 / 87.03、EIA 增加 496 万桶、周四布伦特 87.47、88.69、89.42、87.85、89 美元、WTI 79.85 和升破 80、铜的 +5% / +8.1% / +8.5% / +18% / +15%，仍然分开。它失败的条件，是有人把 89.42 写成周四结算，或者把几套铜价涨幅收成一个数。同时，如果有人把尚未公布的初请写成已经出来，这条也失败。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 31 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周三现金交易和收盘。周四现金还没有开盘。8:30 的初请失业金在抓取结束之后。

**开盘前只核对五样东西。** 指数是停在“周三第三次收低、周四期货走弱”，还是有人把 729.61 写成周四收盘。利率是停在“纪要偏鹰、1 月加息概率有三套”，还是被写成 1 月已经决定加息。芯片是停在“生效日期有三套、稀土限制仍在考虑”，还是被写成已经执行。伊朗是停在“考虑打击、决定还没有做出”，还是被收成打击已经开始。原油和铜是停在“结算 76.36 之后又有 89.42 和几套铜价涨幅”，还是被收成一个现价。五样里，现金开盘和今天的初请都还没到。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周三开盘 7,399.23 / 24,989.25 / 50,437.67。盘中标普和纳斯达克 100 最多跌 0.9%。非官方收盘 7,331.64 / 24,717.95 / 49,960.96。综述 -0.8% / 纳指 100 -0.7% / -1%。WTI 结算 76.36，布伦特 87.03。EIA 原油库存 +4.96M。周四期货先 -0.1%，后来 -0.5%。布伦特后来 88.69 和 89.42。黄金周四 3,558.83。
- RedDog，线外：SPY 周三收 729.61，盘中跌穿 727 后收回。QQQ 669.63。SMH 437.14。周四期货 -0.50% / -0.51% / -0.53%。SPY 看 727、740.37、750。QQQ 看 669、663.50、683.40。自由港、Ivanhoe Electric、哈德湾盘前大约 +11.7%。不要在强势里加仓。今天初请共识靠近 190,000。
- Gary，线外：周四期货 -0.4%。10 年期 5.14%。布伦特 +5.6% 到 89 美元。英伟达 -0.6%，博通 -0.9%，特斯拉 386 美元。1 月加息超过 80%。2027 年标普每股收益估计 425 美元，对应 17.2 倍市盈率。这是他的估值句子，不是指数点位。
- DeItaone：黄金 3,528.40。密码学弱点推动网络安全支出。古巴镍和钴储量。窗口内 6 条原创，没有指数收盘点位。
- Kobeissi：标普 -0.9%，市值 -6,000 亿。油价先跌破 77，周四升破 80。比特币升破 50,000。QQQ 空头 11%。30 年期 5.48%。
- StockMKTNewz：死亡交叉向后看，并不意味着已经见底。芯片限制这个周末生效。52 周新高和新低名单。今天是最后交易日。Dan Ives 看网络安全 2027 年继续领涨。
- WOLF Financial，线外：网络安全上涨，英伟达 -2.5%，拉姆研究 -3.0%，Abbott +4.2%。Kalshi 1 月加息 87%。进入最后交易日前，油价今年 +46%，黄金 -17%，比特币 -42%。
- Bespoke，线外：截至 12 月 29 日，苹果今年 +26%，英伟达 -24.9%。200 日均线连升 418 天。比特币站上 51,000。
- SpotGamma，线外：标普跌破 7,339，靠近 7,300。7,250 是显眼行权价。收盘后 7,330 伽马 -117 亿，7,250 伽马 -199 亿。季末到期在周四。
- Barchart，线外：美元指数 107。铜价飙升 15%。圣诞老人行情连续第四年落空。Cardone 的最多下跌 80% 是警告，不是点位。
- Keith，线外：Quad4。英伟达从泡沫高点 -43%。油价周四逆势反弹 +6%。继续把商品写成周期低点后的政府推动反弹。
- Investing.com：芝加哥 PMI 共识 56.2。道指盘中跌超 400，收盘跌近 500。10 年期 5.07%。古巴不在压力下谈判。甲骨文 157 亿。
- 《华尔街日报》市场账号：周三扩大跌幅，年末反弹希望消退。库存大增。周四期货和国债走弱，油价上涨。
- 路透：周三交投清淡，下午下跌，收盘下跌。油价周四涨近 4%，后来涨 5%。美国情报没有发现古巴导弹。铜关税 15%。
- 彭博商业：特朗普考虑对伊朗新打击。黄金有望录得 2013 年以来最差年份。比特币收复 50,000。10 年期有望在 5% 上方结束一年。
- CNBC：期货周三夜间持平。油价因伊朗报道上涨。10 年期升破 5.1%。谷歌说 Gemini 失窃构成重大事件。
- MarketWatch：Tom Lee 看 2027 年回到中性。网络安全年度大涨。价值股今年有望大幅跑赢成长股。
- unusual_whales：英伟达 -2.7%。Gemini 代码失窃。特朗普考虑伊朗打击。中央情报局评估古巴无人机到不了美国本土。
- FinancialJuice，线外：芝加哥 PMI 53.9 对 56。WTI 结算 76.36。10 年期 5.13%。伊朗外长的战争和谈判句子。七艘触雷。
- TrendSpider：美光八连跌。新云股下跌。油价今年 +50%，黄金 -18%，白银 -40%。英伟达靠近 200 周均线。
- El-Erian：纪要后暂停门槛很高。美元指数 107。12 月会议已经加息 25 个基点到 4.00%–4.25%。
- Hanke：伊朗通胀 120%。人民币以外，他写美国补充弹药需要中国稀土。没有指数点位。
- Cramer：知识工作者面临的末日说法可能被夸大。没有给出买卖代码。
- Burry 本人：音乐视频，没有买卖方向。Ackman 六条都没有点位。美联储一条是纪要链接。
- 巴菲特、高盛、Liz Ann、Cathie 这个窗口没有原创。德意志银行和 Downtown 时间线失败。LiveSquawk 可见时间线早于窗口。

**数据和交易日的顺序。** 12 月 31 日现金开盘前，先看有没有人把 729.61 或期货涨跌写成周四收盘，有没有人把纪要写成 1 月已经决定加息，有没有人把芯片限制写成已经执行，有没有人把考虑中的伊朗打击写成已经开始。8:30 美东的初请失业金在开盘前公布。开盘后才看 SPY 能不能守住 RedDog 的 727 一带，QQQ 能不能守住 669。债市美东下午 2:00 提前收盘。股票照常收到下午 4:00。周五元旦休市。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 期货、盘前和 SPY 留在周四现金收盘之外。综述 -0.8% 和点位 7,331.64 分开。纳斯达克 100 的 -0.7% 和综合指数的 -0.88% 分开。Kobeissi 的 -0.9% 单独留下。WOLF 的英伟达 -2.5% 和 unusual_whales 的 -2.7% 分开。SK 海力士的 69 亿、69.4 亿和 70 亿分开。芯片限制的周末、1 月 2 日和 1 月 1 日分开。“考虑打击”和“最终决定还没有做出”分开。七艘触雷和上一份的四艘分开。周三结算 76.36 和周四布伦特 89.42 分开。铜的 +5%、+8.1%、+8.5%、+18%、+15% 分开。黄金的 3,528.40、3,527.53、3,558.83 分开。10 年期的 5.06%、5.07%、5.13%、5.139%、5.14% 分开。加息概率的 85%、87%、89%、超过 80% 分开。芝加哥 PMI 预期的 56.0、56、56.2 分开。油价年度涨幅的 +46% 和 +50% 分开。黄金年度跌幅的跌超 17%、-17%、-18% 分开。Cramer 的句子不补代码。Cardone 的 80% 不写成指数目标。搜索这次是 503，全站讨论只按样本时间线整理。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是空列表。结束时两边都是 Happy New Year's Eve、BANGKOK、per cnn、Good Thursday、Communist Control Act of 1954、Heisman。开始和结束的名单里都没有美股代码。`Happy New Year's Eve` 和 `Good Thursday` 对得上今天是最后一个交易日、明天休市，但趋势词本身不是股票代码。`Communist Control Act of 1954` 和古巴讨论对得上，也不是股票代码。`Heisman` 是体育词。`BANGKOK` 和 `per cnn` 在样本里没有对应的美股收盘帖。

## 帖文索引

周三收盘和周四期货：[周三开盘](https://x.com/FirstSquawk/status/2138281899567284599)、[标普收盘](https://x.com/FirstSquawk/status/2138380568287158382)、[纳指收盘](https://x.com/FirstSquawk/status/2138380650919141780)、[道指收盘](https://x.com/FirstSquawk/status/2138380410262548647)、[收盘综述](https://x.com/FirstSquawk/status/2138385624260653087)、[标普 -0.9%](https://x.com/KobeissiLetter/status/2138380891735081305)、[周四早报](https://x.com/RedDogT3/status/2138579592147357861)、[期货 -0.5%](https://x.com/FirstSquawk/status/2138559537057874407)、[周四盘前](https://x.com/garyblack00/status/2138584150420369436)。

纪要、芯片和网络安全：[纪要要点](https://x.com/FirstSquawk/status/2138350137336578144)、[暂停门槛很高](https://x.com/elerianm/status/2138368942515376141)、[纪要前 85%](https://x.com/DeItaone/status/2138264459793604733)、[89%](https://x.com/zerohedge/status/2138368249045926065)、[1 月 2 日](https://x.com/FirstSquawk/status/2138428297612771337)、[WOLF 收盘](https://x.com/WOLF_Financial/status/2138387680274919640)、[马斯克口径](https://x.com/StockMKTNewz/status/2138339608811258126)。

伊朗、原油和铜：[考虑新打击](https://x.com/business/status/2138493614875402709)、[七艘触雷](https://x.com/FirstSquawk/status/2138520536762478637)、[WTI 结算](https://x.com/FirstSquawk/status/2138357698173563151)、[布伦特 89.42](https://x.com/FirstSquawk/status/2138581214995075524)、[升破 80](https://x.com/KobeissiLetter/status/2138578526458843603)、[COMEX +18%](https://x.com/FirstSquawk/status/2138476181687247235)。

黄金、利率和日历：[3,528.40](https://x.com/DeItaone/status/2138264459793604733)、[3,558.83](https://x.com/FirstSquawk/status/2138470827272413598)、[5.13%](https://x.com/financialjuice/status/2138531275694915685)、[芝加哥 PMI 56.0](https://x.com/FirstSquawk/status/2138285619390615630)、[EIA +4.96M](https://x.com/FirstSquawk/status/2138297339509174361)、[最后交易日](https://x.com/StockMKTNewz/status/2138586964895105311)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-31 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 220 条、彭博商业 190 条，是补抓后的下限。CNBC 48 条、unusual_whales 35 条，是第一次不完整或失败、重试后读穿的计数。First Squawk 线外合并后的原创是 183。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。LiveSquawk 的 0 是可见时间线最新帖早于窗口。BBC Business 的 0 是可见时间线仍停在 2024 年。CNBCnow 的 0 是可见时间线仍停在 2024 年。沃伦·巴菲特的 0 是可见时间线仍停在更早年份。Cathie、高盛、Liz Ann 的 0 是可见时间线早于窗口，或窗口内没有原创。美联储的 1 条是纪要链接。Ackman 的 6 条没有点位。Burry 的 1 条是音乐视频。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,474,292 | 220 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,362,697 | 128 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,299,528 | 36 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,964 | 17 |
| 5 | [@business](https://x.com/business) | 10,522,668 | 190 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,624,513 | 0 |
| 7 | [@FT](https://x.com/FT) | 7,162,091 | 58 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,284,957 | 48 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,358,219 | 35 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,762,632 | 1 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,663,107 | 20 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,477,277 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,271 | 29 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,453,097 | 6 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,443,699 | 105 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,187,422 | 6 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,073,913 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,829,604 | 15 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,647,364 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,604,859 | 1 |
| 21 | [@chamath](https://x.com/chamath) | 2,558,272 | 3 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,455,421 | 4 |
| 23 | [@BW](https://x.com/BW) | 2,288,254 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,449 | 18 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,286 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,947 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,100,185 | 22 |
| 28 | [@markets](https://x.com/markets) | 2,042,431 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,998,751 | 6 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,816,631 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,815,985 | 3 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,776,261 | 10 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,737,539 | 2 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,073 | 6 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,231 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,665,137 | 19 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,625,143 | 1 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,559,117 | 40 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,530,391 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,485,225 | 16 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,402,958 | 2 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,952 | 3 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,387,137 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,300,768 | 0 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,250,173 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,896 | 74 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,205,189 | 4 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,202,106 | 4 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,043 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,182,295 | 30 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,515 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,356 | 2 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,168,656 | 13 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,976 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,764 | 0 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,126,733 | 5 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,424 | 27 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,100,243 | 5 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,644 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,896 | 3 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,127 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,041,107 | 47 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,029,910 | 1 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,668 | 77 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 944,944 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,399 | 11 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 933,340 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 919,209 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,477 | 14 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 899,082 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,863 | 0 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,782 | 5 |
| 73 | [@axios](https://x.com/axios) | 872,584 | 10 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,381 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,649 | 23 |
| 76 | [@Citi](https://x.com/Citi) | 852,329 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 844,995 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,558 | 0 |
| 79 | [@ecb](https://x.com/ecb) | 838,419 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 822,982 | 2 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,692 | 1 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,485 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,284 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,238 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 798,218 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,167 | 0 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,997 | 4 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,577 | 4 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,495 | 1 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 756,942 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,546 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,976 | 18 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 713,041 | 1 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,517 | 9 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,848 | 1 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 672,878 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 652,427 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,514 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,745 | 1 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,803 | 3 |
