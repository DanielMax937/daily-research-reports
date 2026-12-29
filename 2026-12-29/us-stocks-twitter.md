# 美股 Twitter 观点日报 · 2026-12-29

美东周二现金还没开。抓取结束时是美东周二清晨，周一现金已经收过。能分开引用的是：周一开盘和收盘的几套点位、芯片出口法案的生效日写法、古巴打击之后仍并列的后续口径、原油结算和周二油价标题、黄金和 10 年期的几套报价，以及今天还没公布的房价、消费者信心和七年期拍卖。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-29**。触发时刻约 10:04 UTC。时间线写到 **约 12:10 UTC（北京时间 20:10，美东周二 7:10）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-28 10:35 UTC** 接到这次结束。它覆盖美东周一现金全天、收盘、盘后，以及周二现金开盘以前。周二现金要到美东 9:30 才开。不要把周二期货或盘前写成周二已经开盘，也不要把周一收盘写成周二的新收盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次返回 500。时间线改走数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20`。必须带浏览器 User-Agent，并加 `?_={ns}`，`Connection: close`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor.bottom`。时间线不是严格倒序，最老一条早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始是 Brian Branch、Alaska、Castro、Communist、La Habana、Havana。结束时两边都是 49ers、Libya、Castro、Communist、Havana、Gibbs。见文末。
- 路透读穿窗口后原创 218 条。补抓第一页后又多出窗口内原创，表内用 **229**。彭博商业读穿后 185 条，补抓后 **201**。CNBC 读穿后 40 条，补抓后 **42**。《华尔街日报》市场账号读穿后 12 条，补抓后 **13**。Investing.com 读穿后 29 条，补抓后 **32**。StockMKTNewz 读穿后 34 条，补抓后 **36**。First Squawk 线外读穿后原创 250 条，补抓后 **261**。经济学人 101 条、The Street 79 条、零对冲 69 条、南华早报 60 条、金融时报 44 条、FinancialJuice 53 条、DeItaone 48 条、unusual_whales 52 条、MarketWatch 19 条，都读穿窗口。德意志银行时间线仍是 500，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。BBC Business 可见时间线最新帖仍在 2024 年。CNBCnow 仍停在 2024 年。沃伦·巴菲特可见时间线仍停在更早年份。Cathie Wood、高盛、Liz Ann Sonders 的可见时间线最新帖都早于窗口，或窗口内没有原创。美联储这个窗口有 3 条原创，都是每周数据链接，没有利率决定。Michael Burry 本人这个窗口有 1 条原创，是一篇文章链接，没有买卖方向。Bill Ackman 窗口内 2 条，其中 1 条写古巴，没有点位。Luke Gromen 窗口内只有回复，原创 0。hmeisler 资料页是停用。JoeWeisenthal、BloombergMarkets 的资料页重试后仍失败。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-28 相同，没有对调。截止仍是 Eric Balchunas（623,838）。Morning Brew（595,044）仍在其下。Barchart（591,234）仍在线外。线外 `@garyblack00`（589,566）仍在 `@opinion`（588,794）前面。First Squawk（586,056）仍在线外。Cboe（578,354）更低。排序不代表预测准确度。67 个前 100 账号在窗口内有原创。

## 周一现金已经收过，周二现金还没开

上一份留下的周四收盘继续分开。First Squawk 周四非官方收盘仍是标普 7,426.32、纳斯达克综合指数 25,175.44、道指 50,491.62。这些都不是周一的新价格。线外 RedDog 上一份写过的周四标普 7,430.93，这个窗口没有被改写成周一收盘。

周一开盘按帖留下。线外 First Squawk 周一 14:32 UTC：标普开盘跌 32.23 点，或 0.43%，到 7,398.70。道指跌 121.01 点，或 0.24%，到 50,418.14。纳斯达克跌 171.64 点，或 0.68%，到 25,015.51：[周一开盘](https://x.com/FirstSquawk/status/2137557183755878488)。Investing.com 周一 13:03 UTC：道指期货跌超 200 点，交易员在权衡美国打击古巴和芯片股下跌：[道指期货跌超 200](https://x.com/Investingcom/status/2137534873166397765)。Investing.com 周一 16:12 UTC：股市低开，开始 2026 年最后一周，VIX 跳升，芯片管制和古巴打击打击情绪：[低开](https://x.com/Investingcom/status/2137582499274309714)。路透周一 16:20 UTC：华尔街因中国法案担忧和古巴打击下跌，芯片股下跌：[开盘下跌](https://x.com/Reuters/status/2137584422060773440)。Fox Business 周一 16:14 UTC：股市周一走低。英伟达、英特尔和美光早盘下跌：[早盘芯片下跌](https://x.com/FoxBusiness/status/2137582982798229611)。El-Erian 周一 12:18 UTC：美国股指期货下滑，美元走强：[期货下滑](https://x.com/elerianm/status/2137523601922466159)。线外 FinancialJuice 开盘失衡：标普 +800 万，纳斯达克 100 -700 万，道指 +800 万，七巨头 +300 万：[开盘失衡](https://x.com/financialjuice/status/2137556903119200630)。线外 SpotGamma 周一 14:00 UTC：当天开盘最大一笔是卖出 7,530 万美元标普看跌期权。宽基 ETF 方向相反，净买入看跌期权 7,800 万美元：[开盘期权](https://x.com/spotgamma/status/2137549193233220095)。线外 Bespoke 周一 16:49 UTC：SPY 出现 1993 年成立以来最大的圣诞后向下缺口：[圣诞后缺口](https://x.com/bespokeinvest/status/2137591658153676956)。这些开盘和盘中句子都不是收盘。

周一收盘按帖留下。线外 First Squawk 周一 21:04 UTC：纳斯达克非官方收盘跌 85.72 点，或 0.34%，到 25,101.43：[纳指收盘](https://x.com/FirstSquawk/status/2137655890853675297)。同一分钟：标普非官方收盘跌 13.01 点，或 0.18%，到 7,417.92：[标普收盘](https://x.com/FirstSquawk/status/2137655904229314664)。同一分钟：道指非官方收盘跌 65.50 点，或 0.13%，到 50,473.65：[道指收盘](https://x.com/FirstSquawk/status/2137655915335778636)。不要用这三组点数去改上一份周四非官方收盘。线外 First Squawk 周一 21:23 UTC 综述：标普跌 0.2%，纳斯达克 100 跌 0.3%，道指跌 0.1%。同一帖写比特币跌 2%，跌破 50,000 美元，到 48,628。黄金跌 1.2%，到 3,594 美元：[收盘综述](https://x.com/FirstSquawk/status/2137660742472245579)。0.2%、0.3%、0.1% 是综述，不要拿来替换 7,417.92、25,101.43、50,473.65。纳斯达克 100 的 -0.3% 也不要改写成综合指数的 -0.34%。Investing.com 周一 21:04 UTC：道指、标普和纳斯达克收低，限制芯片出口的法案打击科技股。帖面没有点位：[收低](https://x.com/Investingcom/status/2137656040162300100)。《华尔街日报》市场账号周一 21:37 UTC：美国股市在古巴打击后小幅下跌。帖面没有点位：[小幅下跌](https://x.com/WSJmarkets/status/2137664302089695352)。路透周一 20:30 UTC：华尔街因中国芯片管制和古巴袭击、风险偏好下降而下跌：[盘中下跌](https://x.com/Reuters/status/2137647319046603047)。路透周二 05:00 UTC：美国股市收低，因为美国对古巴的军事打击加重了地缘不确定性：[收低标题](https://x.com/Reuters/status/2137775622931767514)。Fox Business 周二 03:00 UTC：股市因人工智能交易担忧和地缘紧张小幅走低：[小幅走低](https://x.com/FoxBusiness/status/2137745474522063015)。线外 FinancialJuice 收盘失衡：标普 -11.59 亿，纳斯达克 100 +7,500 万，道指 -6.34 亿，七巨头 -1.43 亿：[收盘失衡](https://x.com/financialjuice/status/2137652496239837580)。线外 TrendSpider 周一 22:30 UTC：SPY -0.2%，QQQ -0.3%，原油收红。这是他的 ETF 写法，不是指数点位：[ETF 收盘](https://x.com/TrendSpider/status/2137677474695934451)。

收盘地图按图留下。StockMKTNewz 周一 23:15 UTC 转了 WOLF 的标普热力图，帖面没有百分比：[收盘地图](https://x.com/StockMKTNewz/status/2137688992967463199)。图上能读到的包括：NVDA 0.00%，AAPL -0.55%，GOOGL -0.96%，MSFT -0.62%，AMZN -0.09%，META -1.09%，TSLA -2.00%，MU -1.84%，AMD +0.63%，INTC +2.41%，AVGO +1.44%，LRCX +3.84%，TER +3.50%，KLAC +2.28%，HOOD -3.64%。线外 WOLF 周一 21:34 UTC 的收盘综述写：芯片设备领涨，Lam Research +3.8%，Teradyne +3.5%，KLA +2.3%。多数大型科技回落，特斯拉 -2.0%，Meta -1.1%，谷歌 -1.0%。Robinhood 是地图上最大跌幅，-3.6%：[WOLF 收盘](https://x.com/WOLF_Financial/status/2137663603440505172)。热力图的两位小数和 WOLF 综述的一位小数按来源留下，不要合成。英伟达热力图 0.00%，和 Fox Business 的早盘下跌、First Squawk 盘前美光 -5%，都按时间留下。

周二清晨继续分开。CNBC 周一 23:10 UTC：主要股指以跌势开启 2026 年最后交易周后，标普期货下滑。链接标题没有百分比：[期货下滑标题](https://x.com/CNBC/status/2137687586415976870)。《华尔街日报》市场账号周二 09:21 UTC：纳斯达克期货跟随亚洲和欧洲走高。帖面没有百分比：[纳指期货走高](https://x.com/WSJmarkets/status/2137841388771316031)。线外 RedDog 周二 10:04 UTC，截至美东 4:55：纳斯达克期货 +0.2%，标普期货 +0.1%，道指期货 -0.1%，时间是美东 4:23。同一帖写 SPY 周一收 738.58，跌 0.22%，低点 734.78，高点 739.12。QQQ 收 678.67，跌 0.32%，低点 672.19。SMH 收 451.88，涨 0.72%：[周二早报](https://x.com/RedDogT3/status/2137852303424004257)。周二 10:08 UTC：标普期货 -6。如果 QQQ 能守住 672 一带或更高，有助于这轮反弹延续：[期货 -6](https://x.com/RedDogT3/status/2137853269716431276)。+0.2% / +0.1% / -0.1%、期货 -6、738.58、678.67、451.88，都是期货或 ETF，不是周二现金收盘。CNBC 周二 11:22 UTC：市场对美国打击古巴反应平淡。链接标题没有点位：[反应平淡](https://x.com/CNBC/status/2137871980141461616)。路透周二 10:50 UTC：美元在上涨后暂停，投资者把古巴打击当作可以消化的事件：[美元暂停](https://x.com/Reuters/status/2137863717698093251)。

亚洲和欧洲按帖留下。《华尔街日报》市场账号周二 01:26 UTC：日经上涨 0.7%，市场希望美国对古巴的打击不会升级：[日经 +0.7%](https://x.com/WSJmarkets/status/2137721980321186012)。路透周二 09:35 UTC：亚洲股市上涨，因为古巴没有报复：[亚洲上涨](https://x.com/Reuters/status/2137844840905777525)。Investing.com 周二 10:34 UTC：亚太市场多数收高，台湾股市涨 2.4%：[台湾 +2.4%](https://x.com/Investingcom/status/2137859857063514317)。RedDog 早报另写日经 +0.7%、KOSPI +1.2%、恒生 +1.1%、台湾 +1.8%、SK 海力士 +2.7%。Investing.com 的台湾 +2.4% 和 RedDog 的 +1.8% 按帖留下。线外 First Squawk 周二 00:44 UTC：MSCI 亚太指数涨 0.3%。SK 海力士涨 3%。同一帖写美国股市小幅收低，标普跌 0.2%，芯片股涨 0.8%：[亚洲综述](https://x.com/FirstSquawk/status/2137711310381134254)。芯片股 +0.8% 是这条综述，不要改写成 SMH 的 +0.72%。线外 First Squawk 周二 08:03 UTC：欧洲斯托克 600 涨 0.21%：[欧洲开盘](https://x.com/FirstSquawk/status/2137821830291599852)。同一分钟：富时 100 涨 0.3%，DAX 涨 0.18%：[富时和 DAX](https://x.com/FirstSquawk/status/2137821858963878240)。彭博商业周二 08:48 UTC：欧洲股市连涨第八个交易日，全球人工智能板块上涨：[欧股八连涨](https://x.com/business/status/2137833011160698954)。彭博商业周二 10:39 UTC：新兴市场股市从周一下跌中反弹：[新兴市场反弹](https://x.com/business/status/2137860947616182378)。这些都不是美股价格。

位置按帖留下。线外 RedDog 周一 13:28 UTC：标普期货跌 42 点。他看的 SPY 位置是 736、734.81、731 到 733、726 到 727。SPCX 希望守住大约 152。ANT 要看能否收回 154.52。GOOGL 希望守住 286。TSLA 希望守住 385，更重要的是 382：[周一交易计划](https://x.com/RedDogT3/status/2137541166165864658)。周二早报把周一低点写成新的参照：SPY 734.78 守住则结构仍积极，下方 731.50 / 727，上方 740.37，再往上大约 750。QQQ 672.19 守住，下方 669 / 663.50，上方 683.40。周一计划里的 736、734.81、731–733，和周二的 734.78、731.50、727，按帖留下。TrendSpider 周一 19:10 UTC：SPY 多头在 740 还有未完成的事：[740](https://x.com/TrendSpider/status/2137627244155818025)。线外 Barchart 周二 09:06 UTC：标普有望连续第四年收涨，是 2007 年以来最长连涨：[四年连涨](https://x.com/Barchart/status/2137837536080695652)。周二 04:55 UTC：圣诞夜总看跌看涨比降到 0.61，是 2020 年 12 月以来最低，期权交易员六年来最乐观：[看跌看涨比 0.61](https://x.com/Barchart/status/2137774508660478272)。线外 Keith 周二 10:09 UTC：CNBC 口径的散户投资者昨天又跌 1.5%：[散户 -1.5%](https://x.com/KeithMcCullough/status/2137853620318060873)。线外 SpotGamma 周二 01:00 UTC：12 月 22 日，12 月 31 日到期的标普 7,250 波动率是 14.75%。两侧到期大约低一个点。做市商在那里空着一大块看跌期权：[7,250 波动率](https://x.com/spotgamma/status/2137715224253812777)。7,250 是期权位置，不是收盘价。leadlag 周一 18:30 UTC：半导体较 6 月高点低 33%，12 月三家央行加息，VIX 回到 14.82：[半导体和 VIX](https://x.com/leadlagreport/status/2137617179478564864)。14.82 是他引用的 VIX，不是 Investing.com 开盘时的“VIX 跳升”。

## 芯片法案的生效日还没写成已经执行，CXMT 被移出黑名单

出口管制按帖留下。上一份写到特朗普不签署、不否决、让法案成为法律，RedDog 写 1 月 1 日生效。这个窗口没有找到已经正式执行的帖。线外 LiveSquawk 周一 12:34 UTC：特朗普说他不会签署芯片出口管制法案，但它会在没有他签字的情况下成为法律：[不签字生效](https://x.com/LiveSquawk/status/2137527706174804233)。线外 First Squawk 周二 00:27 UTC：特朗普将允许收紧中国获取先进人工智能芯片的立法在 2027 年 1 月 2 日成为法律。部分出口限制立即生效，其余在随后几个月分阶段实施。潜在的中国报复，包括稀土出口限制，仍是主要风险：[1 月 2 日](https://x.com/FirstSquawk/status/2137707055435894957)。RedDog 周二早报仍写大约 1 月 1 日成为法律，北京警告反制，美中休战到 2027 年 7 月 10 日。1 月 1 日和 1 月 2 日按帖留下。不要把“成为法律”写成周二已经开始执行。The Information 周二 00:00 UTC 转述：他既不会否决，也不会签字，这等于让它直接成为法律，并警告这可能导致与中国的战争、可能导致中国入侵台湾：[不否决不签字](https://x.com/theinformation/status/2137700210050486307)。Hanke 周一 12:10 UTC：特朗普在抵制限制对华芯片出口的法案。他认为对华贸易是好事：[Hanke 芯片法案](https://x.com/steve_hanke/status/2137521444426862883)。

台湾和中国反应按帖留下。《华尔街日报》周一 19:06 UTC：特朗普说中国攻打台湾不可避免，并批评国会新的对华芯片出口限制：[台湾不可避免](https://x.com/WSJ/status/2137626142534160704)。unusual_whales 周一 11:30 UTC：路透口径是特朗普在社交媒体帖里称台湾是中国的一部分：[台湾是中国一部分](https://x.com/unusual_whales/status/2137511602077450722)。路透周二 10:45 UTC：特朗普的说法引发台湾对美国政策转向的担忧：[台湾担忧](https://x.com/Reuters/status/2137862459809562684)。“不可避免”和“台湾是中国一部分”按帖留下。线外 FinancialJuice 周一 11:34 UTC：中国外交部称这项出口管制立法将打击两国关系：[打击关系](https://x.com/financialjuice/status/2137512533024178460)。CNBC 周二 03:58 UTC：更严的美国芯片管制考验华盛顿和北京的贸易休战：[休战受考验](https://x.com/CNBC/status/2137760017352696132)。MarketWatch 周一 18:45 UTC：光学股下跌，稀土股上涨，因为特朗普关于限制人工智能芯片出口法案的评论可能引发中国报复：[光学和稀土](https://x.com/MarketWatch/status/2137620914720161802)。线外 WOLF 周一 11:03 UTC：路透报道中国正在考虑限制稀土出口。盘前 Critical Metals +12%，USA Rare Earth +10%，NioCorp +4.5%，MP Materials +3.3%：[稀土盘前](https://x.com/WOLF_Financial/status/2137504754582364618)。“正在考虑”按帖留下。不要写成稀土禁令已经执行。彭博商业周一 16:57 UTC：谷物期货下跌，因为新的对华芯片限制引发对中国报复美国出口的担忧：[谷物下跌](https://x.com/business/status/2137593683914502231)。线外 First Squawk 收盘综述也写大豆、玉米和小麦大幅下跌。

芯片股路径按帖留下。线外 First Squawk 周一 13:50 UTC：美光迅速扩大跌幅，下跌 5%：[美光 -5%](https://x.com/FirstSquawk/status/2137546727364440284)。同一时段：SK 海力士美国存托凭证也迅速扩大跌幅，下跌 5%：[海力士 ADR -5%](https://x.com/FirstSquawk/status/2137547250767364176)。线外 WOLF 周一写美光盘前大约 -4.4%，通知出来前大约 -3%：[美光盘前](https://x.com/WOLF_Financial/status/2137555605950697750)。-5%、-4.4%、热力图 -1.84%，按时间留下。Fox Business 写英伟达、英特尔和美光早盘下跌，没有百分比。热力图里英特尔 +2.41%，英伟达 0.00%。早盘下跌和收盘地图按时间留下。Investing.com 周一 14:20 UTC：英伟达今年相对纳斯达克 100 落后 31%。同一帖写 NVDA -24%，纳斯达克 100 +11%：[英伟达年内](https://x.com/Investingcom/status/2137554316688801927)。这是年內统计，不是周一跌幅。Brian Feroldi 周一 15:54 UTC：英伟达在 138 美元是好生意、估值偏好：[NVDA 138](https://x.com/BrianFeroldi/status/2137577916770955429)。138 是他引用的价格。线外 SpotGamma 周一 22:00 UTC：英伟达 11 月 9 日到过 179.92 美元，之后没有回去：[179.92](https://x.com/spotgamma/status/2137669934666732011)。179.92 是 11 月高点，不是周一价格。RedDog 周二早报写存储芯片盘前走强，美光、西部数据、闪迪盘前翻绿。这是周二盘前，不是周一收盘。

其他芯片句子按帖留下。StockMKTNewz 周一 14:00 UTC：美国把中国最大存储芯片制造商长鑫存储 CXMT 从与中国军方有关的公司名单上拿掉：[CXMT 移出](https://x.com/StockMKTNewz/status/2137549246270246989)。彭博商业周二 00:33 UTC 写同一件事，并称这是北京与华盛顿因即将到来的人工智能芯片限制发生冲突之后的意外决定：[彭博 CXMT](https://x.com/business/status/2137708440587784693)。线外 First Squawk 收盘后综述：新加坡以涉嫌向中国走私英伟达人工智能芯片，对 Megaspeed 提出刑事指控。这是上一份已经出现过的案件，这个窗口是综述重提。线外 First Squawk 周一 22:00 UTC：英伟达 CEO 黄仁勋 12 月 22 日向他和妻子设立的基金会捐赠 933,000 股：[捐赠 933,000](https://x.com/FirstSquawk/status/2137670097766650087)。StockMKTNewz 周二 01:44 UTC：黄仁勋申报向基金会捐赠 622,000 股，并向捐赠人建议基金捐赠 311,000 股：[622,000 和 311,000](https://x.com/StockMKTNewz/status/2137726397435035719)。933,000 和 622,000 加 311,000，按帖留下，不要自行加总去改另一帖。Yahoo Finance 周一 15:54 UTC：SpaceX 明年可能占英伟达销售额大约三分之一：[三分之一](https://x.com/YahooFinance/status/2137577958826983543)。StockMKTNewz 周二 11:27 UTC 转述马斯克：据他所知，SpaceX 支付的价格和其他人一样：[同一价格](https://x.com/StockMKTNewz/status/2137873204609785977)。“三分之一”和“同一价格”按帖留下。Business Insider 周一 19:00 UTC：该银行认为半导体板块可能在明年一季度见底。链接标题点了 Marvell、Synopsys、美光、博通，帖面没有目标价：[芯片一季度](https://x.com/BusinessInsider/status/2137624706362601958)。没有数字的目标价帖，不补点位。

## 古巴打击之后，后续口径仍然并列

打击本身发生在上一份窗口。这个窗口继续留下后续句子，不要收成已经结束，也不要收成战争已经扩大。

特朗普口径按帖留下。DeItaone 周一 14:57 UTC：特朗普说不认为还需要更多行动：[不认为还需要](https://x.com/DeItaone/status/2137563537362821431)。周一 15:20 UTC：如果古巴不给出正确答案，我们还没有结束：[还没有结束](https://x.com/DeItaone/status/2137569351645753716)。周一 15:33 UTC：我们还没有结束：[我们还没有结束](https://x.com/DeItaone/status/2137572695764005313)。周一 15:37 UTC：第一阶段现在开始，但这不是结束：[第一阶段](https://x.com/DeItaone/status/2137573608721469941)。周一 15:26 UTC：特朗普承认美国没有古巴即将发动攻击的情报：[没有即将攻击的情报](https://x.com/DeItaone/status/2137570974711099507)。Investing.com 周一 16:53 UTC：特朗普说对古巴“可能还有更多”打击，同时说打击完全成功：[可能还有更多](https://x.com/Investingcom/status/2137592794671686027)。unusual_whales 周一 11:45 UTC 转述 CNN：特朗普说古巴在打击后“准备谈判”：[准备谈判](https://x.com/unusual_whales/status/2137515708292706634)。路透周一 16:53 UTC：特朗普说军事目标已经达到，他不认为还需要更多行动，但警告哈瓦那不要报复：[目标已达到](https://x.com/Reuters/status/2137592771716497595)。路透周一 19:15 UTC：特朗普说他对古巴还没有结束，如果岛上领导人不同意，可能还有更多攻击：[还没有结束标题](https://x.com/Reuters/status/2137628572655435903)。金融时报周一 19:03 UTC：特朗普给古巴一个“短暂”谈判窗口，否则会下令进一步军事行动：[短暂窗口](https://x.com/FT/status/2137625485794291917)。“不认为还需要更多行动”、“还没有结束”、“第一阶段”、“准备谈判”、“短暂窗口”，按帖留下。

古巴和外部反应按帖留下。线外 First Squawk 周一 14:05 UTC：古巴外长说古巴断绝与美国的外交关系：[断交](https://x.com/FirstSquawk/status/2137550634077577380)。周一 18:35 UTC：迪亚斯-卡内尔说古巴愿意与美国建立建设性对话：[愿意对话](https://x.com/FirstSquawk/status/2137618572130369795)。周一 19:55 UTC：迪亚斯-卡内尔否认古巴正在与美国谈判：[否认谈判](https://x.com/FirstSquawk/status/2137638674154353084)。DeItaone 周一 16:00 UTC：古巴驻联合国代表断然否认与美国政府有任何对话：[联合国否认对话](https://x.com/DeItaone/status/2137579460694081943)。Kobeissi 周一 14:20 UTC：古巴总理说将对进一步的美国攻击作出有力回应：[有力回应](https://x.com/KobeissiLetter/status/2137554352671789333)。路透周一 23:35 UTC：美国为古巴报复做好了准备，报复没有发生：[报复没有发生](https://x.com/Reuters/status/2137693850126737627)。“愿意对话”、“否认谈判”、“有力回应”、“报复没有发生”，按帖留下。CNBC 周一 12:27 UTC：美国在袭击后关闭古巴空域，禁止商业航班：[关闭空域](https://x.com/CNBC/status/2137525848261501327)。CNBC 周二 01:03 UTC：美国航空暂停古巴航班至少到 1 月 2 日：[暂停到 1 月 2 日](https://x.com/CNBC/status/2137716107108610205)。线外 First Squawk 周一 11:27 UTC：法新社口径是欧盟禁止欧洲航空公司飞古巴至 1 月 4 日：[欧盟禁飞](https://x.com/FirstSquawk/status/2137510871761117291)。

市场句子按帖留下。MarketWatch 周一 18:07 UTC：新的芯片出口管制和美国对古巴的打击，周一让投资者不安：[两个新威胁](https://x.com/MarketWatch/status/2137611408325972225)。彭博商业周一 11:30 UTC：美元上涨，股指期货下跌：[美元涨期货跌](https://x.com/business/status/2137511398120813000)。RedDog 周二早报写：报道中的哈瓦那打击压制了周一开盘，没有维持到收盘，亚洲把更广泛升级看成不太可能。CNBC 周二写市场反应平淡。路透周二写美元暂停、投资者消化古巴打击。这些都是周二清晨的标题，不是周二收盘。Ackman 周二 00:01 UTC 只写“一场关于古巴的重要讲话”，没有点位：[古巴讲话](https://x.com/BillAckman/status/2137700571809559009)。Hanke 周一 14:05 UTC 把打击写成又一天，没有点位：[Hanke 古巴](https://x.com/steve_hanke/status/2137550411699773925)。

## 油价、黄金、天然气、比特币和利率的几套写法

原油按时间留下。上一份的周四结算继续分开：WTI 80.93，布伦特 90.80。这个窗口有了周一结算。

线外 FinancialJuice 周一 19:32 UTC：NYMEX WTI 原油期货结算 79.89 美元，跌 1.04 美元，或 1.29%：[WTI 结算](https://x.com/financialjuice/status/2137632702031654946)。线外 First Squawk 同一分钟写同一结算：[First Squawk WTI](https://x.com/FirstSquawk/status/2137632687968174171)。线外 FinancialJuice 周一 19:53 UTC：布伦特结算 90.15 美元，跌 65 美分，或 0.72%：[布伦特结算](https://x.com/financialjuice/status/2137638170514636975)。线外 First Squawk 同一分钟写同一结算：[First Squawk 布伦特](https://x.com/FirstSquawk/status/2137638428695261666)。Kobeissi 周一 15:31 UTC：美国油价在打击古巴后跌破每桶 80 美元，较伊朗战争高点下跌 33%：[跌破 80](https://x.com/KobeissiLetter/status/2137572063263039555)。DeItaone 周一 15:15 UTC：布伦特和美国油价交易下跌超过 1 美元，此前古巴打击曾把价格推高：[先涨后跌](https://x.com/DeItaone/status/2137568015096926223)。79.89、90.15、跌破 80、下跌超过 1 美元，按帖留下。不要把盘中“跌破 80”写成结算，也不要把 79.89 改回上一份周四的 80.93。

周二油价继续分开。线外 First Squawk 周二 00:05 UTC：油价涨跌不一，WTI 涨 0.2% 到 80.05 美元，布伦特跌 0.7% 到 90.15 美元：[周二 00:05 油价](https://x.com/FirstSquawk/status/2137701415103721556)。RedDog 早报写今早油价涨逾 1%，WTI 回到 80 美元上方，周一结算 79.89，布伦特 90.15。《华尔街日报》市场账号周二 01:55 UTC：油价上涨，因为美伊谈判结束冲突的前景下降。帖面没有价格：[油价上涨](https://x.com/WSJmarkets/status/2137729307124310354)。路透周二 05:50 UTC 和 10:10 UTC：霍尔木兹油轮遇袭重新唤起供应担忧，油价上涨。帖面没有价格：[油价上涨标题](https://x.com/Reuters/status/2137853653121724655)。80.05、回到 80 上方、涨逾 1%、标题“油价上涨”，按帖留下。不要把 80.05 写成新的结算。

船讯和伊朗按帖留下。线外 First Squawk 周一 21:36 UTC：英国海上贸易行动办公室说，一艘油轮在驶出荷姆兹海峡时被不明抛射物击中，地点在阿曼海塞卜以东 7 海里，船员安全，没有报告环境影响：[海塞卜油轮](https://x.com/FirstSquawk/status/2137664054391132571)。路透周二 00:50 UTC：两艘油轮在阿曼附近穿越霍尔木兹时被抛射物击中：[两艘油轮](https://x.com/Reuters/status/2137712749001977951)。线外 First Squawk 周一 23:33 UTC：美国中央司令部摧毁了一艘涉嫌在霍尔木兹布雷的伊朗海上无人机：[海上无人机](https://x.com/FirstSquawk/status/2137693484245213675)。线外 First Squawk 周二 11:55 UTC：英国海上贸易行动办公室接到报告，伊拉克法奥以南 42 海里有事件，一艘油轮报告不明抛射物爆炸，没有损坏、伤亡或环境影响：[法奥以南](https://x.com/FirstSquawk/status/2137880153380548847)。路透周二 12:00 UTC：霍尔木兹海峡无人机袭击造成一名印度海员死亡：[海员死亡](https://x.com/Reuters/status/2137881404343976187)。“海塞卜一艘”、“两艘”、“法奥以南一艘且无损坏”、“无人机袭击致一名海员死亡”，按帖留下。不要加成一个总数，也不要把“无损坏”和“海员死亡”收成同一事件。CNBC 周二 07:00 UTC：特朗普周一说美国已经“完全控制”霍尔木兹海峡，同时海事部门继续报告航道内外船只遇袭：[完全控制](https://x.com/CNBC/status/2137805849703657870)。“完全控制”和船只遇袭按帖留下。线外 First Squawk 周二 02:21 UTC：Kpler 说美国打击古巴对原油市场的即时影响很小，因为古巴不是重要的石油出口国或进口国。进一步军事升级可能影响附近航线：[Kpler](https://x.com/FirstSquawk/status/2137735754118045718)。MarketWatch 周二 00:11 UTC：几乎所有墨西哥湾能源出口都必须经过古巴附近才能进入全球市场，任何中断都可能造成供应过剩：[湾区出口](https://x.com/MarketWatch/status/2137703028358590557)。线外 First Squawk 周一 13:07 UTC：美国战略石油储备原油库存上周降至 2.557 亿桶，为有记录以来最低：[战略储备](https://x.com/FirstSquawk/status/2137535922673791167)。Hanke 这个窗口没有重写霍尔木兹功能上关闭。

天然气按帖留下。线外 First Squawk 周一 14:34 UTC：美国天然气期货因预报转暖暴跌 11%：[天然气 -11%](https://x.com/FirstSquawk/status/2137557902055633007)。周一 16:35 UTC：美国天然气因暖天气暴跌 15%，为 2 月以来最大：[天然气 -15%](https://x.com/FirstSquawk/status/2137588266681729232)。Investing.com 周一 18:08 UTC：天然气期货暴跌 12%，为 2026 年 1 月以来最大单日跌幅：[天然气 -12%](https://x.com/Investingcom/status/2137611544435274102)。Kobeissi 周一 17:12 UTC：美国天然气今天暴跌超过 15%，有望创 1 月 28 日以来最大单日跌幅：[超过 -15%](https://x.com/KobeissiLetter/status/2137597665873690780)。彭博商业周一 18:27 UTC：美国天然气期货暴跌 15%：[彭博 -15%](https://x.com/business/status/2137616335878177234)。Investing.com 周二 06:56 UTC 再次写美国天然气暴跌 15%：[周二再写 -15%](https://x.com/Investingcom/status/2137804937711030695)。-11%、-12%、-15%、超过 -15%，按帖留下。

黄金按帖留下。线外 First Squawk 周一 20:44 UTC：现货黄金最多跌 1.6%，到每盎司 3,581 美元，连续第三周下跌。金价今年至今下跌大约 17%：[现货 3,581](https://x.com/FirstSquawk/status/2137650883152466305)。收盘综述另写黄金跌 1.2% 到 3,594 美元。线外 First Squawk 周二 00:29 UTC：黄金涨 0.4% 到 3,606.30 美元，白银涨 0.6% 到 42.13 美元：[黄金 3,606.30](https://x.com/FirstSquawk/status/2137707536879059313)。彭博商业周二 00:27 UTC：黄金小幅走高，美元回吐涨幅：[黄金小幅走高](https://x.com/business/status/2137706934002184700)。《华尔街日报》市场账号周二 01:47 UTC：黄金上涨，市场注意力转向美联储纪要。帖面没有价格：[黄金上涨](https://x.com/WSJmarkets/status/2137727066938237074)。路透周二 08:30 UTC：黄金因逢低买盘上涨，焦点在美联储纪要。帖面没有价格：[逢低买盘](https://x.com/Reuters/status/2137828495870833000)。RedDog 早报写黄金在 3,600 附近承压。3,581、3,594、3,606.30、3,600 附近、标题“黄金上涨”和“承压”，按帖留下。上一份周一现货 3,604.13 不要被这些报价改写。线外 Barchart 周二 06:51 UTC：白银今年下跌 40%，有望创 45 年来最大年度跌幅：[白银 -40%](https://x.com/Barchart/status/2137803753465991315)。-40% 是年度路径，不是周一跌幅。leadlag 周一 17:17 UTC：原油上涨 47%，黄金下跌 17%。一盎司仍能买 43 桶：[油金分化](https://x.com/leadlagreport/status/2137598713413386549)。+47% 和 -17% 是他的年度写法。

比特币按帖留下。线外 First Squawk 周一 12:54 UTC：比特币在美国打击古巴后进一步跌破 50,000 美元：[跌破 5 万](https://x.com/FirstSquawk/status/2137532713326575678)。收盘综述写跌 2% 到 48,628。周二亚洲综述写比特币在 49,000 附近。48,628 和 49,000 附近按时间留下。上一份“没守住 50,000”这个窗口被写成继续跌破，不要改写成已经收复。The Street 周一 13:20 UTC：比特币回到数周未见的水平，随后在古巴相关紧张中吐回涨幅。帖面没有美元价格：[周末涨幅吐回](https://x.com/TheStreet/status/2137539088085311663)。Hanke 周二 08:00 UTC：比特币是靠炒作推动的高度投机资产：[投机资产](https://x.com/steve_hanke/status/2137820930068095127)。这是他的判断，不是价格。

利率按帖留下。上一份周一清晨的 10 年期 5.02% 继续分开。线外 First Squawk 周二 08:18 UTC：国债继续下跌，美国 10 年期收益率升 6 个基点，到 5.08%：[10 年期 5.08%](https://x.com/FirstSquawk/status/2137825526182232467)。RedDog 早报写 10 年期大约 5.03% 到 5.06%，两年期大约 4.85%。彭博商业周二 04:09 UTC：美国打击古巴加重了对财政和通胀的担忧，国债全曲线下跌。帖面没有点位：[全曲线下跌](https://x.com/business/status/2137762801468776456)。5.08%、5.03%–5.06%、上一份 5.02%，按帖留下。线外 FinancialJuice 周一两年期拍卖：最高收益率 4.864%，尾部 0.4 个基点，投标倍数 2.47，发行 690 亿美元：[两年期拍卖](https://x.com/financialjuice/status/2137587613351530858)。五年期拍卖：最高收益率 4.888%，尾部 0.8 个基点，投标倍数 2.26，发行 700 亿美元：[五年期拍卖](https://x.com/financialjuice/status/2137610266171076684)。零对冲周一 18:05 UTC：五年期连续第 14 次尾部拍卖：[第 14 次尾部](https://x.com/zerohedge/status/2137610987456905513)。Kobeissi 周一 19:17 UTC：1 月加息预期升至新高 88%：[加息 88%](https://x.com/KobeissiLetter/status/2137628942278500849)。RedDog 早报写 1 月加息定价大约 83%。Bianco 周一 17:52 UTC 写大约 82% 的 1 月再加息概率，并写加息开始后 10 年期几乎没动，在 5.03%：[Bianco 5.03%](https://x.com/biancoresearch/status/2137607564430839899)。88%、83%、82%，按帖留下。StockMKTNewz 周一 16:03 UTC：Vanguard 预计美联储 2027 年初至少再加息一次，随后在 4.25% 到 4.5% 附近长时间暂停：[Vanguard](https://x.com/StockMKTNewz/status/2137580221423558940)。MarketWatch 周一 20:28 UTC：高盛预计美联储会在 2027 年底前挤进一次降息。帖面没有写加息次数。链接路径写两次加息然后意外降息：[高盛降息](https://x.com/MarketWatch/status/2137646802559979920)。Business Insider 周一 18:30 UTC：高盛预计 2027 年只有一次加息，市场定价两次：[一次加息](https://x.com/BusinessInsider/status/2137617089410081262)。MarketWatch 的标题和 Business Insider 的正文按帖留下，不要合成。unusual_whales 周一 23:41 UTC：Polymarket 给出 2027 年完全不降息的概率 47%。同一帖写点阵图指向官员预计明年再加息两次，18 人中 17 人看到 2027 年底利率更高：[47% 不降息](https://x.com/unusual_whales/status/2137695529408909557)。线外 WOLF 周一复盘 2026 年美联储：目标区间从 3.50%–3.75% 到 4.00%–4.25%，5 月 22 日 Warsh 接任，9 月 16 日和 12 月 9 日两次加息：[2026 年加息路径](https://x.com/WOLF_Financial/status/2137552848778883193)。这是年度复盘，不是新的利率决定。Keith 周二 10:06 UTC：把轰炸古巴和通胀再加速、国债下跌绑在一起的叙事是胡说：[古巴和国债](https://x.com/KeithMcCullough/status/2137852816752554452)。周一 19:45 UTC：美元的 Quad4 看涨趋势仍在：[美元趋势](https://x.com/KeithMcCullough/status/2137636079004004433)。这些是他的判断。El-Erian 周一 14:08 UTC：过去几天的地缘、汇率、出口限制和特朗普对美联储的说法，提醒人们 2026 年那些制造波动和分化的问题会带进 2027 年：[带进 2027](https://x.com/elerianm/status/2137551278284714222)。

## 周一数据、本周日历和被点名的其他名字

周一数据按帖留下。上一份写到抓取结束时商品贸易和拍卖都还没有结果。这个窗口有了结果。线外 FinancialJuice 周一 13:31 UTC：美国商品贸易差额初值 -1,627 亿美元，预期 -1,464 亿，前值 -1,496.8 亿。批发库存环比 0.2%，预期 0.6%，前值 1.0%：[商品贸易](https://x.com/financialjuice/status/2137541924126876091)。Investing.com 周一 14:35 UTC：11 月商品贸易逆差扩大到 -1,627 亿美元，预期 -1,457 亿，前值 -1,497 亿：[Investing 商品贸易](https://x.com/Investingcom/status/2137558101968511008)。DeItaone 周一 13:33 UTC：商品贸易逆差 1,627 亿美元，前值 1,497 亿，同比扩大 8.7%：[逆差扩大](https://x.com/DeItaone/status/2137542501909065810)。预期 -1,464 亿和 -1,457 亿按帖留下。线外 FinancialJuice 周一 15:32 UTC：达拉斯联储制造业指数 -1.9，预期 5，前值 6.80：[达拉斯联储](https://x.com/financialjuice/status/2137572342649991470)。线外 Bespoke 写同一组批发库存和达拉斯联储：[Bespoke 数据](https://x.com/bespokeinvest/status/2137575376595636396)。

周二日历按帖留下。RedDog 早报写：美东 9:00 Case-Shiller 和 FHFA 房价，10:00 消费者信心，下午 1:00 七年期国债拍卖 440 亿美元。周三 12 月 30 日美东 14:00 美联储纪要。周五 1 月 1 日休市。抓取结束时是美东周二 7:10，这些周二数据都还没有结果帖。不要把日历写成已经公布。StockMKTNewz 周一 12:16 UTC：2026 年只剩 4 个交易日：[还剩 4 天](https://x.com/StockMKTNewz/status/2137523185402987004)。周二 11:50 UTC：纳斯达克 100 有望以两位数回报结束 2026 年。现在只剩 3 个交易日：[还剩 3 天](https://x.com/StockMKTNewz/status/2137878929985896929)。“还剩 4 天”是周一的写法，“还剩 3 天”是周二清晨的写法。TrendSpider 周二 03:30 UTC 写打击发生时 2026 年只剩三个交易日，并问国防是不是进入 2027 年的交易，点了 LMT、RTX、GD、BA，没有价格：[国防交易](https://x.com/TrendSpider/status/2137752975158460511)。没有价格的点名，不补点位。

指数调整按帖留下。StockMKTNewz 周一 22:40 UTC：Axiom Solutions 将在 1 月 4 日开盘前加入标普 500，替换 Aptiv：[AXM 替换 APTV](https://x.com/StockMKTNewz/status/2137680005559943325)。线外 First Squawk 周一 22:19 UTC：Flex 将加入标普 500，IonQ 加入标普中盘 400。Axiom Solutions 将在 2027 年 1 月 4 日替换 Aptiv。Aveanna Healthcare 将替换 CenterSpace，进入标普小盘 600：[指数调整](https://x.com/FirstSquawk/status/2137674911518974411)。RedDog 早报写 IonQ 因 1 月 4 日加入中盘 400，盘前涨约 5.8%。5.8% 是盘前，不是收盘。

其他被点名的名字按帖留下。StockMKTNewz 周一 14:24 UTC：《华尔街日报》口径是联合健康主动提出收购 Surgery Partners：[UNH 收购](https://x.com/StockMKTNewz/status/2137555303042519263)。Brian Feroldi 周一 19:24 UTC：万事达在 685 美元是好生意、估值偏好：[MA 685](https://x.com/BrianFeroldi/status/2137630663960416588)。StockMKTNewz 周一 17:16 UTC：富国银行 2027 年底标普目标区间 8,200 到 8,400：[富国目标](https://x.com/StockMKTNewz/status/2137598588498657373)。StockMKTNewz 周一 14:43 UTC：贝莱德 2027 年展望超配美国股票、新兴市场股票、短期美债：[贝莱德展望](https://x.com/StockMKTNewz/status/2137560090194346297)。彭博商业周二 05:56 UTC：沙特王子 Alwaleed 的 Kingdom Holding 出售 20 亿美元股票，包括花旗、Meta、Uber 和阿里巴巴：[Kingdom 出售](https://x.com/business/status/2137789941136449869)。unusual_whales 周一 20:19 UTC：Anthropic 确认 Claude Desktop 对部分用户电脑做了未披露检查，收集硬件、网络和系统数据：[Claude 检查](https://x.com/unusual_whales/status/2137644579335889189)。彭博商业周一写 Anthropic 上市后面临收入增长和安全审查。这些都没有周一收盘价。Cramer 周一 14:03 UTC：我们按承诺今天做两笔买入，规模小，但是为了建仓。帖面没有股票代码：[两笔买入](https://x.com/jimcramer/status/2137549963848806567)。没有代码的买入帖，不补名字。Bloomberg TV 周一 19:06 UTC：Kim Forrest 预计 2027 年会动荡，类似 2026 年下半年，仍有大幅波动：[2027 动荡](https://x.com/BloombergTV/status/2137626303343821056)。CNBC 周二 11:47 UTC：分析师进入 2027 年的部分偏好股票包括亚马逊、Meta、Shopify。链接标题没有目标价：[2027 偏好](https://x.com/CNBC/status/2137878272914399432)。没有数字的偏好名单，不补目标价。线外 WOLF 周一股票池点了 BB、TXG、做空 TQQQ、做空 SOXL、AVL、NFLX、SQQQ、SOXS、ANTZ、SPCG。这是竞赛名单，不是收盘涨跌。TrendSpider 周二 01:30 UTC：散户最常讨论的 10 只股票等权组合 2026 年涨 17.3%，SPY 涨 9.2%。去掉美光后只剩 1.25%：[去掉美光](https://x.com/TrendSpider/status/2137722774357725220)。17.3% 是年度组合，不是单日涨跌。Kobeissi 周二 02:00 UTC：台湾 11 月工业生产同比增 29.4%：[台湾工业生产](https://x.com/KobeissiLetter/status/2137730434351943828)。这是台湾数据，不是美股价格。

## 要盯住的五件事

1. **周二现金还没开。** 能引用的最近现金收盘是线外 First Squawk 周一非官方 7,417.92 / 25,101.43 / 50,473.65。综述另写标普 -0.2%、纳斯达克 100 -0.3%、道指 -0.1%。RedDog 写 SPY 738.58。周二 4:23 期货是 +0.1% / +0.2% / -0.1%。10:08 标普期货 -6。这些都不是周二收盘。
2. **芯片法案的生效日还没有收成已经执行。** LiveSquawk 写不签字成为法律。First Squawk 写 2027 年 1 月 2 日成为法律，部分限制立即生效。RedDog 仍写大约 1 月 1 日。CXMT 被移出五角大楼黑名单。稀土盘前上涨，但帖面写的是中国正在考虑限制。不要把“成为法律”写成周二已经执行，也不要把“正在考虑”写成禁令已经落地。
3. **古巴后续口径仍然并列。** 特朗普既说不认为还需要更多行动，也说还没有结束、第一阶段现在开始、可能还有更多打击。古巴断交，随后一边说愿意对话，一边否认正在谈判。亚洲标题写古巴没有报复。不要把有限打击写成战争已经扩大，也不要把“准备谈判”写成已经停火。
4. **油价几套报价没有收成一个方向。** 周一结算 WTI 79.89、布伦特 90.15。Kobeissi 写跌破 80。周二 First Squawk 写 WTI 80.05。RedDog 写回到 80 上方。路透和《华尔街日报》写油价上涨。海塞卜一艘、阿曼附近两艘、法奥以南一艘无损坏、霍尔木兹无人机袭击致一名海员死亡，不要加成一个总数。
5. **黄金、利率和今天的数据还要分开看。** 周一现货黄金最多跌到 3,581，综述另有 3,594。周二 3,606.30。10 年期有 5.03%–5.06% 和 5.08%。1 月加息概率有 88%、83%、82%。今天 9:00 的房价、10:00 的消费者信心、下午的七年期拍卖，抓取结束时都还没有结果。周三才有美联储纪要。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周二现金未开。期货、盘前、ETF、年度统计都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周一收盘，线外 | 标普、纳指、道指 | 非官方 7,417.92 / 25,101.43 / 50,473.65。综述另有 -0.2% / 纳指 100 -0.3% / -0.1% | [标普收盘](https://x.com/FirstSquawk/status/2137655904229314664) |
| 周一开盘，线外 | 标普、纳指、道指 | 7,398.70 / 25,015.51 / 50,418.14 | [周一开盘](https://x.com/FirstSquawk/status/2137557183755878488) |
| ETF，线外 | SPY、QQQ、SMH | SPY 738.58，QQQ 678.67，SMH 451.88。要看 SPY 734.78、QQQ 672 | [周二早报](https://x.com/RedDogT3/status/2137852303424004257) |
| 周二期货，线外 | 纳指、标普、道指 | 4:23 是 +0.2% / +0.1% / -0.1%。10:08 标普期货 -6 | [期货 -6](https://x.com/RedDogT3/status/2137853269716431276) |
| 收盘地图 | NVDA、MU、INTC、LRCX | 热力图 NVDA 0.00%，MU -1.84%，INTC +2.41%，LRCX +3.84%。WOLF 综述 LRCX +3.8% | [收盘地图](https://x.com/StockMKTNewz/status/2137688992967463199) |
| 盘前，线外 | MU、SK 海力士 ADR | 美光 -5%，海力士 ADR -5%。WOLF 另写美光盘前大约 -4.4% | [美光 -5%](https://x.com/FirstSquawk/status/2137546727364440284) |
| 法案生效写法，线外 | 芯片出口 | 不签字成为法律。另一帖写 2027 年 1 月 2 日，部分限制立即生效 | [1 月 2 日](https://x.com/FirstSquawk/status/2137707055435894957) |
| 黑名单 | CXMT、MU | CXMT 被移出五角大楼黑名单。美光与之竞争 | [CXMT 移出](https://x.com/StockMKTNewz/status/2137549246270246989) |
| 盘前，线外 | 稀土股 | Critical Metals +12%，USAR +10%。帖面写中国正在考虑限制出口 | [稀土盘前](https://x.com/WOLF_Financial/status/2137504754582364618) |
| 大型科技地图 | TSLA、META、GOOGL、HOOD | 热力图 TSLA -2.00%，META -1.09%，GOOGL -0.96%，HOOD -3.64% | [收盘地图](https://x.com/StockMKTNewz/status/2137688992967463199) |
| 位置，线外 | GOOGL、TSLA、ANT、SPCX | GOOGL 守 286。TSLA 守 385，更重要的是 382。ANT 看 154.52。SPCX 看 152 | [周一交易计划](https://x.com/RedDogT3/status/2137541166165864658) |
| 指数调整 | AXM、APTV、FLEX、IONQ | AXM 1 月 4 日替换 APTV。FLEX 进标普 500。IONQ 进中盘 400，盘前另有约 +5.8% | [指数调整](https://x.com/FirstSquawk/status/2137674911518974411) |
| 打击后续 | 古巴 | 不认为还需要更多行动，同时又说还没有结束。古巴断交后否认谈判 | [还没有结束](https://x.com/DeItaone/status/2137569351645753716) |
| 亚洲 | 日经、台湾 | 日经 +0.7%。台湾有 +2.4% 和 +1.8% 两套 | [台湾 +2.4%](https://x.com/Investingcom/status/2137859857063514317) |
| 结算，线外 | WTI、布伦特 | 79.89 / 90.15。周二另有 WTI 80.05，以及油价上涨标题 | [WTI 结算](https://x.com/financialjuice/status/2137632702031654946) |
| 船讯 | 霍尔木兹 | 海塞卜一艘、阿曼附近两艘、法奥以南一艘无损坏、无人机袭击致一名海员死亡 | [海员死亡](https://x.com/Reuters/status/2137881404343976187) |
| 现货，线外 | 黄金 | 周一最多跌到 3,581。综述 3,594。周二 3,606.30 | [黄金 3,606.30](https://x.com/FirstSquawk/status/2137707536879059313) |
| 关口，线外 | 比特币 | 跌破 50,000。综述 48,628。周二亚洲综述 49,000 附近 | [跌破 5 万](https://x.com/FirstSquawk/status/2137532713326575678) |
| 收益率，线外 | 10 年期 | 周二升 6 个基点到 5.08%。RedDog 另写 5.03%–5.06% | [10 年期 5.08%](https://x.com/FirstSquawk/status/2137825526182232467) |
| 加息概率 | 1 月会议 | Kobeissi 写 88%。RedDog 写大约 83%。Bianco 写大约 82% | [加息 88%](https://x.com/KobeissiLetter/status/2137628942278500849) |
| 数据 | 商品贸易 | 逆差 1,627 亿美元。预期有 -1,464 亿和 -1,457 亿 | [商品贸易](https://x.com/financialjuice/status/2137541924126876091) |
| 目标区间 | 标普 | 富国银行 2027 年底 8,200 到 8,400 | [富国目标](https://x.com/StockMKTNewz/status/2137598588498657373) |
| 出售 | C、META、UBER、BABA | Kingdom Holding 出售 20 亿美元股票，包括这四家 | [Kingdom 出售](https://x.com/business/status/2137789941136449869) |
| 估值句子 | NVDA、MA | 英伟达 138 美元估值偏好。万事达 685 美元估值偏好 | [NVDA 138](https://x.com/BrianFeroldi/status/2137577916770955429) |
| 日历，线外 | 本周 | 今天房价、消费者信心、七年期拍卖。周三纪要。周五休市 | [周二早报](https://x.com/RedDogT3/status/2137852303424004257) |

7,417.92 是周一非官方收盘。738.58 是 SPY。79.89 是周一 WTI 结算。3,606.30 是周二黄金。5.08% 是周二 10 年期。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周二清晨。现金未开。已经写下来的锚是：周一小幅收低；周二期货先被写成跟随亚洲欧洲走高，随后标普期货 -6；芯片法案生效日有 1 月 1 日和 1 月 2 日两套；古巴后续口径并列；油价从周一结算 79.89 走到周二的几套上涨写法。

**7,417.92 会不会被周二期货改写，738.58 会不会被收成指数收盘。** 触发器是周一非官方收盘、综述 -0.2%、RedDog 的 SPY 738.58、4:23 期货 +0.1% / +0.2% / -0.1%、10:08 的期货 -6、SPY 734.78、QQQ 672，仍然分开。它失败的条件，是有人把期货或 SPY 写成周二现金收盘，或者用 738.58 替换 7,417.92。

**1 月 2 日会不会被写成法案已经在周二执行，稀土“正在考虑”会不会被写成禁令已经落地。** 触发器是不签字生效、1 月 2 日、部分限制立即生效、RedDog 的大约 1 月 1 日、CXMT 移出黑名单、稀土盘前上涨，仍然按帖分开。它失败的条件，是有人把“成为法律”写成周二已经执行，或者把“正在考虑”写成稀土报复已经开始。

**“还没有结束”会不会被写成战争扩大，“不认为还需要更多行动”会不会被写成已经停火。** 触发器是不认为还需要更多行动、还没有结束、第一阶段、可能还有更多打击、准备谈判、古巴断交、否认谈判、报复没有发生，仍然并列。它失败的条件，是有人把第一阶段写成地面战争已经开始，或者把亚洲“没有报复”写成打击已经结束。

**79.89 会不会被 80.05 改写成新结算，几起船讯会不会被加成一个总数。** 触发器是周一结算 79.89 / 90.15、跌破 80、周二 80.05、回到 80 上方、油价上涨标题、海塞卜一艘、两艘油轮、法奥以南无损坏、海员死亡，仍然分开。它失败的条件，是有人把 80.05 写成周二结算，或者把这几起船讯加成一个艘数。

**3,606.30 会不会被写成黄金已经回到打击前，5.08% 会不会被收成唯一的 10 年期。** 触发器是 3,581、3,594、3,606.30、3,600 附近、黄金上涨、黄金承压、5.03%–5.06%、5.08%、加息概率 88% / 83% / 82%，仍然分开。它失败的条件，是有人把 3,606.30 改回上一份 3,604.13，或者把 5.08% 写成已经公布的收盘收益率，并把今天尚未公布的房价和消费者信心写成已经出来。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 29 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周一现金交易和收盘。周二现金还没有开盘。9:00 的房价、10:00 的消费者信心和下午的七年期拍卖都在抓取结束之后。

**开盘前只核对五样东西。** 指数是停在“周一小幅收低、周二期货先高后有 -6”，还是有人把 738.58 写成周二收盘。芯片是停在“生效日有两套、CXMT 移出黑名单、稀土盘前上涨”，还是被写成周二已经执行或禁令已经落地。古巴是停在“后续口径并列、亚洲写没有报复”，还是被收成战争扩大或已经停火。原油是停在“结算 79.89 之后又有 80.05 和上涨标题”，还是被收成一个结算。利率和商品是停在“10 年期 5.08%、黄金 3,606.30、比特币仍在 50,000 下方”，还是被收成一个现价。五样里，现金开盘和今天的数据都还没到。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周一开盘 7,398.70 / 25,015.51 / 50,418.14。收盘 7,417.92 / 25,101.43 / 50,473.65。综述 -0.2% / 纳指 100 -0.3% / -0.1%。美光和海力士 ADR 盘前 -5%。WTI 结算 79.89，布伦特 90.15。周二黄金 3,606.30。10 年期 5.08%。芯片法案 1 月 2 日成为法律。
- RedDog，线外：周一期货跌 42 点。SPY 周一收 738.58，低点 734.78。QQQ 收 678.67，低点 672.19。SMH 收 451.88。周二期货先是 +0.1% / +0.2% / -0.1%，随后标普期货 -6。QQQ 要看 672。GOOGL 看 286。TSLA 看 385 和 382。
- DeItaone：古巴打击后油价先涨后跌超 1 美元。特朗普既说不认为还需要更多行动，也说还没有结束。商品贸易逆差 1,627 亿美元。
- Kobeissi：油价跌破 80。天然气跌超 15%。1 月加息概率 88%。古巴总理称将有力回应。
- StockMKTNewz：收盘热力图。AXM 替换 APTV。CXMT 移出黑名单。富国银行 2027 年标普 8,200 到 8,400。贝莱德超配美国股票。周二写纳斯达克 100 有望全年两位数，还剩 3 个交易日。
- WOLF Financial，线外：稀土盘前上涨。收盘芯片设备领涨，特斯拉、Meta、谷歌、Robinhood 下跌。美光盘前大约 -4.4%。
- Bespoke，线外：SPY 圣诞后向下缺口是 1993 年以来最大。批发库存和达拉斯联储不及预期。
- SpotGamma，线外：开盘卖出 7,530 万美元标普看跌期权。英伟达 11 月高点 179.92。12 月 31 日到期的 7,250 波动率 14.75%。
- Barchart，线外：看跌看涨比 0.61。标普有望四年连涨。白银今年 -40%。
- Keith，线外：美元 Quad4 趋势仍在。散户昨天又跌 1.5%。原油距周期高点 -23.5%。他认为把古巴和国债下跌绑在一起是胡说。
- Investing.com：道指期货跌超 200 点。周一低开、收低。天然气先写 -12%，周二再写 -15%。台湾股市 +2.4%。
- 《华尔街日报》市场账号：周一小幅下跌。周二纳指期货跟随亚洲欧洲走高。日经 +0.7%。黄金上涨。油价上涨。
- 路透：开盘因芯片法案和古巴下跌。周一收低。亚洲因古巴未报复上涨。周二油价上涨。霍尔木兹无人机袭击致一名印度海员死亡。美元暂停上涨。
- 彭博商业：期货下跌、美元上涨。天然气 -15%。CXMT 移出黑名单。国债全曲线下跌。欧股八连涨。Kingdom Holding 出售 20 亿美元股票。
- CNBC：周一期货随后下滑。周二写市场对古巴打击反应平淡。霍尔木兹“完全控制”与船只遇袭并列。
- MarketWatch：芯片管制和古巴打击让投资者不安。光学股跌、稀土股涨。高盛帖面写 2027 年底前挤进一次降息，链接路径另写两次加息然后意外降息。
- Business Insider：高盛预计 2027 年只有一次加息。芯片板块可能一季度见底，没有目标价。
- unusual_whales：古巴准备谈判。还没有结束。Claude 未披露检查。2027 年不降息概率 47%。
- FinancialJuice，线外：商品贸易和拍卖结果。WTI 和布伦特结算。开盘和收盘失衡。
- TrendSpider：SPY 在 740 还有未完成的事。周一 SPY -0.2%、QQQ -0.3%。去掉美光后散户热门股组合只剩 +1.25%。
- Bianco：加息开始后 10 年期几乎没动，在 5.03%。1 月再加息概率大约 82%。
- Brian Feroldi：英伟达 138 美元估值偏好。万事达 685 美元估值偏好。
- El-Erian：期货下滑、美元走强。2026 年的波动来源会带进 2027 年。
- Hanke：反对芯片出口限制。打击古巴。比特币是投机资产。这个窗口没有重写霍尔木兹关闭。
- Cramer：今天两笔小额买入，没有代码。
- Burry 本人：一条文章链接，没有买卖方向。Ackman 写古巴讲话，没有点位。美联储三条都是每周数据。
- 巴菲特、高盛、Liz Ann、Cathie 这个窗口没有原创。德意志银行和 Downtown 时间线失败。Luke Gromen 窗口内只有回复。

**数据和交易日的顺序。** 12 月 29 日现金开盘前，先看有没有人把 738.58 或期货涨跌写成周二收盘，有没有人把 1 月 2 日写成法案已经执行，有没有人把古巴口径收成战争已经扩大或已经停火。9:00 美东的房价和 10:00 的消费者信心在开盘前后公布。开盘后才看 SPY 能不能守住 RedDog 的 734.78，QQQ 能不能守住 672。下午 1:00 的七年期拍卖是周一疲弱拍卖之后的利率检验。周三才有美联储纪要。周五元旦休市。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把期货、盘前或 SPY 写成周二现金收盘。不把综述 -0.2% 替换 7,417.92。不把纳斯达克 100 的 -0.3% 改写成综合指数 -0.34%。不把热力图两位小数和 WOLF 一位小数合成。不把美光盘前 -5% 改写成收盘 -1.84%。不把 1 月 1 日和 1 月 2 日收成同一个生效日。不把“正在考虑”写成稀土禁令已经执行。不把“还没有结束”写成战争已经扩大。不把 80.05 写成原油结算。不把几起船讯加成一个总数。不把 3,606.30 改回 3,604.13。不把 5.08% 和 5.03%–5.06% 收成同一个收益率。不把 88%、83%、82% 收成同一个加息概率。不把高盛“一次加息”、MarketWatch 帖面的“挤进一次降息”和链接路径里的“两次加息后降息”合成一句。不把 Cramer 的两笔买入补上代码。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Brian Branch、Alaska、Castro、Communist、La Habana、Havana。结束时两边都是 49ers、Libya、Castro、Communist、Havana、Gibbs。开始和结束的名单里都没有美股代码。`Castro`、`Communist`、`La Habana`、`Havana` 和样本里的古巴帖对得上，但趋势词本身不是股票代码。`Brian Branch`、`49ers`、`Gibbs` 是体育词。

## 帖文索引

周一收盘和周二期货：[周一开盘](https://x.com/FirstSquawk/status/2137557183755878488)、[标普收盘](https://x.com/FirstSquawk/status/2137655904229314664)、[收盘综述](https://x.com/FirstSquawk/status/2137660742472245579)、[小幅下跌](https://x.com/WSJmarkets/status/2137664302089695352)、[周二早报](https://x.com/RedDogT3/status/2137852303424004257)、[期货 -6](https://x.com/RedDogT3/status/2137853269716431276)、[纳指期货走高](https://x.com/WSJmarkets/status/2137841388771316031)。

芯片和古巴：[不签字生效](https://x.com/LiveSquawk/status/2137527706174804233)、[1 月 2 日](https://x.com/FirstSquawk/status/2137707055435894957)、[CXMT 移出](https://x.com/StockMKTNewz/status/2137549246270246989)、[稀土盘前](https://x.com/WOLF_Financial/status/2137504754582364618)、[还没有结束](https://x.com/DeItaone/status/2137569351645753716)、[报复没有发生](https://x.com/Reuters/status/2137693850126737627)。

原油和商品：[WTI 结算](https://x.com/financialjuice/status/2137632702031654946)、[布伦特结算](https://x.com/financialjuice/status/2137638170514636975)、[周二 00:05 油价](https://x.com/FirstSquawk/status/2137701415103721556)、[油价上涨标题](https://x.com/Reuters/status/2137853653121724655)、[海员死亡](https://x.com/Reuters/status/2137881404343976187)、[黄金 3,606.30](https://x.com/FirstSquawk/status/2137707536879059313)、[10 年期 5.08%](https://x.com/FirstSquawk/status/2137825526182232467)。

位置和日历：[周一交易计划](https://x.com/RedDogT3/status/2137541166165864658)、[收盘地图](https://x.com/StockMKTNewz/status/2137688992967463199)、[商品贸易](https://x.com/financialjuice/status/2137541924126876091)、[加息 88%](https://x.com/KobeissiLetter/status/2137628942278500849)、[富国目标](https://x.com/StockMKTNewz/status/2137598588498657373)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-29 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 229 条、彭博商业 201 条、CNBC 42 条、Investing.com 32 条、StockMKTNewz 36 条、《华尔街日报》市场账号 13 条，含结束前补抓第一页后新增的窗口内原创。经济学人 101 条、The Street 79 条、零对冲 69 条、南华早报 60 条、FinancialJuice 53 条，是读穿窗口后的计数。First Squawk 线外补抓后的原创是 261。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。BBC Business 的 0 是可见时间线仍停在 2024 年。CNBCnow 的 0 是可见时间线仍停在 2024 年。沃伦·巴菲特的 0 是可见时间线仍停在更早年份。Cathie、高盛、Liz Ann 的 0 是可见时间线早于窗口，或窗口内没有原创。美联储的 3 条都是每周数据链接。Ackman 的 2 条里只有 1 条写古巴，没有点位。Burry 的 1 条是文章链接。Luke Gromen 的 0 是窗口内只有回复。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,471,775 | 229 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,361,312 | 101 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,298,131 | 57 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,647 | 21 |
| 5 | [@business](https://x.com/business) | 10,520,565 | 201 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,622,288 | 2 |
| 7 | [@FT](https://x.com/FT) | 7,159,868 | 44 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,283,727 | 42 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,358,398 | 52 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,756,330 | 3 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,662,436 | 19 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,475,062 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,273 | 34 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,451,896 | 7 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,442,662 | 69 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,183,508 | 2 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,070,947 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,828,890 | 11 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,642,903 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,602,187 | 1 |
| 21 | [@chamath](https://x.com/chamath) | 2,555,338 | 0 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,454,464 | 3 |
| 23 | [@BW](https://x.com/BW) | 2,288,160 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,429 | 18 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,424 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,145,018 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,099,203 | 14 |
| 28 | [@markets](https://x.com/markets) | 2,042,548 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,998,269 | 48 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,816,265 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,814,849 | 4 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,776,052 | 7 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,736,355 | 1 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,076 | 10 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,307 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,663,252 | 16 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,624,049 | 3 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,558,332 | 32 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,529,625 | 2 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,484,589 | 13 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,401,018 | 0 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,960 | 5 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,386,006 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,298,852 | 3 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,248,029 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,800 | 79 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,204,624 | 3 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,201,672 | 4 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,038 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,181,841 | 36 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,382 | 1 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,205 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,168,036 | 9 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,799 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,637 | 0 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,126,204 | 4 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,455 | 17 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,825 | 4 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,601 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,803 | 1 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,179 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,040,812 | 60 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,024,763 | 1 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,445 | 53 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,013 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,349 | 7 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 930,444 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 919,076 | 1 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,258 | 13 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 898,729 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,650 | 0 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,748 | 15 |
| 73 | [@axios](https://x.com/axios) | 872,042 | 23 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,222 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,514 | 17 |
| 76 | [@Citi](https://x.com/Citi) | 852,344 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,129 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,570 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 838,280 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,013 | 2 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,291 | 1 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,477 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,152 | 2 |
| 84 | [@economics](https://x.com/economics) | 803,374 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 795,708 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,063 | 4 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,966 | 2 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,690 | 4 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,300 | 2 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 754,990 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,605 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,799 | 16 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,975 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,479 | 9 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,878 | 2 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 672,985 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 652,090 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,536 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,769 | 0 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,838 | 3 |
