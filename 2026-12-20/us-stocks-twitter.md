# 美股 Twitter 观点日报 · 2026-12-20

美东周日现金不开。抓取结束时是美东周日清晨，股指期货要到美东 18:00 才开，这个窗口里没有周日晚间期货，也没有新的现货收盘。能分开引用的是：对周五反弹的周末复述、今年至今的几套百分比、美光和英伟达的几套目标价、信用利差、霍尔木兹的几套船讯，以及 2027 年的几套指数目标。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-20**。触发时刻约 10:02 UTC。时间线写到 **约 10:30 UTC（北京时间 18:30，美东周日 5:30）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-19 10:16 UTC** 接到这次结束。它覆盖美东周六大约 5:16 以后、整个周六，以及周日大约 5:30 以前。周六和周日现金都不开。不要把周末的复述写成新的收盘，也不要写周日晚间的期货开盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。时间线用 `/2/profile/{handle}/statuses?count=20`，必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始和结束都有词，见文末。
- 路透第一次只读到 20 条，第 2、3 页是空结果，20 是下限。慢速串行补抓读穿窗口，原创 **209** 条，最早一页已经早于窗口起点。经济学人 80 条、彭博商业 66 条、零对冲 48 条、The Street 48 条、《华尔街日报》47 条、FinancialJuice 23 条、MarketWatch 23 条、Investing.com 23 条，都读穿窗口。First Squawk（线外）原创 126 条，读穿。DeItaone 窗口内 2 条，正文是空的，或者只挂了一篇文章链接，没有指数点位。德意志银行时间线仍是 500，0 不是确认沉默。Liz Ann Sonders、Nick Timiraos、Hedgeye、Morning Brew、Gary Black、LiveSquawk、Ole Hansen 的可见时间线最新帖都还在周五或更早，窗口内 0。Cathie Wood 的可见时间线最新帖在 12 月 16 日。沃伦·巴菲特的可见时间线最新帖仍在 2016 年。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。只对调 fundstrat（672,980）到 amitisinvesting（672,940）前面。截止仍是 Eric Balchunas（623,845）。Morning Brew（595,272）仍在其下。线外顺序没变：Barchart（589,383）在 `@opinion`（588,454）和 `@garyblack00`（588,411）前面。First Squawk（584,861）仍在线外。Cboe（578,286）更低。排序不代表预测准确度。61 个前 100 账号在窗口内有原创。

## 没有新的现金收盘，周末复述不是周日的点位

上一份留下的周五事实继续分开。开盘 First Squawk 是标普 7,207.81、道指 49,182.14、纳指 24,415.31：[开盘](https://x.com/FirstSquawk/status/2133935003172274626)。收盘只有标普和纳斯达克 100 都 +1.5%，没有新的指数收盘点位：[收盘 1.5%](https://x.com/FirstSquawk/status/2134032009727234134)。不要用 +1.5% 去倒推周五点位，也不要把周末的期货标题写成周日已经开盘。

周末能引用的指数句子按账号留下。Investing.com 周六 14:15 UTC：纳斯达克退出回调，美股录得 2025 年 4 月以来最好的三天反弹，没有点位：[退出回调](https://x.com/Investingcom/status/2134291504050864512)。同一账号 18:41 UTC：道指、标普和纳斯达克期货在周末交易里因人工智能乐观情绪小幅走高，没有百分比：[周末期货](https://x.com/Investingcom/status/2134358362531770610)。“小幅走高”不是周日 18:00 的股指期货开盘。同一账号 20:26 UTC 的今年至今是另一套：道指 +3.1%，标普 +6.6%，纳斯达克 +7.1%，纳斯达克 100 +10.2%，罗素 2000 +8.2%，VIX +16.3%：[今年至今](https://x.com/Investingcom/status/2134384992398479425)。+6.6% 不要改成别的账号的今年至今。

CNBC 周六的文章日期是 12 月 19 日。Terranova 写成标普今年仍是正的，涨 6.7%，却有望在 12 个月里录得 8 个下跌月份。若 12 月仍收负而全年仍为正，按二战以来的记录将是第一次。过去一周标普 +3.3%。他写成这个月第二段下跌形成“W 底”，速度很快，更像大资金去杠杆，这个过程可能已经完成：[6.7% 和 8 个月](https://x.com/CNBC/status/2134293387574407249)。6.7% 不是 Investing.com 的 6.6%。The Street 周六的美光文章把 SPY 今年至今写成大约 6.67%。6.67% 只在那篇文章里，不要和 6.6% 或 6.7% 取平均。

MarketWatch 周六 19:37 UTC 转发的是 12 月 16 日的旧文。标题是标普本月下跌大约 5%，并有望成为 1941 年以来第一次在一年最后四个月都录得下跌。正文写当时今年至今只剩 1.9%：[大约 5%](https://x.com/MarketWatch/status/2134372608707551250)。1.9% 是 12 月 16 日的句子，不是这个周末的今年至今。大约 5% 也不要拿去改周五的 +1.5%。

TrendSpider 周六 16:45 UTC：QQQ 刚录得 4 月以来最好的一周：[QQQ](https://x.com/TrendSpider/status/2134329160122458549)。这是周线，不是周日的新价格。El-Erian 周六 19:12 UTC：人工智能带动的周末前暴涨抬起了市场，前面是流动性偏低、数据日程很满的一周：[暴涨](https://x.com/elerianm/status/2134366269470126244)。leadlagreport 周日 00:11 UTC：VIX 偏高，股票在晃：[VIX](https://x.com/leadlagreport/status/2134441405573390783)。这张没有写出 VIX 的点位，也不要拿 Investing.com 的今年至今 +16.3% 去填。

线外 SpotGamma 周六 21:53 UTC：周五在 VIX 到期和月度期权到期之后，波动率被打下去。波动率下降帮助市场冲进创纪录的负 gamma，他写成 -50 亿美元，并带来标普两天 +5%。若标普守在大约 7,250，负 gamma 应是周五所见纪录的 2 到 3 倍，他写成 -100 亿美元。这组 gamma 集中在大约 7,250 附近，越靠近除夕越集中。原因是期权市场有 3 万张 7,250 的看跌，加上 2.2 万张摩根大通领口在 7,245 的看跌，都在 12 月 31 日到期：[7,250](https://x.com/spotgamma/status/2134406690971980025)。7,250 是他的条件句，不是周五收盘。-50 亿和 -100 亿不要相加。两天 +5% 不是周五一天的 +1.5%。

## 反弹之后，看多和看空仍是几句并列

fundstrat 周六 18:43 UTC：股票的风险回报是有利的，但糟糕的价格走势让太多人转空。他列了五句：美联储不是要毁掉经济，而是在把利率正常化，类似 2016 年；基本面仍然强，科技挨打最重，他点了美光；仓位已经翻成看空；去杠杆很大；股票在 12 月初走出了 4 个标准差的下跌。他问现在看空是否说得通：[风险回报](https://x.com/fundstrat/status/2134359023466225718)。2016 年是他的类比，不是已经发生的降息。

Ackman 本人这个窗口没有发那句衰退判断。unusual_whales 周六 19:01 UTC 转述：市场相信美联储犯了政策错误，会把美国经济推进衰退。他希望美联储接受 3% 的通胀，而不是为了回到 2% 去加息：[政策错误](https://x.com/unusual_whales/status/2134363388558102919)。3% 和 2% 是这张转述里的两个目标，不要写成美联储已经改了目标。

StockMKTNewz 周六 12:51 UTC 问的是另一面：美联储是否该继续 2027 年再加息 2 到 3 次，还是已经做完。他引赞助方 ERShares 的 Eva Ados：美联储的语气会转，到明年年底讨论的会是宽松，不是加息：[2 到 3 次](https://x.com/StockMKTNewz/status/2134270436112204241)。线外 WOLF Financial 同一段访谈写得更具体：9 月和 10 月的就业增加被下修 78,000。Eva 说 2027 年后半段有不小的机会看到他们真正放松：[78,000](https://x.com/WOLF_Financial/status/2134381150013677648)。78,000 只在这张线外帖里。2 到 3 次、年底转宽松、后半段可能放松，三句并列。

彭博商业周六 21:15 UTC：美联储偏好的潜在通胀指标 11 月大概会放缓，但大概还不够让决策者离开更高利率的路径：[不够](https://x.com/business/status/2134397136301183165)。这是对尚未公布的 11 月数字的预告，不是已经公布的 PCE。Investing.com 周六 19:38 UTC：纽约联储的威廉姆斯说，人工智能热潮很可能把利率推得更高：[更高](https://x.com/Investingcom/status/2134372930444505264)。更高利率和“不够离开更高利率的路径”是两句，都还没有变成新的决定。

Hanke 周六 17:11 UTC 谈的是 12 月 10 日的准备金要求下调。他写成这给银行更多放贷火力，贷款变成支票存款，货币供应会大幅增加。报纸说美联储收紧了 25 个基点，事实上它放松了：[放松](https://x.com/steve_hanke/status/2134335702829531235)。这是他对已经发生的那次决定的解释，不是这个周末的新决定。

线外 WOLF Financial 周六 18:27 UTC 转述库班：股市处在泡沫里，但不像 2000 年的互联网泡沫。他把比特币、苹果、谷歌和美光放进同一类，理由是价格现在对小消息动得太快。公司每股收益差一分钱或只超一分钱，股价仍可能跌 18%。他写成现在什么都是迷因股，交易它们像交易棒球卡。泡沫何时破，他说不知道：[迷因股](https://x.com/WOLF_Financial/status/2134355014655029582)。18% 是他举的例子，不是这个窗口里某只股票的跌幅。

2027 年的指数目标按文章日期留下，不收成一个数。The Street 周六 15:00 UTC 转发的是 12 月 15 日的旧文：Oppenheimer 在 12 月 14 日把 2027 年底标普目标定在 8,550，大约相当于从 12 月 11 日收盘上涨 21%。文章还写 10 月 6 日高点 7,818.93，当时标普较高点 -9.6%，信息技术较高点 -22.3%。同一篇里的其他目标是：八家策略师平均 8,638；高盛、摩根士丹利和巴克莱 8,700；Yardeni 8,500 到 9,000；美银 7,800；花旗 8,300；德银大约 9,000：[8,550](https://x.com/TheStreet/status/2134302829690884314)。这些都是 12 月 15 日文章里的数，不是这个周末的新目标。The Street 周日 01:00 UTC：Dryden Pence 写成标普 2027 年可能到 8,000，明年是人工智能的“交卷年”，英伟达仍是逢低买入：[8,000](https://x.com/TheStreet/status/2134453782008193516)。同一账号周六 23:00 UTC：Hennion & Walsh 的 Kevin Mahn 问标普 2027 年底会不会到 8,000，并写成这轮回调最坏的部分很可能已经过去：[回调已过](https://x.com/TheStreet/status/2134423631123845415)。同一账号周六 22:00 UTC：Gareth Soloway 写成华尔街仍可能先走出“撕掉脸”的圣诞老人反弹，短线反弹看向 7,500，也可能跌到 5,600 或更低，然后是他预计的 2027 年开始的五年熊市。他在交易摩根大通、美银和甲骨文，想先拿一段快涨再转现金。长期名单是英伟达低于 120 美元、Fiserv 和金矿股：[7,500 和 5,600](https://x.com/TheStreet/status/2134408482098913280)。8,550、8,000、7,500、5,600、120 美元，按帖留下。

## 信用、住房和衰退风险没有收成一条

Kobeissi 周六 16:58 UTC：美国单一 B 级高收益债相对国债的利差到 4.21%，2025 年 4 月以来最宽。自 9 月以来扩大 151 个基点。单一 B 级高收益指数收益率同期上升 170 个基点，到 8.96%，2023 年 11 月以来最高。2022 年熊市高点是 9.84%。全部美国高收益债的有效收益率到 8.56%，也是 2023 年 11 月以来最高。他写成企业借款条件在恶化：[4.21%](https://x.com/KobeissiLetter/status/2134332431297650772)。4.21%、8.96%、8.56%、9.84% 不要收成一个收益率。

MarketWatch 周六 15:51 UTC 转发的文章日期是 12 月 19 日。Michael Kramer 写成信用利差还远没有紧到需要的程度，这对标普是坏消息。金融条件可能还要再收紧。即便 VIX 本周回到 20 下方，波动率仍可能偏高。美联储 12 月已经加息，预测指向 2027 年还要再加，问题只是加多少。反弹往往会短：[利差](https://x.com/MarketWatch/status/2134315635937100259)。这张没有写出新的利差数字，不要用 4.21% 去填。20 是他写的 VIX 位置，不是 leadlag 那张“VIX 偏高”的点位。

MarketWatch 周日 01:40 UTC 转发的是 12 月 17 日的旧文。标题是股市定价的衰退风险几乎是华尔街经济学家所见的两倍。正文写摩根大通策略师 Nikolaos Panigirtzoglou 一组看到银行和其他周期股下跌，提出市场正在定价多少衰退风险的问题。银行股 BKX 周三结束了 12 天连跌：[两倍](https://x.com/MarketWatch/status/2134464011185819715)。抓到的正文没有写出那个百分比。两倍只留在标题里。12 天是周三结束的连跌，不是这个周末的新交易日。

席夫周六 14:12 UTC：11 月成屋签约指数下跌 0.6%，同比下跌 18.8%，到 62.7，2001 年有记录以来最低。按这个口径，今天的住房市场已经弱于大衰退时期。更多加息会让它更差，房价很快会崩：[62.7](https://x.com/PeterSchiff/status/2134290877661290532)。62.7 是签约，不是房价已经跌了 30%。他周日 06:52 UTC 的视频标题另写“工作消失，房价下跌 30%”，那是标题，没有新的房价指数：[30%](https://x.com/PeterSchiff/status/2134542518003937608)。

Kobeissi 周六 14:25 UTC 复述的是已经公布的 12 月 PMI，不是这个周末的新发布。制造业 PMI 下跌 1.6 点，到 52.2，2 月以来最低，连续第二个月下降，两个月合计 -3.7 点，2023 年 6 月以来最大的两个月降幅。服务业下跌 2.1 点，到 51.7，6 月以来最低。综合下跌 2.4 点，到 51.3，3 月以来最低。按标普全球的算法，这些读数指向 12 月年化 GDP +1.0%，2026 年四季度 +1.9%：[52.2](https://x.com/KobeissiLetter/status/2134294153320161499)。52.2、51.7、51.3、+1.0%、+1.9% 按这张复述留下。

零对冲周六 17:00 UTC 的标题是汽车贷款逾期已经越过 2010 年的高点，并且只是十二个圣诞警告信号之一，帖面没有写出逾期率：[汽车贷款](https://x.com/zerohedge/status/2134332984912138358)。不要补一个逾期率。

线外 Barchart 周日 06:18 UTC：美银全球广度规则发出 2022 年 10 月以来第一次逆向买入信号：[广度规则](https://x.com/Barchart/status/2134533929034014913)。零对冲周六 20:39 UTC 的标题是哈特内特自己的买入信号刚刚触发，全球 91% 的股市超卖，而他并不买：[91%](https://x.com/zerohedge/status/2134388095738888581)。91% 和广度规则是两张帖。买入信号触发，不等于哈特内特已经买入。

## 美光、英伟达和 Anthropic 的目标价按日期分开

美光这个窗口没有新的现金交易。The Street 周六 19:00 UTC 的文章日期是 12 月 19 日。文章写成美光 12 月 18 日收盘下跌 6.22%，到 806.37 美元。截至周六早晨，今年至今 +182.53%。收入 636.1 亿美元，环比 +17.29%，同比 +366.34%。GAAP 净利润 472.1 亿美元，摊薄每股收益 41.19 美元。下一季指引是收入 680 亿美元上下 15 亿美元，毛利率大约 87%，摊薄每股收益 43.15 美元上下 1.00 美元。美银在财报前把目标价降到 950 美元，财报后升到 1,100 美元，维持买入，美光仍是它 2027 年半导体首选。MarketBeat 的平均目标价是 1,314.20 美元。美光计划在纽约州 Marcy 投资 250 亿美元做 HBM 先进封装，并与 Wolfspeed 签了合计 6 亿美元的协议，其中包括 2 亿美元入股：[806.37](https://x.com/TheStreet/status/2134363219057664261)。6.22% 和 806.37 美元是这篇周六文章对周五收盘的写法。上一份没有周五收盘跌幅，这两句不要写回上一份，也不要和上一份盘中的 -10% 收成同一个数。182.53% 和 StockMKTNewz 的美光今年至今相同。

The Street 周日 10:00 UTC 的标题是美银大幅下调美光 2027 年目标价，链接指向的文章更新日期是 12 月 16 日，早于 12 月 17 日的财报。那篇旧文写的是目标价从 1,550 美元降到 950 美元，维持买入，当时 12 月 15 日收盘 743.26 美元：[周日转发](https://x.com/TheStreet/status/2134589682860150944)。950 美元是财报前的旧目标。不要把周日这张转发写成财报后又一次新的下调，也不要用它覆盖周六文章里的 1,100 美元。

线外 SpotGamma 周六 13:59 UTC：美光周五看涨期权成交 160 万张，比此前高点高 39%，财报和到期一起推高：[160 万张](https://x.com/spotgamma/status/2134287527347630506)。160 万张不是股价。Brian Feroldi 周六 13:36 UTC 只写美光看起来便宜得离谱，帖面没有价格：[便宜](https://x.com/BrianFeroldi/status/2134281795159867504)。StockMKTNewz 周六 12:10 UTC 的纳斯达克 100 今年至今前几名是：Moderna +716.41%，闪迪 +211.13%，美光 +182.53%，Palo Alto +164.63%，AMD +139.47%：[前几名](https://x.com/StockMKTNewz/status/2134260005821960280)。线外 WOLF Financial 同一天写 Strategy 今年至今 -61%，有望连续第二年成为纳斯达克 100 最差的股票：[−61%](https://x.com/WOLF_Financial/status/2134275808403562798)。

MarketWatch 周六 18:10 UTC 转发的文章日期是 12 月 17 日。标题是 AMD 和博通在富国明年最看好的芯片股里，美光不在。正文写富国分析师 Joe Quatrochi 把 AMD 列为人工智能算力芯片里的首选，理由是 MI400 和第一套机架级系统 Helios。抓到的正文没有写出美光为什么不在名单上：[AMD](https://x.com/MarketWatch/status/2134350596853358819)。不要补一个美光目标价。

英伟达这个窗口同样没有新的现金收盘。The Street 周日 04:00 UTC 的文章日期是 12 月 19 日。文章写成英伟达今年至今大约 -24.28%，12 月 18 日收盘 141.22 美元。富国把目标价从 250 美元降到 200 美元，维持增持，理由是 2028 年收入能见度不足。同一篇还写：Evercore 从 184 美元降到 151 美元，评级相当于持有；Baird 从 200 美元降到 154 美元，中性；美银从 280 美元降到 180 美元，仍是买入；摩根士丹利 12 月 14 日维持增持和 260 美元：[141.22](https://x.com/TheStreet/status/2134499056575516769)。141.22 美元是这篇周六文章的写法。上一份英伟达没有周五收盘价，这个数不要写回上一份。200、151、154、180、260 不要取平均。

The Street 周日 05:00 UTC 转发的是 12 月 14 日的旧文。那篇写美银在延期 10-Q 之后维持买入和 280 美元目标价，并按 12 月 11 日收盘 127.53 美元算出大约 120% 的上涨空间：[280 美元旧文](https://x.com/TheStreet/status/2134514186600288374)。280 美元是 12 月 14 日文章里的目标。周六那篇已经写成美银后来降到 180 美元。两篇按日期留下，不要把周日转发的 280 美元写成这个周末的新目标。

TrendSpider 周日 02:00 UTC：英伟达这一周涨了 8.5%，却是人工智能硬件里表现最差的之一：[8.5%](https://x.com/TrendSpider/status/2134468836581642702)。8.5% 是一周，不是周五一天。Investing.com 周六 16:41 UTC：英伟达董事会告诉国会，他们不得不把黄仁勋请回来：[请回来](https://x.com/Investingcom/status/2134328342824288464)。同一账号 21:48 UTC：董事会承认没有明确的黄仁勋接班人：[没有接班人](https://x.com/Investingcom/status/2134405433666261461)。First Squawk 周日 06:23 UTC：黄仁勋在 Anthropic 新的 Claude 限制引发大规模反弹之后，反驳对人工智能研究的限制：[反驳](https://x.com/FirstSquawk/status/2134535052080161115)。StockMKTNewz 周日 03:24 UTC 引英伟达的帖：“试图限制研究让我们困惑”：[困惑](https://x.com/StockMKTNewz/status/2134490008132456789)。Investing.com 周日 06:52 UTC 转发 Jesse Cohen：周日晚上、期货开盘前，《60 分钟》有一篇英伟达的负面报道，要做好准备：[60 分钟](https://x.com/Investingcom/status/2134542440652526065)。这是转发，不进 Investing.com 的原创计数。节目在抓取结束之后，这个窗口没有节目内容，也没有因此产生的新价格。

Anthropic 这个窗口没有新的收盘价。Investing.com 周六 14:39 UTC：Anthropic 扩大 Claude 在人工智能研究上的保障，阻止预训练研究，从下一款 Opus 模型开始：[预训练](https://x.com/Investingcom/status/2134297533996315023)。路透周六 11:10 UTC 的标题相同：[路透](https://x.com/Reuters/status/2134244872341094499)。零对冲周六 21:33 UTC 和周日 00:31 UTC 写开发者反弹，`#DeClaude` 传播，有人给代码加上禁止 Claude 的许可：[反弹](https://x.com/zerohedge/status/2134401712098079043)、[#DeClaude](https://x.com/zerohedge/status/2134446476839281111)。The Street 周日 03:30 UTC 的文章日期是 12 月 19 日。美银 12 月 14 日开始覆盖，买入，目标价 148 美元。彭博统计当天至少 19 家券商开始覆盖，目标价在 148 到 185 美元。巴克莱也是 148 美元。摩根士丹利 175 美元。美银的上行情景大约 230 美元，下行情景大约 60 美元。笔记用的起始价是 121.64 美元。文章还写最大一笔解禁在全年业绩之后两天，最多大约 17 亿股：[148 美元](https://x.com/TheStreet/status/2134491533432750550)。148、175、185、230、60 不要收成一个目标。上一份周五的 155 美元附近不要用 121.64 美元改写。

金融时报周日 10:02 UTC：把 Anthropic 联合创始人 Dario 和 Daniela Amodei 选为年度人物：[年度人物](https://x.com/FT/status/2134590168963121177)。First Squawk 周日 00:14 UTC 和 unusual_whales 同一分钟：Daniela Amodei 成为美国最富有的白手起家女性，身家大约 320 亿美元，来源是 CNBC：[320 亿](https://x.com/FirstSquawk/status/2134442232682033555)、[320 亿](https://x.com/unusual_whales/status/2134438885899804693)。StockMKTNewz 周六 20:03 UTC：Leopold Aschenbrenner 的 Anthropic 持股现在估计值 90 亿美元，他买入时花了 3.2 亿美元：[90 亿](https://x.com/StockMKTNewz/status/2134379077893308927)。320 亿和 90 亿不要相加。上一份写过的 12 月 21 日纳入纳斯达克 100，这个窗口没有出现改期的帖。

其他被点名的名字按帖留下。StockMKTNewz 周六 13:20 UTC：亚马逊计划投资在 Vistra 宾夕法尼亚核电站建设十二座小型下一代反应堆，地点是匹兹堡西北大约 25 英里的 Beaver Valley。亚马逊还在寻求一份 20 年合同，购买那里两座在运反应堆的电力，容量大约 1.8 吉瓦，来源是彭博：[Vistra](https://x.com/StockMKTNewz/status/2134277744204582944)。TrendSpider 周六 23:30 UTC：台积电在找支撑，分析师目标价停在 569 美元：[569](https://x.com/TrendSpider/status/2134431083894571208)。569 是目标价，不是现价。同一账号周六 14:15 UTC：埃克森美孚在 50 周均线上打出锤子线，成交量 3 月以来最高：[锤子线](https://x.com/TrendSpider/status/2134291412527063411)。CNBC 周六 13:43 UTC 的文章日期是 12 月 19 日。美银点名的 2027 年名字包括迪士尼，目标价从 135 美元升到 195 美元；另外还有 Roblox、Freshworks、TeraWulf 和 Crocs：[迪士尼 195](https://x.com/CNBC/status/2134283568218046481)。MarketWatch 周六 22:35 UTC 转发的是 12 月 17 日的旧文：Wedbush 看好的三只网络安全股是 Palo Alto、CrowdStrike 和 Rubrik：[三只](https://x.com/MarketWatch/status/2134417423973364176)。Investing.com 周六 18:31 UTC：美银说网络安全股几乎在每一种情景里都是人工智能赢家，帖面没有点名：[网络安全](https://x.com/Investingcom/status/2134355925318205877)。The Transcript 周日 10:08 UTC 列出的四季报日期是：1 月 14 到 15 日摩根大通、富国、花旗、美银；1 月 19 到 22 日高盛、盈透、摩根士丹利、奈飞、通用电气；1 月 25 到 29 日微软、Meta、特斯拉、阿斯麦、英特尔、苹果：[四季报](https://x.com/TheTranscript_/status/2134591688241029519)。

## 霍尔木兹有几套船讯，原油没有新结算

上一份的周五结算继续分开：WTI 81.25，布伦特 90.02：[WTI](https://x.com/FirstSquawk/status/2134011568954499129)、[布伦特](https://x.com/FirstSquawk/status/2134012200587239491)。这个窗口没有新的原油结算，也没有 First Squawk 的 `#DOW`、`#NASDAQ`、`#GOLD`、`#USOIL` 代码帖。

霍尔木兹按帖留下，不合成一种状态。FinancialJuice 周六 14:40 UTC：伊朗因大风和恶劣海况，把霍尔木兹海峡的船舶通行停到周日早晨，来源是国家媒体：[停航](https://x.com/financialjuice/status/2134297939422155169)。First Squawk 15:10 UTC 的长文相同，并写当局会在周日早晨的预定结束时再看：[停到周日](https://x.com/FirstSquawk/status/2134305485931385231)。FinancialJuice 15:52 UTC：革命卫队海军称，自周六早晨以来，霍尔木兹有四艘油轮在爆炸后起火，来源是伊朗国家媒体：[四艘](https://x.com/financialjuice/status/2134315915873239283)。First Squawk 16:09 UTC 的长文写这四艘是在船对船过驳时起火，原因、损坏和伤亡当时都不清楚，并写这份报道无法独立核实：[无法核实](https://x.com/FirstSquawk/status/2134320122374561842)。零对冲周日 04:30 UTC 的标题是游客带着草坪椅到阿曼海岸看燃烧的油轮，没有写出艘数：[燃烧](https://x.com/zerohedge/status/2134506621636124775)。

Hanke 周六 19:16 UTC：去年 12 月 17 日有 38 艘油轮穿过霍尔木兹。今年追踪显示当天是 2 艘。他写成和特朗普的说法相反，海峡实际上已经关闭：[2 对 38](https://x.com/steve_hanke/status/2134367160386670715)。First Squawk 周日 02:52 UTC：美国国务卿说，霍尔木兹航线大体已经重新开放，只有伊朗石油仍然运不出去：[大体重开](https://x.com/FirstSquawk/status/2134482161902469152)。2 对 38、实际上关闭、大体重开、四艘起火且无法核实，四句并列。不要用其中一句改写另外三句。

胡塞和沙特也分开。FinancialJuice 周六 13:33 UTC：胡塞称打击了沙特 Jazan 地区三座电站，沙特没有确认：[三座电站](https://x.com/financialjuice/status/2134267648619724981)。同一账号 18:50 UTC：胡塞对沙特吉达港发出撤离警报：[吉达](https://x.com/financialjuice/status/2134360725011542260)。18:51 UTC：胡塞称 Ras Isa 港遇袭之后，沙特所有红海港口都可能遭到攻击：[红海港口](https://x.com/financialjuice/status/2134361040838099395)。First Squawk 周日 07:14 UTC：沙特领导的联军说，胡塞无人机周日击中吉达一家名为 Khazeen 的天然气设施：[Khazeen](https://x.com/FirstSquawk/status/2134547852768809458)。同一账号 07:45 UTC 的短讯是沙特说胡塞无人机击中吉达一家天然气公司：[天然气公司](https://x.com/FirstSquawk/status/2134555724810498547)。三座电站没有沙特确认。吉达的天然气设施有联军的说法。两句不要并成同一次袭击已经全部确认。

制裁是另一句。First Squawk 周六 14:07 UTC：美国财政部取消对六家公司和九艘油轮的制裁，这些实体此前被指把伊朗石油伪装成伊拉克原油。决定在周五宣布，财政部没有给出具体理由：[六家和九艘](https://x.com/FirstSquawk/status/2134289401761189990)。路透 13:30 UTC 的标题相同：[取消制裁](https://x.com/Reuters/status/2134280128926502914)。取消制裁不是霍尔木兹已经重新开放。路透周日 09:35 UTC：中国录得 2023 年以来首次对美国的镓出口：[镓](https://x.com/Reuters/status/2134583353764393157)。First Squawk 周六 10:28 UTC：台湾将调查被美国列入黑名单、涉嫌向中国走私人工智能芯片的本地公司：[台湾](https://x.com/FirstSquawk/status/2134234522204205400)。Investing.com 周六 16:03 UTC：美国扩大人工智能芯片黑名单，点名 Megaspeed：[Megaspeed](https://x.com/Investingcom/status/2134318820437192781)。

## 黄金、美元、比特币和人工智能债务

黄金这个窗口没有新的现货结算。Robin Brooks 周六 13:07 UTC：他昨天给出 2027 年黄金展望。他认为能回到 4,000 美元上方并守住，已经算运气好。即便央行购金明显加快，因为中国今年开始买得更多，他也这么写：[4,000](https://x.com/robin_j_brooks/status/2134274542763688378)。同一天 16:41 UTC：过去两年黄金几乎完全跟着美联储走。2025 年偏鸽带来大涨，2026 年偏鹰带来下跌。他的 2027 年底目标是 4,000 美元：[年底 4,000](https://x.com/robin_j_brooks/status/2134328176671363217)。“回到 4,000 上方已经算运气”和“2027 年底目标 4,000”是两句，不要收成一个现价。零对冲周六 13:30 UTC 的标题是黄金跌了三分之一，代币化黄金的持有人几乎一盎司都没卖，帖面没有现价：[三分之一](https://x.com/zerohedge/status/2134280131128578361)。

美元按 Brooks 留下。周六 12:56 UTC：市场在给几乎每一家 G10 央行的鸽派转向定价，只有美联储除外。所以美元涨了很多，他认为会一直涨到明年一季度：[一季度](https://x.com/robin_j_brooks/status/2134271626971901958)。17:12 UTC：美元相对 G10 的上涨已经非常拉伸。11 月初以后，美元不再跟着利差走，而是在恐惧上升里被抢购：[拉伸](https://x.com/robin_j_brooks/status/2134335979431633139)。他预告周日美东 9:30 的直播谈日元套息交易全年都在平仓，以及对风险资产、美债收益率和日元的含义：[日元直播](https://x.com/robin_j_brooks/status/2134331798369005676)。直播在抓取结束之后，这个窗口没有直播内容。MarketWatch 周六 15:04 UTC 的标题是华尔街的新“芯片美元”理论，人工智能和半导体贸易在推动美元，而不是石油，帖面没有汇率：[芯片美元](https://x.com/MarketWatch/status/2134303865725927532)。

比特币只有一张带价格的帖。First Squawk 周六 14:01 UTC：`#Bitcoin 47263.00 +2.79%`，`#Ether 1561.00 +2.18%`，`#Solana 60.1300 +3.37%`：[加密](https://x.com/FirstSquawk/status/2134287961805950979)。47,263 不要换成上一份的 4.46 万或跌破 44,000。席夫周日 02:34 UTC 的回复写 64.3% 的人会看着比特币跌 92% 仍认为自己是对的。92% 是他的假设，不是这个窗口的跌幅：[92%](https://x.com/PeterSchiff/status/2134477620201058681)。彭博商业周六 15:15 UTC：20 只最大的美国加密股票今年中位数跌幅接近 45%：[接近 45%](https://x.com/business/status/2134306539884188038)。接近 45% 是股票，不是比特币现价。

人工智能债务按账号留下。unusual_whales 周六 17:01 UTC 引路透：意大利经济部长 Giorgetti 说，大型科技公司为人工智能举债看起来像科技泡沫，并把它比作引发 2008 年的次贷危机。美国投资级债券发行今年创下 1.88 万亿美元的纪录：[1.88 万亿](https://x.com/unusual_whales/status/2134333186587107520)。同一账号周日 01:01 UTC 引马斯克：债务危机是不是要来，他说“已经来了”。如果连自由现金流像尼亚加拉瀑布一样的 Meta 都难借到债，非投资级公司就更没有希望：[已经来了](https://x.com/unusual_whales/status/2134453986237554905)。彭博商业周六 20:18 UTC：对冲基金在更大程度上买入高等级公司债，华尔街越来越依靠快钱买家来消化空前的人工智能债务浪潮：[快钱](https://x.com/business/status/2134382776661000625)。Kobeissi 周日 04:30 UTC：科技现在占美国非住宅固定投资的 37%，超过其他任何一类企业支出。2000 年互联网泡沫高峰时大约是 30%：[37%](https://x.com/KobeissiLetter/status/2134506725898059950)。37% 和 30% 是投资占比，不是股价。彭博商业周六 14:15 UTC：华尔街会把 2026 年记成人工智能交易至少暂时裂开的一年。明年决定这是喘息还是破裂：[喘息还是破裂](https://x.com/business/status/2134291425357406660)。

## 要盯住的五件事

1. **周日没有新的现金点位。** 周五能引用的仍是开盘 7,207.81 / 49,182.14 / 24,415.31，以及收盘标普和纳斯达克 100 都 +1.5%。Investing.com 的今年至今是标普 +6.6%。CNBC 的 Terranova 是 +6.7%。MarketWatch 转发的 12 月 16 日文章仍写本月大约 -5%、当时今年至今 1.9%。周末期货“小幅走高”没有百分比。SpotGamma 的 7,250 是条件句。
2. **2027 年的路径没有收成一条。** fundstrat 把美联储写成类似 2016 年的正常化。Ackman 的转述是市场认为政策错误会带来衰退，他希望接受 3% 通胀。StockMKTNewz 问的是 2027 年再加 2 到 3 次，还是已经做完。Eva Ados 写成明年年底会谈宽松。威廉姆斯写成人工智能会把利率推高。彭博写成 11 月通胀大概放缓，但不够离开更高利率的路径。12 月 23 日的 PCE 还没公布。
3. **美光和英伟达的目标价要按文章日期读。** 周六文章写美光周五收在 806.37 美元，美银目标价 1,100 美元。周日转发的是 12 月 16 日那篇 950 美元。英伟达周六文章写 12 月 18 日收盘 141.22 美元，富国 200 美元，美银 180 美元。周日转发的 280 美元是 12 月 14 日的旧文。Anthropic 的 148 到 185 美元是 12 月 14 日开始覆盖时的区间。
4. **霍尔木兹没有收成一种状态。** 周六先是因大风停航到周日早晨。四艘油轮起火来自伊朗国家媒体，First Squawk 写无法独立核实。Hanke 写 12 月 17 日 2 艘对 38 艘，实际上关闭。鲁比奥周日写成航线大体重开，只有伊朗石油运不出去。原油没有新结算。
5. **下周先看流动性和日历。** El-Erian 写成流动性偏低、数据很满的一周。上一份留下的日历仍是 12 月 21 日纳斯达克 100 再平衡和 Anthropic 纳入，12 月 23 日 PCE 和三季度 GDP，12 月 24 日提前收盘，12 月 25 日休市，12 月 30 日议息纪要。周日晚间的《60 分钟》和 Brooks 的日元直播都不在这个窗口里。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周六和周日现金不开。周末复述、旧文转发和标题都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 没有新收盘 | 标普、纳指、道指 | 上一份周五开盘 7,207.81 / 24,415.31 / 49,182.14。收盘只有 +1.5% / +1.5%。不要倒推点位 | [开盘](https://x.com/FirstSquawk/status/2133935003172274626) |
| 周末标题 | 股指期货 | Investing.com：周末交易里小幅走高，没有百分比。不是周日 18:00 开盘 | [小幅走高](https://x.com/Investingcom/status/2134358362531770610) |
| 今年至今，分开 | 标普 | Investing.com +6.6%。CNBC 文章 +6.7%。The Street 的 SPY 大约 +6.67% | [+6.6%](https://x.com/Investingcom/status/2134384992398479425) |
| 12 月 16 日旧文 | 标普 | 本月大约 -5%。当时今年至今 1.9%。不是这个周末的今年至今 | [大约 5%](https://x.com/MarketWatch/status/2134372608707551250) |
| 条件句，线外 | 标普 | 守在大约 7,250，负 gamma 可能到 -100 亿美元。3 万张 7,250 看跌和 2.2 万张 7,245 看跌 12 月 31 日到期 | [7,250](https://x.com/spotgamma/status/2134406690971980025) |
| 周线 | QQQ、NVDA | QQQ 4 月以来最好的一周。英伟达这一周 +8.5%，仍是人工智能硬件里较差的之一 | [8.5%](https://x.com/TrendSpider/status/2134468836581642702) |
| 周六文章 | MU | 12 月 18 日收盘 -6.22%，到 806.37 美元。今年至今 +182.53%。美银目标价 1,100 美元，从 950 美元上调 | [806.37](https://x.com/TheStreet/status/2134363219057664261) |
| 12 月 16 日旧文 | MU | 目标价从 1,550 美元降到 950 美元。周日转发，不是财报后的新下调 | [950](https://x.com/TheStreet/status/2134589682860150944) |
| 期权，线外 | MU | 周五看涨期权 160 万张，比此前高点高 39% | [160 万张](https://x.com/spotgamma/status/2134287527347630506) |
| 周六文章 | NVDA | 12 月 18 日收盘 141.22 美元。今年至今大约 -24.28%。富国 200 美元，从 250 美元。美银 180 美元，从 280 美元 | [141.22](https://x.com/TheStreet/status/2134499056575516769) |
| 12 月 14 日旧文 | NVDA | 维持买入和 280 美元。不要写成这个周末的新目标 | [280](https://x.com/TheStreet/status/2134514186600288374) |
| 转发，不是原创 | NVDA | 《60 分钟》周日晚上、期货开盘前的负面报道。节目不在这个窗口 | [60 分钟](https://x.com/Investingcom/status/2134542440652526065) |
| 12 月 19 日文章 | ANT | 美银买入 148 美元。覆盖区间 148 到 185。上行大约 230，下行大约 60 | [148](https://x.com/TheStreet/status/2134491533432750550) |
| 限制研究 | ANT、NVDA | Anthropic 从下一款 Opus 起阻止预训练研究。黄仁勋反驳限制 | [预训练](https://x.com/Investingcom/status/2134297533996315023) |
| 目标价，不是现价 | TSM | 分析师目标价停在 569 美元。帖面没有现价 | [569](https://x.com/TrendSpider/status/2134431083894571208) |
| 2027 年名单 | AMD、AVGO | 富国把 AMD 列为人工智能算力首选。标题写美光不在名单上 | [AMD](https://x.com/MarketWatch/status/2134350596853358819) |
| 2027 年名单 | DIS、RBLX、FRSH、WULF、CROX | 迪士尼目标价 195 美元，从 135 美元 | [195](https://x.com/CNBC/status/2134283568218046481) |
| 12 月 17 日旧文 | PANW、CRWD、RBRK | Wedbush 看好的三只网络安全股 | [三只](https://x.com/MarketWatch/status/2134417423973364176) |
| 核电 | AMZN、VST | 十二座小型反应堆。20 年购电，大约 1.8 吉瓦 | [Vistra](https://x.com/StockMKTNewz/status/2134277744204582944) |
| 信用 | 单一 B 级 | 利差 4.21%。收益率 8.96%。全部高收益 8.56% | [4.21%](https://x.com/KobeissiLetter/status/2134332431297650772) |
| 住房 | 成屋签约 | 11 月 -0.6%，同比 -18.8%，到 62.7 | [62.7](https://x.com/PeterSchiff/status/2134290877661290532) |
| 复述，不是新发布 | PMI | 制造业 52.2，服务业 51.7，综合 51.3。12 月年化 GDP +1.0%，四季度 +1.9% | [52.2](https://x.com/KobeissiLetter/status/2134294153320161499) |
| 信号，线外 | 广度 | 美银全球广度规则 2022 年 10 月以来第一次逆向买入信号 | [广度](https://x.com/Barchart/status/2134533929034014913) |
| 标题 | 哈特内特 | 买入信号触发，全球 91% 股市超卖，他并不买 | [91%](https://x.com/zerohedge/status/2134388095738888581) |
| 四套船讯 | 霍尔木兹 | 停航到周日早晨。四艘起火且无法核实。2 对 38。鲁比奥说大体重开 | [大体重开](https://x.com/FirstSquawk/status/2134482161902469152) |
| 没有新结算 | 原油 | 上一份 WTI 81.25、布伦特 90.02。这个窗口没有新结算 | [布伦特](https://x.com/FirstSquawk/status/2134012200587239491) |
| 预期，不是现价 | 黄金 | 回到 4,000 美元上方并守住已经算运气。2027 年底目标也是 4,000 | [4,000](https://x.com/robin_j_brooks/status/2134274542763688378) |
| 代码，不是收盘 | 比特币 | 47,263，+2.79%。以太坊 1,561 | [47,263](https://x.com/FirstSquawk/status/2134287961805950979) |
| 债务 | 投资级债、META | 投资级发行 1.88 万亿美元。马斯克说债务危机已经来了 | [1.88 万亿](https://x.com/unusual_whales/status/2134333186587107520) |
| 2027 年目标，旧文 | 标普 | Oppenheimer 8,550。Pence 和 Mahn 谈到 8,000。Soloway 看 7,500 或 5,600 | [8,550](https://x.com/TheStreet/status/2134302829690884314) |

7,250 是 SpotGamma 的条件句。806.37 和 141.22 是周六文章对 12 月 18 日收盘的写法。950 和 280 是更早文章里的目标价。4,000 是黄金预期。47,263 是周六的加密报价。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周日清晨。周六和周日的现金都没有交易。周日晚间的股指期货还不在这个窗口里。已经写下来的锚是：没有新的现货收盘；今年至今有几套百分比；美光和英伟达的目标价按文章日期分开；霍尔木兹有几套船讯；原油没有新结算。

**周末复述会不会被写成周日的新收盘，6.6% 会不会和 6.7% 取平均。** 触发器是 Investing.com 的 +6.6%、CNBC 的 +6.7%、The Street 的大约 +6.67%、MarketWatch 旧文的大约 -5% 和 1.9%、周末期货“小幅走高”，仍然分开。它失败的条件，是有人用 +1.5% 倒推周五点位，把 7,250 写成收盘，把 1.9% 写成这个周末的今年至今，或者把“小幅走高”写成周日 18:00 已经开盘。

**1,100 美元会不会被周日那张 950 美元的转发盖掉，141.22 美元会不会被写回上一份。** 触发器是周六文章的 806.37 美元和 1,100 美元、周日转发的 950 美元、英伟达的 141.22 美元和 200 / 180 / 280 美元，仍然按文章日期分开。它失败的条件，是有人把 12 月 16 日的 950 美元写成财报后的新目标，把 12 月 14 日的 280 美元写成这个周末美银的目标，或者把 8.5% 写成周五一天的涨幅。

**2 到 3 次加息会不会和“年底谈宽松”收成一条，4.21% 会不会被写进没有数字的利差评论。** 触发器是 fundstrat 的 2016 年类比、Ackman 转述的 3% 通胀、StockMKTNewz 的 2 到 3 次、Eva Ados 的宽松、威廉姆斯的更高利率、彭博的“不够离开更高利率路径”、Kobeissi 的 4.21%，仍然并列。它失败的条件，是有人把尚未公布的 11 月 PCE 写成已经放缓，把 78,000 写进 StockMKTNewz 那张没有这个数的帖，或者把 Kramer 的评论填上 4.21%。

**四艘起火会不会和“大体重开”收成一种状态，90.02 会不会被改写成新结算。** 触发器是停航到周日早晨、四艘起火且无法核实、Hanke 的 2 对 38、鲁比奥的大体重开、吉达天然气设施被击中，仍然分开。它失败的条件，是有人把无法核实的四艘写成已经确认的袭击，把三座没有沙特确认的电站写成已经确认，或者给这个窗口补一个新的 WTI 或布伦特结算。

**4,000 美元会不会被写成黄金现价，47,263 会不会被换成上一份的 4.46 万。** 触发器是 Brooks 的两句 4,000、First Squawk 的 47,263、美元涨到明年一季度、日元直播在窗口之后，仍然分开。它失败的条件，是有人把 4,000 写成这个周末的黄金价格，把 92% 写成已经发生的跌幅，或者把加密股票中位数接近 -45% 写成比特币的跌幅。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照周日晚间期货开盘和周一现金开盘。它不决定仓位大小。这个窗口已经发生的是周末复述、几套目标价、信用利差和霍尔木兹船讯。现金还没有交易。

**开盘前只核对五样东西。** 指数是停在“没有新收盘，几套今年至今分开”，还是有人用 +1.5% 倒推点位。利率是停在“2 到 3 次、年底宽松、更高利率、3% 通胀并列”，还是被收成一条路径。美光和英伟达是停在“周六文章和更早旧文分开”，还是被 950 美元或 280 美元盖掉。霍尔木兹是停在“停航、四艘无法核实、2 对 38、大体重开”，还是被收成已经关闭或已经重开。黄金和比特币是停在“4,000 是预期，47,263 是周六报价”，还是被写成新的结算。五样里，SpotGamma 的 7,250 仍是条件句。12 月 23 日的 PCE 仍未公布。

**已经公开的方向，按账号而不是按共识。**

- Investing.com：纳斯达克退出回调，三天反弹是 2025 年 4 月以来最好。周末期货小幅走高，没有百分比。今年至今道指 +3.1%，标普 +6.6%，纳斯达克 +7.1%，纳斯达克 100 +10.2%，罗素 2000 +8.2%，VIX +16.3%。威廉姆斯说人工智能会把利率推高。
- CNBC：Terranova 写标普今年至今 +6.7%，有望 8 个下跌月份，过去一周 +3.3%，W 底和去杠杆可能已经完成。美银 2027 年名单有迪士尼 195 美元，以及 Roblox、Freshworks、TeraWulf、Crocs。
- fundstrat：风险回报有利，太多人转空。美联储被他写成类似 2016 年的正常化。美光是科技里挨打最重的名字之一。
- unusual_whales：Ackman 的转述是政策错误可能带来衰退，他希望接受 3% 通胀。Giorgetti 把人工智能举债比作泡沫。投资级发行 1.88 万亿美元。马斯克说债务危机已经来了。
- StockMKTNewz：2027 年再加 2 到 3 次还是已经做完。Eva Ados 看到明年年底谈宽松。美光今年至今 +182.53%。亚马逊和 Vistra 的核电项目。Anthropic 持股从 3.2 亿美元到 90 亿美元。
- Kobeissi：单一 B 级利差 4.21%，收益率 8.96%，全部高收益 8.56%。12 月 PMI 是复述：52.2 / 51.7 / 51.3。科技占非住宅固定投资 37%。
- The Street：周六文章写美光 806.37 美元、美银 1,100 美元，英伟达 141.22 美元、富国 200 美元。周日转发的 950 美元和 280 美元是旧文。Anthropic 的美银目标价 148 美元。Pence 谈到标普 8,000。Soloway 看 7,500 或 5,600。
- SpotGamma，线外：周五负 gamma -50 亿美元，两天 +5%。守住大约 7,250 则可能到 -100 亿美元。美光看涨期权 160 万张。
- Barchart，线外：美银全球广度规则发出 2022 年 10 月以来第一次逆向买入信号。
- 零对冲：哈特内特买入信号触发，91% 超卖，他并不买。汽车贷款逾期标题没有写出比率。
- 席夫：成屋签约 62.7，同比 -18.8%。房价下跌 30% 只在视频标题里。
- First Squawk，线外：没有指数代码帖。加密报价比特币 47,263。霍尔木兹四艘起火无法核实。鲁比奥说航线大体重开。吉达天然气设施被击中。财政部取消六家公司和九艘油轮的制裁。
- Hanke：12 月 17 日过境 2 对 38，海峡实际上关闭。准备金要求下调被他写成放松，不是收紧。
- Robin Brooks：黄金回到 4,000 美元上方并守住已经算运气。美元可能涨到明年一季度。日元直播在周日美东 9:30，不在这个窗口。
- El-Erian：周末前人工智能带动的暴涨，前面是流动性偏低、数据很满的一周。
- Liz Ann、Nick Timiraos、Hedgeye、Gary Black、LiveSquawk 这个窗口没有新帖。德意志银行时间线仍失败。DeItaone 的两张帖没有点位。

**数据和交易日的顺序。** 周日美东 18:00 的股指期货在抓取结束之后才开。《60 分钟》的英伟达节目和 Brooks 的日元直播也在结束之后。周一现金开盘前，先看有没有人把周末复述收成新收盘，有没有人把 950 美元写成美光的新目标，有没有人把霍尔木兹收成一种状态。12 月 21 日有纳斯达克 100 再平衡和 Anthropic 纳入。12 月 23 日有 PCE 和三季度 GDP。12 月 24 日提前收盘。12 月 25 日休市。这些都在抓取结束之后。这个窗口没有新的 PCE 数字，也没有新的原油结算。

**明确留在观察、不放进计划的东西。** 不把 +1.5% 倒推成周五点位。不把 6.6%、6.7%、6.67% 和 1.9% 收成一个今年至今。不把 7,250 写成收盘。不把 806.37 和 141.22 写回上一份没有美元收盘价的句子，但可以按周六文章引用。不把 950 美元和 280 美元写成这个周末的新目标。不把 148 到 185 美元写成 Anthropic 的现价。不把 4.21%、8.96% 和 8.56% 收成一个信用数字。不把四艘起火、2 对 38 和大体重开收成一种状态。不给原油和黄金补这个窗口没有的结算。不把 4,000 写成黄金现价。不把 47,263 换成上一份的比特币价格。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是同一份：ELBOW、Casablanca、`#True5GxTeeTeeGraduation`、Fiesta Bowl、AFC East、Texas Tech。结束时两边都是 Hannah、Ryan Garcia、Cooper Flagg、`#True5GxTeeTeeGraduation`、Fiesta Bowl、AFC East。开始和结束的名单里都没有美股代码。

## 帖文索引

指数和今年至今：[退出回调](https://x.com/Investingcom/status/2134291504050864512)、[小幅走高](https://x.com/Investingcom/status/2134358362531770610)、[+6.6%](https://x.com/Investingcom/status/2134384992398479425)、[6.7%](https://x.com/CNBC/status/2134293387574407249)、[大约 5%](https://x.com/MarketWatch/status/2134372608707551250)、[7,250](https://x.com/spotgamma/status/2134406690971980025)。

利率和信用：[风险回报](https://x.com/fundstrat/status/2134359023466225718)、[3%](https://x.com/unusual_whales/status/2134363388558102919)、[2 到 3 次](https://x.com/StockMKTNewz/status/2134270436112204241)、[4.21%](https://x.com/KobeissiLetter/status/2134332431297650772)、[62.7](https://x.com/PeterSchiff/status/2134290877661290532)。

芯片和目标价：[806.37](https://x.com/TheStreet/status/2134363219057664261)、[950](https://x.com/TheStreet/status/2134589682860150944)、[141.22](https://x.com/TheStreet/status/2134499056575516769)、[148](https://x.com/TheStreet/status/2134491533432750550)、[8.5%](https://x.com/TrendSpider/status/2134468836581642702)。

霍尔木兹和商品：[停航](https://x.com/FirstSquawk/status/2134305485931385231)、[无法核实](https://x.com/FirstSquawk/status/2134320122374561842)、[2 对 38](https://x.com/steve_hanke/status/2134367160386670715)、[大体重开](https://x.com/FirstSquawk/status/2134482161902469152)、[4,000](https://x.com/robin_j_brooks/status/2134274542763688378)、[47,263](https://x.com/FirstSquawk/status/2134287961805950979)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-20 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 209 条、经济学人 80 条、彭博商业 66 条、零对冲 48 条、The Street 48 条，是读穿窗口后的计数。路透第一次的 20 条是下限，表里用的是补抓后的 209。德意志银行的 0 不是确认没发帖，时间线仍是 500。沃伦·巴菲特的 0 是可见时间线停在 2016 年。Liz Ann、Nick Timiraos 的 0 是可见时间线早于窗口。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、Robin Brooks、WOLF Financial 不在这张表里。First Squawk 线外原创 126 条。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,463,387 | 209 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,354,688 | 80 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,290,032 | 47 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,269,587 | 14 |
| 5 | [@business](https://x.com/business) | 10,514,204 | 66 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,611,178 | 4 |
| 7 | [@FT](https://x.com/FT) | 7,151,376 | 20 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,278,270 | 13 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,359,214 | 16 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,727,053 | 2 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,659,432 | 23 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,465,026 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,345,711 | 12 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,446,914 | 1 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,439,850 | 48 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,165,569 | 2 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,056,210 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,823,629 | 4 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,628,626 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,589,038 | 2 |
| 21 | [@chamath](https://x.com/chamath) | 2,541,401 | 1 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,449,645 | 6 |
| 23 | [@BW](https://x.com/BW) | 2,287,839 | 1 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,090 | 17 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,812 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,143,334 | 0 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,095,697 | 1 |
| 28 | [@markets](https://x.com/markets) | 2,042,771 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,995,687 | 2 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,814,441 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,809,576 | 3 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,290 | 3 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,729,185 | 2 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,704,807 | 0 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,601 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,654,796 | 18 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,621,054 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,555,164 | 23 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,525,038 | 2 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,482,181 | 0 |
| 41 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,527 | 4 |
| 42 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,391,699 | 1 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,381,084 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,290,229 | 3 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,237,768 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,686 | 48 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,202,000 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,200,008 | 1 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,146 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,179,452 | 17 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,171,938 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,171,454 | 0 |
| 53 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,007 | 1 |
| 54 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,164,820 | 10 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,266 | 2 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,124,656 | 1 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,465 | 12 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,588 | 5 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,026 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,071,325 | 0 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,299 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,039,843 | 36 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,020,217 | 0 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 967,415 | 23 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,140 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 934,806 | 8 |
| 67 | [@tradingview](https://x.com/tradingview) | 918,088 | 0 |
| 68 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 917,595 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 899,739 | 1 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 897,183 | 0 |
| 71 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,472 | 2 |
| 72 | [@charliebilello](https://x.com/charliebilello) | 880,280 | 2 |
| 73 | [@axios](https://x.com/axios) | 870,722 | 19 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 866,369 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 864,622 | 21 |
| 76 | [@Citi](https://x.com/Citi) | 852,380 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,603 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,626 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 837,348 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,088 | 0 |
| 81 | [@bgurley](https://x.com/bgurley) | 816,870 | 0 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,451 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 807,458 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,704 | 0 |
| 85 | [@biancoresearch](https://x.com/biancoresearch) | 790,685 | 3 |
| 86 | [@morganhousel](https://x.com/morganhousel) | 784,600 | 0 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,619 | 0 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,670 | 16 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 763,743 | 0 |
| 90 | [@CNBCnow](https://x.com/CNBCnow) | 749,856 | 0 |
| 91 | [@Nouriel](https://x.com/Nouriel) | 746,228 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,030 | 11 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,609 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,078 | 10 |
| 95 | [@fundstrat](https://x.com/fundstrat) | 672,980 | 4 |
| 96 | [@amitisinvesting](https://x.com/amitisinvesting) | 672,940 | 1 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 650,634 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,668 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,762 | 2 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,845 | 3 |
