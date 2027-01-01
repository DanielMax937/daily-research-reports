# 美股 Twitter 观点日报 · 2027-01-01

美东周五元旦休市。抓取结束时是美东周五清晨，周四现金已经收过。周四是 2026 年最后一个交易日。能分开引用的是：周四开盘、盘中和收盘的几套写法、年末四季度和四连跌、初请失业金、伊朗打击仍停在“还没有决定”、铜关税从今天起算、原油结算、黄金和 10 年期的几套报价，以及下周才重新开盘的日历。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2027-01-01**。触发时刻约 10:01 UTC。时间线写到 **约 10:54 UTC（北京时间 18:54，美东周五 5:54）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-31 11:02 UTC** 接到这次结束。它覆盖美东周四现金全天、收盘、盘后，以及周五元旦休市清晨。周五现金不开。下一个现金交易日是 1 月 4 日星期一。不要把周四收盘写成周五的新收盘，也不要把周五清晨的亚洲标题写成美股已经开盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次可以读，随后又间歇 404 或 500。数字 id 路径作补抓。必须带浏览器 User-Agent，并加 `?_={ns}`，`Connection: close`。空的 404 或 500 要原请求重试。分页参数是 URL 编码的 `cursor.bottom`。时间线不是严格倒序，最老一条早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503。`/2/trends` 和美国地区 `id=23424977` 开始是 Happy New Year、Anderson Cooper、Missouri、#PValley、joonie、Gifford。结束时两边都是 Happy New Year、Micah Gifford、Mizzou、#PValley、dick clark、joon。见文末。
- 路透读穿后原创 193 条。经济学人 119 条。彭博商业 99 条。零对冲 62 条。《华尔街日报》59 条。The Street 59 条。南华早报 48 条。FinancialJuice 42 条。CNBC 34 条。StockMKTNewz 34 条。Investing.com 33 条。金融时报 33 条。MarketWatch 23 条。DeItaone 23 条。unusual_whales 16 条。First Squawk 第一次停在部分完成，补抓后读穿，原创 129 条。德意志银行时间线失败，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。BBC Business 可见时间线仍停在 2024 年。CNN Business 仍停在更早年份。CNBCnow 仍停在 2024 年。沃伦·巴菲特可见时间线仍停在更早年份。Cathie Wood、Liz Ann Sonders、Cramer 的可见时间线最新帖都早于窗口，或窗口内没有原创。高盛窗口内 1 条原创，是 Talks at GS 鞋履品牌访谈，没有点位。美联储这个窗口有 3 条原创，是资产负债表和 2027 年以后的假日日历，没有利率决定。Michael Burry 本人这个窗口有 1 条原创，是 Substack 链接，没有买卖方向。Bill Ackman 窗口内 3 条，没有点位。Luke Gromen 窗口内 2 条，有 10 年期和美元句子，没有指数点位。Gary Black 线外窗口内 1 条，写特斯拉，没有指数点位。hmeisler 资料页是停用。JoeWeisenthal、BloombergMarkets 的资料页重试后仍失败。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-31 相同，没有对调。截止仍是 Eric Balchunas（623,785）。Morning Brew（594,895）仍在其下。Barchart（591,740）仍在线外。线外 `@garyblack00`（589,814）仍在 `@opinion`（588,889）前面。First Squawk（586,802）仍在线外。Cboe（578,356）更低。排序不代表预测准确度。66 个前 100 账号在窗口内有原创。

## 周四现金已经收过，周五元旦休市

上一份留下的周三收盘继续分开。线外 First Squawk 周三非官方收盘仍是标普 7,331.64、纳斯达克综合指数 24,717.95、道指 49,960.96。这些都不是周四的新价格。

周四开盘按帖留下。线外 First Squawk 周四 14:32 UTC：道指开盘跌 162.34 点，或 0.32%，到 49,800.17。标普跌 14.21 点，或 0.19%，到 7,317.23。纳斯达克跌 43.58 点，或 0.18%，到 24,686.24：[周四开盘](https://x.com/FirstSquawk/status/2138644352348172567)。点数加回去对不上上一份周三非官方收盘，按帖引用。FinancialJuice 开盘失衡：标普 -5,700 万，纳斯达克 100 -700 万，道指 +600 万，七巨头 +100 万：[开盘失衡](https://x.com/financialjuice/status/2138644356571828230)。Investing.com 周四 14:42 UTC：美国股市低开，VIX 上升，油价和收益率上涨。帖面没有点位：[低开](https://x.com/Investingcom/status/2138647012610347058)。线外 First Squawk 周四 13:14 UTC：股指期货周四早盘下跌，投资者评估新的通胀担忧。帖面没有百分比：[期货下跌](https://x.com/FirstSquawk/status/2138624817314324981)。线外 RedDog 周四 13:07 UTC：标普期货 -30：[期货 -30](https://x.com/RedDogT3/status/2138622980422787577)。El-Erian 周四 13:48 UTC：油价涨超 5%，10 年期升到 5.14%，股指期货承压：[盘前期货承压](https://x.com/elerianm/status/2138633374189117572)。这些开盘和盘前句子都不是收盘。

周四盘中按帖留下。线外 First Squawk 周四 15:38 UTC：纳斯达克 100 跌 1.1%，到当日低点。标普跌 0.9%：[盘中低点](https://x.com/FirstSquawk/status/2138660980892782902)。DeItaone 周四 15:35 UTC：美股跌幅扩大，纳斯达克跌 1.00%：[纳指 -1%](https://x.com/DeItaone/status/2138660268238377022)。Investing.com 周四 20:25 UTC：纳斯达克 100 跌 1.6%，再创盘中新低：[纳指 100 -1.6%](https://x.com/Investingcom/status/2138733380418126317)。Kobeissi 周四 16:49 UTC：纳斯达克 100 跌幅扩大到超过 1.6%，油价和收益率因特朗普准备打击伊朗的标题上涨：[纳指 100 超 -1.6%](https://x.com/KobeissiLetter/status/2138678820970336490)。线外 RedDog 周四约 14:20 美东：SPY 721.15，区间 718.71 到 729.18，低于周三收盘 729.61。QQQ 659.95。SMH 428.71。十一个板块午盘全红：[周四午盘](https://x.com/RedDogT3/status/2138718115173171414)。721.15、659.95、428.71 是午盘位置，不是收盘。线外 SpotGamma 周四 13:27 UTC：今天有大量标普伽马到期。最重的两个行权价是 7,300 和 7,250。这两处大约 90% 的伽马来自今天收盘到期的期权，而且都是负伽马：[7,300 和 7,250](https://x.com/spotgamma/status/2138628175496188218)。7,300、7,250 是期权位置，不是收盘点位。线外 First Squawk 周四 14:48 UTC：标普 1500 航空指数跌近 4%：[航空 -4%](https://x.com/FirstSquawk/status/2138648561038590113)。周四 11:55 UTC：美国航空跌 2.2%，联合航空跌 2.1%：[航司盘前](https://x.com/FirstSquawk/status/2138604977119723758)。DeItaone 周四 16:58 UTC：Anthropic 股价跌到一周多以来最低，当时跌 7.1%：[ANT -7.1%](https://x.com/DeItaone/status/2138681151006912617)。线外 First Squawk 周四 17:42 UTC：Datadog 在内部系统被入侵、合作方数据被访问的报道后跌 4%：[DDOG -4%](https://x.com/FirstSquawk/status/2138692278369894451)。

周四收盘按帖留下。线外 First Squawk 周四 21:01 UTC：标普非官方收跌 68.80 点，或 0.94%，到 7,262.64：[标普收盘](https://x.com/FirstSquawk/status/2138742368044306931)。同一分钟：道指非官方收跌 473.83 点，或 0.95%，到 49,488.68：[道指收盘](https://x.com/FirstSquawk/status/2138742325006467546)。周四 21:01 UTC：纳斯达克非官方收跌 243.10 点，或 0.98%，到 24,486.72：[纳指收盘](https://x.com/FirstSquawk/status/2138742417239249366)。线外 RedDog 周四收盘铃：标普跌 0.90% 到 7,265.50，纳斯达克综合指数跌 0.96% 到 24,493.16，道指跌 0.89% 到 49,517.98。三大指数从 12 月 23 日以来都在下跌，全年仍收高：[RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132)。线外 WOLF 写标普全年收涨 6.14%，收在 7,265.61。当天 308 只上涨，191 只下跌，1 只持平：[WOLF 收盘](https://x.com/WOLF_Financial/status/2138773302089068693)。Kobeissi 周四 21:00 UTC：标普正式收完 2026 年最后一个交易日，全年上涨 6.1%，这是连续第四年上涨：[全年 +6.1%](https://x.com/KobeissiLetter/status/2138742071691506101)。StockMKTNewz 写同一组 6.1%。Investing.com 写全年上涨 6%。金融时报周四 21:13 UTC 标题写成华尔街股市小幅收涨，并写这是 2022 年以来最差的一年。帖面没有点位：[FT 小幅收涨](https://x.com/FT/status/2138745261824389591)。7,262.64、7,265.50、7,265.61，以及 6.14%、6.1%、6%，和金融时报的“小幅收涨”，按帖留下。收跌点位继续按通讯社和交易员的帖引用。MarketWatch 周四写三大指数按 FactSet 初步数据下跌，道指 -0.9%，标普 -0.9%，纳斯达克 -1%：[FactSet 初步](https://x.com/MarketWatch/status/2138746782448250954)。路透周五 00:50 UTC：美国股市 2026 年以连续第四个交易日下跌收尾：[四连跌](https://x.com/Reuters/status/2138799868281811343)。《华尔街日报》市场账号周四 21:23 UTC：美国股市因伊朗紧张局势升温而下滑，年末收在偏弱的位置。帖面没有点位：[年末偏弱](https://x.com/WSJmarkets/status/2138747871448940952)。FinancialJuice 收盘失衡：标普 -13.92 亿，纳斯达克 100 +1.47 亿，道指 -3.23 亿，七巨头 +4.56 亿：[收盘失衡](https://x.com/financialjuice/status/2138740268102996293)。线外 RedDog 写 SPY 收 723.41，跌 0.85%，区间 718.71 到 729.18，较高点低 7.4%。QQQ 收 662.52，跌 1.06%。SMH 收 431.04，跌 1.40%。

收盘地图和年度路径按帖留下。线外 WOLF 写苹果今年 +24.1%，亚马逊 +17.0%，英伟达 -27.7%，特斯拉 -13.3%，谷歌 -10.1%。年度赢家包括 Moderna +764.7%、Dell +184.1%、SanDisk +182.3%、Palo Alto +179.1%、Fortinet +169.1%、美光 +138.3%。年度输家包括 Intuit -58.5%、Coinbase -58.2%、Oracle -43.0%。线外 Morning Brew 另写苹果 +24.5%，亚马逊 +19.2%，Meta +8.1%，微软 -3.3%，Alphabet -10.9%，特斯拉 -11.0%，英伟达 -28.6%：[Morning Brew 七巨头](https://x.com/MorningBrew/status/2138746458342089169)。Yahoo Finance 写七巨头里只有苹果、亚马逊和 Meta 跑赢指数，英伟达跌得最多，为 -27.7%：[七巨头分化](https://x.com/YahooFinance/status/2138750932053602495)。Investing.com 写英伟达全年跌 28%，市值蒸发 1.3 万亿美元：[NVDA -28%](https://x.com/Investingcom/status/2138746556220346628)。零对冲写同一组 -28% 和 1.3 万亿。线外 Barchart 写七巨头里只有苹果、亚马逊和 Meta 跑赢标普。这些是年度路径，不是周四单日涨跌。StockMKTNewz 周四 20:37 UTC 列出当天一度创 52 周新低的名字，包括拉姆研究、Lennar、D.R. Horton、Zillow、百度：[52 周新低](https://x.com/StockMKTNewz/status/2138736252887159101)。没有收盘价的新低名单，不补点位。TrendSpider 写 Fortinet 今年悄悄上涨 170%，并坐在新的 52 周高点：[FTNT +170%](https://x.com/TrendSpider/status/2138723143904809059)。

四季度和季节性按帖留下。unusual_whales 周四 20:56 UTC：标普连续第四个月收跌。9 月到 12 月这样的连续下跌，上一次是 1941 年：[四个月下跌](https://x.com/unusual_whales/status/2138741229055815712)。Charlie Bilello 写 9 月 -0.5%、10 月 -0.9%、11 月 -3.1%、12 月 -1.1%。从 1957 年指数成立以来，没有见过年末连续四个月下跌，也没有见过连续三个月：[月度路径](https://x.com/charliebilello/status/2138761038682108289)。线外 Barchart 写标普在 9 月、10 月、11 月、12 月连续收红，这是 1957 年推出以来第一次：[1957 年以来第一次](https://x.com/Barchart/status/2138751794092069116)。“1941 年”和“1957 年指数成立以来第一次”，按帖留下。StockMKTNewz 写标普连续第六年在一年最后一个交易日收低：[最后一天六连跌](https://x.com/StockMKTNewz/status/2138744243698962919)。线外 Barchart 写这是十多年来最差的一年最后一个交易日：[十年最差收官日](https://x.com/Barchart/status/2138821751421219024)。线外 Bespoke 周四盘中写，如果当天跌幅守住，将连续第三年以四连跌结束一年：[三年四连跌](https://x.com/bespokeinvest/status/2138653136424222863)。路透后来写连续第四个交易日下跌。DeItaone 周四 14:25 UTC 转述 BTIG 的 Jonathan Krinsky：如果标普今天收在 7,344 下方，将出现 1941 年以来第一次 9 月到 12 月连续四个月下跌。他维持大约 6,600 的下行目标：[Krinsky 7,344](https://x.com/DeItaone/status/2138642666657087632)。7,344 是他设的月线门槛，6,600 是他的目标，都不是收盘点位。CNBC 周四 19:21 UTC 标题：没有圣诞老人行情，还有死亡交叉，2027 年交易下周在偏弱的位置开始。帖面没有点位：[下周展望标题](https://x.com/CNBC/status/2138717266443158009)。El-Erian 写美股没能守住圣诞老人行情。

周五清晨继续分开。这个窗口没有找到新的美股现金开盘帖、收盘帖或股指期货百分比。TrendSpider 周五写 1 月 4 日美东 9:30 再开：[1 月 4 日开盘](https://x.com/TrendSpider/status/2138915635711377797)。线外 RedDog 收盘铃写周五 1 月 1 日休市。Bianco 写一年里按日历最容易波动的一天通常是年第一个交易日，并写“周一见”：[周一见](https://x.com/biancoresearch/status/2138714997484065059)。路透周五 07:00 UTC：印度股市因中东担忧、油价升破 90 美元而下滑。帖面没有美股点位：[印度油价升破 90](https://x.com/Reuters/status/2138893139607765347)。这是周五亚洲标题，不是美股周五价格。

位置按帖留下。线外 RedDog 周四午盘写 SPY 仍在 727 下方。昨天已经跌破 734.50。如果继续留在 727 下方，下一处看 719 一带。QQQ 昨天跌破 672，今天跌破 665.42，下一处大约 657，再往下是 650 缺口。他写 2027 年开始时更低总敞口、更低净敞口，比下大注更合适：[周四午盘](https://x.com/RedDogT3/status/2138718115173171414)。收盘铃写 SPY 收盘跌破 728.50，但盘中低点 718.71 之后收回，719 到 721 这一带在收盘口径上守住了。BOS 账户仍是三分之一多头。12 月 24 日收盘卖掉第二笔买入的一半，另一半仍是多头：[RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132)。

## 初请、利率、芯片和 2027 年目标同时出现

周四数据按帖留下。上一份写到抓取结束时初请还没有结果。这个窗口有了结果。

线外 First Squawk 周四 13:31 UTC：美国截至 12 月 26 日当周初请失业金 188,000，预期 190,000：[初请 190K](https://x.com/FirstSquawk/status/2138629028588462429)。同一分钟：续请 1.637M，预期 1.655M：[续请 1.655M](https://x.com/FirstSquawk/status/2138629207878205782)。FinancialJuice 写初请 188k，预期 190k，前值 181k。续请 1.637M，预期 1.6545M，前值 1.652M：[预期 1.6545M](https://x.com/financialjuice/status/2138628813315526738)。Investing.com 写初请 188,000，预期 188,000，前值 182,000：[预期 188,000](https://x.com/Investingcom/status/2138629888831623374)。续请预期另写 1.654M，前值 1.638M。线外 LiveSquawk 写初请 188K，预期 185K，前值 181K，修正前值 182K：[预期 185K](https://x.com/LiveSquawk/status/2138653432378483047)。StockMKTNewz 写 188K，低于预期 190K。线外 Bespoke 写初请 188k 对 190k，续请 1.637 million 对 1.655 million。188,000、190,000、188,000、185K、181k、182,000，以及续请预期 1.655M、1.6545M、1.654M，按帖留下。DeItaone 写初请仍靠近历史低位，同时写网络攻击扰乱部分州的失业系统，数据里有估计值和不全的数字：[数据受扰动](https://x.com/DeItaone/status/2138642347755716760)。路透标题写初请从网络攻击造成的低位回升。Bianco 写初请四周均值处在 57 年序列的历史低位。MarketWatch 写按一种口径，裁员降到 57 年低位。

利率按帖留下。上一份周四清晨的 10 年期 5.13%、5.139%、5.14% 继续分开。DeItaone 周四 14:32 UTC：10 年期升到 5.175%，为 10 月 14 日以来最高，最新报 5.17%，上升 11.9 个基点：[5.175%](https://x.com/DeItaone/status/2138644475236741207)。Kobeissi 周四 14:35 UTC：10 年期升到 5.18%：[5.18%](https://x.com/KobeissiLetter/status/2138645104214614144)。线外 Bespoke 周四 15:32 UTC：10 年期上升 12 个基点，到 5.17%：[5.17%](https://x.com/bespokeinvest/status/2138659687687987449)。Investing.com 周四 20:25 UTC：10 年期升破 5.20%：[升破 5.20%](https://x.com/Investingcom/status/2138733203691360729)。线外 Nick Timiraos 周四 21:09 UTC：10 年期周四上升 0.141 个百分点，到 5.197%。全年上升 1.044 个百分点，是 2022 年以来最大的一年升幅：[5.197%](https://x.com/NickTimiraos/status/2138744422670204935)。线外 RedDog 收盘铃写 10 年期升到 5.197%。线外 Bespoke 写 10 年期年末收在 5.2%：[年末 5.2%](https://x.com/bespokeinvest/status/2138743644240662865)。线外 Barchart 周五 01:23 UTC：10 年期升到 5.21%，为 10 月初以来最高：[5.21%](https://x.com/Barchart/status/2138808202141503917)。5.14%、5.175%、5.18%、5.17%、升破 5.20%、5.197%、5.2%、5.21%，按帖留下。线外 First Squawk 周四 16:00 UTC：2 年期升到 4.96%，为 2024 年 5 月以来最高：[2 年期 4.96%](https://x.com/FirstSquawk/status/2138666729534570981)。线外 Nick 写 2 年期周四上升 0.144 个百分点，到 4.983%，收在 52 周新高。线外 RedDog 写 2 年期 4.983%，30 年期 5.581%。El-Erian 周四 18:59 UTC：3 年期以外的各期限基准收益率都升到 5% 上方。2 年期在 4.99%，接近这一关：[各期限过 5%](https://x.com/elerianm/status/2138711738635989161)。线外 Luke Gromen 写 10 年期重新靠近 25 年高位。Bianco 写 2026 年 10 年期最低是 2 月 27 日的 3.94%，最高是 10 月 5 日的 5.30%。

加息句子按帖留下。DeItaone 周四 14:39 UTC：几乎所有美联储官员预计 2027 年进一步收紧，核心 PCE 仍在 3.4%。预测市场对 2027 年加息次数的概率是：恰好一次 26%，恰好两次 31%，恰好三次 23%：[加息次数概率](https://x.com/DeItaone/status/2138646330532643209)。El-Erian 写纪要强化了 1 月和 3 月加息的定价。线外 RedDog 写 1 月 27 日第一次议息，加息可能性很高。26%、31%、23% 是次数分布，不要收成上一份的 1 月加息 85%、87%、89%。

芯片和汽车句子按帖留下。CNBC 周五 07:00 UTC：扩大对华芯片出口限制的法案 1 月生效。帖面没有写成今天已经执行：[1 月生效](https://x.com/CNBC/status/2138892998385578390)。上一份的“这个周末”、“1 月 2 日”、“1 月 1 日”继续分开。这个窗口没有找到“限制已经执行”的帖。线外 First Squawk 周四 18:53 UTC：特朗普签署联网汽车安全法，至少 15 年禁止进口、销售和制造与中国、俄罗斯、伊朗、朝鲜相关的汽车：[联网汽车法](https://x.com/FirstSquawk/status/2138710180481339816)。线外 LiveSquawk 写特朗普签署立法，至少到 2042 年禁止中国汽车。线外 First Squawk 周五 04:12 UTC：中国商务部坚决反对美国国会推进禁止中国汽车的法案。同一分钟：中国说将适时宣布反制措施：[适时反制](https://x.com/FirstSquawk/status/2138850720334090381)。“适时宣布”不是已经执行的反制。The Information 写国会把针对中国汽车和芯片的新法案送给特朗普之后，如果北京报复，美国机器人和无人机创业公司可能被波及。中国供应全球 90% 以上的稀土磁材。The Information 周四 16:30 UTC：博通向甲骨文最多出借 157 亿美元，用于购买和 OpenAI 一起设计的芯片：[157 亿](https://x.com/theinformation/status/2138674067129421996)。上一份的 157 亿这个窗口再次出现。线外 LiveSquawk 周四 15:09 UTC：《华尔街日报》口径是 SK 海力士将向 ASML 购买大约 70 亿美元设备：[大约 70 亿](https://x.com/LiveSquawk/status/2138653870532497521)。上一份的 69 亿、69.4 亿、70 亿继续分开。

2027 年目标按帖留下。StockMKTNewz 周四 15:19 UTC 列出彭博口径的 2027 年标普目标：Thorne 10,000，Navellier 9,500，德意志银行 9,000，Tom Lee 8,900，高盛、Mike Wilson、巴克莱都是 8,700，Jay Woods 8,600，法兴 8,500，Wells Fargo 8,200 到 8,400，花旗 8,300，LPL 8,150 到 8,250，Jefferies 8,200，美银 7,800，摩根大通 7,700。帖面当时写标普 7,300：[2027 年目标](https://x.com/StockMKTNewz/status/2138656175000326544)。这些是各机构的预期，不是点位共识。同一账号另列一年前各机构对 2026 年标普收盘的目标，从 Oppenheimer 的 8,100 到美银的 7,100。那是回顾，不是新目标。线外 First Squawk 周五 07:16 UTC：华尔街警告 2027 年有人工智能泡沫、重大网络攻击、地缘冲突、政府债务上升和美联储独立性受挑战等风险：[2027 年风险](https://x.com/FirstSquawk/status/2138897060447609237)。金融时报周五民调标题：主要经济体有望扛住 2027 年人工智能对就业的冲击：[FT 民调](https://x.com/FT/status/2138875869930135785)。StockMKTNewz 转述 George Gammon：即便 2027 年人工智能资本开支仍有 5,000 亿美元，也可能不够避免衰退。这是他的假设情景，不是预测共识。

## 伊朗仍停在“还没有决定”，古巴和加拿大关税继续分开

伊朗口径按帖留下。上一份写特朗普考虑新一轮重大打击，最终决定还没有做出。这个窗口有了新句子。

线外 First Squawk 周四 18:15 UTC：Axios 援引与总统的电话，特朗普说对伊朗新打击还没有做出决定：[还没有决定](https://x.com/FirstSquawk/status/2138700542964883854)。DeItaone 写同一句，并引特朗普原话 “We haven't made a decision. No decisions yet.”：[尚未决定](https://x.com/DeItaone/status/2138695781251244509)。FinancialJuice 写同一句。线外 First Squawk 周五 01:55 UTC：特朗普说伊朗正在表现不当。同一分钟：特朗普说伊朗问题上没有迫在眉睫的事情：[没有迫在眉睫](https://x.com/FirstSquawk/status/2138816379738546334)。路透周四 17:00 UTC：伊朗说已准备好再次开战，特朗普在权衡恢复打击：[伊朗准备再战](https://x.com/Reuters/status/2138681745360777562)。DeItaone 周四 12:59 UTC：以色列安全内阁周四开会，担心与伊朗的军事对抗恢复。Kobeissi 盘中把纳斯达克 100 跌超 1.6% 写成“特朗普准备打击伊朗”的标题。Charlie Bilello 把当天标题写成“特朗普正在考虑对伊朗的新打击”。线外 First Squawk 周四 20:25 UTC：卡塔尔埃米尔和特朗普通电话，讨论缓和并防止地区冲突扩大。“还没有决定”、“没有迫在眉睫”、“准备打击”、“考虑新打击”、“准备再战”，按帖留下。

船讯按帖留下。路透周四 16:50 UTC：伊朗说七艘油轮在霍尔木兹触雷后起火：[路透七艘](https://x.com/Reuters/status/2138679092807422174)。上一份已经引过伊朗军方和官媒的七艘。这个窗口是路透转述，不加成一个新总数。线外 First Squawk 周四 14:14 UTC：沙特领导的联军说，也门胡塞武装开始在红海南部部署漂浮水雷：[红海水雷](https://x.com/FirstSquawk/status/2138639919572742401)。这是另一处水域，不和霍尔木兹七艘加成一个总数。

古巴口径按帖留下。线外 First Squawk 周四 19:34 UTC：特朗普告诉 NBC，他听取了以色列情报，古巴无人机可能瞄准他的海湖庄园：[海湖庄园](https://x.com/FirstSquawk/status/2138720506966913205)。周四 18:50 UTC：特朗普说，如果美国事先知道，古巴无人机就不危险。DeItaone 写路透此前报道以色列情报称伊朗向古巴提供攻击无人机。伊朗否认。美国情报没有独立证实这些交付。线外 First Squawk 周四 20:47 UTC：伊朗否认向古巴提供无人机或进攻性武器，称之为谎言：[伊朗否认](https://x.com/FirstSquawk/status/2138738811354092017)。周五 01:55 UTC：特朗普说他觉得卡斯特罗家族会离开古巴。Kobeissi 周四 23:52 UTC：特朗普宣布签署命令，实施 1954 年《共产党控制法》，目标是防止“极端组织”与古巴非法共谋：[共产党控制法](https://x.com/KobeissiLetter/status/2138785323576611166)。《华尔街日报》周五写对古巴的打击降低了军事干预门槛。这些都不是停火帖。

加拿大关税按帖留下。线外 First Squawk 周四 22:08 UTC：白宫说加拿大乘用车关税将从 25% 升到 35%。同一分钟：特朗普没有说明更高加拿大关税的生效日期：[未说明生效日](https://x.com/FirstSquawk/status/2138759100322439496)。线外 First Squawk 另写加拿大汽车零部件也将面临 35% 关税，此前这些零部件豁免。符合美墨加协定的车辆，关税只适用于非美国含量。Kobeissi 写关税升到 35%，1 月 4 日生效：[1 月 4 日](https://x.com/KobeissiLetter/status/2138775979669467498)。TrendSpider 写《纽约时报》口径是下周开始。Peter Schiff 写可能在 2027 年 1 月初生效。线外 WOLF 写加拿大汽车关税“将翻倍到 50%，不过还没有正式确定”。线外 RedDog 收盘铃写即将到来的 50% 加拿大汽车关税理论上定在 1 月 1 日。FinancialJuice 周四 21:25 UTC：白宫发布修订后的公告，删去了对加拿大乘用车和核心汽车零部件征收 35% 关税的表述：[修订公告](https://x.com/financialjuice/status/2138748480940130531)。随后又发白宫仍写升到 35% 的句子。DeItaone 写加拿大总理卡尼说正在仔细评估，如果实施将采取行动。35%、50%、1 月 4 日、1 月 1 日、下周、未说明生效日、修订公告删去 35%，按帖留下。

## 油价、铜、黄金、比特币和按揭的几套写法

原油按时间留下。上一份的周三结算继续分开：WTI 76.36，布伦特 87.03。这个窗口有了周四结算。

线外 First Squawk 周四 19:32 UTC：美国原油期货结算 80.87 美元，涨 4.51 美元，或 5.91%：[WTI 结算](https://x.com/FirstSquawk/status/2138720040719688065)。周四 19:49 UTC：布伦特结算 90.33 美元，涨 6.01 美元，或 7.13%：[布伦特结算](https://x.com/FirstSquawk/status/2138724302858207502)。FinancialJuice 写同一组 WTI 结算。线外 RedDog 写 WTI 结算涨 5.9% 到 80.87，布伦特涨 7.1% 到 90.33。线外 First Squawk 另写 WTI 今年涨大约 41%，布伦特今年涨大约 48%，都是 2021 年以来最大年度涨幅。上一份 WOLF 的油价今年 +46%、TrendSpider 的 +50%，这个窗口没有改写成结算。Investing.com 周四 11:22 UTC：油价因特朗普认真考虑对伊朗的重大新打击而跳涨 6%。这是盘中口号，不是结算。路透周五写油价升破 90 美元，是印度市场标题，不是新的布伦特结算。Kobeissi 周四 17:46 UTC：战略石油储备上周减少 370 万桶，到 2.557 亿桶，为有记录以来最低：[SPR 新低](https://x.com/KobeissiLetter/status/2138693165465182365)。线外 First Squawk 周四 15:31 UTC：美国天然气库存上周减少 790 亿立方英尺。FinancialJuice 写实际 -79B，预期 -94B，前值 -101B。

铜按帖留下。上一份写 2027 年 1 月 1 日起对精炼铜征收 15% 关税，2028 年升到 30%。这个窗口是生效日前最后一个交易日，也是生效日当天的休市窗口。

CNBC 周四 13:03 UTC：精炼铜关税从 1 月 1 日起适用，2028 年 1 月 1 日起翻倍到 30%：[1 月 1 日起](https://x.com/CNBC/status/2138622025270714850)。线外 First Squawk 周四 12:25 UTC：特朗普推出意外关税后，铜价大幅上涨，市场担心全球短缺：[铜价大涨](https://x.com/FirstSquawk/status/2138612494398828877)。Kobeissi 周四 11:03 UTC：铜期货在 15% 关税公布后涨超 15%：[铜期货 +15%](https://x.com/KobeissiLetter/status/2138591747974517081)。Investing.com 写 COMEX 铜期货在宣布后涨 9%：[COMEX +9%](https://x.com/Investingcom/status/2138595436378161621)。线外 RedDog 写铜价大约上涨 10%。自由港麦克莫兰收涨大约 12.5%，到 56.30 美元。Ivanhoe Electric 盘中涨大约 18%。路透写铜矿股上涨。MarketWatch 写铜矿股上涨，房屋建筑商等对铜价敏感的行业小幅走低。+15%、+9%、大约 10%、自由港 +12.5%、Ivanhoe 盘中 +18%，按帖留下。上一份周四清晨的伦敦铜 +5%、最多 +8.1%、最多 +8.5%、COMEX 最多 +18%，继续分开。Peter Schiff 写关税不会减少美国对进口的依赖，只会让进口更贵。南华早报写中国面临铜关税的即时挤压。彭博商业写智利将就新关税向美国提出关切。

黄金按帖留下。上一份周四清晨的 3,558.83 继续分开。DeItaone 周四 19:20 UTC：黄金 2026 年跌 17%，收到每盎司 3,584.70 美元，全年下跌 740.90 美元。白银跌 39%，到 42.442 美元：[黄金 3,584.70](https://x.com/DeItaone/status/2138716946527056202)。Investing.com 写黄金和白银 2026 年分别跌 17% 和 39%。线外 First Squawk 周四 18:36 UTC：现货黄金 2026 年有望下跌超过 16%，是 2013 年以来最差的一年：[跌超 16%](https://x.com/FirstSquawk/status/2138705839758446701)。FinancialJuice 写同一句。TrendSpider 写黄金 2026 年下跌 18.6%，比 1 月纪录高点低大约 36%：[黄金 -18.6%](https://x.com/TrendSpider/status/2138764642629689766)。线外 First Squawk 另写白银有望下跌超过 40%，铂金有望下跌 29%，钯金超过 40%。Peter Schiff 写黄金在疲弱的一年里看起来以强势收盘，并建议买入黄金和白银。3,584.70、跌 17%、跌超 16%、-18.6%，按帖留下。上一份的 3,528.40、3,527.53、3,558.83 不改写成周四收盘。

比特币按帖留下。上一份写升破 50,000 和 51,000。这个窗口 Investing.com 写比特币今年跌 45%，黄金跌 17%：[BTC -45%](https://x.com/Investingcom/status/2138659139639235042)。Peter Schiff 写比特币今年崩了 52%。DeItaone 周四 14:33 UTC：比特币涨 4.1%，加密相关股票上涨。Strategy +6.9%，Circle +5.8%，Coinbase +5.2%，Robinhood +2.3%：[加密股开盘后](https://x.com/DeItaone/status/2138644786647126059)。这些是当时的涨幅，不是收盘。MarketWatch 周五写开发者就比特币密码学风险达成共同处理办法的协议，可能是周四反弹的原因。帖面没有新的美元价格。FinancialJuice 写加密恐惧与贪婪指数 19，极度恐惧。股票恐惧与贪婪指数 43，恐惧。

按揭按帖留下。线外 First Squawk 周四 17:28 UTC：截至 12 月 31 日当周，美国 30 年期固定按揭利率平均 7.25%，前一周 7.21%：[按揭 7.25%](https://x.com/FirstSquawk/status/2138688853590573345)。DeItaone 写同一组，并写一年前是 6.15%。StockMKTNewz 写这是 2001 年以来第一次有一年的平均新 30 年按揭利率收在 7% 上方。Charlie Bilello 写 30 年期按揭利率年末在 7.3%，是 1999 年以来最高的年末水平：[7.3%](https://x.com/charliebilello/status/2138724387679502461)。7.25% 和 7.3% 按帖留下。

## 要盯住的五件事

1. **周五现金不开，周四已经收过。** 能引用的最近现金收盘点位有三套：线外 First Squawk 非官方收盘 7,262.64 / 24,486.72 / 49,488.68；线外 RedDog 7,265.50 / 24,493.16 / 49,517.98；线外 WOLF 的标普 7,265.61。全年涨幅有 6.14%、6.1%、6%。下一个现金日是 1 月 4 日。这个窗口没有新的周五期货百分比。
2. **利率和加息路径还要分开看。** 10 年期有盘前 5.14%、盘中 5.175%、5.18%、5.17%、升破 5.20%、收盘口径 5.197%、年末 5.2%、Barchart 5.21%。2 年期有 4.96%、4.983%、4.99%。2027 年加息次数概率是一次 26%、两次 31%、三次 23%。El-Erian 写纪要强化了 1 月和 3 月加息定价。RedDog 写 1 月 27 日加息可能性很高。
3. **铜关税今天起算，芯片限制仍停在“1 月生效”。** CNBC 写精炼铜 15% 关税从 1 月 1 日起适用。铜价涨幅有 +15%、+9%、大约 10%。自由港收涨大约 12.5%。CNBC 周五只写芯片法案 1 月生效，没有写成今天已经执行。中国对汽车禁令的反制仍是“适时宣布”。
4. **伊朗打击仍停在“还没有决定”。** Axios 口径是特朗普说还没有做出决定。周五他又说没有迫在眉睫的事情。盘中另有“准备打击”、“考虑新打击”的标题。霍尔木兹七艘是路透转述伊朗的说法，不加成新总数。红海水雷是另一处。
5. **油价、黄金和加拿大关税还要分开看。** 周四结算 WTI 80.87、布伦特 90.33。黄金有 3,584.70、跌 17%、跌超 16%、-18.6%。加拿大汽车关税有 35% 和 50%，生效日有 1 月 4 日、RedDog 的 1 月 1 日、下周、未说明，以及修订公告一度删去 35%。金融时报标题另写华尔街小幅收涨。三套收跌点位继续分开引用。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周五现金不开。年度统计、盘中位置和 ETF 都不是新的周五收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周四收盘，线外 | 标普、纳指、道指 | 非官方 7,262.64 / 24,486.72 / 49,488.68。RedDog 另有 7,265.50 / 24,493.16 / 49,517.98。WOLF 另有标普 7,265.61 | [标普收盘](https://x.com/FirstSquawk/status/2138742368044306931) |
| 周四开盘，线外 | 标普、纳指、道指 | 7,317.23 / 24,686.24 / 49,800.17 | [周四开盘](https://x.com/FirstSquawk/status/2138644352348172567) |
| ETF，线外 | SPY、QQQ、SMH | 收盘 723.41 / 662.52 / 431.04。午盘另有 721.15 / 659.95 / 428.71 | [RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132) |
| 位置，线外 | SPY、QQQ | SPY 看 727、719 到 721。QQQ 看 665.42、657、650 | [周四午盘](https://x.com/RedDogT3/status/2138718115173171414) |
| 期权，线外 | 标普 | 最重行权价 7,300 和 7,250，负伽马，当天收盘到期 | [7,300 和 7,250](https://x.com/spotgamma/status/2138628175496188218) |
| 年度，线外 | AAPL、AMZN、NVDA、TSLA | WOLF 写 +24.1% / +17.0% / -27.7% / -13.3%。Morning Brew 另有 +24.5% / +19.2% / -28.6% / -11.0% | [WOLF 收盘](https://x.com/WOLF_Financial/status/2138773302089068693) |
| 年度 | NVDA | Investing.com 和零对冲写全年 -28%，市值蒸发 1.3 万亿 | [NVDA -28%](https://x.com/Investingcom/status/2138746556220346628) |
| 盘中 | ANT、DDOG | Anthropic 当时 -7.1%。Datadog 报道后 -4% | [ANT -7.1%](https://x.com/DeItaone/status/2138681151006912617) |
| 铜股，线外 | FCX、IE | 自由港收涨大约 12.5% 到 56.30。Ivanhoe Electric 盘中大约 +18% | [RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132) |
| 关税 | 精炼铜 | 1 月 1 日起 15%，2028 年升到 30%。涨幅有 +15%、+9%、大约 10% | [1 月 1 日起](https://x.com/CNBC/status/2138622025270714850) |
| 生效日 | 对华芯片限制 | CNBC 周五写 1 月生效。没有写成今天已经执行 | [1 月生效](https://x.com/CNBC/status/2138892998385578390) |
| 汽车 | 中国汽车、加拿大汽车 | 中国汽车至少禁到 2042 年。加拿大有 35% 和 50% 两套，生效日有 1 月 4 日、1 月 1 日、下周、未说明 | [1 月 4 日](https://x.com/KobeissiLetter/status/2138775979669467498) |
| 打击 | 伊朗 | 还没有决定。没有迫在眉睫。盘中另有准备打击的标题 | [还没有决定](https://x.com/FirstSquawk/status/2138700542964883854) |
| 船讯 | 霍尔木兹、红海 | 路透转述七艘触雷。红海另有漂浮水雷 | [路透七艘](https://x.com/Reuters/status/2138679092807422174) |
| 结算，线外 | WTI、布伦特 | 80.87 / 90.33。年度涨幅大约 +41% / +48% | [WTI 结算](https://x.com/FirstSquawk/status/2138720040719688065) |
| 收盘，线外 | 黄金、白银 | DeItaone 写 3,584.70 / 42.442，全年 -17% / -39%。另有跌超 16%、-18.6% | [黄金 3,584.70](https://x.com/DeItaone/status/2138716946527056202) |
| 收益率，线外 | 10 年期、2 年期 | 10 年期有 5.17%、5.197%、5.2%、5.21%。2 年期有 4.96%、4.983% | [5.197%](https://x.com/NickTimiraos/status/2138744422670204935) |
| 数据，线外 | 初请、续请 | 初请 188,000。预期有 190,000、188,000、185K。续请 1.637M | [初请 190K](https://x.com/FirstSquawk/status/2138629028588462429) |
| 目标 | 标普 2027 | 从摩根大通 7,700 到 Thorne 10,000，各家分开 | [2027 年目标](https://x.com/StockMKTNewz/status/2138656175000326544) |
| 日历，线外 | 下周 | 周五休市。1 月 4 日开盘。ISM 在周二和周四。非农在 1 月 8 日 | [RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132) |

7,262.64 是周四非官方收盘点位。7,265.50 是 RedDog 的标普。723.41 是 SPY。80.87 是周四 WTI 结算。3,584.70 是 DeItaone 的黄金收盘写法。5.197% 是 Timiraos 的 10 年期。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周五清晨。现金不开。已经写下来的锚是：周四第四天收低；标普连续四个月下跌；10 年期收到 5.2% 一带；油价结算回到 80 美元上方；铜关税从今天起算；伊朗打击仍停在还没有决定。

**7,262.64 会不会被 7,265.50 或 7,265.61 改写成同一个收盘。** 触发器是非官方收盘、RedDog 收盘铃、WOLF 的 7,265.61、全年 6.14% / 6.1% / 6%、SPY 723.41、QQQ 662.52，仍然分开。它失败的条件，是有人把其中一套写成唯一收盘，或者把周四收盘写成周五的新价格。

**“连续四个月下跌”会不会被写成已经见底，7,344 会不会被写成收盘点位。** 触发器是 1941 年以来、1957 年以来第一次、Bilello 的月度涨跌、Krinsky 的 7,344 和 6,600、CNBC 的死亡交叉标题，仍然按帖分开。它失败的条件，是有人把季节性回顾写成已经见底，或者把 7,344 写成周四收盘。

**“1 月生效”会不会被写成今天已经执行，“适时反制”会不会被写成反制已经落地。** 触发器是 CNBC 的 1 月生效、上一份的周末 / 1 月 2 日 / 1 月 1 日、中国对汽车禁令的适时反制、157 亿、大约 70 亿，仍然分开。它失败的条件，是有人把尚未被样本写成已执行的芯片限制写成已经执行，或者把适时反制写成已经宣布的具体措施。

**“还没有决定”会不会被写成打击已经开始，七艘会不会和红海水雷加成一个总数。** 触发器是还没有决定、没有迫在眉睫、准备打击、考虑新打击、伊朗准备再战、路透七艘、红海水雷，仍然并列。它失败的条件，是有人把考虑中的打击写成已经发生，或者把七艘和红海水雷加成一个艘数。

**80.87 会不会被周五“升破 90”改写成新结算，几套铜价涨幅会不会被收成一个数。** 触发器是周四结算 80.87 / 90.33、Investing.com 盘中油价 +6%、路透周五油价升破 90、铜的 +15% / +9% / 大约 10%、自由港 +12.5%、黄金 3,584.70 / -17% / 跌超 16% / -18.6%，仍然分开。它失败的条件，是有人把升破 90 写成周四结算，或者把几套铜价涨幅收成一个数。同时，如果有人把加拿大关税的 35% 和 50%、1 月 4 日、1 月 1 日和未说明生效日收成一套，这条也失败。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 1 月 4 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周四现金交易和收盘。周五元旦休市。下一个现金日是星期一。

**开盘前只核对五样东西。** 指数是停在“周四第四天收低、三套收盘点位”，还是有人把 7,265.61 写成唯一收盘。利率是停在“10 年期收到 5.2% 一带、加息次数有三套概率”，还是被写成 1 月已经决定加息。芯片和铜是停在“铜关税今天起算、芯片限制仍写 1 月生效”，还是被写成芯片限制已经执行。伊朗是停在“还没有决定、没有迫在眉睫”，还是被收成打击已经开始。原油和加拿大关税是停在“结算 80.87 / 90.33，加拿大关税生效日未收成一天”，还是被收成一个现价。五样里，周五现金和周末期货都不在这个窗口的新报价里。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周四开盘 7,317.23 / 24,686.24 / 49,800.17。盘中纳斯达克 100 跌 1.1%。非官方收盘 7,262.64 / 24,486.72 / 49,488.68。WTI 结算 80.87，布伦特 90.33。初请 188,000 对 190,000。黄金跌超 16%。特朗普说伊朗打击还没有决定，周五又说没有迫在眉睫。
- RedDog，线外：标普收 7,265.50，纳指 24,493.16，道指 49,517.98。SPY 723.41，QQQ 662.52，SMH 431.04。SPY 看 727、719 到 721。QQQ 看 665.42、657、650。自由港大约 +12.5% 到 56.30。10 年期 5.197%。2027 年开始时更低总敞口。1 月 27 日加息可能性很高。
- WOLF，线外：标普全年 +6.14%，收 7,265.61。苹果 +24.1%，英伟达 -27.7%。铜关税今天起算。加拿大汽车关税被写成可能到 50%，并注明还没有正式确定。
- Kobeissi：标普全年 +6.1%。纳斯达克 100 盘中跌超 1.6%。10 年期 5.18%。铜期货 +15%。加拿大关税 1 月 4 日生效。SPR 降到 2.557 亿桶。
- StockMKTNewz：全年 +6.1%，八个月下跌。最后一天连续第六年收低。2027 年目标从 7,700 到 10,000。按揭 7.25%。
- DeItaone：黄金 3,584.70，-17%。10 年期 5.175%。加息次数 26% / 31% / 23%。Anthropic -7.1%。特朗普说还没有决定。
- Nick Timiraos，线外：10 年期 5.197%，全年 +1.044 个百分点。2 年期 4.983%，52 周新高。
- Bespoke，线外：盘中 10 年期 5.17%。年末 10 年期 5.2%。四个月下跌是 85 年来第一次。初请 188k 对 190k。
- SpotGamma，线外：7,300 和 7,250 是最重负伽马行权价，当天到期。
- Krinsky，经 DeItaone：收在 7,344 下方才确认四个月下跌。下行目标大约 6,600。这是他的门槛和目标，不是收盘。
- El-Erian：盘前 10 年期 5.14%。3 年期以外各期限过 5%。圣诞老人行情没有守住。1 月和 3 月加息定价被纪要强化。
- Bianco：年第一个交易日通常更波动。周一见。初请四周均值在历史低位。
- Barchart，线外：最后一天是十多年来最差。10 年期 5.21%。七巨头只有三家跑赢标普。
- Investing.com：三大指数收低。纳斯达克 100 盘中 -1.6%。10 年期升破 5.20%。英伟达全年 -28%。黄金 -17%，白银 -39%，比特币 -45%。COMEX 铜 +9%。
- CNBC：铜关税 1 月 1 日起 15%。芯片法案 1 月生效。下周展望标题写没有圣诞老人行情，还有死亡交叉。
- 路透：连续第四个交易日下跌。七艘触雷。伊朗准备再战。周五印度标题写油价升破 90。
- 《华尔街日报》市场账号：伊朗紧张局势升温，年末收在偏弱位置。外汇和债券周展望把就业数据写成 2027 年第一周焦点。
- Keith，线外：英伟达从泡沫高点有 -43% 和 -44% 两套。零售篮子从 6 月的年内 +22% 转到 -21%。
- TrendSpider：黄金 -18.6%。QQQ 上一次死亡交叉后底部已经出现。1 月 4 日 9:30 再开。加拿大关税《纽约时报》口径是下周开始。
- Gary，线外：特斯拉五年大约 +10%，纳斯达克 100 +68%。没有指数点位。
- Schiff：建议买入黄金和白银。铜关税不会减少进口依赖。比特币今年 -52%。
- Burry 本人：Substack 链接，没有买卖方向。Ackman 三条都没有点位。美联储三条都不是利率决定。
- 巴菲特、Liz Ann、Cathie、Cramer 这个窗口没有原创。高盛 1 条是鞋履品牌访谈，没有点位。德意志银行和 Downtown 时间线失败。

**数据和交易日的顺序。** 1 月 4 日现金开盘前，先看有没有人把 7,262.64 或 7,265.61 写成唯一收盘，有没有人把芯片限制写成已经执行，有没有人把伊朗打击写成已经开始，有没有人把加拿大关税的生效日收成一天。线外 RedDog 写第一周先看周二 ISM 制造业、周四 ISM 服务业、1 月 8 日非农。Bianco 写周一通常更波动。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 周四收盘的三套点位分开。全年涨幅的 6.14%、6.1%、6% 分开。WOLF 和 Morning Brew 的七巨头年度涨跌分开。英伟达的 -27.7% 和 -28% 分开。10 年期的 5.14%、5.175%、5.18%、5.17%、升破 5.20%、5.197%、5.2%、5.21% 分开。2 年期的 4.96%、4.983%、4.99% 分开。初请预期的 190,000、188,000、185K 分开。铜的 +15%、+9%、大约 10% 分开。黄金的 3,584.70、-17%、跌超 16%、-18.6% 分开。比特币的 -45% 和 -52% 分开。按揭的 7.25% 和 7.3% 分开。加拿大关税的 35% 和 50% 分开。生效日的 1 月 4 日、1 月 1 日、下周、未说明分开。金融时报的“小幅收涨”和三套收跌点位分开。芯片限制的 1 月生效和上一份三套日期分开。“还没有决定”和“准备打击”分开。七艘触雷和红海水雷分开。Krinsky 的 6,600 不写成指数目标共识。搜索这次是 503，全站讨论只按样本时间线整理。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Happy New Year、Anderson Cooper、Missouri、#PValley、joonie、Gifford。结束时两边都是 Happy New Year、Micah Gifford、Mizzou、#PValley、dick clark、joon。开始和结束的名单里都没有美股代码。`Happy New Year` 对得上今天休市，但趋势词本身不是股票代码。`Anderson Cooper` 和 `dick clark` 对得上跨年电视，不是股票代码。`Missouri`、`Mizzou`、`#PValley`、`joonie`、`Gifford`、`Micah Gifford`、`joon` 在样本里没有对应的美股收盘帖。

## 帖文索引

周四收盘和位置：[周四开盘](https://x.com/FirstSquawk/status/2138644352348172567)、[标普收盘](https://x.com/FirstSquawk/status/2138742368044306931)、[纳指收盘](https://x.com/FirstSquawk/status/2138742417239249366)、[道指收盘](https://x.com/FirstSquawk/status/2138742325006467546)、[RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132)、[WOLF 收盘](https://x.com/WOLF_Financial/status/2138773302089068693)、[全年 +6.1%](https://x.com/KobeissiLetter/status/2138742071691506101)、[四个月下跌](https://x.com/unusual_whales/status/2138741229055815712)。

数据、利率和芯片：[初请 190K](https://x.com/FirstSquawk/status/2138629028588462429)、[5.197%](https://x.com/NickTimiraos/status/2138744422670204935)、[加息次数概率](https://x.com/DeItaone/status/2138646330532643209)、[1 月生效](https://x.com/CNBC/status/2138892998385578390)、[2027 年目标](https://x.com/StockMKTNewz/status/2138656175000326544)。

伊朗、原油和铜：[还没有决定](https://x.com/FirstSquawk/status/2138700542964883854)、[没有迫在眉睫](https://x.com/FirstSquawk/status/2138816379738546334)、[路透七艘](https://x.com/Reuters/status/2138679092807422174)、[WTI 结算](https://x.com/FirstSquawk/status/2138720040719688065)、[布伦特结算](https://x.com/FirstSquawk/status/2138724302858207502)、[1 月 1 日起](https://x.com/CNBC/status/2138622025270714850)、[铜期货 +15%](https://x.com/KobeissiLetter/status/2138591747974517081)。

黄金、加拿大关税和日历：[黄金 3,584.70](https://x.com/DeItaone/status/2138716946527056202)、[未说明生效日](https://x.com/FirstSquawk/status/2138759100322439496)、[1 月 4 日](https://x.com/KobeissiLetter/status/2138775979669467498)、[1 月 4 日开盘](https://x.com/TrendSpider/status/2138915635711377797)、[按揭 7.25%](https://x.com/FirstSquawk/status/2138688853590573345)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2027-01-01 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 193 条、经济学人 119 条、彭博商业 99 条，是读穿后的计数。First Squawk 线外第一次部分完成，补抓后读穿，原创 129。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。BBC Business 的 0 是可见时间线仍停在 2024 年。CNBCnow 的 0 是可见时间线仍停在 2024 年。沃伦·巴菲特的 0 是可见时间线仍停在更早年份。Cathie、Liz Ann、Cramer 的 0 是可见时间线早于窗口，或窗口内没有原创。高盛的 1 条是 Talks at GS 鞋履品牌访谈，没有点位。美联储的 3 条是资产负债表和假日日历。Ackman 的 3 条没有点位。Burry 的 1 条是 Substack 链接。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,475,071 | 193 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,363,448 | 119 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,300,208 | 59 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,880 | 20 |
| 5 | [@business](https://x.com/business) | 10,523,340 | 99 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,625,436 | 0 |
| 7 | [@FT](https://x.com/FT) | 7,162,929 | 33 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,285,355 | 34 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,357,828 | 16 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,765,504 | 0 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,663,376 | 23 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,478,252 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,179 | 24 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,453,568 | 2 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,444,001 | 62 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,189,111 | 3 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,075,282 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,829,902 | 10 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,648,762 | 3 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,606,071 | 0 |
| 21 | [@chamath](https://x.com/chamath) | 2,559,806 | 2 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,455,816 | 4 |
| 23 | [@BW](https://x.com/BW) | 2,288,264 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,464 | 17 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,240 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,892 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,100,537 | 23 |
| 28 | [@markets](https://x.com/markets) | 2,042,350 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,998,868 | 23 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,816,769 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,816,544 | 10 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,776,327 | 11 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,738,272 | 7 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,010 | 8 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,189 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,666,244 | 19 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,625,441 | 3 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,559,449 | 33 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,530,728 | 3 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,485,448 | 4 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,403,808 | 1 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,847 | 4 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,387,597 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,301,628 | 1 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,251,189 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,873 | 59 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,205,441 | 3 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,202,283 | 4 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,013 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,182,387 | 34 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,500 | 3 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,400 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,169,214 | 22 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,166,060 | 1 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,737 | 1 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,126,899 | 3 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,442 | 16 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,100,470 | 8 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,613 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,894 | 4 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,086 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,041,190 | 48 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,031,607 | 4 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,697 | 42 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 944,919 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,465 | 9 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 934,638 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 919,232 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,558 | 6 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 899,236 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 882,002 | 5 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,798 | 8 |
| 73 | [@axios](https://x.com/axios) | 872,729 | 13 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,428 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,670 | 24 |
| 76 | [@Citi](https://x.com/Citi) | 852,314 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 844,895 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,552 | 2 |
| 79 | [@ecb](https://x.com/ecb) | 838,495 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 822,961 | 0 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,752 | 1 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,470 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,299 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,163 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 799,295 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,220 | 7 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,995 | 4 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,532 | 4 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 765,005 | 0 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 757,864 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,489 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 721,170 | 20 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 713,050 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,481 | 10 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,805 | 2 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 672,820 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 652,546 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,498 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,703 | 2 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,785 | 3 |
