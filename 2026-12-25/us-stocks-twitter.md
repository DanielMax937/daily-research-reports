# 美股 Twitter 观点日报 · 2026-12-25

美东周五圣诞休市。抓取结束时是美东周五清晨，周四现金已经提前收过。能分开引用的是：周四的几套期货、开盘和收盘写法、圣诞老人行情窗口的几套季节性句子、特朗普从倾向否决改成将签署芯片出口法案、Anthropic 的新高、原油的周四结算、霍尔木兹的几套船讯，以及周五亚洲收盘和中国外交部对芯片法案的反应。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-25**。触发时刻约 10:02 UTC。时间线写到 **约 10:45 UTC（北京时间 18:45，美东周五 5:45）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-24 10:48 UTC** 接到这次结束。它覆盖美东周四盘前、周四提前收盘的现金交易、周四收盘、周四盘后，以及周五圣诞休市清晨。周四现金 13:00 提前收盘。周五现金不开。下一个现金交易日是 12 月 28 日。不要把周四收盘写成周五的新收盘，也不要把周五清晨的亚洲收盘写成美股已经开盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 开始后多次 500。时间线改走数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20`。必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始是空列表。结束时两边都有词，见文末。
- First Squawk 第一次停在周五 06:35 UTC，原创 20 条是下限。补抓后读穿窗口，原创 **158** 条。路透 222 条、彭博商业 104 条、经济学人 106 条、《华尔街日报》54 条、金融时报 32 条、CNBC 27 条、零对冲 66 条、The Street 62 条、南华早报 40 条、FinancialJuice 32 条、LiveSquawk 6 条，都读穿窗口。DeItaone 窗口内 1 条，没有指数点位。德意志银行时间线仍是 500，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。Cathie Wood 窗口内有 1 条原创。高盛、美联储、Liz Ann Sonders、Nick Timiraos 的可见时间线最新帖都早于窗口，窗口内 0。沃伦·巴菲特的可见时间线最新帖仍在 2016 年。Michael Burry 本人这个窗口没有原创，买入博通的句子来自 CNBC 转述。Bill Ackman 窗口内只有转发。Charlie Bilello 窗口内只有一条转发。hmeisler 资料页是停用。JoeWeisenthal 重试后仍是 404。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-24 相同，没有对调。截止仍是 Eric Balchunas（623,852）。Morning Brew（595,207）仍在其下。Barchart（590,848）仍在线外。线外 `@garyblack00`（589,220）仍在 `@opinion`（588,635）前面。First Squawk（585,597）仍在线外。Cboe（578,323）更低。排序不代表预测准确度。67 个前 100 账号在窗口内有原创。

## 周四已经提前收盘，周五现金不开

上一份留下的周四期货继续分开。First Squawk 周四 09:02 UTC 是标普电子盘 +0.17%、纳斯达克 100 +0.15%、道指期货 +0.26%。这些都不是周四开盘，也不在这个窗口里改写。

周四盘前按帖留下。彭博商业 12:51 UTC：美国股指期货上涨，大型科技股走高。标普合约在纽约时间早上 7:28 上涨 0.2%：[7:28 期货](https://x.com/business/status/2136082224860496056)。Investing.com 12:04 UTC：华尔街股指期货小幅走高，VIX 下跌，美国和中国延长贸易休战：[期货小幅走高](https://x.com/Investingcom/status/2136070514749632632)。First Squawk 11:53 UTC：纳斯达克 100 期货涨幅扩大，升到当日高点 0.5%：[纳指期货 0.5%](https://x.com/FirstSquawk/status/2136067663889870990)。零对冲 13:25 UTC：期货上涨，中美休战延长让圣诞老人行情还在，油价下滑，帖面没有百分比：[期货上涨](https://x.com/zerohedge/status/2136090812958024145)。彭博商业 14:30 UTC：美国股指期货继续走高，休战延长让标普有望录得 9 月初以来第一次连续两周上涨，帖面没有百分比：[连续两周](https://x.com/business/status/2136107190838542385)。+0.2%、+0.5%、“小幅走高”、“期货上涨”，按帖留下。09:02 的 +0.17% 仍是上一份的清晨期货，不要改成 7:28 的 +0.2%。

周四开盘按帖留下。First Squawk 14:33 UTC：道指开盘后上涨 164.81 点，或 0.33%，报 50,271.27。标普上涨 17.62 点，或 0.24%，报 7,396.06。纳斯达克上涨 83.25 点，或 0.33%，报 25,112.21：[开盘](https://x.com/FirstSquawk/status/2136107980311711854)。Investing.com 14:42 UTC：股市高开，投资者押注圣诞老人行情，当天是提前收盘，帖面没有点位：[高开](https://x.com/Investingcom/status/2136110186314006650)。StockMKTNewz 14:33 UTC：美国股市重新开盘：[重新开盘](https://x.com/StockMKTNewz/status/2136107984497328549)。开盘点位按帖留下。不要用开盘点数去改上一份周三非官方收盘 7,376.09 / 25,021.93 / 50,088.90。开盘帖里的前收，和周三非官方收盘不是同一组数。

周四收盘按账号留下，都不是周五价格。First Squawk 18:09 UTC 写的是非官方收盘：道指上涨 385.16 点，或 0.77%，收在 50,491.62：[道指 50,491.62](https://x.com/FirstSquawk/status/2136162469995565502)。同一分钟：标普上涨 47.88 点，或 0.65%，收在 7,426.32：[标普 7,426.32](https://x.com/FirstSquawk/status/2136162485359214878)。同一分钟：纳斯达克综合指数上涨 146.48 点，或 0.59%，收在 25,175.44：[纳指 25,175.44](https://x.com/FirstSquawk/status/2136162502895624406)。18:36 UTC 的综述是另一套：标普上涨 0.7%，到将近六周高点。道指上涨 0.9%。纳斯达克 100 上涨 0.5%：[收盘综述](https://x.com/FirstSquawk/status/2136169225136042137)。Kobeissi 18:05 UTC：标普正式录得 11 月 13 日以来最高收盘，较 12 月 16 日低点上涨 8%。过去 7 个交易日市值增加 5 万亿美元：[最高收盘](https://x.com/KobeissiLetter/status/2136161364934525027)。路透 21:40 UTC：华尔街收高，主要指数在缩短的圣诞前夕交易后录得周线涨幅，大型股和中美贸易休战延长提供支撑，帖面没有点位：[周线涨幅](https://x.com/Reuters/status/2136215338005999637)。《华尔街日报》市场账号 18:43 UTC：美国股市上涨，圣诞老人行情窗口打开，帖面没有点位：[窗口打开](https://x.com/WSJmarkets/status/2136170808053477406)。Investing.com 18:49 UTC：美股圣诞前夕收高，圣诞老人行情阶段开始：[收高](https://x.com/Investingcom/status/2136172363113017458)。StockMKTNewz 18:01 UTC：美国股市现已因圣诞关闭：[圣诞关闭](https://x.com/StockMKTNewz/status/2136160290886865116)。7,426.32、+0.65%、+0.7%、纳斯达克综指 +0.59%、纳斯达克 100 +0.5%，按帖留下。不要用这些百分比去改点位，也不要把纳斯达克综指和纳斯达克 100 收成同一个涨幅。

盘中句子按时间留下。Kobeissi 15:07 UTC：标普再涨 0.7%，到 11 月 16 日以来最高。纳斯达克 100 上涨 0.8%。标普较自身低点上涨 8%，距离新高不到 6%：[盘中新高](https://x.com/KobeissiLetter/status/2136116537589469635)。16:30 UTC：空头开始投降。自 12 月 17 日以来标普上涨 6.5%，距离新高大约 5.5%：[空头投降](https://x.com/KobeissiLetter/status/2136137325390233644)。11 月 16 日和 11 月 13 日按时间留下，不要收成同一个“最高”。

亚洲是另一组。First Squawk 周五 06:34 UTC：日经收在 60,245.04，下跌 0.6%：[日经 60,245.04](https://x.com/FirstSquawk/status/2136349775058657638)。同一分钟：东证下跌 0.4%，到 3,910.96：[东证](https://x.com/FirstSquawk/status/2136349753743118445)。CNBC 周五 05:27 UTC：中国股市正走向两个月来最差的一周，更紧的美国芯片限制打击情绪，帖面没有点位：[中国最差一周](https://x.com/CNBC/status/2136333075743195437)。彭博商业 05:15 UTC：中国股市已经吐回上月下旬意外支持以来的全部涨幅：[吐回涨幅](https://x.com/business/status/2136329862155555287)。日经 -0.6% 是周五亚洲收盘，不是美股周五价格。

## 圣诞老人行情有几套季节性，看多和看空仍是几句并列

季节性按账号留下。Investing.com 周四 16:09 UTC：圣诞老人行情窗口今天打开。1950 年以来，这七个交易日标普平均上涨大约 1.3%。最近三年都以收低结束。它把起点写成 7,378，今年至今上涨 7.8%：[起点 7,378](https://x.com/Investingcom/status/2136132213309628694)。线外 Hedgeye 16:50 UTC：标普在圣诞老人行情窗口连续三年下跌，历史平均涨幅 1.55%：[连续三年下跌](https://x.com/Hedgeye/status/2136142412250796251)。线外 Bespoke 14:33 UTC：如果标普今天收高，将是连续第七年在圣诞前最后一个交易日上涨，追平截至 1982 年的最长纪录：[七年连涨](https://x.com/bespokeinvest/status/2136107933326778860)。Business Insider 13:30 UTC：窗口从 12 月 24 日持续到 2027 年 1 月 5 日：[窗口日期](https://x.com/BusinessInsider/status/2136092054467825897)。1.3% 和 1.55%、最近三年收低和连续三年下跌，按帖留下。7,378 是 Investing.com 写的窗口起点，不是周四非官方收盘 7,426.32。

位置按帖留下。线外 SpotGamma 周四 13:42 UTC：芯片昨天反弹，英伟达上涨 4.3%。标普 gamma 盘前中性。TRACE 上标普刚好在 7,400 看涨墙下方，上方正 gamma，下方负 gamma。过去一个月几乎到处都是负 gamma：[7,400](https://x.com/spotgamma/status/2136095258320494877)。周五 01:58 UTC：12 月 22 日 TRACE 在 7,305 显示标普 gamma 为 -35 亿美元。再高 50 点就是正值：[7,305](https://x.com/spotgamma/status/2136280299386618028)。Bianco 19:55 UTC：经过 12% 的回调后，11 月 20 日和 12 月 15 日双底。标普过去 7 个交易日上涨 7.8%。已经收回前一段跌幅的一半以上，今天创出高于 12 月 2 日高点的更高高点：[双底后 7.8%](https://x.com/biancoresearch/status/2136189028860940567)。线外 Bespoke 13:52 UTC：标普已经离开极度超卖，回到中性，仍略低于 50 日均线。超买股票占比刚刚超过超卖股票占比：[回到中性](https://x.com/bespokeinvest/status/2136097685585133791)。7,400、7,305、7,378、7,426.32，按帖留下。周四非官方收盘已经高于 7,400。

其他句子按账号留下。Kobeissi 盘中写短线轧空还在继续。线外 Barchart 21:03 UTC：股市恐惧与贪婪指数升到 8 月以来最高：[恐惧贪婪](https://x.com/Barchart/status/2136206050587971820)。线外 Keith McCullough 10:53 UTC：标普短期日历波动率在 12 月周期低点 6,894 之后，10 天里从 33 降到 12：[波动率 33 到 12](https://x.com/KeithMcCullough/status/2136052705915175045)。10:56 UTC：昨天标普无量上涨里，三分之一来自英伟达和博通：[三分之一](https://x.com/KeithMcCullough/status/2136053381701480650)。线外 Hedgeye 18:54 UTC：VIX 收在 14 开头：[VIX 14 开头](https://x.com/Hedgeye/status/2136173749389217806)。14 开头是 Hedgeye 的写法，这个窗口没有找到 VIX 的两位小数收盘。上一份 SpotGamma 的 15.68 不要被改写。El-Erian 17:45 UTC：尽管宏观数据互相分歧、国会科技出口限制还在等特朗普签字、标普下调英伟达评级，股市仍走出一段异常平静的圣诞老人行情：[平静的圣诞行情](https://x.com/elerianm/status/2136156237918097814)。APompliano 15:27 UTC 转述 Dan Ives：仍是科技牛市，这不是熊市，只是几个月的完美风暴造成大幅回撤：[仍是牛市](https://x.com/APompliano/status/2136121704237728245)。16:03 UTC：圣诞老人行情已经到来：[行情到来](https://x.com/APompliano/status/2136130643415466176)。TrendSpider 16:55 UTC：圣诞老人也许找到了入场点，并点名 SPY：[SPY](https://x.com/TrendSpider/status/2136143672899244100)。The Street 周五 06:00 UTC 转述 Osaic 的 Phil Blancato：2027 年股市仍有上涨空间，但进一步加息可能改变这个看法，帖面没有新的目标点位：[Blancato](https://x.com/TheStreet/status/2136341233928655067)。上一份 Blancato 的 2027 年上涨 10% 到 15%，这个窗口没有重写。

线外 RedDog 这个窗口没有给出新的标普点位。13:01 UTC：他认为谷歌会在随后几个交易日回补上方缺口：[谷歌缺口](https://x.com/RedDogT3/status/2136084851908653350)。17:01 UTC：收盘指令已经挂出。11 月 20 日买入以来上涨 7.5% 之后，BOS 账户将减半：[减半](https://x.com/RedDogT3/status/2136145179111284764)。上一份的 7,277、7,366、SPY 740 美元，这个窗口没有重发。

## 芯片法案从倾向否决改成将签署，周五仍没有已经签字的帖

出口管制按时间留下。上一份写到法案仍未签字，特朗普被写成倾向否决。这个窗口句子改了。LiveSquawk 周四 13:02 UTC：无论是否否决，国会都在推进更多芯片法案：[更多芯片法案](https://x.com/LiveSquawk/status/2136085174580396168)。SquawkCNBC 13:40 UTC 仍写特朗普对这项两党法案表现出犹豫：[仍写犹豫](https://x.com/SquawkCNBC/status/2136094678399218031)。FinancialJuice 17:44 UTC：特朗普将签署出口管制法案。NBC 的写法是他将“很快”签署国会通过的芯片出口管制：[很快签署](https://x.com/financialjuice/status/2136156060230603096)。同一分钟：特朗普说尽管法案可能带来问题，他仍会签署：[尽管有问题](https://x.com/financialjuice/status/2136156247204491768)。First Squawk 17:56 UTC 和 18:06 UTC 转述同一组 NBC 句子：[NBC 将签署](https://x.com/FirstSquawk/status/2136161585630736541)。Axios 18:41 UTC：特朗普说他将签署打击芯片出口的法案：[Axios](https://x.com/axios/status/2136170296402968633)。《华尔街日报》21:00 UTC：特朗普计划签署限制向美国对手出口先进芯片的立法，尽管他对法案有保留：[计划签署](https://x.com/WSJ/status/2136205276449517591)。金融时报 22:26 UTC：特朗普准备对中国实施人工智能芯片出口管制：[准备实施](https://x.com/FT/status/2136226975727415777)。First Squawk 22:32 UTC：特朗普说他今晚将阅读芯片出口管制法案：[今晚阅读](https://x.com/FirstSquawk/status/2136228522498957515)。FinancialJuice 同一时刻：他将阅读法案，并且会签署：[阅读并签署](https://x.com/financialjuice/status/2136226159448973452)。SJosephBurns 17:10 UTC：特朗普确认将签署两党《出口管制现代化法案》，不会否决，法案送到后会“很快”签署，并点名 SMH：[不会否决](https://x.com/SJosephBurns/status/2136157485354430877)。Yahoo Finance 18:21 UTC：特朗普示意将签署这项两党法案，帖面没有签字时间：[Yahoo 将签署](https://x.com/YahooFinance/status/2136171128880041988)。“犹豫”、“很快签署”、“计划签署”、“今晚阅读”、“不会否决”，按时间留下。抓取结束前，样本账号没有发出已经签字的帖。

中国反应按帖留下。路透商业账号周四 13:15 UTC：北京警告，如果美国实施限制中国获取先进人工智能芯片的新立法，将采取坚决反制：[坚决反制](https://x.com/ReutersBiz/status/2136088251287167417)。FinancialJuice 19:55 UTC：中国驻华盛顿使馆重复要求美国停止把经贸和科技问题政治化、武器化，并停止立法进程，否则将坚决反制：[使馆](https://x.com/financialjuice/status/2136189039996809681)。First Squawk 周五 07:09 UTC：中国外交部说，没有人能从特朗普计划签署芯片法案中获益，美国也不例外：[没有人获益](https://x.com/FirstSquawk/status/2136358719256686644)。同一分钟：外交部敦促美国不要让芯片法案生效，否则将坚决反制：[不要生效](https://x.com/FirstSquawk/status/2136358770485952543)。南华早报周五 04:47 UTC 另有一句：特朗普示意对华芯片限制是选择性的，只有“顶级”技术不能出口：[只限顶级](https://x.com/SCMPNews/status/2136322825304875073)。“全面法案将签署”和“只限顶级”按帖留下，不要收成同一种管制。

Kevin O'Leary 16:34 UTC：完全切断对华芯片出口可能是战略错误。让中国落后美国一两代，美国仍保有优势。完全切断，会促使对方自己做：[切断的代价](https://x.com/kevinolearytv/status/2136138557672612149)。这是他的判断，不是已经发生的全面禁运。

## Anthropic 再创新高，英伟达周四只有收盘涨幅

Anthropic 按帖留下。Kobeissi 周四 15:42 UTC：Anthropic 股价创历史新高 160 美元，市值 2.1 万亿美元。它已经大于 SpaceX，成为全球第六大上市公司。较 11 月 25 日低点上涨 119%：[160 美元](https://x.com/KobeissiLetter/status/2136125341815247016)。零对冲 14:53 UTC：Anthropic 完全稀释市值 2.9 万亿美元，距离英伟达只差 5,000 亿：[2.9 万亿](https://x.com/zerohedge/status/2136113077871382808)。福布斯 17:55 UTC：Anthropic 在乐观报道和 Claude 发布后冲到历史新高，帖面没有价格：[新高标题](https://x.com/Forbes/status/2136158746548068640)。19:45 UTC：周四再创历史新高，帖面仍没有美元收盘价：[再创新高](https://x.com/Forbes/status/2136186404669632852)。160 美元是盘中新高，不是收盘价。2.1 万亿和 2.9 万亿按账号留下。上一份盘中 151.84 美元不要被 160 美元改写成周三价格。

英伟达这个窗口没有单独的周四美元收盘价。线外 SpotGamma 把周三写成上涨 4.3%，对得上上一份 WOLF 的收盘地图 +4.4%，不要改成周四涨幅。线外 WOLF 周四 21:18 UTC 的圣诞前夕地图：微软 +1.4%，谷歌 +1.2%，苹果 +1.0%。芯片股回落，Marvell -2.4%，英特尔 -1.6%，美光 -1.4%。英伟达仍收高 0.7%：[圣诞前夕地图](https://x.com/WOLF_Financial/status/2136209801696968849)。+0.7% 是收盘地图，没有美元收盘价。The Street 14:40 UTC：标普下调评级后，这只股票再次下滑，帖面没有点名，也没有周四涨跌幅。链接标题写的是英伟达：[评级余波](https://x.com/TheStreet/status/2136109668720144785)。22:00 UTC 的标题是一个绿色交易日没有消除更深的疑虑。链接标题写的是 Cramer 把英伟达和 AMD 分开：[分开写](https://x.com/TheStreet/status/2136220474686267683)。TrendSpider 22:00 UTC：英伟达在需要的位置获得买盘，帖面没有价格：[获得买盘](https://x.com/TrendSpider/status/2136220388137021477)。

其他被点名的名字按帖留下。CNBC 14:22 UTC：Michael Burry 买入博通，并称在英伟达主导地位消退时，博通是“天然赢家”：[Burry 买博通](https://x.com/CNBC/status/2136105238419407286)。FinancialJuice 14:21 UTC 转述同一句：[FinancialJuice 转述](https://x.com/financialjuice/status/2136105059138089020)。Burry 本人这个窗口没有发帖。线外 WOLF 13:00 UTC：Ares 以每股 11 美元现金收购 XPLR Infrastructure。这是周三收盘 5.51 美元的两倍。盘前 XIFR 上涨 94%，到 10.69 美元：[XIFR 10.69](https://x.com/WOLF_Financial/status/2136084643161964584)。10.69 美元是盘前，不是收盘。线外 Gary Black 14:21 UTC：特斯拉全自动驾驶 Cybercab 自己开到奥斯汀第一位零售买家门口：[Cybercab](https://x.com/garyblack00/status/2136105090108842314)。14:54 UTC：特斯拉在 Consumer Reports 车主满意度调查里升到第一：[满意度第一](https://x.com/garyblack00/status/2136113204988129722)。Cathie Wood 13:53 UTC：电信泡沫结束于产能过剩。今天的人工智能周期面对的是可能持续的芯片短缺。她认为这场技术革命仍早：[芯片短缺](https://x.com/CathieDWood/status/2136097813666906446)。线外 Barchart 周五 01:56 UTC：Alphabet 有望成为 2010 年以来第五次全年收跌。2010 年以来，每次收跌年之后都正好跟着三个上涨年：[Alphabet 收跌年](https://x.com/Barchart/status/2136279951737291006)。The Street 17:40 UTC：这家银行最新的标普看法让投资者追问下一步，帖面没有点名，也没有新的点位。链接标题写的是花旗重置标普目标价：[花旗目标价](https://x.com/TheStreet/status/2136154975424102662)。线外 WOLF 17:58 UTC 发了华尔街对 2027 年标普的目标图，帖面没有写出数字：[2027 目标图](https://x.com/WOLF_Financial/status/2136159575602770092)。没有数字的目标图，不补点位。

## 油价有周四结算，船讯没有收成一种状态

上一份的周三结算继续分开：WTI 81.29，布伦特 90.65。

周四结算按帖留下。FinancialJuice 18:34 UTC：NYMEX 2 月 WTI 结算下跌 36 美分，或 0.44%，到 80.93 美元：[WTI 80.93](https://x.com/financialjuice/status/2136168572460380601)。18:42 UTC：ICE 布伦特结算上涨 15 美分，或 0.17%，到 90.80 美元：[布伦特 90.80](https://x.com/financialjuice/status/2136170657641894347)。同一张 WTI 帖还写天然气 1 月合约结算 3.4440 美元。First Squawk 23:01 UTC 写美国天然气期货下跌 2.8%，到 3.444 美元：[天然气 3.444](https://x.com/FirstSquawk/status/2136235847213285562)。这个窗口没有找到 First Squawk 的 WTI 或布伦特结算帖。

周四油价标题按帖留下。路透 11:10 UTC：油价企稳，特朗普缓和伊朗担忧，同时有油轮遇袭，帖面没有价格：[油价企稳](https://x.com/Reuters/status/2136056812231127042)。12:15 UTC：特朗普排除立即对伊朗采取军事行动后，油价扩大跌幅：[排除立即行动](https://x.com/Reuters/status/2136073151427527149)。First Squawk 23:44 UTC：特朗普说油价正在下跌，并预期还会再跌：[还会再跌](https://x.com/FirstSquawk/status/2136246747093725213)。零对冲 11:30 UTC 的标题是史上最大石油冲击之后，布伦特回到 80 美元区间，帖面没有结算价：[回到 80 美元区间](https://x.com/zerohedge/status/2136061875808862589)。80 美元区间不是周四结算 90.80。线外 Keith 11:17 UTC：原油的四季度崩跌还在继续，从 9 月通胀周期高点下跌 24%：[Keith 原油](https://x.com/KeithMcCullough/status/2136058691120160906)。-24% 是他的句子，不要改结算的 -0.44%。Hanke 11:45 UTC 转述 Helima Croft：如果中东供应中断持续，布伦特 2027 年可能到 120 美元。他不接受原油过剩的说法：[120 美元](https://x.com/steve_hanke/status/2136065601730957694)。120 美元是预期，不是现价。周五 10:00 UTC：美国战略石油储备上周再减少 370 万桶，到创纪录低点 2.594 亿桶：[战略储备](https://x.com/steve_hanke/status/2136401586528108905)。

船讯按地点留下。First Squawk 周四 18:18 UTC：伊朗军方称又一艘油轮在霍尔木兹以东起火，来源是 Fars：[又一艘起火](https://x.com/FirstSquawk/status/2136164680385306708)。FinancialJuice 17:44 UTC：英国海上贸易行动办公室收到报告，阿曼 Khasab 东北 19 海里发生事件，帖面没有说船种：[Khasab 事件](https://x.com/financialjuice/status/2136156081412079989)。First Squawk 19:33 UTC：财长 Bessent 说伊朗在霍尔木兹油轮触雷一事上撒谎，海峡对除伊朗以外的所有船只开放：[Bessent 开放](https://x.com/FirstSquawk/status/2136183445051347179)。Bessent 本人 19:27 UTC 写同一句，并说伊朗海军已经被击沉：[本人帖](https://x.com/SecScottBessent/status/2136182088835781019)。First Squawk 周五 08:06 UTC：伊朗说两艘油轮在霍尔木兹附近触雷起火：[周五两艘](https://x.com/FirstSquawk/status/2136372896587296777)。Hanke 周四 14:50 UTC 仍写霍尔木兹被关闭：[仍写关闭](https://x.com/steve_hanke/status/2136112158966435978)。“又一艘”、“两艘”、“开放”、“关闭”，按帖留下，不要加成一个艘数，也不要把 Bessent 的开放写成海峡已经恢复正常。上一份周四清晨的“油轮未被击中”和“拖船”不在这个窗口里改写。

## 利率、黄金、比特币和已经公布的其他数字

利率句子继续并列。First Squawk 周四收盘综述写国债收益率升到 5.03%，市场在计价美联储进一步加息：[收益率 5.03%](https://x.com/FirstSquawk/status/2136169235760246964)。CNBC 15:40 UTC：11 月通胀仍高，核心通胀升到多年高点，加大美联储新年继续加息的压力，帖面没有新的 PCE 数字：[继续加息压力](https://x.com/CNBC/status/2136124760371122384)。unusual_whales 14:37 UTC：纽约联储主席威廉姆斯说，明年可能还需要“进一步紧缩”，才能把通胀带回 2%。他看到 2029 年才回到目标。市场预期一月再加息一次：[威廉姆斯](https://x.com/unusual_whales/status/2136108886767935807)。线外 Hedgeye 19:34 UTC 复述核心 PCE 11 月升到 3.4%，2023 年末以来最高，连续第四个月上升：[核心 3.4%](https://x.com/Hedgeye/status/2136183629172691454)。Hanke 21:45 UTC 也写核心 PCE 3.4%：[Hanke 3.4%](https://x.com/steve_hanke/status/2136216596834107473)。FinancialJuice 13:59 UTC：有效联邦基金利率 12 月 23 日 4.14%，前一日也是 4.14%：[有效利率 4.14%](https://x.com/financialjuice/status/2136099497256087801)。First Squawk 17:02 UTC：截至 12 月 24 日当周，30 年期固定抵押贷款平均利率 7.21%，前一周 7.15%：[房贷 7.21%](https://x.com/FirstSquawk/status/2136145497866088955)。5.03% 是综述里的收益率，这个窗口没有找到 10 年期的单独收盘帖。3.4% 是复述周三已经公布的核心 PCE，不是周四新发布。

日历按帖留下。StockMKTNewz 周四 12:04 UTC：今天股市至少开一部分，13:00 ET 提前收盘，明天圣诞全天休市：[假期提醒](https://x.com/StockMKTNewz/status/2136070443669074000)。路透 15:50 UTC：投资者盯着美联储会议纪要，为波动的一年收尾，帖面没有点位：[会议纪要](https://x.com/Reuters/status/2136127307953692830)。CNBC 17:22 UTC 的标题是投资者在 2026 年最后一周关注什么，帖面没有列出具体数据：[最后一周](https://x.com/CNBC/status/2136150537665904711)。路透周五没有新的美股现金交易。

黄金按帖留下。路透周四 12:10 UTC：美元回落，黄金上涨，美联储加息担忧仍在，帖面没有价格：[黄金上涨](https://x.com/Reuters/status/2136071912522494064)。First Squawk 21:37 UTC：黄金上涨 0.4%，到 3,639.41 美元。油价回落和美元下跌 0.2% 支撑金价。白银上涨 1%，到 42.63 美元：[3,639.41](https://x.com/FirstSquawk/status/2136214707350688055)。unusual_whales 12:57 UTC：瑞银看到 2027 年底黄金 5,000 美元、白银 90 美元：[瑞银 5,000](https://x.com/unusual_whales/status/2136083720956424648)。5,000 美元是预期，不是现价。上一份的 3,623.36 不要被 3,639.41 改写。

比特币按帖留下。彭博商业周四 11:45 UTC：油价回落和科技股反弹提升风险偏好，比特币上涨，帖面没有价格：[比特币上涨](https://x.com/business/status/2136065627508916643)。Kobeissi 15:30 UTC：比特币升破 49,000 美元，ETH 接近 1,600 美元。过去 60 分钟有 1 亿美元杠杆空头被清算：[升破 49,000](https://x.com/KobeissiLetter/status/2136122226059751884)。First Squawk 收盘综述：比特币上涨 4.8%，到 49,190 美元：[49,190](https://x.com/FirstSquawk/status/2136169235760246964)。Scaramucci 19:27 UTC：情绪停在极度恐惧，比特币正在敲 50,000 美元的门：[敲 50,000](https://x.com/Scaramucci/status/2136182101439283565)。CNBC 周五 04:00 UTC 写比特币曾跌破 41,000 美元，随后回到 50,000 美元上方，那是量子威胁讨论里的回顾，不是周四收盘：[量子回顾](https://x.com/CNBC/status/2136310987200274807)。49,000、49,190、敲 50,000 的门，按帖留下。不要把量子回顾里的 41,000 写成周四价格。上一份盘前 4.73 万美元不要被 49,190 改写。

其他句子按帖留下。Kobeissi 17:38 UTC：美元指数有望录得连续第九周上涨，2024 年 11 月以来最长，期间上涨 4.3%：[美元九周](https://x.com/KobeissiLetter/status/2136154593000391000)。First Squawk 综述写美元下跌 0.3%，和 Kobeissi 的周线不是同一句。unusual_whales 12:37 UTC：高盛把 2027 年美国 GDP 增速预期从 2.3% 下调到 2.0%：[高盛 2.0%](https://x.com/unusual_whales/status/2136078687787487430)。12:17 UTC：美银基金经理调查里，最大风险是人工智能泡沫 35%，以及人工智能超大规模云厂商信用事件 34%：[基金经理风险](https://x.com/unusual_whales/status/2136073654605951008)。Kobeissi 21:52 UTC 复述 11 月新屋销售年化 562,000，环比 -11.1%：[新屋复述](https://x.com/KobeissiLetter/status/2136218463387501036)。这是周三已经公布的数字，不是周四新发布。Investing.com 周五 10:17 UTC：日本 12 月东京核心 CPI 同比 3.1%，预期 3.2%，前值 2.9%：[东京核心 3.1%](https://x.com/Investingcom/status/2136405886801248721)。First Squawk 23:31 UTC 把前值写成 2.8%，核心 3.1%，低于预期 3.2%：[前值 2.8%](https://x.com/FirstSquawk/status/2136243316534730948)。前值 2.9% 和 2.8% 按帖留下。MarketWatch 周五 03:11 UTC 转述高盛：如果去掉美联储议息日和议息前一天的回报，标普会在 3,290，比当前水平低 55%：[去掉议息日](https://x.com/MarketWatch/status/2136296878920634602)。3,290 是反事实，不是现价。

## 要盯住的五件事

1. **周四已经提前收盘，周五现金不开。** 能引用的收盘是 First Squawk 的非官方 7,426.32 / 25,175.44 / 50,491.62，综述的 +0.7% / +0.5% / +0.9%，以及 Kobeissi 的 11 月 13 日以来最高收盘。开盘是 7,396.06 / 25,112.21 / 50,271.27。周五只有日经 60,245.04（-0.6%）和东证 3,910.96（-0.4%）。下一个现金交易日是 12 月 28 日。
2. **7,426.32 已经高于 7,400，7,378 是窗口起点。** SpotGamma 把 7,400 写成看涨墙。Investing.com 把圣诞老人行情起点写成 7,378。Hedgeye 写连续三年在这个窗口下跌，Investing.com 写最近三年收低。Bespoke 写若周四收高，就是连续第七年圣诞前上涨。这些句子不要收成一个年底方向。
3. **芯片法案被写成将签署，抓取结束时仍没有已经签字的帖。** 特朗普被写成很快签署、尽管有问题仍签署、今晚阅读。中国外交部周五要求法案不要生效。南华早报另写只限顶级技术。Anthropic 盘中新高 160 美元。英伟达周四收盘地图 +0.7%，没有美元收盘价。
4. **油价和船讯没有收成一套。** 周四结算是 WTI 80.93、布伦特 90.80。零对冲标题里的布伦特 80 美元区间不是结算。周四“又一艘起火”、周五“两艘触雷”、Bessent 的“海峡开放”、Hanke 的“海峡关闭”，按帖留下。
5. **利率和季节性都还是几句并列。** 收益率综述 5.03%。威廉姆斯说明年可能还要再紧缩。核心 PCE 3.4% 是复述。VIX 只有 14 开头。黄金 3,639.41。比特币综述 49,190。12 月 28 日现金才重新开盘。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周五现金不开。期货、盘前涨跌和盘中价格都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周四非官方收盘，线外 | 标普、纳指、道指 | 7,426.32（+0.65%），25,175.44（+0.59%），50,491.62（+0.77%） | [标普 7,426.32](https://x.com/FirstSquawk/status/2136162485359214878) |
| 收盘综述，线外 | 标普、纳指 100、道指 | +0.7% / +0.5% / +0.9%。没有点位 | [收盘综述](https://x.com/FirstSquawk/status/2136169225136042137) |
| 周四开盘，线外 | 标普、纳指、道指 | 7,396.06（+0.24%），25,112.21（+0.33%），50,271.27（+0.33%） | [开盘](https://x.com/FirstSquawk/status/2136107980311711854) |
| 7:28 期货 | 标普 | +0.2%。不是开盘 | [7:28 期货](https://x.com/business/status/2136082224860496056) |
| 看涨墙，线外 | 标普 | 盘前刚好在 7,400 下方。收盘 7,426.32 已高于 7,400 | [7,400](https://x.com/spotgamma/status/2136095258320494877) |
| 窗口起点 | 标普 | 圣诞老人行情起点 7,378。今年至今 +7.8% | [起点 7,378](https://x.com/Investingcom/status/2136132213309628694) |
| 盘中新高 | ANT | 160 美元，市值 2.1 万亿。不是收盘价 | [160 美元](https://x.com/KobeissiLetter/status/2136125341815247016) |
| 完全稀释 | ANT | 市值 2.9 万亿。和 2.1 万亿分开 | [2.9 万亿](https://x.com/zerohedge/status/2136113077871382808) |
| 收盘地图，线外 | NVDA、MSFT、芯片 | 英伟达 +0.7%。微软 +1.4%。MRVL -2.4%。没有美元收盘价 | [圣诞前夕地图](https://x.com/WOLF_Financial/status/2136209801696968849) |
| 转述买入 | AVGO、NVDA | Burry 买入博通。本人没有发帖 | [Burry 买博通](https://x.com/CNBC/status/2136105238419407286) |
| 盘前，线外 | XIFR | Ares 11 美元收购。盘前 +94% 到 10.69 美元 | [XIFR 10.69](https://x.com/WOLF_Financial/status/2136084643161964584) |
| 将签署 | 芯片法案 | 很快签署。今晚阅读。仍没有已经签字的帖 | [很快签署](https://x.com/financialjuice/status/2136156060230603096) |
| 反制，线外 | 芯片法案 | 中国外交部要求法案不要生效 | [不要生效](https://x.com/FirstSquawk/status/2136358770485952543) |
| 周四结算 | 原油 | WTI 80.93（-0.44%）。布伦特 90.80（+0.17%） | [WTI 80.93](https://x.com/financialjuice/status/2136168572460380601) |
| 船讯分开 | 霍尔木兹 | 周四又一艘起火。周五两艘触雷。Bessent 写开放。Hanke 写关闭 | [周五两艘](https://x.com/FirstSquawk/status/2136372896587296777) |
| 收益率，线外 | 10 年期 | 综述升到 5.03%。没有单独收盘帖 | [收益率 5.03%](https://x.com/FirstSquawk/status/2136169235760246964) |
| 黄金，线外 | 黄金、白银 | 黄金 +0.4% 到 3,639.41。白银 +1% 到 42.63 | [3,639.41](https://x.com/FirstSquawk/status/2136214707350688055) |
| 比特币，线外 | 比特币 | 综述 +4.8% 到 49,190。盘中升破 49,000 | [49,190](https://x.com/FirstSquawk/status/2136169235760246964) |
| 周五亚洲，线外 | 日经、东证 | 60,245.04（-0.6%），3,910.96（-0.4%） | [日经 60,245.04](https://x.com/FirstSquawk/status/2136349775058657638) |
| 季节性，线外 | 标普、VIX | 窗口连续三年下跌。VIX 收在 14 开头 | [连续三年下跌](https://x.com/Hedgeye/status/2136142412250796251) |

7,426.32 是周四非官方收盘。+0.2% 是周四 7:28 的期货。160 美元是 Anthropic 盘中。+0.7% 是英伟达收盘地图。80.93 和 90.80 是周四结算。120 美元、5,000 美元和 7,400 是预期或条件，不是现价。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周五清晨。现金休市。已经写下来的锚是：周四收盘有几套写法；7,400 已被非官方收盘越过；芯片法案被写成将签署；Anthropic 和英伟达的价格按时间分开；油价有结算；船讯没有收成一种状态。

**7,426.32 会不会被改成 +0.7%，7:28 的 +0.2% 会不会被写成开盘。** 触发器是 First Squawk 的点位和百分比、综述的 +0.7% / +0.5% / +0.9%、彭博的 +0.2%、First Squawk 的纳指期货 0.5%，仍然分开。它失败的条件，是有人把纳斯达克综指 +0.59% 写成纳斯达克 100 的收盘，用 +0.7% 倒推点位，或者把 7:28 的期货写成周四现金开盘。

**7,400 会不会被写成还没越过，7,378 会不会被写成周四收盘。** 触发器是 SpotGamma 的 7,400、Investing.com 的 7,378、周四非官方收盘 7,426.32、Bianco 的 7.8%，仍然并列。它失败的条件，是有人把 7,378 写成周四收盘，把 7,400 写成收盘后仍未到达，或者把周三的 7,376.09 写成周四收盘。

**160 美元会不会写成 Anthropic 收盘，英伟达的 +0.7% 会不会被补成美元价。** 触发器是 160 美元、2.1 万亿、2.9 万亿、英伟达 +0.7%、微软 +1.4%、MRVL -2.4%，仍然按时间分开。它失败的条件，是有人把 160 美元写成周四收盘，把 2.9 万亿写成 2.1 万亿，或者给英伟达补一个帖面上没有的美元收盘价。

**80.93 会不会被 80 美元区间改写，几套船讯会不会收成一个艘数。** 触发器是 WTI 80.93、布伦特 90.80、零对冲的 80 美元区间、Keith 的 -24%、周四又一艘、周五两艘、Bessent 的开放、Hanke 的关闭，仍然分开。它失败的条件，是有人把 80 美元区间写成结算，把两艘和又一艘加成一个总数，或者把 Bessent 的开放写成 Hanke 已经改口。

**5.03% 会不会被写成唯一的利率句子，法案会不会被写成已经签字。** 触发器是 5.03%、威廉姆斯的进一步紧缩、核心 3.4% 复述、很快签署、今晚阅读、周五外交部不要生效、南华早报的只限顶级，仍然分开。它失败的条件，是有人把 4.14% 写成 10 年期，把 3.4% 写成周四新发布，或者把“将签署”写成“已经签字”。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 28 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周四提前收盘、周四盘后和周五休市。周五现金没有交易。

**开盘前只核对五样东西。** 指数是停在“周四收盘几套写法分开，周五没有新的美股收盘”，还是有人把日经 -0.6% 写成美股周五价格。位置是停在“7,426.32 是收盘，7,400 是条件，7,378 是窗口起点”，还是被收成一个方向。芯片是停在“将签署、尚未见到签字帖、Anthropic 160 美元、英伟达 +0.7%”，还是被写成法案已经生效。原油是停在“80.93 和 90.80 是结算，船讯分开”，还是被收成海峡已经关闭或已经重开。利率是停在“5.03%、进一步紧缩、核心 3.4% 复述”，还是被收成一个收益率。五样里，芯片法案还没有签字帖。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周四非官方收盘 7,426.32 / 25,175.44 / 50,491.62。开盘 7,396.06 / 25,112.21 / 50,271.27。综述 +0.7% / +0.5% / +0.9%。黄金 3,639.41。比特币 49,190。收益率 5.03%。周五日经 -0.6%。
- 彭博商业：周四 7:28 标普期货 +0.2%。休战延长后期货继续走高。
- Kobeissi：标普周四最高收盘自 11 月 13 日。Anthropic 盘中 160 美元、2.1 万亿。比特币升破 49,000。
- SpotGamma，线外：7,400 看涨墙。12 月 22 日 7,305 附近 gamma 为负。
- Investing.com：圣诞老人行情起点 7,378。窗口平均 +1.3%，最近三年收低。
- Hedgeye，线外：窗口连续三年下跌，历史平均 +1.55%。VIX 收在 14 开头。核心 PCE 3.4% 是复述。
- Bespoke，线外：标普回到中性，仍略低于 50 日均线。周四若收高，就是连续第七年圣诞前上涨。
- Bianco：双底后 7 个交易日 +7.8%，并创高于 12 月 2 日的更高高点。
- WOLF Financial，线外：英伟达周四 +0.7%。微软 +1.4%。XIFR 盘前 10.69 美元。
- RedDog，线外：谷歌可能回补缺口。BOS 账户在 11 月 20 日买入上涨 7.5% 后减半。这个窗口没有新的标普点位。
- Cathie Wood：人工智能周期的约束是芯片短缺，革命仍早。
- Dan Ives，经 Pompliano：仍是科技牛市。
- Kevin O'Leary：完全切断对华芯片出口可能是战略错误。
- CNBC：Burry 买入博通。核心通胀多年高点，加息压力还在。
- SJosephBurns：特朗普确认将签署出口管制法案，不会否决，送到后很快签署。
- MarketWatch：高盛反事实是去掉议息日回报后标普在 3,290，不是现价。
- 威廉姆斯，经 unusual_whales：明年可能还要进一步紧缩。
- FinancialJuice：WTI 结算 80.93，布伦特结算 90.80。特朗普将签署芯片法案。
- Bessent：伊朗在油轮触雷一事上撒谎，海峡对除伊朗外开放。
- Hanke：仍写海峡关闭。布伦特 2027 年可能到 120 美元。战略储备 2.594 亿桶。
- Keith McCullough，线外：原油从 9 月高点下跌 24%。标普短期波动率从 33 降到 12。
- 路透：周四收高，周线涨幅。下周盯会议纪要。
- El-Erian：圣诞老人行情异常平静，出口限制还在等签字。
- 中国外交部，经 First Squawk：不要让芯片法案生效。
- 南华早报：另有只限顶级芯片的写法。
- 巴菲特、美联储、高盛、Liz Ann、Nick、Burry 本人这个窗口没有原创。德意志银行和 Downtown 时间线失败。Ackman 只有转发。

**数据和交易日的顺序。** 12 月 28 日现金开盘前，先看有没有人把日经 -0.6% 写成美股周五收盘，有没有人把 160 美元写成 Anthropic 收盘，有没有人把“将签署”写成“已经签字”。开盘后才看芯片法案有没有签字帖，以及圣诞老人行情窗口还剩几天。周五休市。12 月 28 日到 30 日按上一份日历是正常交易。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把 +0.2% 写成周四开盘。不把 +0.7% 改成 7,426.32。不把纳斯达克综指和纳斯达克 100 收成同一个涨幅。不把 7,378 写成周四收盘。不把 7,400 写成还没越过。不把 160 美元写成 Anthropic 收盘。不把 2.9 万亿写成 2.1 万亿。不给英伟达补美元收盘价。不把 80 美元区间写成结算。不把几套船讯加成一个艘数。不把 Bessent 的开放写成海峡已经正常。不把 3,639.41 改成上一份的 3,623.36。不把量子回顾里的 41,000 写成周四比特币价格。不把 4.14% 写成 10 年期。不把 3.4% 写成周四新发布。不把“将签署”写成“已经签字”。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时都是空列表。结束时两边都是 roulette、T-ARA、Marv、`#Texans`、Keyshawn、Murda。开始和结束的名单里都没有美股代码。`#Texans` 是橄榄球，不是一只股票。

## 帖文索引

收盘和开盘：[标普 7,426.32](https://x.com/FirstSquawk/status/2136162485359214878)、[纳指 25,175.44](https://x.com/FirstSquawk/status/2136162502895624406)、[道指 50,491.62](https://x.com/FirstSquawk/status/2136162469995565502)、[开盘](https://x.com/FirstSquawk/status/2136107980311711854)、[7:28 期货](https://x.com/business/status/2136082224860496056)、[日经 60,245.04](https://x.com/FirstSquawk/status/2136349775058657638)。

位置和季节性：[7,400](https://x.com/spotgamma/status/2136095258320494877)、[起点 7,378](https://x.com/Investingcom/status/2136132213309628694)、[连续三年下跌](https://x.com/Hedgeye/status/2136142412250796251)、[双底后 7.8%](https://x.com/biancoresearch/status/2136189028860940567)、[VIX 14 开头](https://x.com/Hedgeye/status/2136173749389217806)。

芯片和 Anthropic：[160 美元](https://x.com/KobeissiLetter/status/2136125341815247016)、[圣诞前夕地图](https://x.com/WOLF_Financial/status/2136209801696968849)、[很快签署](https://x.com/financialjuice/status/2136156060230603096)、[不要生效](https://x.com/FirstSquawk/status/2136358770485952543)、[Burry 买博通](https://x.com/CNBC/status/2136105238419407286)。

原油和船讯：[WTI 80.93](https://x.com/financialjuice/status/2136168572460380601)、[布伦特 90.80](https://x.com/financialjuice/status/2136170657641894347)、[周五两艘](https://x.com/FirstSquawk/status/2136372896587296777)、[Bessent 开放](https://x.com/FirstSquawk/status/2136183445051347179)、[仍写关闭](https://x.com/steve_hanke/status/2136112158966435978)。

利率和商品：[收益率 5.03%](https://x.com/FirstSquawk/status/2136169235760246964)、[威廉姆斯](https://x.com/unusual_whales/status/2136108886767935807)、[3,639.41](https://x.com/FirstSquawk/status/2136214707350688055)、[49,190](https://x.com/FirstSquawk/status/2136169235760246964)、[假期提醒](https://x.com/StockMKTNewz/status/2136070443669074000)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-25 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 222 条、彭博商业 104 条、经济学人 106 条、零对冲 66 条、The Street 62 条，是读穿窗口后的计数。First Squawk 线外补抓后的原创是 158。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。沃伦·巴菲特的 0 是可见时间线停在 2016 年。美联储、高盛、Liz Ann、Nick 的 0 是可见时间线早于窗口。Ackman 的 0 是窗口内只有转发。Burry 的 0 是本人没有发帖。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Hedgeye、Keith McCullough 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,467,111 | 222 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,357,702 | 106 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,294,417 | 54 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,403 | 36 |
| 5 | [@business](https://x.com/business) | 10,518,146 | 104 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,617,182 | 6 |
| 7 | [@FT](https://x.com/FT) | 7,155,800 | 32 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,281,284 | 27 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,358,962 | 23 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,743,392 | 1 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,661,066 | 22 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,470,360 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,144 | 27 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,449,565 | 9 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,441,407 | 66 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,176,124 | 0 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,064,498 | 1 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,826,584 | 8 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,636,541 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,596,617 | 1 |
| 21 | [@chamath](https://x.com/chamath) | 2,549,345 | 2 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,452,643 | 6 |
| 23 | [@BW](https://x.com/BW) | 2,288,020 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,258 | 20 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,556 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,631 | 0 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,097,839 | 13 |
| 28 | [@markets](https://x.com/markets) | 2,042,680 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,997,182 | 1 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,815,469 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,812,635 | 0 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,717 | 5 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,733,196 | 3 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,704,908 | 5 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,445 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,659,250 | 19 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,622,631 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,556,993 | 11 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,527,978 | 2 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,483,433 | 3 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,396,813 | 2 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,393,033 | 2 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,383,865 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,294,927 | 3 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,243,381 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,664 | 62 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,203,466 | 6 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,200,981 | 4 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,031 | 3 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,181,160 | 23 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,009 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,171,844 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,167,135 | 3 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,526 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,471 | 1 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,125,533 | 3 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,458 | 34 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,831 | 5 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,477 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,073,648 | 2 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,257 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,040,368 | 40 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,022,726 | 3 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,062 | 32 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,088 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,147 | 8 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 924,548 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 918,654 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,045 | 5 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 898,067 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,135 | 0 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,552 | 12 |
| 73 | [@axios](https://x.com/axios) | 871,364 | 6 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 866,957 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,472 | 22 |
| 76 | [@Citi](https://x.com/Citi) | 852,369 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,388 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,585 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 838,058 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,084 | 2 |
| 81 | [@bgurley](https://x.com/bgurley) | 817,805 | 1 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,512 | 1 |
| 83 | [@markminervini](https://x.com/markminervini) | 807,908 | 1 |
| 84 | [@economics](https://x.com/economics) | 803,550 | 0 |
| 85 | [@biancoresearch](https://x.com/biancoresearch) | 790,960 | 2 |
| 86 | [@morganhousel](https://x.com/morganhousel) | 790,612 | 0 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,833 | 4 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,821 | 4 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,097 | 0 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 751,016 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,740 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,455 | 14 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,729 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,334 | 9 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,298 | 1 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 673,148 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 651,481 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,604 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,863 | 2 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,852 | 1 |
