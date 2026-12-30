# 美股 Twitter 观点日报 · 2026-12-30

美东周三现金还没开。抓取结束时是美东周三清晨，周二现金已经收过。能分开引用的是：周二开盘、盘中和收盘的几套写法、死亡交叉、谷歌 Gemini 代码失窃、芯片和网络安全的收盘地图、古巴后续仍并列的口径、原油结算和周三油价、黄金和 10 年期的几套报价，以及今天还没公布的芝加哥 PMI、EIA 库存和美联储纪要。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-30**。触发时刻约 10:00 UTC。时间线写到 **约 11:10 UTC（北京时间 19:10，美东周三 6:10）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-29 12:10 UTC** 接到这次结束。它覆盖美东周二现金全天、收盘、盘后，以及周三现金开盘以前。周三现金要到美东 9:30 才开。不要把周三期货或盘前写成周三已经开盘，也不要把周二收盘写成周三的新收盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次可以读。必须带浏览器 User-Agent，并加 `?_={ns}`，`Connection: close`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor.bottom`。时间线不是严格倒序，最老一条早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始是 Monroe Doctrine、Taiwan、#JSN4MVP、Public Law 87-733、Batista、North Korea。结束时两边都是 Eli Manning、No Kings、Grimes、ethel、oklahoma state、Sdsu。见文末。
- 路透读穿窗口后原创 207 条。彭博商业 176 条。经济学人 106 条。零对冲第一次失败，重试后读穿，原创 92 条。The Street 72 条。金融时报 52 条。南华早报 50 条。《华尔街日报》44 条。CNBC 39 条。unusual_whales 34 条。FinancialJuice 读穿后 30 条，比上一份的 53 条少，条数按这次读穿留下。Investing.com 第一次不完整，重试后读穿，原创 16 条。《华尔街日报》市场账号第一次失败，重试后读穿，原创 16 条。StockMKTNewz 24 条。DeItaone 读穿后窗口内只有 4 条，比上一份的 48 条少，4 条按读穿留下，不补没有读到的帖。First Squawk 线外读穿后原创 150 条。这个窗口没有找到周二非官方收盘点位帖，收盘点位改引线外 RedDog。德意志银行时间线失败，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。LiveSquawk 可见时间线最新帖早于窗口，窗口内 0 不是确认沉默。BBC Business 可见时间线最新帖仍在 2024 年。CNN Business 仍停在 2021 年。CNBCnow 仍停在 2024 年。沃伦·巴菲特可见时间线仍停在更早年份。Cathie Wood、高盛、Liz Ann Sonders、Charlie Bilello 的可见时间线最新帖都早于窗口，或窗口内没有原创。美联储这个窗口有 2 条原创，一条是防诈骗提示，一条是社区再投资法门槛，没有利率决定。Michael Burry 本人这个窗口有 1 条原创，是慈善名单，没有买卖方向。Bill Ackman 窗口内 5 条，没有点位。Luke Gromen 窗口内 5 条，有美元和石油句子，没有指数点位。hmeisler 资料页是停用。JoeWeisenthal、BloombergMarkets 的资料页重试后仍失败。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-29 相同，没有对调。截止仍是 Eric Balchunas（623,832）。Morning Brew（595,036）仍在其下。Barchart（591,548）仍在线外。线外 `@garyblack00`（589,674）仍在 `@opinion`（588,834）前面。First Squawk（586,296）仍在线外。Cboe（578,356）更低。排序不代表预测准确度。68 个前 100 账号在窗口内有原创。

## 周二现金已经收过，周三现金还没开

上一份留下的周一收盘继续分开。线外 First Squawk 周一非官方收盘仍是标普 7,417.92、纳斯达克综合指数 25,101.43、道指 50,473.65。线外 SpotGamma 周二写周一标普收在 7,419。7,419 和 7,417.92 按帖留下。这些都不是周二的新价格。

周二开盘按帖留下。线外 First Squawk 周二 14:33 UTC：纳斯达克开盘跌 19.66 点，或 0.08%，到 25,070.97。道指跌 2.19 点，或 0.00%，到 50,479.73。标普跌 6.44 点，或 0.09%，到 7,412.53：[周二开盘](https://x.com/FirstSquawk/status/2137919833870409774)。路透周二 15:30 UTC：华尔街低开，人工智能交易担忧和收益率上升打击风险偏好。帖面没有点位：[低开](https://x.com/Reuters/status/2137934287127130508)。线外 FinancialJuice 开盘失衡：标普 -2,300 万，纳斯达克 100 -1,300 万，道指 +1,600 万，七巨头 +900 万：[开盘失衡](https://x.com/financialjuice/status/2137919241131036754)。线外 SpotGamma 周二 13:16 UTC：周一标普收在 7,419，VIX 回到 15 附近。看跌需求偏低，负伽马主要在 7,300：[开盘设置](https://x.com/spotgamma/status/2137900641531912378)。这些开盘和盘前句子都不是收盘。

周二盘中按帖留下。线外 First Squawk 周二 15:15 UTC：标普和纳斯达克 100 跌到当日低点：[盘中低点](https://x.com/FirstSquawk/status/2137930399267594441)。周二 18:06 UTC：美股继续下跌，标普跌 0.42%，纳斯达克跌 0.54%，道指跌 0.16%：[盘中跌幅](https://x.com/FirstSquawk/status/2137973563303047513)。路透周二 19:35 UTC：华尔街回落，人工智能担忧和收益率上升压制风险偏好：[盘中回落](https://x.com/Reuters/status/2137995839578497048)。线外 SpotGamma 周二 20:03 UTC：当天最大的 0DTE 伽马行权价是 7,400，当时约 -82 亿美元。下一簇在 7,390 到 7,380。标普当时交易在 7,389：[0DTE 伽马](https://x.com/spotgamma/status/2138002987863703692)。7,389 是盘中位置，不是收盘。线外 RedDog 周二 18:37 UTC：如果 SPY 跌破昨天低点，行情可能更乱：[昨天低点](https://x.com/RedDogT3/status/2137981274409283884)。

周二收盘按帖留下。这个窗口没有找到线外 First Squawk 的周二非官方收盘点位。能引用的点位来自线外 RedDog 周二 23:05 UTC：标普跌 0.34% 到 7,393.40，纳斯达克综合指数跌 0.61% 到 24,936.33，道指跌 0.05% 到 50,455.94。同一帖写 SPY 收 736.27，QQQ 收 674.72，SMH 收 444.03。Alphabet 跌 1.6%，IonQ 涨 8.4%，Moderna 涨 6.9%。10 年期结算 5.063%，盘中到过 5.105%。布伦特结算 89.37，WTI 结算 78.93：[周二收盘铃](https://x.com/RedDogT3/status/2138048898690351549)。线外 First Squawk 周二 21:35 UTC 综述：标普跌 0.3%，纳斯达克 100 跌 0.6%，道指大体持平。同一帖写标普出现死亡交叉，50 日均线落到 200 日均线下方。Alphabet 领跌大型科技。半导体指数跌近 2%。10 年期升 4 个基点到 5.06%。1 月加息概率大约 90%。比特币跌 1.2% 到 48,046。WTI 跌 1.4% 到 78.75。黄金跌 1.5% 到 3,540：[收盘综述](https://x.com/FirstSquawk/status/2138026095962423796)。0.3%、0.6%、大体持平是综述，不要拿来替换 7,393.40、24,936.33、50,455.94。纳斯达克 100 的 -0.6% 也不要改写成综合指数的 -0.61%。78.75 和 3,540 是综述，不要替换结算 78.93 和盘中黄金报价。路透周三 01:25 UTC：美国股市收低，人工智能交易担忧压着大型科技，收益率上升和古巴打击也限制了股市：[收低](https://x.com/Reuters/status/2138083995460174156)。《华尔街日报》市场账号周二 21:34 UTC：美国股市因国债收益率上升和交投清淡下跌。帖面没有点位：[收益率和清淡](https://x.com/WSJmarkets/status/2138025830101962942)。Investing.com 周二 22:05 UTC：华尔街因谷歌人工智能代码失窃和古巴紧张下跌。帖面没有点位：[华尔街下跌](https://x.com/Investingcom/status/2138033624947835028)。线外 FinancialJuice 收盘失衡：标普 +27.17 亿，纳斯达克 100 +15.87 亿，道指 +8.30 亿，七巨头 +8.24 亿：[收盘失衡](https://x.com/financialjuice/status/2138014848818512274)。线外 WOLF 周二写标普有望全年收涨大约 8.3%，当时还剩 3 个交易日：[全年约 +8.3%](https://x.com/WOLF_Financial/status/2137917906679918852)。收盘后又写只剩 2 个交易日：[还剩 2 天](https://x.com/WOLF_Financial/status/2138026537932972137)。

收盘地图按帖留下。线外 WOLF 周二 21:41 UTC：芯片股回落，美光 -4.5%，泰瑞达 -3.3%，拉姆研究 -2.5%。网络安全走另一边，Fortinet +2.6%，Palo Alto +1.5%，CrowdStrike +1.5%。Moderna 领涨地图，+4.7%：[WOLF 收盘](https://x.com/WOLF_Financial/status/2138027768587948091)。线外 TrendSpider 周二 19:00 UTC 写盘中网络安全：Okta +4%，SentinelOne +3%，CrowdStrike +2%，Palo Alto +2%：[盘中网络安全](https://x.com/TrendSpider/status/2137987022736277686)。盘中百分比和 WOLF 收盘百分比按时间留下。unusual_whales 周二 20:14 UTC：英伟达当天跌 1.4%，到 139.84 美元，开盘后曾升破 143 美元：[NVDA 139.84](https://x.com/unusual_whales/status/2138005694569939400)。周二 20:53 UTC：Anthropic 当天跌 2.2%，到 150.81 美元：[ANT 150.81](https://x.com/unusual_whales/status/2138015643043860640)。139.84 和 150.81 是盘中或接近收盘的报价，WOLF 地图没有这两只的收盘百分比。线外 TrendSpider 周二 17:00 UTC：IonQ 因将加入标普中盘 400，当天涨 11%：[IonQ +11%](https://x.com/TrendSpider/status/2137957019558539632)。The Street 周三 02:00 UTC 帖面正文没有百分比。链接路径写 IonQ 涨 16%：[IonQ 链接](https://x.com/TheStreet/status/2138092756606095377)。RedDog 的 +8.4%、TrendSpider 的 +11%、链接路径里的 16%，按来源留下。

周三清晨继续分开。线外 First Squawk 周三 09:06 UTC：标普和道指期货持平，纳斯达克 100 期货涨 0.2%：[期货持平](https://x.com/FirstSquawk/status/2138200075193176552)。线外 RedDog 周三 09:59 UTC，截至美东 4:08：标普期货 +0.01%，道指期货 -0.05%，纳斯达克 100 期货 +0.16%。同一帖写 SPY 盘前 736.72，QQQ 676.68，SMH 447.03。10 年期 5.08%，30 年期靠近 5.50%。1 月加息定价大约 85%。布伦特到 87.90，WTI 低于 78：[周三早报](https://x.com/RedDogT3/status/2138213454456430698)。周三 10:00 UTC：标普期货 +6。SPY 试图守住大约 734：[期货 +6](https://x.com/RedDogT3/status/2138213683738050964)。线外 Gary 周三 10:44 UTC：标普期货持平，纳斯达克 100 期货 +0.3%。10 年期升 1.4 个基点到 5.07%。布伦特跌 2.5% 到 87 美元。比特币涨 1.1% 到 4.86 万。黄金涨 0.2% 到 3,558。1 月加息概率超过 80%。博通 +0.9%，AMD +0.6%，Anthropic +1.9%：[周三盘前](https://x.com/garyblack00/status/2138224737771720976)。《华尔街日报》市场账号周三 09:40 UTC：股指期货平稳，投资者等待美联储纪要。帖面没有百分比：[期货平稳](https://x.com/WSJmarkets/status/2138208693330071634)。CNBC 周三 07:53 UTC：国债收益率在纪要前小幅走高，交易员权衡 1 月加息。帖面没有点位：[收益率走高](https://x.com/CNBC/status/2138181646738239493)。+0.01% / +0.16% / -0.05%、持平 / +0.2%、期货 +6、Gary 的持平 / +0.3%，都是期货或盘前，不是周三现金收盘。

亚洲和欧洲按帖留下。线外 First Squawk 周三 06:33 UTC：日经收涨 0.5%，到 61,060.46：[日经收盘](https://x.com/FirstSquawk/status/2138161514746155127)。同一分钟：东证收涨 0.6%，到 3,981.45：[东证收盘](https://x.com/FirstSquawk/status/2138161493447438809)。RedDog 早报另写日经 +0.5% 到 61,060.46，韩国综合指数 -1.2% 到 5,177.80。《华尔街日报》市场账号周三 01:10 UTC：日经跌 0.2%，芯片股拖累：[日经 -0.2%](https://x.com/WSJmarkets/status/2138080144405201118)。-0.2% 是早盘，+0.5% 是收盘，按时间留下。路透周三 05:30 UTC：亚洲股市走软，美元平稳，等待美联储纪要：[亚洲走软](https://x.com/Reuters/status/2138145635601649880)。路透周三 09:35 UTC：亚洲股市上涨，美元平稳：[亚洲上涨](https://x.com/Reuters/status/2138207227366318573)。线外 First Squawk 周三 08:08 UTC：富时 100 涨 0.28%，DAX 涨 0.37%：[欧洲开盘](https://x.com/FirstSquawk/status/2138185464289124433)。RedDog 早报写斯托克 600 +0.3%。这些都不是美股价格。

位置按帖留下。线外 RedDog 周二 12:39 UTC：标普继续从 12 月双底修复。他看 7,379 是维持动能的支撑，7,436 是近端阻力：[周二支撑](https://x.com/RedDogT3/status/2137891159938900196)。周二 13:57 UTC：SPY 从 734 反弹，希望在该位置上方横盘，再拿下 740。QQQ 守住 672。英伟达守住 137。谷歌对着 286 买。特斯拉先要 382，后来改成希望守住 379。SpaceX 跌破 152 可能吓出一部分人：[年末交易计划](https://x.com/RedDogT3/status/2137910763893272813)。收盘铃把周二低点写成新的参照：SPY 盘中到过 734.55，收盘回到 734.78 上方，收在 736.27。下方 731.50 / 727，上方 740.37，再往上大约 750。周三早报把 QQQ 的参照写成 672.19，下方 669 / 663.50，上方 683.40。7,379、734、734.78、734.55，按帖留下。线外 Barchart 发了华尔街 2027 年标普目标价，帖面没有数字：[2027 目标价](https://x.com/Barchart/status/2138137089766048149)。没有数字的目标价帖，不补点位。线外 SpotGamma 周三 01:00 UTC：摩根大通领口周四到期。过去 30 个季度里，它的看跌期权只在 2 个季度赚到钱：[领口到期](https://x.com/spotgamma/status/2138077611482034425)。

## 死亡交叉、谷歌代码失窃和芯片回落同时出现

死亡交叉按帖留下。线外 First Squawk 收盘综述写标普 50 日均线落到 200 日均线下方。线外 Barchart 周二 20:46 UTC：标普 500 的 SPY 出现 2025 年 4 月以来第一次死亡交叉。上一次标出了底部：[SPY 死亡交叉](https://x.com/Barchart/status/2138013822472356318)。周三 01:00 UTC：道指出现 2025 年 4 月以来第一次死亡交叉。上一次也标出了底部：[道指死亡交叉](https://x.com/Barchart/status/2138077763487621124)。线外 TrendSpider 周二 22:00 UTC：SPY 死亡交叉。上一次几乎标在 2025 年 4 月的底部：[TrendSpider 死亡交叉](https://x.com/TrendSpider/status/2138032323157233966)。零对冲周二 23:00 UTC：BTIG 的 Krinsky 翻转痛苦交易，标普再次失去 200 日均线：[失去 200 日均线](https://x.com/zerohedge/status/2138047457741230122)。MarketWatch 周二 20:26 UTC：死亡交叉多数时候是滞后指标，但仍值得看。链接标题写到道指和标普有望出现 2025 年 4 月以来第一次死亡交叉：[滞后指标](https://x.com/MarketWatch/status/2138008750468256028)。Cramer 周二 21:00 UTC：死亡交叉警报回来了。人工智能听证会还要开，一些很好的股票大概还有一个月零十天的炼狱：[Cramer 死亡交叉](https://x.com/jimcramer/status/2138017246496612608)。“标出底部”、“滞后指标”、“失去 200 日均线”，按帖留下。不要把死亡交叉写成周三已经确认见底，也不要写成熊市已经开始。

谷歌失窃按帖留下。线外 First Squawk 周二 14:16 UTC 起连续发帖：谷歌说测试环境发生未经授权的外带，没有客户或训练数据被访问，攻击者利用了员工凭证漏洞：[测试环境](https://x.com/FirstSquawk/status/2137915676413374658)。周二 18:53 UTC 综述：黑客进入谷歌云测试环境，偷走 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的源代码。谷歌说没有客户数据或训练数据被访问，没有发现模型被篡改：[Gemini 失窃综述](https://x.com/FirstSquawk/status/2137985405479997598)。unusual_whales 周二 16:14 UTC：这是 Alphabet 第一次就重大网络安全事件提交 SEC 文件：[首次重大事件申报](https://x.com/unusual_whales/status/2137945383317979537)。线外 FinancialJuice 周二 19:14 UTC：金融时报口径是 FBI 调查谷歌先进人工智能模型失窃：[FBI 调查](https://x.com/financialjuice/status/2137990581343174875)。DeItaone 周三 10:17 UTC：如果失窃材料包括专有模型权重，攻击者可能去掉安全限制。谷歌没有披露权重是否被偷：[权重是否被偷](https://x.com/DeItaone/status/2138217946740560221)。“没有客户数据”、“FBI 调查”、“权重是否被偷”，按帖留下。线外 TrendSpider 周二 16:00 UTC：谷歌当天 GOOG -1%：[GOOG -1%](https://x.com/TrendSpider/status/2137941720587194429)。RedDog 收盘铃写 Alphabet -1.6%。-1% 和 -1.6% 按帖留下。

芯片和人工智能句子按帖留下。StockMKTNewz 周二 12:47 UTC：高盛资产管理在进入 2027 年前削减了存储芯片投资。帖面引述 DRAM 未来两到三年可能大约翻倍，因为中国供应上线：[削减存储](https://x.com/StockMKTNewz/status/2137893271946829839)。周二 12:36 UTC：高盛预计全球人工智能建设支出从 2026 年的 1.1 万亿美元升到 1.8 万亿美元。最大的超大规模云厂商资本开支大约相当于经营现金流的 115%，自由现金流转负，资金缺口转向信贷市场：[AI 支出 1.8 万亿](https://x.com/StockMKTNewz/status/2137890588267552866)。线外 FinancialJuice 周二 17:02 UTC：消息人士说谷歌预计 2027 年芯片产量追上英伟达：[追上英伟达产量](https://x.com/financialjuice/status/2137957347310125522)。同一分钟：英伟达客户越来越愿意讨论谷歌和 AMD 作为替代：[替代供应商](https://x.com/financialjuice/status/2137957371951374792)。线外 First Squawk 周三 08:12 UTC：ASML 将向 SK 海力士供应价值 65.3 亿欧元的 DUV 设备：[ASML 海力士](https://x.com/FirstSquawk/status/2138186499829166459)。线外 The Transcript 周三 00:00 UTC：AMD 副总裁说传统服务器和人工智能加速器都是需求大于供应：[AMD 供需](https://x.com/TheTranscript_/status/2138062516416843811)。Investing.com 周二 17:46 UTC：迈克尔·伯里说人工智能泡沫已经破裂，并质疑英伟达对黄仁勋的依赖：[泡沫已破标题](https://x.com/Investingcom/status/2137968491122585608)。伯里本人这个窗口的原创是慈善名单，没有这句。标题和本人帖按来源留下。线外 Gary 周三写新的对华芯片出口规则让人工智能名字小幅上涨。经济学人周二 19:05 UTC：美国最新一轮出口管制是迄今最严：[最严出口管制](https://x.com/TheEconomist/status/2137988386392612970)。RedDog 收盘铃和早报都写“Taipei for Chips”，以及特朗普的台湾表述是在稳住还是刺激北京。这些是讨论句子，不是周三已经执行的新价格。

听证会和融资按帖留下。StockMKTNewz 周二 16:09 UTC：奥尔特曼、阿莫代伊、皮查伊、扎克伯格、马斯克将在 2 月 9 日出席国会听证：[2 月 9 日听证](https://x.com/StockMKTNewz/status/2137944096555872424)。线外 FinancialJuice 周三 04:06 UTC：据 The Information，甲骨文最多借款 160 亿美元购买 OpenAI 的 Jalapeño 芯片，贷款来自博通：[最多 160 亿](https://x.com/financialjuice/status/2138124610470088797)。路透周三 06:40 UTC 写同一上限 160 亿：[路透 160 亿](https://x.com/Reuters/status/2138163210091937970)。CNBC 周三 06:26 UTC：报道称甲骨文从博通获得最多 157 亿美元，用于 OpenAI 芯片：[最多 157 亿](https://x.com/CNBC/status/2138159687145066808)。160 亿和 157 亿按帖留下。线外 TrendSpider 周二 23:00 UTC：甲骨文 2026 年跌大约 40%，还剩两个交易日，有望创 2001 年以来最差年份：[甲骨文约 -40%](https://x.com/TrendSpider/status/2138047428230046175)。-40% 是年度路径，不是周二跌幅。

## 古巴后续口径仍然并列

打击本身发生在更早的窗口。这个窗口继续留下后续句子，不要收成已经结束，也不要收成战争已经扩大。

特朗普口径按帖留下。线外 First Squawk 周三 00:25 UTC：特朗普说美国对古巴“独裁政权”的耐心不是无限的：[耐心不是无限](https://x.com/FirstSquawk/status/2138068953436160510)。同一分钟：鲁比奥每天、每小时都在和古巴谈：[每天每小时](https://x.com/FirstSquawk/status/2138068965951971658)。同一分钟：打击古巴没有人死亡：[没有人死亡](https://x.com/FirstSquawk/status/2138068984536895502)。金融时报周三 02:26 UTC：特朗普说美国与古巴正在进行“极其良好的谈判”：[极其良好的谈判](https://x.com/FT/status/2138099289305858468)。CNBC 周三 04:00 UTC：特朗普说耐心不是无限的，并说鲁比奥一直在进行“非常好的谈判”。古巴常驻联合国代表 Ernesto Soberon Guzman 当天早些时候说，袭击前后都没有与美国官员谈判：[没有谈判](https://x.com/CNBC/status/2138122924028485979)。路透周三 09:20 UTC：特朗普在拉美盟友峰会上为打击辩护，并誓言“自由古巴”：[自由古巴](https://x.com/Reuters/status/2138203476811284620)。“耐心不是无限”、“极其良好的谈判”、“没有谈判”、“自由古巴”，按帖留下。

情报和外部反应按帖留下。DeItaone 周二 21:37 UTC：路透口径是以色列情报警告特朗普，伊朗可能向古巴提供可打击美国目标、包括马阿拉歌的无人机：[以色列情报](https://x.com/DeItaone/status/2138026549697827319)。线外 First Squawk 周三 00:25 UTC 写同一情报，并写目前不清楚这份情报是否影响了打击决定：[情报是否影响决定](https://x.com/FirstSquawk/status/2138069024588337356)。DeItaone 上一份窗口已经写过美国情报没有得到证实。这个窗口的新句子是以色列情报说法，不要改写成美国情报已经证实。线外 First Squawk 周三 07:08 UTC：中国外交部在联合国安理会讨论美古问题前表示支持古巴维护自主：[中国支持古巴](https://x.com/FirstSquawk/status/2138170266572480699)。路透周三 06:20 UTC：特朗普说耐心不是无限的。政府已经提出进一步军事行动的可能，同时也在探索与古巴领导人谈判：[进一步行动和谈判](https://x.com/Reuters/status/2138158139761676490)。《华尔街日报》周三 02:48 UTC：打击本想吓出古巴让步，结果可能让谈判更复杂：[谈判更复杂](https://x.com/WSJ/status/2138105009233375655)。Hanke 周三 01:08 UTC：他认为以色列把美国拖进哈瓦那，和此前拖进德黑兰是同一类事：[Hanke 古巴](https://x.com/steve_hanke/status/2138079844600868905)。这是他的判断，不是点位。

市场句子按帖留下。路透收低标题把古巴打击和人工智能担忧、收益率上升写在一起。Investing.com 收盘标题写谷歌代码失窃和古巴紧张。彭博商业周二 13:51 UTC：美股期货小幅走低，投资者继续消化古巴打击，以及限制高端人工智能芯片购买的美国法律可能引发的中国报复：[期货小幅走低](https://x.com/business/status/2137909265251627159)。这些都是标题，不是点位。

## 油价、黄金、比特币和利率的几套写法

原油按时间留下。上一份的周一结算继续分开：WTI 79.89，布伦特 90.15。这个窗口有了周二结算。

线外 First Squawk 周二 19:32 UTC：WTI 原油期货结算 78.93 美元，跌 96 美分，或 1.20%：[WTI 结算](https://x.com/FirstSquawk/status/2137995203810382277)。周二 19:47 UTC：布伦特结算 89.37 美元，跌 78 美分，或 0.87%：[布伦特结算](https://x.com/FirstSquawk/status/2137999014973071811)。RedDog 收盘铃写同一组结算。收盘综述另写 WTI 跌 1.4% 到 78.75。78.93 和 78.75 按帖留下。不要把 78.93 改回上一份周一的 79.89。

周三油价继续分开。线外 FinancialJuice 周二 21:43 UTC：API 原油库存增加 850 万桶，预期减少 210 万桶，前值增加 248.4 万桶。馏分油增加 110 万桶。库欣减少 40 万桶。汽油减少 210 万桶：[API 库存](https://x.com/financialjuice/status/2138028277734543435)。路透周三 06:50 UTC：美国库存上升，油价跌超 1%。帖面没有价格：[油价跌超 1%](https://x.com/Reuters/status/2138165719174934739)。《华尔街日报》市场账号周三 08:22 UTC：尽管胡塞武装再次打击，油价下跌。帖面没有价格：[油价下跌标题](https://x.com/WSJmarkets/status/2138188853198393623)。RedDog 早报写布伦特 87.90，WTI 低于 78。Gary 写布伦特跌 2.5% 到 87 美元。87.90、低于 78、87 美元、跌超 1%，按帖留下。不要把这些写成新的结算。线外 Bespoke 周二写能源连涨九日：[能源九日](https://x.com/bespokeinvest/status/2138041705630761383)。九日连涨是板块路径，不是周二油价方向。

船讯和地区袭击按帖留下。路透周二 18:20 UTC：英国海上贸易行动办公室说，伊拉克附近一艘油轮遇袭，霍尔木兹另有一艘：[伊拉克和霍尔木兹](https://x.com/Reuters/status/2137977012471955594)。线外 FinancialJuice 周二 20:41 UTC：胡塞武装说袭击了沙特奈季兰和吉赞的能源储存设施：[奈季兰和吉赞](https://x.com/financialjuice/status/2138012670238585222)。周二 20:43 UTC：胡塞武装说袭击了延布以东的阿美泵油站：[延布泵油站](https://x.com/financialjuice/status/2138013054012883183)。线外 First Squawk 周三 03:32 UTC：英国海上贸易行动办公室核实，一艘油轮被不明抛射物击中，船员安全，没有发现环境影响：[油轮被击中](https://x.com/FirstSquawk/status/2138116078601753013)。周三 05:33 UTC：伊朗说自昨夜以来，四艘油轮在霍尔木兹以东触雷：[四艘触雷](https://x.com/FirstSquawk/status/2138146382146138190)。周三 08:34 UTC：第三方消息说一艘汽车运输船被不明抛射物击中并起火：[汽车运输船](https://x.com/FirstSquawk/status/2138191979662168528)。线外 FinancialJuice 周三 08:33 UTC：富查伊拉以东 5 海里有事件报告：[富查伊拉](https://x.com/financialjuice/status/2138191735679270973)。“伊拉克附近一艘和霍尔木兹一艘”、“吉赞油轮”、“四艘触雷”、“汽车运输船起火”、“富查伊拉 5 海里”，按帖留下。不要加成一个总数。Investing.com 周二 17:52 UTC：特朗普说美国对霍尔木兹有“完全控制”，伊朗质疑华盛顿对谈判的承诺：[完全控制](https://x.com/Investingcom/status/2137969935485682051)。Hanke 周三 09:30 UTC：霍尔木兹实际上基本被封锁：[基本封锁](https://x.com/steve_hanke/status/2138205961428811847)。“完全控制”和“基本封锁”按帖留下。

黄金按帖留下。线外 First Squawk 周二 16:32 UTC：现货黄金跌超 1%，到每盎司 3,555.36 美元：[现货 3,555.36](https://x.com/FirstSquawk/status/2137949980837163120)。Kobeissi 周二 20:21 UTC：现货黄金跌破 3,550 美元，白银跌破 41 美元，因为美国国债收益率继续上升：[跌破 3,550](https://x.com/KobeissiLetter/status/2138007412506234990)。收盘综述另写黄金跌 1.5% 到 3,540。El-Erian 周二 13:42 UTC：黄金跌到大约 3,600，有望录得四年来第一次年度下跌，也是 2013 年以来最差：[大约 3,600](https://x.com/elerianm/status/2137907021718655223)。MarketWatch 周二 15:10 UTC：11 月低点 3,426 美元是判断黄金是否已经见底的最重要技术参照：[3,426 参照](https://x.com/MarketWatch/status/2137929330571280770)。路透周三 04:30 UTC：黄金在一个多月低点附近徘徊，等待美联储纪要：[一个多月低点](https://x.com/Reuters/status/2138130563970080777)。路透周三 08:35 UTC：黄金从一个多月低点小幅回升：[小幅回升](https://x.com/Reuters/status/2138192129612517762)。Gary 周三写黄金涨 0.2% 到 3,558。3,555.36、跌破 3,550、3,540、大约 3,600、3,426、3,558，按帖留下。上一份周二清晨的 3,606.30 不要被这些报价改写。Kobeissi 另写黄金进入季节性强势窗口，1 月平均上涨，这是季节统计，不是现价。

比特币按帖留下。收盘综述写跌 1.2% 到 48,046。The Street 周二 16:20 UTC：比特币靠近 49,000，今年下跌 44%：[靠近 49,000](https://x.com/TheStreet/status/2137946764317516163)。Gary 周三写涨 1.1% 到 4.86 万。48,046、靠近 49,000、4.86 万，按时间留下。上一份“跌破 50,000”这个窗口仍在 50,000 下方，不要改写成已经收复。线外 First Squawk 周三 03:09 UTC：Coinbase 说已阻止进行中的攻击，损失估计为 8,750 万美元公司资金，客户资金未受影响：[Coinbase 8,750 万](https://x.com/FirstSquawk/status/2138110081636184214)。CNBC 周二 13:02 UTC：BTIG 因安全担忧和加密价格疲弱，把 Coinbase 目标价下调 29%：[目标价下调 29%](https://x.com/CNBC/status/2137897023240110158)。RedDog 早报写目标价从 240 降到 170，维持买入。29% 和 170，按帖留下。

利率按帖留下。上一份周二清晨的 10 年期 5.08% 继续分开。零对冲周二 13:26 UTC 标题：全球债市抛售把 10 年期收益率送到 5.10%：[5.10%](https://x.com/zerohedge/status/2137903014681756067)。Investing.com 周二 15:10 UTC：国债收益率上升，10 年期留在 5% 上方：[5% 上方](https://x.com/Investingcom/status/2137929364746424773)。StockMKTNewz 周二 17:03 UTC：10 年期目前在 5.06%。如果周四仍在 5% 上方，将是 2001 年以来第一次在这个位置结束一年：[5.06%](https://x.com/StockMKTNewz/status/2137957773887308250)。收盘综述写升 4 个基点到 5.06%。RedDog 收盘铃写结算 5.063%，盘中到过 5.105%。线外 leadlag 周二 18:15 UTC：周一 10 年期收在 5.04%：[周一 5.04%](https://x.com/leadlagreport/status/2137975788888531369)。RedDog 早报写周三 10 年期 5.08%，30 年期靠近 5.50%。Gary 写升 1.4 个基点到 5.07%。5.10%、5.06%、5.063%、5.105%、5.04%、5.08%、5.07%，按帖留下。El-Erian 周二 12:50 UTC：5.00% 到 5.25% 仍是目前最可能覆盖多数日度观察的 10 年期区间：[5.00%–5.25%](https://x.com/elerianm/status/2137894041757139305)。线外 FinancialJuice 七年期拍卖：最高收益率 4.985%，尾部 1.5 个基点，投标倍数 2.30，发行 440 亿美元：[七年期拍卖](https://x.com/financialjuice/status/2137972657819939322)。线外 First Squawk 写同一组拍卖结果：[First Squawk 七年期](https://x.com/FirstSquawk/status/2137973140341109129)。零对冲写这是 2026 年最后一次拍卖，间接投标降到 50.5%，为 2021 年 2 月以来最低：[间接投标 50.5%](https://x.com/zerohedge/status/2137973202420932887)。收盘综述写 1 月加息概率大约 90%。RedDog 早报写大约 85%。Gary 写超过 80%。90%、85%、超过 80%，按帖留下。DeItaone 周二 17:57 UTC：有交易员买入大约 940 万美元的 10 年期国债期货看涨期权，押注收益率回落：[940 万看涨期权](https://x.com/DeItaone/status/2137971366670602245)。线外 First Squawk 周二 18:17 UTC：美元指数升到 106.75，为 2025 年 3 月以来最高：[美元 106.75](https://x.com/FirstSquawk/status/2137976195950260399)。Investing.com 写同一组：[Investing 美元](https://x.com/Investingcom/status/2138011022044848543)。线外 Keith 周二 19:48 UTC：美元多头升到新的周期高点：[美元周期高点](https://x.com/KeithMcCullough/status/2137999256338235407)。线外 Brooks 周二 12:54 UTC：古巴之后又出现全球债市抛售，美国 10 年期升幅远高于全球均值：[债市抛售](https://x.com/robin_j_brooks/status/2137895067985826227)。Keith 写 10 年期通胀周期高点在 2026 年 10 月的 5.3%，这是他的图，不是周二收盘。

## 周二数据、周三日历和被点名的其他名字

周二数据按帖留下。上一份写到抓取结束时房价、消费者信心和七年期拍卖都还没有结果。这个窗口有了房价和七年期拍卖。线外 FinancialJuice 周二 14:00 UTC：FHFA 房价指数环比 -0.6%，预期 +0.1%，前值 0.0%。同比 +1.5%，前值 +2.5%。Case-Shiller 20 城同比 +2.45%，预期 +2.4%，前值 +2.6%：[房价数据](https://x.com/financialjuice/status/2137911709859778635)。线外 Bespoke 写 FHFA 下跌 0.6%，预期上涨 0.1%：[Bespoke FHFA](https://x.com/bespokeinvest/status/2137923706735456540)。Peter Schiff 写 FHFA 10 月下跌 0.6%，是 15 年半以来最大单月跌幅，同比仍涨 1.5%：[Schiff FHFA](https://x.com/PeterSchiff/status/2137927984032162087)。零对冲写 Case-Shiller 20 城综合指数环比 0.17%，预期 0.03%，前值 0.12%：[Case-Shiller 环比](https://x.com/zerohedge/status/2137911726901248086)。同比 2.45% 和环比 0.17% 按帖留下。这个窗口没有找到美国消费者信心结果帖。不要把网页上的数字写成周二已经公布。线外 First Squawk 周三写的是意大利 12 月消费者信心 89.8，不是美国数据。

周三日历按帖留下。线外 RedDog 早报写：美东 9:45 芝加哥 PMI，预期 56.2 到 56.6，11 月 57.4。10:30 EIA 原油库存。下午 2:00 美联储纪要。他写 12 月加息后区间到 4.00%–4.25%。周四是今年最后一个交易日。周五 1 月 1 日休市。线外 Bespoke 周二 22:30 UTC：纪要明天美东下午 2:00。当天更早有 10:30 能源库存，下午 1:00 贝克休斯钻井数：[周三日历](https://x.com/bespokeinvest/status/2138039866008997917)。抓取结束时是美东周三 6:10，这些周三数据都还没有结果帖。不要把日历写成已经公布。StockMKTNewz 周二 14:32 UTC：美股重新开盘，2026 年在今天之后只剩 2 次这样的帖：[还剩 2 次](https://x.com/StockMKTNewz/status/2137919678085202113)。

指数调整按帖留下。线外 First Squawk 收盘综述：Axiom Solutions 将在 1 月 4 日加入标普 500，替换 Aptiv。IonQ 将替换 Equitable Holdings，进入标普中盘 400。MarketWatch 周二 18:12 UTC：Aptiv 今年的下跌让它被调出标普 500，一路降到标普小盘 600：[Aptiv 下调](https://x.com/MarketWatch/status/2137975126041805274)。IonQ 的周二涨幅见上文，几套百分比不要合成。

其他被点名的名字按帖留下。线外 First Squawk 周二 15:38 UTC：Moderna 在新冠疫苗专利案中避免 13 亿美元损失：[Moderna 专利](https://x.com/FirstSquawk/status/2137936415594058097)。WOLF 写 Moderna 收盘 +4.7%。RedDog 写 +6.9%。+4.7% 和 +6.9% 按帖留下。StockMKTNewz 周二 20:17 UTC：当天一度创 52 周新高的名字包括思科、Cloudflare、Palo Alto、Fortinet、Arista：[52 周新高](https://x.com/StockMKTNewz/status/2138006389855301653)。没有收盘价的新高名单，不补点位。线外 WOLF 写标普全年有望大约 +8.3%。StockMKTNewz 写标普有望连续第四年收涨。线外 Bespoke 写医疗和能源都连涨九日，医疗是 2015 年 2 月以来最长连涨。unusual_whales 周二 13:37 UTC：摩根大通 2027 年科技偏好包括博通、德州仪器、亚德诺、科磊、新思、Astera Labs、MKS，以及 Meta、亚马逊、谷歌。帖面没有目标价：[摩根大通偏好](https://x.com/unusual_whales/status/2137905726517567867)。没有数字的偏好名单，不补目标价。The Street 周三 05:30 UTC：Brian Stutland 更偏好 Palantir、Anthropic、Alphabet、亚马逊、微软，而不是半导体和 Salesforce、Adobe。链接标题没有目标价：[软件优于半导体](https://x.com/TheStreet/status/2138145579154759991)。线外 Gary 写 2027 年标普每股收益估计 425 美元，对应 17.4 倍市盈率。这是他的估值句子，不是指数点位。线外 FinancialJuice 周二恐惧贪婪指数 52，中性。加密恐惧贪婪指数 12，极度恐惧。这两个读数不是股价。Bianco 周三 01:43 UTC：花旗意外指数从 12 月 3 日的 71 降到 12 月 29 日的 22，他认为这是预测者跑在数据前面，增长没有掉头：[意外指数 22](https://x.com/biancoresearch/status/2138088625862537301)。零对冲周二 21:01 UTC：圣诞老人行情开始两天，两天都下跌。过去四年的圣诞老人行情都失败了：[两天两跌](https://x.com/zerohedge/status/2138017487262449780)。MarketWatch 周二 18:57 UTC：圣诞到新年之间的下跌不是末日：[不是末日](https://x.com/MarketWatch/status/2137986279438499919)。Stocktwits 周二写“圣诞老人求你了，我们需要反弹”。这些是情绪句子，不是点位。

## 要盯住的五件事

1. **周三现金还没开。** 能引用的最近现金收盘点位是线外 RedDog 周二 7,393.40 / 24,936.33 / 50,455.94。综述另写标普 -0.3%、纳斯达克 100 -0.6%、道指大体持平。这个窗口没有找到 First Squawk 的周二非官方收盘点位。周三 4:08 期货是 +0.01% / +0.16% / -0.05%。09:06 是持平 / +0.2% / 持平。10:00 标普期货 +6。Gary 10:44 是持平 / +0.3%。这些都不是周三收盘。
2. **死亡交叉和 200 日均线还没有收成一个结论。** First Squawk 写标普死亡交叉。Barchart 写 SPY 和道指死亡交叉，并写上一次标出底部。零对冲写标普再次失去 200 日均线。MarketWatch 写死亡交叉多数时候是滞后指标。Cramer 写警报回来了。不要把“上一次标出底部”写成周三已经见底，也不要把死亡交叉写成熊市已经开始。
3. **谷歌失窃和芯片回落要分开看。** 谷歌确认测试环境代码被偷，客户和训练数据未被访问。权重是否被偷，DeItaone 写谷歌没有披露。Alphabet 有盘中 -1% 和收盘 -1.6% 两套。美光收盘 -4.5%。网络安全收盘上涨。英伟达盘中 139.84。不要把代码失窃写成客户数据已经泄露，也不要把盘中百分比改写成收盘。
4. **古巴后续口径仍然并列。** 特朗普说耐心不是无限的，也说谈判极其良好、每天每小时都在谈。古巴联合国代表说没有谈判。中国支持古巴。路透写进一步军事行动的可能和谈判同时存在。不要把有限打击写成战争已经扩大，也不要把“极其良好的谈判”写成已经停火。
5. **油价、黄金、利率和今天的数据还要分开看。** 周二结算 WTI 78.93、布伦特 89.37。周三另有布伦特 87.90、87 美元、WTI 低于 78。黄金有 3,555.36、跌破 3,550、综述 3,540、周三 3,558。10 年期有 5.06%、5.063%、5.08%、5.07%。1 月加息概率有大约 90%、大约 85%、超过 80%。今天 9:45 的芝加哥 PMI、10:30 的 EIA 库存、下午 2:00 的美联储纪要，抓取结束时都还没有结果。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周三现金未开。期货、盘前、ETF、年度统计都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周二收盘，线外 | 标普、纳指、道指 | 7,393.40 / 24,936.33 / 50,455.94。综述另有 -0.3% / 纳指 100 -0.6% / 大体持平 | [周二收盘铃](https://x.com/RedDogT3/status/2138048898690351549) |
| 周二开盘，线外 | 标普、纳指、道指 | 7,412.53 / 25,070.97 / 50,479.73 | [周二开盘](https://x.com/FirstSquawk/status/2137919833870409774) |
| ETF，线外 | SPY、QQQ、SMH | 收盘 736.27 / 674.72 / 444.03。盘前另有 736.72 / 676.68 / 447.03 | [周三早报](https://x.com/RedDogT3/status/2138213454456430698) |
| 周三期货，线外 | 纳指、标普、道指 | 4:08 是 +0.16% / +0.01% / -0.05%。10:00 标普期货 +6 | [期货 +6](https://x.com/RedDogT3/status/2138213683738050964) |
| 收盘地图，线外 | MU、TER、LRCX、MRNA | 美光 -4.5%，泰瑞达 -3.3%，拉姆研究 -2.5%，Moderna +4.7% | [WOLF 收盘](https://x.com/WOLF_Financial/status/2138027768587948091) |
| 网络安全，线外 | FTNT、PANW、CRWD | 收盘 +2.6% / +1.5% / +1.5%。盘前 PANW 526，FTNT 216 | [周三早报](https://x.com/RedDogT3/status/2138213454456430698) |
| 失窃，线外 | GOOGL、GOOG | 综述领跌大型科技。盘中 GOOG -1%。收盘铃 Alphabet -1.6% | [Gemini 失窃综述](https://x.com/FirstSquawk/status/2137985405479997598) |
| 盘中 | NVDA、ANT | 英伟达 -1.4% 到 139.84。Anthropic -2.2% 到 150.81 | [NVDA 139.84](https://x.com/unusual_whales/status/2138005694569939400) |
| 指数调整 | IONQ、AXM、APTV | IonQ 1 月 4 日进中盘 400。涨幅有 +8.4%、+11%、链接路径 16% | [IonQ +11%](https://x.com/TrendSpider/status/2137957019558539632) |
| 死亡交叉，线外 | SPY、DJIA | SPY 和道指都出现 2025 年 4 月以来第一次死亡交叉。上一次标出底部 | [SPY 死亡交叉](https://x.com/Barchart/status/2138013822472356318) |
| 位置，线外 | SPY、QQQ、NVDA | SPY 看 734.78、734、740.37。QQQ 看 672.19。NVDA 看 137 | [年末交易计划](https://x.com/RedDogT3/status/2137910763893272813) |
| 融资 | ORCL、AVGO | 借款上限有 160 亿和 157 亿两套。甲骨文今年跌大约 40% | [最多 160 亿](https://x.com/financialjuice/status/2138124610470088797) |
| 设备 | ASML、海力士 | ASML 向 SK 海力士供应 65.3 亿欧元 DUV 设备 | [ASML 海力士](https://x.com/FirstSquawk/status/2138186499829166459) |
| 打击后续 | 古巴 | 耐心不是无限。极其良好的谈判。联合国代表说没有谈判 | [没有谈判](https://x.com/CNBC/status/2138122924028485979) |
| 亚洲，线外 | 日经、东证 | 日经 +0.5% 到 61,060.46。东证 +0.6% 到 3,981.45。早盘另有日经 -0.2% | [日经收盘](https://x.com/FirstSquawk/status/2138161514746155127) |
| 结算，线外 | WTI、布伦特 | 78.93 / 89.37。周三另有布伦特 87.90 和 87 美元 | [WTI 结算](https://x.com/FirstSquawk/status/2137995203810382277) |
| 船讯 | 霍尔木兹、吉赞 | 伊拉克附近一艘、霍尔木兹一艘、吉赞油轮、四艘触雷、汽车运输船起火 | [四艘触雷](https://x.com/FirstSquawk/status/2138146382146138190) |
| 现货，线外 | 黄金 | 盘中 3,555.36。跌破 3,550。综述 3,540。周三 3,558 | [现货 3,555.36](https://x.com/FirstSquawk/status/2137949980837163120) |
| 关口，线外 | 比特币 | 综述 48,046。The Street 靠近 49,000。周三 4.86 万 | [收盘综述](https://x.com/FirstSquawk/status/2138026095962423796) |
| 收益率 | 10 年期 | 有 5.06%、结算 5.063%、周三 5.08% 和 5.07% | [5.06%](https://x.com/StockMKTNewz/status/2137957773887308250) |
| 加息概率 | 1 月会议 | 综述大约 90%。RedDog 大约 85%。Gary 超过 80% | [收盘综述](https://x.com/FirstSquawk/status/2138026095962423796) |
| 数据，线外 | 房价、七年期 | FHFA 环比 -0.6%。Case-Shiller 同比 2.45%。七年期 4.985% | [房价数据](https://x.com/financialjuice/status/2137911709859778635) |
| 日历，线外 | 本周 | 今天芝加哥 PMI、EIA、纪要。周四最后交易日。周五休市 | [周三早报](https://x.com/RedDogT3/status/2138213454456430698) |

7,393.40 是周二收盘铃点位。736.27 是 SPY。78.93 是周二 WTI 结算。3,555.36 是周二盘中黄金。5.063% 是周二 10 年期结算。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周三清晨。现金未开。已经写下来的锚是：周二再次收低；周三期货大体持平；死亡交叉刚出现；谷歌代码失窃压着 Alphabet；古巴后续口径并列；油价从周二结算 78.93 走到周三的几套下跌写法。

**7,393.40 会不会被周三期货改写，736.27 会不会被收成指数收盘。** 触发器是周二收盘铃、综述 -0.3%、RedDog 的 SPY 736.27、4:08 期货 +0.01% / +0.16% / -0.05%、09:06 的持平 / +0.2%、10:00 的期货 +6、SPY 734.78、QQQ 672.19，仍然分开。它失败的条件，是有人把期货或 SPY 写成周三现金收盘，或者用 736.27 替换 7,393.40。

**死亡交叉会不会被写成已经见底，200 日均线会不会被写成熊市已经开始。** 触发器是标普死亡交叉、SPY 死亡交叉、道指死亡交叉、上一次标出底部、滞后指标、再次失去 200 日均线，仍然按帖分开。它失败的条件，是有人把“上一次标出底部”写成周三已经确认底部，或者把死亡交叉写成下跌已经结束或熊市已经开始。

**“权重是否被偷”会不会被写成客户数据已经泄露，盘中 -1% 会不会被改写成收盘。** 触发器是测试环境代码被偷、客户和训练数据未被访问、FBI 调查、权重是否被偷、GOOG -1%、Alphabet -1.6%、美光 -4.5%、网络安全上涨，仍然分开。它失败的条件，是有人把代码失窃写成客户数据已经泄露，或者把盘中百分比改写成收盘。

**“极其良好的谈判”会不会被写成已经停火，“耐心不是无限”会不会被写成战争扩大。** 触发器是耐心不是无限、每天每小时在谈、极其良好的谈判、没有谈判、没有人死亡、中国支持古巴、进一步行动的可能，仍然并列。它失败的条件，是有人把谈判写成打击已经结束，或者把进一步行动的可能写成战争已经扩大。

**78.93 会不会被 87.90 改写成新结算，几起船讯会不会被加成一个总数。** 触发器是周二结算 78.93 / 89.37、综述 78.75、API 库存增加 850 万桶、油价跌超 1%、布伦特 87.90 和 87 美元、伊拉克附近一艘、霍尔木兹一艘、吉赞油轮、四艘触雷、汽车运输船，仍然分开。它失败的条件，是有人把 87.90 写成周三结算，或者把这几起船讯加成一个艘数。同时，如果有人把尚未公布的芝加哥 PMI、EIA 和纪要写成已经出来，这条也失败。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 30 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周二现金交易和收盘。周三现金还没有开盘。9:45 的芝加哥 PMI、10:30 的 EIA 库存和下午 2:00 的美联储纪要都在抓取结束之后。

**开盘前只核对五样东西。** 指数是停在“周二再次收低、周三期货大体持平”，还是有人把 736.27 写成周三收盘。技术面是停在“死亡交叉刚出现、有人写上一次标出底部、有人写滞后指标”，还是被写成已经见底或熊市已经开始。谷歌是停在“代码被偷、客户数据未被访问、权重是否被偷”，还是被写成客户数据已经泄露。古巴是停在“后续口径并列”，还是被收成战争扩大或已经停火。原油和利率是停在“结算 78.93 之后又有 87.90 和 87 美元、10 年期几套 5.06% 到 5.08%”，还是被收成一个现价。五样里，现金开盘和今天的数据都还没到。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周二开盘 7,412.53 / 25,070.97 / 50,479.73。盘中标普 -0.42%、纳斯达克 -0.54%、道指 -0.16%。收盘综述 -0.3% / 纳指 100 -0.6% / 大体持平。死亡交叉。WTI 结算 78.93，布伦特 89.37。黄金盘中 3,555.36。综述比特币 48,046。周三期货持平 / +0.2%。这个窗口没有周二非官方收盘点位。
- RedDog，线外：周二收盘 7,393.40 / 24,936.33 / 50,455.94。SPY 736.27，低点 734.55，收盘回到 734.78 上方。QQQ 674.72。SMH 444.03。周三期货 +0.01% / +0.16% / -0.05%。10:00 标普期货 +6。SPY 看 734、731.50、727、740.37、750。QQQ 看 672.19。NVDA 看 137。不要在强势里加仓。
- DeItaone：以色列情报的古巴无人机说法。940 万美元国债看涨期权。谷歌权重是否被偷。窗口内只有 4 条原创。
- Kobeissi：黄金跌破 3,550，白银跌破 41。黄金进入 1 月季节性强势窗口。商品贸易逆差仍写 1,627 亿美元，这是上一份已经出现过的十一月数据。
- StockMKTNewz：10 年期 5.06%。高盛削减存储投资。人工智能支出 1.8 万亿。2 月 9 日听证。52 周新高名单。
- WOLF Financial，线外：芯片回落，网络安全上涨，Moderna +4.7%。标普全年有望大约 +8.3%。还剩 2 个交易日。
- Bespoke，线外：FHFA -0.6%。医疗和能源连涨九日。周三纪要、EIA、钻井数。
- SpotGamma，线外：周一收盘 7,419。周二 0DTE 伽马在 7,400，盘中 7,389。负伽马主要在 7,300。摩根大通领口周四到期。
- Barchart，线外：SPY 和道指死亡交叉，上一次标出底部。美元指数升到 2025 年 3 月以来最高。2027 年标普目标价帖面没有数字。
- Keith，线外：美元周期高点。美元涨则黄金跌。继续做空欧元和加元、做多美元。10 年期图上的周期高点是 2026 年 10 月的 5.3%。
- Investing.com：10 年期在 5% 上方。华尔街因谷歌代码失窃和古巴下跌。伯里泡沫标题。霍尔木兹“完全控制”。
- 《华尔街日报》市场账号：周二因收益率上升和交投清淡下跌。周三期货平稳，等待纪要。日经早盘 -0.2%。油价下跌。
- 路透：周二低开、盘中回落、收低。油价因库存上升跌超 1%。黄金在一个多月低点附近。甲骨文借款最多 160 亿。
- 彭博商业：周二期货小幅走低。黄金维持跌势。2027 年盈利增长看起来更分散。
- CNBC：Coinbase 目标价下调 29%。古巴“没有谈判”。收益率在纪要前走高。甲骨文最多 157 亿。
- MarketWatch：死亡交叉多数时候是滞后指标。黄金 11 月低点 3,426。圣诞到新年下跌不是末日。Aptiv 降到小盘 600。
- unusual_whales：英伟达 139.84。Anthropic 150.81。谷歌首次重大网络安全申报。摩根大通 2027 年科技偏好，没有目标价。
- FinancialJuice，线外：房价、七年期拍卖、API 库存。开盘和收盘失衡。甲骨文最多 160 亿。胡塞武装袭击沙特能源设施。
- TrendSpider：IonQ +11%。网络安全盘中上涨。SPY 死亡交叉。甲骨文今年大约 -40%。
- El-Erian：10 年期区间 5.00%–5.25%。黄金大约 3,600，四年来第一次年度下跌。美元指数接近两年高点。
- Hanke：霍尔木兹基本封锁。比特币不适合作为交换媒介。古巴打击，他认为以色列在推动美国。
- Cramer：死亡交叉警报回来了。人工智能听证带来一个月零十天的炼狱。没有给出买卖代码。
- Burry 本人：慈善名单，没有买卖方向。泡沫句子来自 Investing.com 标题。Ackman 五条都没有点位。美联储两条都不是利率决定。
- 巴菲特、高盛、Liz Ann、Cathie 这个窗口没有原创。德意志银行和 Downtown 时间线失败。LiveSquawk 可见时间线早于窗口。

**数据和交易日的顺序。** 12 月 30 日现金开盘前，先看有没有人把 736.27 或期货涨跌写成周三收盘，有没有人把死亡交叉写成已经见底，有没有人把谷歌失窃写成客户数据已经泄露，有没有人把古巴口径收成战争已经扩大或已经停火。9:45 美东的芝加哥 PMI 和 10:30 的 EIA 库存，在开盘前后公布。开盘后才看 SPY 能不能守住 RedDog 的 734 一带，QQQ 能不能守住 672.19。下午 2:00 的美联储纪要是今天的主事件。周四是今年最后一个交易日。周五元旦休市。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把期货、盘前或 SPY 写成周三现金收盘。不把综述 -0.3% 替换 7,393.40。不把纳斯达克 100 的 -0.6% 改写成综合指数 -0.61%。不把 SpotGamma 的周一 7,419 改写成 First Squawk 的 7,417.92。不把 WOLF 的 Moderna +4.7% 和 RedDog 的 +6.9% 合成。不把 IonQ 的 +8.4%、+11% 和链接路径里的 16% 合成。不把 GOOG 盘中 -1% 改写成 Alphabet 收盘 -1.6%。不把 160 亿和 157 亿收成同一个借款上限。不把“极其良好的谈判”写成已经停火。不把 78.75 写成原油结算。不把 87.90 写成新结算。不把几起船讯加成一个总数。不把 3,540 改回 3,606.30。不把 5.06%、5.063%、5.08%、5.07% 收成同一个收益率。不把 90%、85%、超过 80% 收成同一个加息概率。不把意大利消费者信心 89.8 写成美国数据。不把 Cramer 的炼狱句子补上代码。不把 Barchart 的 2027 目标价帖补上数字。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Monroe Doctrine、Taiwan、#JSN4MVP、Public Law 87-733、Batista、North Korea。结束时两边都是 Eli Manning、No Kings、Grimes、ethel、oklahoma state、Sdsu。开始和结束的名单里都没有美股代码。`Taiwan` 和样本里的芯片、台湾帖对得上，但趋势词本身不是股票代码。`Monroe Doctrine`、`Batista`、`Public Law 87-733` 和古巴讨论对得上，也不是股票代码。`Eli Manning`、`#JSN4MVP`、`oklahoma state`、`Sdsu` 是体育词。

## 帖文索引

周二收盘和周三期货：[周二开盘](https://x.com/FirstSquawk/status/2137919833870409774)、[周二收盘铃](https://x.com/RedDogT3/status/2138048898690351549)、[收盘综述](https://x.com/FirstSquawk/status/2138026095962423796)、[收低](https://x.com/Reuters/status/2138083995460174156)、[周三早报](https://x.com/RedDogT3/status/2138213454456430698)、[期货 +6](https://x.com/RedDogT3/status/2138213683738050964)、[期货持平](https://x.com/FirstSquawk/status/2138200075193176552)、[周三盘前](https://x.com/garyblack00/status/2138224737771720976)。

死亡交叉和谷歌：[SPY 死亡交叉](https://x.com/Barchart/status/2138013822472356318)、[失去 200 日均线](https://x.com/zerohedge/status/2138047457741230122)、[Cramer 死亡交叉](https://x.com/jimcramer/status/2138017246496612608)、[Gemini 失窃综述](https://x.com/FirstSquawk/status/2137985405479997598)、[权重是否被偷](https://x.com/DeItaone/status/2138217946740560221)、[WOLF 收盘](https://x.com/WOLF_Financial/status/2138027768587948091)。

古巴和原油：[耐心不是无限](https://x.com/FirstSquawk/status/2138068953436160510)、[没有谈判](https://x.com/CNBC/status/2138122924028485979)、[WTI 结算](https://x.com/FirstSquawk/status/2137995203810382277)、[布伦特结算](https://x.com/FirstSquawk/status/2137999014973071811)、[油价跌超 1%](https://x.com/Reuters/status/2138165719174934739)、[四艘触雷](https://x.com/FirstSquawk/status/2138146382146138190)、[基本封锁](https://x.com/steve_hanke/status/2138205961428811847)。

黄金、利率和日历：[现货 3,555.36](https://x.com/FirstSquawk/status/2137949980837163120)、[跌破 3,550](https://x.com/KobeissiLetter/status/2138007412506234990)、[5.06%](https://x.com/StockMKTNewz/status/2137957773887308250)、[七年期拍卖](https://x.com/financialjuice/status/2137972657819939322)、[房价数据](https://x.com/financialjuice/status/2137911709859778635)、[周三日历](https://x.com/bespokeinvest/status/2138039866008997917)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-30 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。零对冲 92 条、Investing.com 16 条、《华尔街日报》市场账号 16 条，是第一次失败或不完整、重试后读穿的计数。路透 207 条、彭博商业 176 条、经济学人 106 条、The Street 72 条、金融时报 52 条，是读穿窗口后的计数。FinancialJuice 读穿后 30 条。DeItaone 读穿后 4 条。First Squawk 线外读穿后的原创是 150。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。LiveSquawk 的 0 是可见时间线最新帖早于窗口。BBC Business 的 0 是可见时间线仍停在 2024 年。CNBCnow 的 0 是可见时间线仍停在 2024 年。沃伦·巴菲特的 0 是可见时间线仍停在更早年份。Cathie、高盛、Liz Ann 的 0 是可见时间线早于窗口，或窗口内没有原创。美联储的 2 条都不是利率决定。Ackman 的 5 条没有点位。Burry 的 1 条是慈善名单。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,473,089 | 207 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,361,952 | 106 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,298,805 | 44 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,919 | 22 |
| 5 | [@business](https://x.com/business) | 10,521,719 | 176 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,623,367 | 4 |
| 7 | [@FT](https://x.com/FT) | 7,160,963 | 52 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,284,325 | 39 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,358,397 | 34 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,759,594 | 2 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,662,740 | 21 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,476,193 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,250 | 29 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,452,499 | 2 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,443,107 | 92 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,185,177 | 5 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,072,369 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,829,203 | 8 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,645,517 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,603,501 | 1 |
| 21 | [@chamath](https://x.com/chamath) | 2,556,753 | 0 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,454,863 | 5 |
| 23 | [@BW](https://x.com/BW) | 2,288,218 | 4 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,436 | 19 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,362 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,145,031 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,099,708 | 18 |
| 28 | [@markets](https://x.com/markets) | 2,042,504 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,998,542 | 4 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,816,429 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,815,429 | 3 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,776,153 | 8 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,736,951 | 6 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,064 | 7 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,251 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,664,264 | 9 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,624,408 | 2 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,558,703 | 16 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,530,020 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,484,933 | 16 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,401,998 | 0 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,889 | 2 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,386,555 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,299,782 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,249,098 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,864 | 72 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,204,867 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,201,855 | 4 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,051 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,182,169 | 24 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,431 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,263 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,168,419 | 15 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,875 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,734 | 1 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,126,489 | 3 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,461 | 23 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,837 | 4 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,617 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,917 | 2 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,155 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,041,016 | 50 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,027,618 | 3 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,592 | 30 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 944,969 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,378 | 9 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 931,838 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 919,162 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,316 | 13 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 898,892 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,799 | 0 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,757 | 11 |
| 73 | [@axios](https://x.com/axios) | 872,363 | 14 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,301 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,599 | 18 |
| 76 | [@Citi](https://x.com/Citi) | 852,335 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,055 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,553 | 2 |
| 79 | [@ecb](https://x.com/ecb) | 838,332 | 1 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 822,991 | 0 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,524 | 2 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,487 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,206 | 1 |
| 84 | [@economics](https://x.com/economics) | 803,317 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 796,930 | 1 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,135 | 2 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,999 | 3 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,635 | 8 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,376 | 1 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 755,926 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,582 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,850 | 17 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 713,010 | 1 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,495 | 8 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,886 | 2 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 672,945 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 652,254 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,527 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,750 | 5 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,832 | 0 |
