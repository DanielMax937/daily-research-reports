# 美股 Twitter 观点日报 · 2026-12-19

美东周五现金已经收盘。这个窗口从上一份写明的 **2026-12-18 10:16 UTC** 接到 **10:16 UTC**。它盖住美东周五盘前、四巫日现货全天、收盘，以及周六上午。周六现金不开。周日美东 18:00 的股指期货不在这个窗口。能分开引用的是周五开盘的一套点位、收盘的几套百分比、美光的几套跌幅和目标价、密歇根的两套预期、原油的两个结算。周五没有新的指数收盘点位。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-19**。触发时刻约 10:03 UTC。时间线写到 **10:16 UTC**。终点是北京时间 18:16，美东周六 5:16。美国夏令时已经结束。观察窗口从上一份的 **2026-12-18 10:16 UTC** 接到这次结束。周五现金已经收盘。周六现金不开。不要把周六的帖文写成新的现金收盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。用户名路径 `/2/profile/{handle}/statuses?count=20` 和数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20` 这次都能读。粉丝数用 `https://api.fxtwitter.com/{handle}`。必须带浏览器 User-Agent，并加 `?_={ns}`。`api.vxtwitter.com` 这次是 Cloudflare 403。空页和 500 要原请求重试。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。全站搜索仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始时有词，结束时两边都是空列表，见文末。
- 路透 227 条、彭博商业 262 条、经济学人 100 条、零对冲 109 条、FinancialJuice 171 条、First Squawk 159 条，读穿窗口。First Squawk 第一次并行翻页停在周五 17:44 UTC，159 是慢速串行补抓之后的数。DeItaone 读穿后最新原创仍是周五 21:40 UTC，没有周六帖，也没有周五指数收盘点位。LiveSquawk 读穿后最新原创是周五 20:20 UTC。德意志银行时间线仍是 500，0 不是确认沉默。沃伦·巴菲特的可见时间线最新帖仍在 2016 年。BBC Business、markets、CNN Business、Bloomberg 主号、tradingview、nytimesbusiness、CNBCnow、paulkrugman 的可见时间线仍早于窗口。线外 Ole Hansen 窗口内 0。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都没变。截止仍是 Eric Balchunas（623,868）。Morning Brew（595,289）仍在其下。线外顺序没变：Barchart（589,341）在 `@opinion`（588,431）和 `@garyblack00`（588,322）前面。First Squawk（584,767）仍在线外。Cboe（578,276）更低。LiveSquawk（504,925）更低。排序不代表预测准确度。80 个前 100 账号在窗口内有原创。

## 周五收盘只有百分比，没有新的点位

上一份留下的周四收盘不要拿来倒推周五。First Squawk 的周四非官方收盘是纳指 24,414.92、标普 7,187.97、道指 48,920.50。线外 RedDog 的周四收盘铃是标普 7,196.60、纳指 24,420.18、道指 48,973.79，SPY 719.14，QQQ 667.39。这两套点位继续分开。

盘前不要写成开盘。线外 Gary Black 11:54 UTC：标普期货 -0.2%，纳斯达克 100 期货 -0.5%，10 年期 4.97%，布伦特 89 美元，比特币 -2.9% 到 4.46 万美元，英伟达 -1.4% 到 136 美元：[盘前](https://x.com/garyblack00/status/2133893720932007999)。线外 RedDog 早报：ES 大约 -0.3% 到 -0.5%，NQ 大约 -0.6% 到 -1.0%，道指大约 -0.1%；SPY 盘前 715.26 美元（-0.54%），QQQ 664.20 美元（-0.48%），对照的是他周四的 719.14 / 667.39；美光盘前 -5.4%，SMH -1.6%，耐克 -2.4%；10 年期大约 4.98%，布伦特大约 89.4，WTI 大约 81.2，黄金大约 3,672：[早报](https://x.com/RedDogT3/status/2133879158623088891)。-0.2% 和大约 -0.3% 到 -0.5% 不要收成一个期货跌幅。4.97% 和大约 4.98% 不要收成一个收益率。大约 3,672 不是周五黄金结算。

零对冲 13:09 UTC 的七巨头盘前是微软 +0.8%、Meta +0.4%、苹果 +0.3%、亚马逊 +0.2%、特斯拉 -0.1%、英伟达 -0.2%、谷歌 -0.7%；美光跌 5%：[盘前](https://x.com/zerohedge/status/2133912488609484840)。-0.2% 不是 Gary 的 -1.4%，也不是 136 美元。

开盘有点位。First Squawk 14:38 UTC：标普 +11.21 点，或 +0.16%，到 7,207.81；道指 +208.35 点，或 +0.43%，到 49,182.14；纳指 -4.87 点，或 -0.02%，到 24,415.31：[开盘](https://x.com/FirstSquawk/status/2133935003172274626)。7,207.81 减 11.21 是 7,196.60，对得上上一份 RedDog 的周四标普，对不上上一份 First Squawk 的 7,187.97。24,415.31 加 4.87 是 24,420.18，对得上上一份 RedDog 的周四纳指，对不上 24,414.92。49,182.14 减 208.35 是 48,973.79，对得上上一份 RedDog 的周四道指，对不上 48,920.50。这只说明开盘点数用的是哪一套前收，不产生周五收盘点位。路透 14:50 UTC 的标题是标普和纳指开盘偏软，美光结果打断人工智能反弹，没有点位：[开盘标题](https://x.com/Reuters/status/2133948038716457106)。

盘中的指数按时间留下，都不是收盘。Kobeissi 15:35 UTC：标普升破 7,250，较周三低点 +5.3%，过去 48 小时市值增加 3.3 万亿美元：[7,250](https://x.com/KobeissiLetter/status/2133949359884787914)。零对冲 15:35 UTC 只写 7,250 碰到了：[碰到](https://x.com/zerohedge/status/2133949224827879441)。First Squawk 15:49 UTC：标普涨幅扩到 1%。15:50 UTC：纳斯达克 100 涨幅扩到 0.5%。16:14 UTC：纳斯达克 100 涨幅扩到 1%：[标普 1%](https://x.com/FirstSquawk/status/2133952918298698196)、[纳斯达克 100 0.5%](https://x.com/FirstSquawk/status/2133953154580635675)、[纳斯达克 100 1%](https://x.com/FirstSquawk/status/2133958982306054496)。DeItaone 15:50 UTC：纳指涨 1.00%：[纳指 1%](https://x.com/DeItaone/status/2133952989412950301)。1.00% 在这张是纳指，不是纳斯达克 100 的 1%。Kobeissi 16:47 UTC：标普升破 7,300，12 月 4 日以来第一次，当天 +1.4%；纳斯达克 100 较 48 小时前低点 +7%：[7,300](https://x.com/KobeissiLetter/status/2133967275057418604)。+1.4% 早于收盘的 +1.5%。

线外 RedDog 午盘大约美东 13:42：SPY 726.12 美元（+0.97%），区间 714.69 到 728.45，较高点低 7.1%；QQQ 675.77 美元（+1.26%），较高点低 11.4%；SMH 468.17 美元，持平，较高点低 30.3%；XLF 55.00 美元（+1.38%），银行连续第三天收绿。他写成 10 年期大约 4.98%，布伦特大约 89：[午盘](https://x.com/RedDogT3/status/2133997299227644035)。726.12 不是指数点位。+0.97% 不是收盘。

收盘没有点位。First Squawk 21:04 UTC：标普和纳斯达克 100 都收高 1.5%：[1.5%](https://x.com/FirstSquawk/status/2134032009727234134)。Kobeissi 21:01 UTC：标普收盘 +1.5%，市值增加 1 万亿美元：[+1.5%](https://x.com/KobeissiLetter/status/2134031414014136726)。First Squawk 21:53 UTC 的周线是另一句：美股连续第三天上涨，标普周五 +1.5%，全周超过 +3%；纳斯达克 100 全周 +5.8%，11 月下旬以来最好：[周线](https://x.com/FirstSquawk/status/2134044496254103761)。+5.8% 是纳斯达克 100 的一周，不是周五一天。路透 00:20 UTC：美股收高，连续第三天上涨，部分由可选消费带动，美光的需求警告压住了半导体此前的涨势，没有百分比，也没有点位：[路透收盘](https://x.com/Reuters/status/2134081276235636980)。Investing.com 21:15 UTC 的标题是华尔街本周大涨，人工智能交易重新点燃圣诞老人反弹的希望，没有数字：[周线标题](https://x.com/Investingcom/status/2134034758434775218)。CNBC 23:18 UTC 的原创只写当天三大指数的涨跌榜。同一分钟的“科技股领涨、三天反弹、主要指数录得上涨的一周”是回复，不进原创计数，也没有点位：[涨跌榜](https://x.com/CNBC/status/2134065715514638403)。不要用周四的 7,196.60 或 7,187.97 去乘 1.5%。

收盘附近的利率和商品是另一张。First Squawk 21:54 UTC：12 月消费者信心到 10 个月高位，比特币继续下跌，投资者未实现亏损超过 4,000 亿美元，10 年期在 4.99% 附近，布伦特到 90 美元：[4.99% 和 90](https://x.com/FirstSquawk/status/2134044535005360226)。4.99% 不是盘前的 4.97%，也不是午盘的大约 4.98%。90 美元不是结算的 90.02。Kobeissi 17:36 UTC 另写美国 10 年期 4.97%，中国 10 年期 1.48%，日本 10 年期 2.68%：[4.97%](https://x.com/KobeissiLetter/status/2133979606419972300)。17:36 UTC 的 4.97% 不是收盘综述的 4.99%。

## 四巫日的名义金额和 delta 不是同一个数

到期规模按帖留下。DeItaone：大约 7.6 万亿美元名义金额到期，同时有标普和纳斯达克 100 再平衡。纳斯达克 100 纳入 Anthropic、通用汽车、希尔顿、金佰利、Medline；剔除 Alnylam、CoreWeave、Dexcom、Old Dominion、Microchip：[7.6 万亿](https://x.com/DeItaone/status/2133966605843358148)。StockMKTNewz 写成大约 7.6 万亿美元，来源是彭博：[7.6 万亿](https://x.com/StockMKTNewz/status/2133924037902376984)。零对冲写成创纪录的 7.6 万亿美元三巫到期，标普当时还在 12 月 31 日 7,250 行权价下方，交易商 gamma 在 7,330 转正：[7,250 和 7,330](https://x.com/zerohedge/status/2133911676575424578)。MarketWatch 直播标题写的是创纪录的 9 万亿张合约。9 万亿是合约张数的标题，不是 7.6 万亿名义金额：[9 万亿](https://x.com/MarketWatch/status/2133955197470687281)。

线外 SpotGamma 写成有史以来最大的到期，到期 delta 2.6 万亿美元，gamma 仍为负，交易商会给突破的方向加燃料。同一张还写周四英伟达收涨 12.1%。12.1% 是周四，不是周五：[2.6 万亿和 12.1%](https://x.com/spotgamma/status/2133910756441620681)。另一张提醒银行给出的到期名义金额被放大了，因为按原始名义、把深度虚值也按 100 股计：[名义金额被放大](https://x.com/spotgamma/status/2133885517506752747)。2.6 万亿不要加成 7.6 万亿。

美光是这天最大的单一个股到期。零对冲：美光周五到期期权 650 亿美元，是去年 12 月 150 亿美元的四倍多，但仍低于 6 月的 1,140 亿美元：[650 亿](https://x.com/zerohedge/status/2133913238190305655)。FinancialJuice 的开盘失衡是标普 1,250.8 百万，纳斯达克 100 505.5 百万，道指 656.6 百万，七巨头 293.7 百万：[开盘失衡](https://x.com/financialjuice/status/2133933057098776777)。收盘失衡是标普 -9,095.5 百万，纳斯达克 100 -4,375.1 百万，道指 -2,162.4 百万，七巨头 -2,497.6 百万：[收盘失衡](https://x.com/financialjuice/status/2134028675729535255)。负的收盘失衡不要写成指数收跌。

## 美光超了预期，股价按时间往下走

实际数里，RedDog 写收入 636.1 亿美元、调整后每股收益 39.93 美元，对照大约 621 亿美元和大约 38.3 美元；指引高于共识、低于耳语：[636.1 亿和 39.93](https://x.com/RedDogT3/status/2133879158623088891)。TrendSpider 写成这一季收入 636.1 亿美元，超过 2024 和 2025 两个财年合计的 624.9 亿美元：[两个财年](https://x.com/TrendSpider/status/2133966161843028161)。Minervini 写成创纪录的 636.1 亿美元季度，并把第二财季指引写成 680 亿美元，股价仍被抛售：[680 亿](https://x.com/markminervini/status/2133931391763046578)。680 亿是他的句子。上一份的 665 亿到 695 亿、以及 680 亿上下 15 亿，这窗没有被他重写成区间。

跌幅按时间留，不要收成一个收盘。RedDog 盘前 -5.4%。零对冲盘前 -5%。线外 Goldman 的 delta-one 交易台经零对冲：跌大约 6% 到 7%，指引不差但低于耳语；环比收入增速 74%、31%、17%，指引 7%；毛利率在 87% 见顶；上半年资本开支收到 240 亿美元；七个交易日回购 190 亿美元，仍有 520 亿美元授权：[6% 到 7%](https://x.com/zerohedge/status/2133925176186147032)。Investing.com 15:11 UTC：美光跌 10%，销售展望没有让投资者满意：[10%](https://x.com/Investingcom/status/2133943188062609565)。Morning Brew 转发 `@brewmarkets` 的同一句是美光跌 10%：[转发的 10%](https://x.com/brewmarkets/status/2133945005744287761)。15:11 UTC 的 10% 不是收盘。这个窗口没有美光的周五收盘百分比。StockMKTNewz 时间线上那张“美光 -6.9%、闪迪 -6.8%”的作者是 `WOLF_Financial`，StockMKTNewz 只是转发，不拿来当收盘。

目标价不要并。FinancialJuice：摩根士丹利把美光目标价从 1,080 美元降到 1,000 美元：[1,000](https://x.com/financialjuice/status/2133878776698454497)。美银从 950 美元升到 1,100 美元：[1,100](https://x.com/financialjuice/status/2133905736585380181)。RedDog 早报：富国银行改成与大盘持平，目标价 860 美元；Lynx 目标价 1,575 美元：[860 和 1,575](https://x.com/RedDogT3/status/2133879158623088891)。The Street 周六标题写富国银行告诉美光投资者上行空间没了，收盘时股价几乎就在新目标价上，标题没有写出 860：[标题](https://x.com/TheStreet/status/2134081295600796075)。克拉默：高带宽存储各条线都更好，公司仍在签战略合作；因为把回购说成“opportunistic”而不是“massive”，被按 4.5 倍市盈率惩罚：[4.5 倍](https://x.com/jimcramer/status/2133922876143333676)。First Squawk 盘前：美光提交混合证券储架，规模未披露：[储架](https://x.com/FirstSquawk/status/2133882394315038882)。CNBC 夜里：美光在纽约州为一座计划中的 1,000 亿美元晶圆厂开工，四座厂，大约 1,400 英亩，工期超过 20 年：[1,000 亿](https://x.com/CNBC/status/2134067289431359805)。路透 20:00 UTC 的标题是美光下滑，消费市场疲弱和即将到来的数据中心监管让前景蒙上阴影：[标题](https://x.com/Reuters/status/2134015958163374133)。MarketWatch 的标题是财报没能消除内存景气见顶的担心：[见顶](https://x.com/MarketWatch/status/2133895962208690251)。

芯片股早盘跟着跌。DeItaone 和 Investing.com 同一句：英特尔 -2.8%，AMD -1.2%，英伟达 -1%：[芯片早盘](https://x.com/DeItaone/status/2133935152439136725)。这是美光财报后的早盘，不是收盘。Yahoo Finance 15:36 UTC 的标题是英伟达、闪迪和其他芯片股在美光展望令人失望后下跌：[标题](https://x.com/YahooFinance/status/2133949417350717615)。

## 耐克收到 2013 年以来低位，嘉年华和达顿是另一组

耐克的收盘只有 First Squawk。21:03 UTC：耐克跌 6.7%，收在 2013 年 8 月以来最低：[6.7%](https://x.com/FirstSquawk/status/2134031839836918260)。线外 Barchart 周六 01:03 UTC：耐克跌到 13 年多以来最低，没有百分比：[13 年](https://x.com/Barchart/status/2134092132252037424)。“2013 年 8 月”和“13 年多”按帖留下。

经营上的句子也不要并进跌幅。StockMKTNewz：首席财务官 Dave Denton 在全员会上说，冻结截至 5 月的下半财年招聘，削减差旅，继续五年节省 25 亿美元；竞争对手拿走 50 亿美元生意：[冻结招聘](https://x.com/StockMKTNewz/status/2133967704432275887)。unusual_whales：未来 12 个月要“抽走”40 亿美元收入：[40 亿](https://x.com/unusual_whales/status/2134005527059304775)。Kobeissi：北美收入 -8%，大中华区 -29%，各主要市场都在下降；股价较高点 -83%：[ -83%](https://x.com/KobeissiLetter/status/2133993071616438339)。Morning Brew 转发 `@brewmarkets`：耐克过去 5 年跌 80%：[5 年 80%](https://x.com/brewmarkets/status/2134018702215684566)。-83% 是较高点，-80% 是 5 年，不要收成一个回撤。Yahoo Finance 引 Brian Sozzi：销售下降 11%，不及预期，中国下降 29%：[销售 -11%](https://x.com/YahooFinance/status/2133988688115679594)。-11% 是他列的财报销售，不是周五股价的 -6.7%。FinancialJuice：瑞银把耐克目标价从 33 美元降到 32 美元：[32](https://x.com/financialjuice/status/2133923540474991086)。RedDog 把耐克写成基本符合、中性、无聊：收入 110.2 亿美元，每股收益 0.37 美元，中国 -29%。0.37 是上一份已经引用过的实际数，这窗他重写了一次。StockMKTNewz 的 52 周新低名单里有耐克、Lennar、唯品会、HubSpot、Zillow：[新低](https://x.com/StockMKTNewz/status/2134023714538680592)。

嘉年华在开盘前。LiveSquawk：调整后每股收益 24 美分，预期 22 美分；收入 64.6 亿美元，预期 64.7 亿美元；调整后 EBITDA 13.3 亿美元，预期 13.2 亿美元；调整后净利润 3.20 亿美元，预期 2.967 亿美元：[24 美分](https://x.com/LiveSquawk/status/2133929403826733495)。收入略低于预期，利润高于预期，不要写成全面超预期。Yahoo Finance 另写全年：乘客量几乎没动，船上及其他收入增长 6.7% 到 98 亿美元，全年收入创纪录 277 亿美元，2027 年将近三分之二已经按历史高价订出：[277 亿](https://x.com/YahooFinance/status/2133975186902761834)。277 亿是全年，不是第四季的 64.6 亿。这个窗口没有嘉年华的周五涨跌幅。

达顿只有标题和一张新高名单。CNBC：达顿销售增长 6%，Olive Garden 反弹：[6%](https://x.com/CNBC/status/2133908927834148999)。StockMKTNewz 的 52 周新高名单里有达顿，也有 Palo Alto、Arista、思科、SentinelOne、Lattice：[新高](https://x.com/StockMKTNewz/status/2134021734798160063)。6% 是销售，不是股价。Winnebago 只有零对冲的标题：下调展望，拖挂式房车销售骤降。标题里没有收入，也没有股价：[标题](https://x.com/zerohedge/status/2133994499193884778)。Lennar 是另一张。unusual_whales：季度利润下降 97%，赚 1,400 万美元，一年前是 4.90 亿美元；财报以来跌 7%，过去一年跌 38%：[利润 -97%](https://x.com/unusual_whales/status/2133980864564339145)。-7% 是财报以来，不是单日收盘。

## 密歇根的预期有两套，领先指标的前值也有两套

头条实际数对得上，都是 56.4。预期和前值不要并。

LiveSquawk 和 FinancialJuice：12 月密歇根终值 56.4，预期 55.8，前值 55.7；现状 52.9，预期 50.8，前值 50.8；预期分项 58.7，预期 58.6，前值 58.8；一年通胀预期 3.5%，预期 3.4%，前值 3.5%；五年 3.2%，预期 3.2%，前值 3.2%：[56.4 对 55.8](https://x.com/LiveSquawk/status/2133941010799439958)、[FinancialJuice](https://x.com/financialjuice/status/2133940474717360625)。

DeItaone：56.4，共识 55.7，11 月 51.5；现状 52.9，预期 51.4，前值 49.4；预期分项 58.7，预期 58.2，前值 52.9；一年通胀 3.5%，从 11 月的 3.7% 下降；五年 3.2%，从 3.3% 下降：[共识 55.7](https://x.com/DeItaone/status/2133940551615447100)。

Liz Ann：56.4，对照初值 55.7 和前值 51.5；现状 52.9，对照初值 50.8 和前值 49.4；预期分项 58.7，对照初值 58.8 和前值 52.9；一年和五年通胀预期维持 3.5% 和 3.2%：[初值 55.7](https://x.com/LizAnnSonders/status/2133949992331329624)。

55.8 和 55.7 都叫预期，不要收成一个。55.7 在 LiveSquawk 是前值，在 DeItaone 是共识，在 Liz Ann 是初值。51.5 只在 DeItaone 和 Liz Ann 的前值里。现状的 50.8 和 51.4、49.4 按账号留下。零对冲这张只写了现状 52.9，对照预期 50.8 和初值 50.8，一年通胀 3.5% 对 3.4%，五年 3.2% 对 3.2%。他这张没有写出头条 56.4：[现状 52.9](https://x.com/zerohedge/status/2133940621786087760)。另一张标题是密歇根到 10 个月高位，同时不持股家庭的现状对上纪录低点：[10 个月高位](https://x.com/zerohedge/status/2133943163098136831)。First Squawk 的收盘综述也写 10 个月高位，没有写出 56.4。

领先指标的实际数都是 -0.5%，预期都是 -0.1%。前值不要并。LiveSquawk：前值 -0.3%，修正 -0.2%：[修正 -0.2%](https://x.com/LiveSquawk/status/2133941193775931841)。FinancialJuice 的前值栏仍是 -0.3%，没有写出修正：[前值 -0.3%](https://x.com/financialjuice/status/2133940528442134757)。Liz Ann：前值 -0.2%：[前值 -0.2%](https://x.com/LizAnnSonders/status/2133944748368859272)。席夫写成 11 月下降 0.5%，3 月以来最大的单月降幅；上一次下降 0.5% 或更多是 2025 年 4 月：[0.5%](https://x.com/PeterSchiff/status/2133948333685387684)。

经常账户的实际数都是 -3,614 亿美元。预期和前值不要并。LiveSquawk 和 FinancialJuice：预期 -3,390 亿美元，前值 -2,460 亿美元：[预期 -339.0B](https://x.com/LiveSquawk/status/2133917964629897684)。DeItaone：共识 -3,200 亿美元，对照二季度 -2,600 亿美元，前值 -2,460 亿美元：[共识 -320.0B](https://x.com/DeItaone/status/2133917796950028406)。-3,390 亿和 -3,200 亿不要收成一个预期。-2,600 亿只在 DeItaone。

其他数据按帖留下。纽约联储一季度 GDP 现估 2.83%，前值 2.85%。2.83% 是现估，不是已经公布的 GDP：[2.83%](https://x.com/FirstSquawk/status/2133984513294499988)。堪萨斯城联储服务业 12 月 7，预期 4，前值 3：[7](https://x.com/LiveSquawk/status/2133961518945271894)。贝克休斯石油钻机 476，前值 472；总钻机 612，前值 608：[476 和 612](https://x.com/LiveSquawk/status/2133986449703768329)。有效联邦基金利率 12 月 17 日 4.14%，前一日也是 4.14%：[4.14%](https://x.com/financialjuice/status/2133925260483248335)。Kobeissi 周六写的 NAHB 12 月降 1 点到 24、2011 年 12 月以来最低，是更早公布的住房数据复述，不是周五新发布：[NAHB 24](https://x.com/KobeissiLetter/status/2134093053988155542)。

## 威廉姆斯说利率要更高，一月加息概率是 81% 和 85%

威廉姆斯的原话按帖留下。First Squawk：看到更多需求因素在推通胀；当前展望意味着更高的利率；货币政策需要更紧，才能平衡经济活动；人工智能投资前景有很大不确定性；预计美国明年增长大约 2.5%；不认为市场在发出衰退恐惧：[更高利率](https://x.com/FirstSquawk/status/2133921326549360980)、[更紧](https://x.com/FirstSquawk/status/2133921354542190598)、[2.5%](https://x.com/FirstSquawk/status/2133921396539716096)、[不是衰退](https://x.com/FirstSquawk/status/2133922823790108930)。DeItaone 另写：能源和关税因素缓解会帮助通胀降温；人工智能会提高生产率和中性利率；仍预计 2027 年人工智能投资强劲：[中性利率](https://x.com/financialjuice/status/2133920186201960728)。FinancialJuice 这张的作者是 FinancialJuice，内容是威廉姆斯。

哈塞特不是点阵。First Squawk：美联储按住、降息、加息都有理由；过去 6 个月总体 CPI 只有 1.9%；库克的事特朗普来决定：[三种理由](https://x.com/FirstSquawk/status/2133914080016818496)、[1.9%](https://x.com/FirstSquawk/status/2133915013366812735)、[特朗普决定](https://x.com/FirstSquawk/status/2133916722684100708)。1.9% 是他的 6 个月口径，不是新的 CPI 同比。DeItaone 另引他在 CNBC：怀疑美联储可能做过了头：[做过了头](https://x.com/DeItaone/status/2133915317265145959)。

一月加息概率有两张。DeItaone 14:30 UTC：加 25 个基点 81%，按住 18%，更大幅度 2%：[81%](https://x.com/DeItaone/status/2133932915264295069)。线外 Barchart 20:03 UTC：一月加息概率升到 85%：[85%](https://x.com/Barchart/status/2134016661883629747)。81% 和 85% 按时间留下。

库克是另一句。DeItaone：特朗普说想解雇美联储理事库克：[想解雇](https://x.com/DeItaone/status/2134034768480137545)。线外 Nick Timiraos：特朗普周五说他“愿意”解雇库克；被问理由时说她不称职、不正直，并且美联储应当降息：[应当降息](https://x.com/NickTimiraos/status/2134055186016645414)。愿意解雇不是已经解雇。应当降息是特朗普的句子，不是威廉姆斯的句子。

Kaplan 的句子在 StockMKTNewz：美联储必须先打通胀，因为人工智能的生产率还没出现；他支持上周的加息：[先打通胀](https://x.com/StockMKTNewz/status/2133952791500525723)。unusual_whales 引 Axios：10 年期和 2 年期利差收到 0.17 个百分点，接近倒挂：[0.17](https://x.com/unusual_whales/status/2133924493647061295)。0.17 是利差，不是 10 年期本身。

## 英伟达没有周五收盘价，董事会的信不是价格

周五的英伟达按时间留。Gary 盘前 -1.4% 到 136 美元。零对冲盘前 -0.2%。DeItaone 早盘 -1%。Kobeissi 13:28 UTC：30 日已实现波动率升到 117，2020 年 4 月以来最高；50 个交易日跌超过 50%，靠近 2025 年 5 月以来最低：[波动率 117](https://x.com/KobeissiLetter/status/2133917294199783888)。-50% 是 50 个交易日，不是周五。StockMKTNewz 18:43 UTC 问读者怎么看 139 美元的英伟达。139 是提问时的价，不是收盘：[139](https://x.com/StockMKTNewz/status/2133996552012366133)。Kobeissi 20:17 UTC：英伟达升破 140 美元，较周二低点 +20%，自周二低点以来市值增加 6,700 亿美元：[140 和 +20%](https://x.com/KobeissiLetter/status/2134020160017309732)。20:17 UTC 早于收盘。这个窗口没有英伟达的周五收盘百分比，也没有收盘价。

周四的涨幅不要写成周五。CNBC 周五 12:12 UTC 复述：英伟达周四涨近 12%，是黄仁勋回归消息以来最大单日涨幅：[周四近 12%](https://x.com/CNBC/status/2133898099433111786)。SpotGamma 周五早晨写的 12.1% 也是周四。上一份的 12% 和收盘铃 +11.8% 继续分开，不改写成今天的收盘。

公司和监管是另一组，没有新的美元收盘。First Squawk：英伟达董事会告诉国会，他们不得不把黄仁勋请回来：[请回来](https://x.com/FirstSquawk/status/2133969371789996036)。DeItaone：董事会承认没有明确的接替人选，担心没有他的未来：[没有接替](https://x.com/DeItaone/status/2133972412861399326)。CNBC：英伟达要求云厂商报告已知或涉嫌的出口管制违规：[云厂商](https://x.com/CNBC/status/2133917669388669333)。unusual_whales 引 BI：Lutnick 说一个月内会有规则，要求先进芯片装上远程开关，GPS 显示在中国就锁死：[一个月](https://x.com/unusual_whales/status/2133909393930346995)。规则是“会来”，不是已经生效。商务部把 Megaspeed 的印尼关联公司和另外几十家实体列入黑名单：[黑名单](https://x.com/CNBC/status/2133984642948636711)、[unusual_whales](https://x.com/unusual_whales/status/2133990427590008980)。参议院银行委员会要求司法部、财政部、国务院和中央情报局保存英伟达和 Megaspeed 的记录：[保存记录](https://x.com/FirstSquawk/status/2134040251077366104)。路透周六：特朗普说贝森特和 Lutnick 已经把中国芯片出口争端“理顺”：[理顺](https://x.com/Reuters/status/2134169382691406082)。理顺是他的句子，不是一份新的出口规则。

Kobeissi 周五下午的判断是另一张。他认为 Lutnick 听证的最好结果已经出现，责任被放到 Megaspeed 上，市场开始越过过去五周的安全担忧；当天上涨是广泛的，不是科技或半导体单独拉起来的；后面仍预期两边大幅波动，人工智能革命的判断没有改：[广泛上涨](https://x.com/KobeissiLetter/status/2133964528694030813)。Bianco 把同一段反弹写成另一件事：标普自周二低点反弹超过 6%，疫情以来只有“解放日”之后那三天更大；他把原因写成 Lutnick 的证词刚好够把水搅浑，监管会拖上几个月；英伟达三天涨 16.6%，接近黄仁勋复职后三天的 18.9%：[6% 和 16.6%](https://x.com/biancoresearch/status/2133986851312832618)。16.6% 是三天，不是周五一天。更早 15:49 UTC 他写的是如果守住当时位置，三天反弹 5% 以上，此前是 12% 的回调：[5% 和 12%](https://x.com/biancoresearch/status/2133952705144246426)。

## Anthropic 的价格按时间留，周一才进纳斯达克 100

价格不要收成一个收盘。DeItaone 17:29 UTC：上市后新高，最新 +4.5%，报 143.6 美元：[143.6](https://x.com/DeItaone/status/2133977912730882408)。unusual_whales 17:03 UTC：盘中新高 144.24 美元，较 83 美元发行价 +73%，较 11 月 25 日低点 73.85 美元 +94%：[144.24](https://x.com/unusual_whales/status/2133971302029636061)。19:03 UTC：+5.6%，报 145.25 美元：[145.25](https://x.com/unusual_whales/status/2134001500938744277)。Kobeissi 16:12 UTC：再创纪录，较发行价 +73%，较 11 月 25 日低点 +97%，市值创纪录 1.9 万亿美元：[1.9 万亿](https://x.com/KobeissiLetter/status/2133958521683399000)。+97% 和 +94% 不要收成一个低点涨幅。1.9 万亿早于后来的 2 万亿。

收盘附近是另一组。Bespoke 20:54 UTC：涨 9%，离 150 美元只差几美分：[9%](https://x.com/bespokeinvest/status/2134029572605984917)。StockMKTNewz 20:59 UTC：当天涨超过 12%：[超过 12%](https://x.com/StockMKTNewz/status/2134030869916754078)。unusual_whales 21:58 UTC：当天涨 11.8%，创纪录 155.99 美元，较发行价 +85%，较 11 月 25 日低点翻倍有余：[11.8% 和 155.99](https://x.com/unusual_whales/status/2134045540807840110)。Morning Brew 转发 `@brewmarkets`：发行价 83 美元，现价 155 美元：[155](https://x.com/brewmarkets/status/2134035730917933314)。155 和 155.99 不要收成一个收盘价。Kobeissi 21:12 UTC：市值正式超过 2 万亿美元，较 11 月 25 日低点 +112%，离超过 SpaceX 成为第六大上市公司还差 200 亿美元：[2 万亿](https://x.com/KobeissiLetter/status/2134034045109784760)。StockMKTNewz 21:53 UTC：收盘市值第一次站上 2 万亿美元，并且大于博通、台积电和 Meta：[收盘站上 2 万亿](https://x.com/StockMKTNewz/status/2134044462917542249)。Barchart 23:10 UTC 和 unusual_whales 22:54 UTC 也写市值超过 2 万亿：[Barchart](https://x.com/Barchart/status/2134063906767200493)、[unusual_whales](https://x.com/unusual_whales/status/2134059797087687095)。MarketWatch 周六标题：只有另外七家美国公司到过这个市值门槛：[七家](https://x.com/MarketWatch/status/2134110525248217094)。

尾盘是 Bespoke 的担心。21:05 UTC：Anthropic 在最后 10 分钟涨了 5 美元以上，因为 12 月期权到期，并且周一进入纳斯达克 100；他问下周会不会吐回一些；股价较 11 月 25 日盘中低点涨 109%：[最后 10 分钟](https://x.com/bespokeinvest/status/2134032304809091094)。109% 不是 112%。CNBC 的标题是 Anthropic 将加入纳斯达克 100，下周股票应有需求：[下周需求](https://x.com/CNBC/status/2133921250275643731)。StockMKTNewz：周一开盘时这五家会成为纳斯达克 100 成员，Anthropic、通用汽车、希尔顿、金佰利、Medline：[周一](https://x.com/StockMKTNewz/status/2133943119016292491)。Yahoo Finance 写 Anthropic 本周涨大约 13%，即使第一批锁定到期：[本周 13%](https://x.com/YahooFinance/status/2133986658601070994)。13% 是一周，不是周五的 11.8%。周六另有产品帖：Anthropic 扩大 Claude 的研究限制，从下一个 Opus 模型开始阻止预训练研究。这不是价格：[限制](https://x.com/zerohedge/status/2134106469142556948)、[路透](https://x.com/Reuters/status/2134182072822444042)。

## 网络安全在涨，银行和区域银行的帖不是同一个方向

网络安全的盘中百分比在 DeItaone 14:51 UTC：Palo Alto +6.0% 并创新高，CrowdStrike +6.5%，Zscaler +6.6%，Fortinet +5.7%，Cloudflare +5.8%，SentinelOne +6.8%：[网络安全](https://x.com/DeItaone/status/2133938317196755079)。这些是 14:51 UTC，不是收盘。StockMKTNewz 的新高名单和这组对得上一部分，没有写出百分比。Keith 收盘前写自己做多的网络安全组合 `$BUG` 在创新高，同时继续看空 `$DRAM`：[网络安全新高](https://x.com/KeithMcCullough/status/2134011432735801656)。MarketWatch 周六的标题是网络安全被写成几乎任何情景都能赢的反向人工智能交易，没有新的涨跌幅：[标题](https://x.com/MarketWatch/status/2134101303613612353)。LiveSquawk：美银开始覆盖 Cloudflare，买入，目标价 450 美元：[450](https://x.com/LiveSquawk/status/2133935860332614067)。

银行是另一句。RedDog 午盘写 XLF +1.38%，银行连续第三天收绿。CNBC 的标题是银行股在创纪录连跌之后显得便宜，又获得一次上调：[银行上调](https://x.com/CNBC/status/2133962796085706939)。另一张标题是银行股看起来在定价衰退：[衰退定价](https://x.com/CNBC/status/2133996481140932946)。Kobeissi：区域银行 ETF `$KRE` 的 5 日平均看跌期权成交升到 2.47 亿美元，2023 年 3 月银行业危机以来最高；`$KRE` 较 8 月中高点 -21%：[2.47 亿](https://x.com/KobeissiLetter/status/2134008547381846502)。XLF 的上涨和 KRE 的看跌成交按帖留下。

大麻是收盘后的另一张。MarketWatch：一位 DEA 法官建议不要把娱乐用大麻重新分类之后，一只大麻 ETF 周五收跌 25%：[25%](https://x.com/MarketWatch/status/2134066604086374877)。Keith 问大麻多头的葬礼在哪，点名 `$MSOS` 和 `$CNBS`，没有写出 25%：[葬礼](https://x.com/KeithMcCullough/status/2134027125670006817)。

## 油有结算，黄金没有周五结算，霍尔木兹的船数不要相加

原油结算按帖留下。First Squawk 和 FinancialJuice：WTI 结算 81.25 美元，跌 26 美分，-0.32%；布伦特结算 90.02 美元，涨 36 美分，+0.4%：[WTI](https://x.com/FirstSquawk/status/2134011568954499129)、[布伦特](https://x.com/FirstSquawk/status/2134012200587239491)、[FinancialJuice WTI](https://x.com/financialjuice/status/2134008609277083706)、[FinancialJuice 布伦特](https://x.com/financialjuice/status/2134011694594601342)。FinancialJuice 另写柴油结算 3.3316 美元，汽油 2.4526 美元，天然气 3.5710 美元：[柴油](https://x.com/financialjuice/status/2134008666856579217)、[汽油](https://x.com/financialjuice/status/2134008704122941828)、[天然气](https://x.com/financialjuice/status/2134008888232140929)。收盘综述的布伦特 90 美元不是 90.02。Gary 盘前的 89 美元和 RedDog 的大约 89.4、大约 81.2 都早于结算。Keith 盘前写油价当天跌 1%，较高点的周期跌幅仍是 -24%。-1% 不是结算的 -0.32%：[当天 -1%](https://x.com/KeithMcCullough/status/2133888620536934719)。

黄金这个窗口没有周五现货结算。RedDog 早报大约 3,672。Gary 只写金银下跌，没有价。MarketWatch 周末阅读的标题是比特币和黄金下跌，没有价：[标题](https://x.com/MarketWatch/status/2134044307589824815)。线外 Brooks 周五写：过去两年黄金基本跟着美联储走，要有鸽派转向，黄金才会有意义地站上 4,000；另一张写黄金近几个月和油价的负相关高于标普和比特币：[4,000](https://x.com/robin_j_brooks/status/2133904083572621455)。他预告的周六直播是另一句：最好的希望是回到 4,000 并守住。这是预期，不是现价：[回到 4,000](https://x.com/robin_j_brooks/status/2134025219417260214)。Kobeissi 夜里写的是中国 11 月黄金批发需求同比 +71%，到 144 吨，2021 年以来最高的 11 月，年初至今 1,071 吨。这是需求，不是金价：[144 吨](https://x.com/KobeissiLetter/status/2134070641183654300)。白银有盘中价。First Squawk 和 DeItaone：现货白银跌近 3%，到 42.11 美元：[42.11](https://x.com/FirstSquawk/status/2133928017965859052)。Hedgeye 早晨写白银当天 -2%，黄金仍是看跌趋势。-2% 早于 -3%：[早晨 -2%](https://x.com/Hedgeye/status/2133911662298107923)。

船数按来源留下，不要相加。周五 LiveSquawk 和 First Squawk：欧盟说至少八艘船在一天内被击中，并敦促伊朗停止袭击商船：[八艘](https://x.com/LiveSquawk/status/2133973037108121659)、[First Squawk](https://x.com/FirstSquawk/status/2133997089726292223)。这是欧盟的一天，不是周六早晨。周六 First Squawk：伊朗革命卫队海军说，两艘油轮周六清晨在霍尔木兹海峡走“未授权航线”时触雷起火：[两艘](https://x.com/FirstSquawk/status/2134190961270149251)。线外 Hanke 周六 01:10 UTC：伊朗 24 小时内至少打击 8 艘油轮，是 2 月开战以来单日最高；海峡实际上仍然危险，并且功能性关闭：[8 艘和功能性关闭](https://x.com/steve_hanke/status/2134093880350183902)。两艘触雷、欧盟的八艘、Hanke 的 8 艘，是三句。DeItaone 引特朗普：再过两周，伊朗不会再有石油：[两周](https://x.com/DeItaone/status/2134040965044163056)。两周是他说的出口，不是船数。Brooks 另写美元兑新兴市场货币当天创年内新高，他觉得美元大约在一季度见顶：[美元](https://x.com/robin_j_brooks/status/2134028686466666991)。

比特币按时间留。Kobeissi 13:57 UTC：比特币跌破 44,000 美元，以太坊靠近 1,400：[44,000](https://x.com/KobeissiLetter/status/2133924585007731135)。El-Erian 13:45 UTC：比特币交易低于 44,000 美元：[低于 44,000](https://x.com/elerianm/status/2133921690547544286)。Gary 11:54 UTC 是 4.46 万美元，-2.9%，三个月跌 50%。4.46 万和跌破 44,000 按时间留下。First Squawk 18:50 UTC：比特币投资者未实现亏损超过 4,000 亿美元，接近 2022 年峰值的两倍：[4,000 亿](https://x.com/FirstSquawk/status/2133998268380250291)。席夫 20:29 UTC 问的是 2027 年如果跌破 10,000 美元。10,000 是他的假设，不是现价：[10,000](https://x.com/PeterSchiff/status/2134023341094920249)。路透的标题是经历痛苦的 2026 年之后，比特币明年可能继续低迷：[标题](https://x.com/Reuters/status/2133960529760714850)。FinancialJuice 的恐惧贪婪指数是股票 40，恐惧；加密 10，极度恐惧：[40](https://x.com/financialjuice/status/2133944902354690199)、[10](https://x.com/financialjuice/status/2133945106533364052)。

## 大家怎么看这段反弹

偏多的句子和偏空的句子并列，不收成一个结论。

Kobeissi 认为信心在回来，上涨是广泛的，后面仍有大幅双向波动，人工智能判断不改。Bianco 把三天超过 6% 的反弹主要归因于 Lutnick 证词把监管风险搅浑，并写成现状暂时够用。Bespoke 盘中写，如果 QQQ 收在当时位置，会是更高的高点，半导体周二以来涨 7.4%：[7.4%](https://x.com/bespokeinvest/status/2133958220276212151)。另一张：若标普收高 1% 以上，将是 1953 年以来第八次在周三、周四、周五都收高 1% 以上来结束一周：[第八次](https://x.com/bespokeinvest/status/2133965495900746101)。16:39 UTC 的“若收高”不是已经确认的收盘。周五收盘帖后来写的是标普 +1.5%，和这张条件句分开。Bespoke 18:02 UTC：标普有望录得 2025 年 4 月 22 日和 23 日以来最强的两日宽度：[宽度](https://x.com/bespokeinvest/status/2133986158975524976)。amit 周六：这是 2025 年 4 月以来标普最好的两天，+4%：[两天 +4%](https://x.com/amitisinvesting/status/2134097322032365747)。+4% 是两天，不是周五的 +1.5%。Bilello：11 月 5 日 -4.4% 和 11 月 20 日 -3.7% 是 1989 年以来最差的日子里的两天；11 月 23 日 +4.7% 和 12 月 17 日 +3.2% 是最好的两天：[最好和最差](https://x.com/charliebilello/status/2134079973451276393)。+3.2% 是 12 月 17 日，也就是周四，不是周五。他另一张写 VIX 四周下跌 52%，是史上第二大波动率崩跌。这张在时间线里被标成他自己的转发，不进原创计数，状态页作者仍是他：[VIX -52%](https://x.com/charliebilello/status/2134069750045032689)。DeItaone 14:46 UTC：VIX 跌破 20，12 月 10 日以来第一次：[跌破 20](https://x.com/DeItaone/status/2133936881528434826)。跌破 20 没有写出收盘点位。leadlag 周五 19:00 UTC 写的标普 +3.19%、VIX 从 23.77 到 20.00，说的是周四，不是周五：[周四 +3.19%](https://x.com/leadlagreport/status/2134000906815295529)。

RedDog 的操作句是战术。早盘他看 7,055 为支撑，看动能能否延续到圣诞。午盘他写市场 90% 是技术、10% 是现实，并预期迷你圣诞老人反弹；SPY 在 719.24 上方管理仓位，下一档 727；QQQ 在 675 上方，下方 663 和 650。收盘后他写 SPY 自周三双底以来走得不错，QQQ 的更高低点带来信心：[支撑 7,055](https://x.com/RedDogT3/status/2133918969732153660)、[周末](https://x.com/RedDogT3/status/2134044382458204279)。7,055 是他的支撑，不是收盘价。CNBC 的标题是大反弹给下周的圣诞老人反弹带来谨慎希望：[谨慎希望](https://x.com/CNBC/status/2134002790154293368)。路透早晨的播客标题是科技股在享受圣诞老人反弹，但美光说出口管制在伤害芯片需求：[播客](https://x.com/Reuters/status/2133932837342495217)。

偏谨慎的句子也按帖留下。DeItaone 引美银：全球宽度规则发出反向买入信号，91% 的全球股指低于 50 日和 200 日均线；2001 年以来出现 24 次，历史成功率 75%，成功后四周通常涨 4% 到 5%；Hartnett 同时警告标普持续站上 7,377 不太可能：[7,377](https://x.com/DeItaone/status/2133906636854935557)。CNBC 的标题是买入信号触发了，但只够短线反弹：[短线](https://x.com/CNBC/status/2133942346710458607)。MarketWatch 的标题是这周的急涨来得准时，策略师警告可能持续不久：[可能不久](https://x.com/MarketWatch/status/2133942262211965337)。零对冲转述高盛 Privorotsky：半导体这波挤压看起来像熊市反弹：[熊市反弹](https://x.com/zerohedge/status/2133910194916671667)。另一张转述 BTIG 的 Krinsky：半导体 2002 年以来最好的两天，看起来像每一次互联网熊市里的反弹：[2002](https://x.com/zerohedge/status/2133925293626626204)。零对冲 17:05 UTC：标普冲破 7,250 的钉住，高盛 Garrett 警告周一可能比今天更重要：[周一](https://x.com/zerohedge/status/2133971849646088288)。

更长的目标也不要并。零对冲标题：汇丰的 8,500 需要额外 40 美元的芯片盈利，否则就是摩根大通的 7,700：[8,500 和 7,700](https://x.com/zerohedge/status/2134005824116691290)。StockMKTNewz：瑞银把 2027 年底标普目标从 8,200 降到 7,700，并写成 2027 年美股上涨 7%：[7,700](https://x.com/StockMKTNewz/status/2133908735550726335)。7,700 在这张是瑞银的 2027 目标，在零对冲那张是摩根大通。MarketWatch 的标题是标普两天涨 4.4%，美银前技术分析负责人 Bartels 仍看到前面有 12% 的下跌，反弹没有改变她的看法，她也担心美联储继续加息：[12%](https://x.com/MarketWatch/status/2133921453934366789)。4.4% 是标题里的两天，不是周五。DeItaone：Gavekal 的 Louis-Vincent Gave 认为人工智能资本开支热潮已经到极限，融资模式越来越难以持续，2027 年科技面临艰难一年：[热潮结束](https://x.com/DeItaone/status/2133939495720411626)。

Minervini 的早晨笔记说的是周四，不是周五。周四的反弹在百分比上很醒目，但纽交所和纳斯达克成交都低于前一天，所以不算跟进日。当时离低点 18 天，成功跟进日的历史中位数是 10 天。标普只有 25% 的成分股同时站上 50 日和 200 日均线。没有跟进日，就还没有新的上升段。他也写下 1994 到 1995 年的横盘类比，以及 1998 年的 V 形类比，两者都还只是类比：[不是跟进日](https://x.com/markminervini/status/2133931391763046578)。Keith 的句子是另一边：纳斯达克回撤 18%、标普回撤 12% 之后再谈底部，不是事先的定位：[18% 和 12%](https://x.com/KeithMcCullough/status/2133995308036325666)。18% 和 12% 是他写的这段回撤，不是周五。

CNBC 周五 21:00 UTC 的统计是另一张风险提示：两天前标普距离全年转负不到 0.5%；如果全年收负，将是除 1929 年以外，唯一一个年内至少 28 次新高却收跌的年份：[28 次新高](https://x.com/CNBC/status/2134031010870235151)。这张没有说周五已经转负。零对冲另写养老金准备在年底前买入 630 亿美元股票，除非反弹先把这笔单取消。只有新冠那次更大：[630 亿](https://x.com/zerohedge/status/2133960272826032298)。

## 下周要核对的日历

RedDog 早报：下周 12 月 23 日有 PCE 和三季度 GDP，12 月 24 日提前收盘，12 月 25 日休市。午盘他又写最后两周日历很稀，只有 12 月 23 日的 11 月 PCE 和 12 月 30 日的议息纪要要紧，下一组大催化剂在 1 月 11 日那一周的 12 月 CPI 和四季报。FinancialJuice 发了 12 月 21 日到 25 日的美国数据日历链接，帖面没有列出数字：[日历](https://x.com/financialjuice/status/2134017381877809362)。周一还有纳斯达克 100 再平衡，以及 Bespoke 担心的 Anthropic 尾盘涨幅。DeItaone：TD Cowen 维持 SpaceX 买入，目标价 224 美元，星舰第 16 次飞行定在 12 月 20 日：[224 和 12 月 20 日](https://x.com/DeItaone/status/2133885063984996741)。224 是目标价，不是现价。

## 后续情景

这些情景只整理帖文里已经写下的条件，用来事后核对。它们不是预测保证。

1. 反弹延续。核对的是周一之后标普是否还留在帖文写过的位置上方：盘中到过的 7,250 和 7,300，RedDog 的支撑 7,055，以及美银那句“持续站上 7,377 不太可能”。若价格留在这些位置上方，同时 Anthropic 在纳入后没有按 Bespoke 担心的那样吐回尾盘涨幅，Kobeissi 的广泛上涨和 RedDog 的迷你圣诞老人反弹就还对得上。依据：[7,300](https://x.com/KobeissiLetter/status/2133967275057418604)、[7,055](https://x.com/RedDogT3/status/2133918969732153660)、[7,377](https://x.com/DeItaone/status/2133906636854935557)、[尾盘](https://x.com/bespokeinvest/status/2134032304809091094)。
2. 反弹被写成熊市反弹。核对的是半导体能否继续强于大盘。周五午盘 SMH 持平、较高点仍低 30.3%，美光没有收复盘前跌幅的收盘帖。若下周芯片继续弱、大盘却靠其他板块撑住，BTIG 和高盛交易台的“熊市反弹”就还在；若芯片重新领涨，这句就要收回。依据：[SMH 持平](https://x.com/RedDogT3/status/2133997299227644035)、[熊市反弹](https://x.com/zerohedge/status/2133910194916671667)、[路透：美光警告压住半导体](https://x.com/Reuters/status/2134081276235636980)。
3. 利率重新压过反弹。核对的是 10 年期是否重新离开周五帖文里的 4.97% 到 4.99%，以及一月加息概率是否继续停在 81% 或 85% 附近。威廉姆斯写的是更高的利率，Bartels 担心的也是继续加息。若 12 月 23 日的 PCE 让加息概率再升，而指数同时跌回 7,250 下方，谨慎的那一组就占上风。依据：[威廉姆斯](https://x.com/FirstSquawk/status/2133921326549360980)、[81%](https://x.com/DeItaone/status/2133932915264295069)、[85%](https://x.com/Barchart/status/2134016661883629747)、[4.99%](https://x.com/FirstSquawk/status/2134044535005360226)。
4. 霍尔木兹在周末改写油价。周五布伦特已经结算在 90.02。周六的帖是两艘触雷，以及 Hanke 的 8 艘和功能性关闭。周一日如果布伦特离开 90 美元附近，油和航空、运输的帖要重读；如果结算附近的价格还在，周六的船讯就还没有改写周五的结算。依据：[结算 90.02](https://x.com/FirstSquawk/status/2134012200587239491)、[两艘](https://x.com/FirstSquawk/status/2134190961270149251)、[8 艘](https://x.com/steve_hanke/status/2134093880350183902)。

## 交易计划

计划只对应上面这些帖文，仓位和进出由读者自己决定。周六没有现金盘。

- 指数：先记下周五能引用的事实。开盘标普 7,207.81、纳指 24,415.31、道指 49,182.14。收盘只有标普 +1.5%、纳斯达克 100 +1.5%，以及标普全周超过 +3%、纳斯达克 100 全周 +5.8%。在出现带点位的收盘帖之前，不把 7,300 或 7,250 写成收盘。RedDog 留下的观察位是 7,055、SPY 719.24 和 727、QQQ 675、663、650。美银留下的位置是 7,377。
- 美光和存储：收入和每股收益高于 RedDog 写的预期，指引被写成高于共识、低于耳语。盘前到早盘的跌幅有 -5%、-5.4%、大约 -6% 到 -7%、-10%。目标价有 860、1,000、1,100、1,575。在看到周五收盘跌幅之前，不把 -10% 写成收盘。闪迪只出现在一张不能当作 StockMKTNewz 原创的转发里，这窗不引用它的跌幅。
- 耐克：收盘 -6.7%，2013 年 8 月以来最低。后面的经营句子是冻结招聘到 5 月、12 个月收入少 40 亿美元、中国 -29%。瑞银目标价 32 美元。Lennar 的 -7% 是财报以来，先和耐克的单日收盘分开。
- Anthropic：收盘附近的价格有 155 美元和 155.99 美元，涨幅有 11.8% 和超过 12%，市值超过 2 万亿美元。周一纳入纳斯达克 100。Bespoke 已经写下尾盘拉升和下周回吐的可能。纳入当天先看它是否守住 155 附近，再决定是否把周五的涨幅当成趋势。
- 英伟达：周五没有收盘价。盘前和早盘是下跌，20:17 UTC 回到 140 美元上方、较周二低点 +20%。董事会的信、云厂商申报和一个月内的远程开关规则，都还没有变成新的收盘价。
- 网络安全：14:51 UTC 的涨幅在 +5.7% 到 +6.8%。这是盘中。若下周这些名字回吐，而存储继续弱，周五的上涨就还只是四巫日里的一段。
- 利率和数据：10 年期在 4.97%、大约 4.98%、4.99% 三句之间。一月加息是 81% 和后来的 85%。12 月 23 日的 PCE 和三季度 GDP 是 RedDog 写下的下一个数据点。在那之前，威廉姆斯的“更高利率”和特朗普的“应当降息”继续分开。
- 油和周末风险：WTI 81.25，布伦特 90.02。周六先看霍尔木兹的船讯有没有改写这两个结算。黄金没有周五结算，Brooks 的 4,000 是预期。比特币在 44,000 美元附近，未实现亏损超过 4,000 亿美元。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是同一份：Cignetti、Tinsley、Brad Bird、Coiny、Dark Horse、`#GoCougs`。结束时两边都是空列表。开始的名单里没有美股代码。

## 帖文索引

收盘和开盘：[开盘点位](https://x.com/FirstSquawk/status/2133935003172274626)、[收盘 1.5%](https://x.com/FirstSquawk/status/2134032009727234134)、[标普 +1.5%](https://x.com/KobeissiLetter/status/2134031414014136726)、[周线](https://x.com/FirstSquawk/status/2134044496254103761)。

美光、耐克和数据：[美光 10%](https://x.com/Investingcom/status/2133943188062609565)、[耐克 6.7%](https://x.com/FirstSquawk/status/2134031839836918260)、[密歇根 56.4](https://x.com/LiveSquawk/status/2133941010799439958)、[领先指标](https://x.com/LiveSquawk/status/2133941193775931841)。

芯片、油和周末：[Anthropic 155.99](https://x.com/unusual_whales/status/2134045540807840110)、[WTI](https://x.com/FirstSquawk/status/2134011568954499129)、[布伦特](https://x.com/FirstSquawk/status/2134012200587239491)、[霍尔木兹两艘](https://x.com/FirstSquawk/status/2134190961270149251)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-19 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 227 条、彭博商业 262 条、零对冲 109 条。First Squawk 不在表内，原创 159 条。德意志银行的 0 不是确认没发帖，时间线仍是 500。沃伦·巴菲特的 0 是可见时间线停在 2016 年。比莱洛表内的 1 不含那张被标成转发的 VIX 帖。Morning Brew 表内的原创不含它转发的 `@brewmarkets` 市场帖。Gary Black、First Squawk、Barchart、LiveSquawk、RedDog、SpotGamma、Bespoke、Ole Hansen、Robin Brooks、Nick Timiraos 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,462,568 | 227 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,353,940 | 100 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,288,785 | 43 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,269,363 | 25 |
| 5 | [@business](https://x.com/business) | 10,513,204 | 262 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,609,839 | 1 |
| 7 | [@FT](https://x.com/FT) | 7,150,529 | 56 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,277,497 | 57 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,359,180 | 42 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,723,939 | 5 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,658,968 | 22 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,463,805 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,345,665 | 41 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,446,219 | 20 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,439,305 | 109 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,162,121 | 2 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,054,215 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,822,777 | 17 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,626,783 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,587,417 | 2 |
| 21 | [@chamath](https://x.com/chamath) | 2,539,130 | 4 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,448,652 | 8 |
| 23 | [@BW](https://x.com/BW) | 2,287,809 | 4 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,056 | 22 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,826 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,143,323 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,095,226 | 14 |
| 28 | [@markets](https://x.com/markets) | 2,042,810 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,995,299 | 58 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,814,063 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,808,591 | 5 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,197 | 21 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,728,230 | 3 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,704,781 | 7 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,618 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,653,895 | 22 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,620,713 | 3 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,554,711 | 8 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,524,457 | 2 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,481,848 | 5 |
| 41 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,499 | 7 |
| 42 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,390,548 | 7 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,380,186 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,289,119 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,236,573 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,695 | 67 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,201,536 | 5 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,199,689 | 4 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,168 | 6 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,179,083 | 37 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,171,905 | 4 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,171,419 | 0 |
| 53 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,164,818 | 1 |
| 54 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,164,589 | 9 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,139 | 1 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,124,435 | 3 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,434 | 23 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,588 | 6 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,086,955 | 2 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,071,091 | 2 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,290 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,039,767 | 38 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,020,153 | 1 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 967,353 | 171 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,137 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 934,764 | 11 |
| 67 | [@tradingview](https://x.com/tradingview) | 917,980 | 0 |
| 68 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 915,982 | 15 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 899,687 | 11 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 896,911 | 0 |
| 71 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,453 | 3 |
| 72 | [@charliebilello](https://x.com/charliebilello) | 880,089 | 1 |
| 73 | [@axios](https://x.com/axios) | 870,678 | 8 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 866,249 | 1 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 864,610 | 31 |
| 76 | [@Citi](https://x.com/Citi) | 852,380 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,665 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,602 | 2 |
| 79 | [@ecb](https://x.com/ecb) | 837,277 | 1 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,095 | 1 |
| 81 | [@bgurley](https://x.com/bgurley) | 816,404 | 2 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,425 | 2 |
| 83 | [@markminervini](https://x.com/markminervini) | 807,265 | 3 |
| 84 | [@economics](https://x.com/economics) | 803,771 | 0 |
| 85 | [@biancoresearch](https://x.com/biancoresearch) | 790,555 | 3 |
| 86 | [@morganhousel](https://x.com/morganhousel) | 783,277 | 1 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,537 | 7 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,718 | 22 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 763,673 | 2 |
| 90 | [@CNBCnow](https://x.com/CNBCnow) | 749,885 | 0 |
| 91 | [@Nouriel](https://x.com/Nouriel) | 745,073 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 719,860 | 16 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,590 | 1 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,015 | 8 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 672,991 | 1 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 672,970 | 7 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 650,331 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,669 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,772 | 3 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,868 | 4 |
