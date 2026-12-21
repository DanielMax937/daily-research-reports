# 美股 Twitter 观点日报 · 2026-12-21

美东周一现金还没开。抓取结束时是美东周一清晨，股指期货已经在周日晚间开过。能分开引用的是：周日晚间和周一清晨的几套期货写法、上周标普的逐日涨跌、英伟达和 Anthropic 的隔夜涨跌、原油的两套周一报价、霍尔木兹和伊拉克港口的几套船讯，以及本周的数据日历。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-21**。触发时刻约 10:04 UTC。时间线写到 **约 10:12 UTC（北京时间 18:12，美东周一 5:12）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-20 10:30 UTC** 接到这次结束。它覆盖美东周日大约 5:30 以后、周日 18:00 的股指期货开盘，以及周一现金开盘以前。周一现金要到美东 9:30 才开。不要把期货写成周一已经开盘，也不要把隔夜涨跌写成新的现金收盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次多次返回 500。时间线改走数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20`。必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始和结束都有词，见文末。
- First Squawk 第一次停在周日 14:17 UTC，120 条是下限。慢速串行补抓读穿窗口，原创 **163** 条，最早一页已经早于窗口起点。路透 199 条、彭博商业 167 条、经济学人 81 条、零对冲 57 条、The Street 48 条、《华尔街日报》46 条、金融时报 38 条，都读穿窗口。FinancialJuice 读穿后窗口内只有 6 条，最新原创是周一 06:03 UTC。DeItaone 窗口内 1 条，写的是《复仇者联盟》票房，没有指数点位。德意志银行时间线仍是 500，0 不是确认沉默。Liz Ann Sonders、Nick Timiraos、Hedgeye、Cathie Wood、Charlie Bilello、Ole Hansen 的可见时间线最新帖都早于窗口，窗口内 0。沃伦·巴菲特的可见时间线最新帖仍在 2016 年。Gary Black 窗口内没有原创，只有一条回复。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。三处对调：Sawyer Merritt（1,165,134）到高盛（1,165,128）前面；Liz Ann Sonders（919,238）到 tradingview（918,158）前面；线外 `@garyblack00`（588,550）到 `@opinion`（588,492）前面。截止仍是 Eric Balchunas（623,841）。Morning Brew（595,237）仍在其下。Barchart（589,510）仍在线外。First Squawk（584,914）仍在线外。Cboe（578,295）更低。排序不代表预测准确度。64 个前 100 账号在窗口内有原创。

## 现金还没开，期货有几套写法

上一份留下的周五事实继续分开。开盘 First Squawk 是标普 7,207.81、道指 49,182.14、纳指 24,415.31。收盘只有标普和纳斯达克 100 都 +1.5%。不要用 +1.5% 去倒推周五点位。这个窗口没有新的现金收盘。

上周的逐日涨跌按 StockMKTNewz 留下。周日 13:00 UTC：标普周一 -1.12%，周二 -1.27%，周三 +1.10%，周四 +3.30%，周五 +1.48%，全周 +3.5%：[逐日](https://x.com/StockMKTNewz/status/2134635064415916324)。+1.48% 不是上一份的 +1.5%。+3.30% 是周四一天，不是上一份周四收盘铃的 +3.19% 或非官方收盘的 +3.07%。全周 +3.5% 不要改成上一份 First Squawk 的全周超过 +3%。

期货按时间留下，都不是现金开盘。TrendSpider 周日 23:02 UTC 只写“先看一眼期货”，帖面没有百分比：[先看一眼](https://x.com/TrendSpider/status/2134786484477845887)。CNBC 23:07 UTC：股指期货在华尔街录得上涨的一周之后几乎没动：[几乎没动](https://x.com/CNBC/status/2134787836331127233)。Investing.com 23:08 UTC：美国股指期货在周日晚间交易里上涨，VIX 回落，投资者准备迎接繁忙的一周，帖面没有百分比：[期货上涨](https://x.com/Investingcom/status/2134788055064105290)。StockMKTNewz 23:15 UTC 只写期货回来了：[回来了](https://x.com/StockMKTNewz/status/2134789889690664972)。《华尔街日报》市场账号周一 09:27 UTC：股指期货在假期缩短的一周开始前小幅走高，帖面没有百分比：[小幅走高](https://x.com/WSJmarkets/status/2134943822282924145)。First Squawk 09:02 UTC：标普 500 电子盘 +0.4%，纳斯达克 100 +0.6%，道指 +0.1%：[09:02 期货](https://x.com/FirstSquawk/status/2134937642165059685)。“几乎没动”“上涨”“小幅走高”和 +0.4% / +0.6% / +0.1% 按帖留下。09:02 的百分比不是开盘，也不是收盘。

亚洲是另一组。First Squawk 周一 04:29 UTC：MSCI 亚太指数 +1.6%，日本、台湾和韩国领涨，台积电 +3.5%。同一张写美债收益率基本不变，投资者在等本周的增长和通胀数据：[亚太 1.6%](https://x.com/FirstSquawk/status/2134868925079060777)。《华尔街日报》市场账号 00:59 UTC：日经上涨 1.2%，电子和科技股带动：[日经 1.2%](https://x.com/WSJmarkets/status/2134816002164568384)。First Squawk 周日 23:46 UTC：日经平均期货早盘 +1.6%：[日经期货](https://x.com/FirstSquawk/status/2134797724356919357)。Investing.com 周一 09:40 UTC：亚太市场普遍上涨，韩国 Kospi 跳涨 2.7%：[Kospi 2.7%](https://x.com/Investingcom/status/2134947199922405620)。+1.6%、+1.2%、期货 +1.6%、Kospi +2.7% 不要收成一个亚洲涨幅。First Squawk 08:04 UTC：德国 DAX +0.83%，法国 CAC 40 +0.08%，英国富时 100 -0.06%：[欧洲开盘](https://x.com/FirstSquawk/status/2134923036088516820)。

线外 WOLF Financial 周日写，今天开盘后 Anthropic、通用汽车、希尔顿、金佰利和 Medline 会正式成为纳斯达克 100 成员：[五只纳入](https://x.com/WOLF_Financial/status/2134643174668689653)。StockMKTNewz 周日 21:21 UTC 只点了 Anthropic：[Anthropic 纳入](https://x.com/StockMKTNewz/status/2134761250680918136)。抓取结束时现金未开，纳入还没有变成新的收盘。

## 反弹之后，看多和看空仍是几句并列

fundstrat 周一 03:42 UTC 只写“科技领先”，并引用 Walter Deemer 周五的帖。Deemer 写成 QQQ 当天收在 12 月 3 日高点上方，完成了对 11 月低点的一次成功测试；若 SPY 收盘升破 738.91，看多理由会再加强：[科技领先](https://x.com/fundstrat/status/2134857043446272359)。738.91 是 Deemer 周五的条件句，不是这个窗口的 SPY 价格。fundstrat 这张没有写出指数点位。

线外 SpotGamma 周日 14:28 UTC：标普升破 7,250 之后，12 月 31 日到期的看跌期权衰减应支持标普。圣诞周标普平均 +77 个基点，大约 68% 的时候上涨。正 gamma 阻力在 7,350 或以上，一直到 12 月 31 日。12 月 31 日之后负 gamma 消失。低于 7,200 是活板门，gamma 动态偏向向下：[7,250 和 7,350](https://x.com/spotgamma/status/2134657137586614340)。同一分钟的回复写，这张图只含 SPX，不含大约 2 万张摩根大通领口在 7,245 的看跌，所以 12 月 31 日 7,250 附近实际的负 gamma 大约是图上的两倍：[两倍](https://x.com/spotgamma/status/2134657455322013904)。周日 22:46 UTC：上周标普低点靠近 6,900，高点在 7,300。到年底，7,250 是要盯的关键位置：[6,900 和 7,300](https://x.com/spotgamma/status/2134782396042035606)。7,250、7,350、7,200、6,900、7,300 都是条件或回顾，不是周一期货点位。上一份的 -50 亿和 -100 亿这个窗口没有被重写成新的美元金额。

MarketWatch 周日 18:52 UTC 转发的标题是：美银说股票变得非常超卖，季节性支撑同时出现，但策略师警告反弹可能不持久：[超卖](https://x.com/MarketWatch/status/2134723572799029638)。同一账号周日 14:29 UTC：所有投资者想要的圣诞礼物，是 12 月回到不赚不亏：[回到不赚不亏](https://x.com/MarketWatch/status/2134657353043607613)。零对冲周日 19:20 UTC 的标题是散户相信圣诞老人，养老金半信半疑，高盛交易台提醒留好收据：[留好收据](https://x.com/zerohedge/status/2134730607607394784)。线外 Barchart 周一 05:33 UTC：养老金本月预计买入 630 亿美元美国股票，是历史上第二大的单月估计，仅次于 2020 年 3 月：[630 亿](https://x.com/Barchart/status/2134884945952710704)。630 亿是预测买入，不是已经成交。

Business Insider 周日 13:30 UTC：Panmure Liberum 的 Joachim Klement 说，他已经卖掉全部个人股票持仓，并看到明年有 30% 的崩盘：[30%](https://x.com/BusinessInsider/status/2134642494956511553)。30% 是他的预期，不是已经发生的跌幅。彭博商业周日 14:15 UTC：22 位策略师的平均预期是标普 2027 年底到 8,250 点，相当于从当前水平上涨 13%：[8,250](https://x.com/business/status/2134653816825938189)。The Street 周日 17:30 UTC 的标题是一次突然的逆转暴露了市场裂缝，链接路径写着摩根大通把标普 2027 年目标降到 7,700，帖面没有写出 7,700：[7,700 路径](https://x.com/TheStreet/status/2134702941260984640)。8,250 和路径里的 7,700 不要取平均。上一份的 8,550、8,000、7,500、5,600 这个窗口没有被这些账号重写成新目标。

线外 leadlagreport 周日 23:15 UTC：五个 Lead-Lag 信号里有四个带着风险偏好进入圣诞周。高收益债相对国债只差 0.12% 就会翻成风险规避。木材相对黄金落后 5.00%。周三美东 8:30 的 PCE、三季度 GDP 和耐用品订单落在偏薄的假期流动性里：[四个风险偏好](https://x.com/leadlagreport/status/2134789708886483061)。Keith McCullough 周一 09:58 UTC：2018 年的今天，美联储在第四象限放缓里加息 25 个基点，股票继续跌到 12 月 24 日的收盘低点，较高点下跌 20%：[2018](https://x.com/KeithMcCullough/status/2134951704198058184)。20% 是 2018 年，不是这个窗口的跌幅。

## 本周先看数据和假期，利率路径没有收成一条

日历按账号留下。Kobeissi 周日 15:06 UTC：周二 12 月消费者信心、周二 API 原油库存、周三 11 月 PCE、周三美国三季度 GDP、周三 11 月新屋销售、周五休市：[本周事件](https://x.com/KobeissiLetter/status/2134666634950287679)。Investing.com 13:14 UTC 的清单更长：周二消费者信心和里奇蒙德联储，周三核心 PCE、三季度 GDP、GDP 物价指数、耐用品、个人收入、个人支出和新屋销售，周四初请，周五圣诞：[更长清单](https://x.com/Investingcom/status/2134638505523335463)。同一账号 14:00 UTC：本周因圣诞没有美联储讲话：[没有讲话](https://x.com/Investingcom/status/2134650040547496207)。15:00 UTC：本周因圣诞假期没有财报：[没有财报](https://x.com/Investingcom/status/2134665127584485730)。StockMKTNewz 周日 20:04 UTC 写成圣诞周只有 2 只股票发财报，没有点名：[2 只](https://x.com/StockMKTNewz/status/2134741848749219915)。SJosephBurns 23:50 UTC 列出的圣诞周财报是 RFIL、PAYX、KBH，三只：[三只](https://x.com/SJosephBurns/status/2134798752749687069)。“没有财报”“2 只”“三只”按帖留下。StockMKTNewz 和 WOLF Financial 都写周四美东 13:00 提前收盘，周五休市：[提前收盘](https://x.com/StockMKTNewz/status/2134733147137015837)、[7.5 个交易日](https://x.com/WOLF_Financial/status/2134770938487189788)。

利率句子继续并列。彭博商业周日 16:45 UTC：纽约联储的威廉姆斯上周说，美国要到 2029 年才回到 2% 的通胀目标，2027 年还需要“进一步收紧一些”。PIMCO 的 Tony Crescenzi 说，明年的关键词是平衡，并由此带来通胀回落：[2029 和进一步收紧](https://x.com/business/status/2134691563930300489)。彭博商业 20:36 UTC：美债市场在看假期之后的通胀和就业数据，以判断 10 年期收益率能否停在 5% 附近，这个位置离数十年高点不远：[5% 附近](https://x.com/business/status/2134749697986187357)。CNBC 周一 07:47 UTC 的标题是假期缩短的一周开始时，美债收益率保持平稳，帖面没有写出收益率：[保持平稳](https://x.com/CNBC/status/2134918721881637337)。First Squawk 的亚洲综述也写收益率基本不变。线外 Barchart 周一 06:25 UTC：10 年期减 2 年期利差正在接近 2022 年以来第一次从正转负。过去 10 次美国衰退之前都出现过收益率曲线倒挂：[接近倒挂](https://x.com/Barchart/status/2134898040200737141)。这张没有写出利差的具体水平。5% 附近、保持平稳、接近倒挂，三句不要收成一个收益率。

线外 WOLF Financial 周日转述 Austin Hankwitz：再一次加息周期要像 2022 年，还要看当时有没有盈利衰退。客户还在花钱的公司，和盈利已经在收缩的公司，起点不同：[2022 年对照](https://x.com/WOLF_Financial/status/2134697839582204300)。这是访谈转述，不是新的联邦基金决定。上一份的 2 到 3 次加息、年底谈宽松、接受 3% 通胀，这个窗口没有被这些账号重写成同一条路径。

## 英伟达隔夜反弹，Anthropic 隔夜下跌，美光只有标题

英伟达这个窗口没有现金收盘。First Squawk 周一 07:15 UTC：英伟达隔夜上涨 2%，此前一度下跌后收复：[隔夜 +2%](https://x.com/FirstSquawk/status/2134910664091238832)。Kobeissi 09:37 UTC：英伟达上涨超过 3%，重新站上 145 美元，较 6 天前的低点上涨 25%。自周二低点以来，市值增加 7,000 亿美元：[145 美元](https://x.com/KobeissiLetter/status/2134946309593301093)。克拉默 09:56 UTC：整个早上英伟达都在被猛烈买入，几乎看不到下跌的跳动：[猛烈买入](https://x.com/jimcramer/status/2134951183840133157)。+2%、超过 +3%、145 美元、+25%、7,000 亿美元按时间留下。145 美元是盘前，不是周五收盘。上一份周六文章里的 141.22 美元不要被 145 美元改写。MarketWatch 周一 00:51 UTC：英伟达今年的股价表现，在一个主要芯片指数里排在倒数第二，帖面没有百分比：[倒数第二](https://x.com/MarketWatch/status/2134813910049955857)。线外 WOLF Financial 周日写英伟达今年至今 -24.3%，和上一份 The Street 的大约 -24.28% 接近，仍按账号留下：[-24.3%](https://x.com/WOLF_Financial/status/2134626684447891932)。

目标价这个窗口只有标题。The Street 周一 07:00 UTC：富国银行对英伟达下一步的看法。02:30 UTC：摩根士丹利在一份关键文件之后重新考虑英伟达。06:00 UTC：芯片销售很旺，背后有一个 800 亿美元的问题。帖面都没有写出新的目标价：[富国标题](https://x.com/TheStreet/status/2134906783051247918)、[摩根士丹利标题](https://x.com/TheStreet/status/2134838823389389125)、[800 亿标题](https://x.com/TheStreet/status/2134891672332829077)。不要把上一份的 200、180、260、280 美元填进这些标题。The Street 周日还转发 Cathie Wood 卖出 4,830 万美元下跌中的半导体股英伟达，以及 Burry 在 Wood 卖出几天后押注英伟达。帖面没有写出成交价：[Wood 卖出](https://x.com/TheStreet/status/2134627439414251547)、[反向交易](https://x.com/TheStreet/status/2134642540003365342)。Cathie Wood 本人这个窗口没有发帖。

芯片出口是另一组。彭博商业周日 14:03 UTC 和 16:30 UTC：参议院通过针对先进人工智能芯片和设备的新出口管制立法，众议院预计周一处理：[参议院通过](https://x.com/business/status/2134650795010240769)、[众议院周一](https://x.com/business/status/2134687909043228751)。CNBC 17:43 UTC 写法案已送交众议院：[送交众议院](https://x.com/CNBC/status/2134706328849220091)。路透 20:45 UTC 的标题相同：[路透](https://x.com/Reuters/status/2134751979976966502)。抓取结束时没有众议院已经表决的帖。彭博商业周一 02:21 UTC：新加坡对 Megaspeed 展开新调查：[Megaspeed](https://x.com/business/status/2134836517818216839)。First Squawk 04:25 UTC 的长文相同，并写这家公司上个月已被列入美国黑名单，公司否认参与芯片走私：[黑名单](https://x.com/FirstSquawk/status/2134867904772591941)。CNBC 02:05 UTC 的标题是英伟达客户 Megaspeed 可能在新加坡面临进一步行动：[进一步行动](https://x.com/CNBC/status/2134832622622666924)。

Anthropic 这个窗口没有现金收盘。First Squawk 周一 04:40 UTC：Anthropic 隔夜跌幅扩大到 3.6%：[隔夜 -3.6%](https://x.com/FirstSquawk/status/2134871606065553498)。MarketWatch 03:45 UTC：Anthropic 市值升破 2 万亿美元，历史上只有另外七家美国公司越过这个门槛：[2 万亿](https://x.com/MarketWatch/status/2134857674030219346)。The Street 周日 17:00 UTC：Daniela Amodei 的持股 12 月 15 日大约值 310 亿美元，此后股价上涨，周一纳入纳斯达克 100；链接路径写持股升到 370 亿美元：[310 亿](https://x.com/TheStreet/status/2134695352645169619)。上一份的大约 320 亿美元不要被 310 亿或路径里的 370 亿改写。The Information 周日 15:02 UTC：OpenAI 高管讨论春天上市，此前 Anthropic 股价较 IPO 价格上涨 56%：[春天上市](https://x.com/theinformation/status/2134665629894316536)。56% 是相对 IPO 价格，不是这个窗口的涨跌。

限制研究和数据中心按帖留下。CNBC 周日 18:24 UTC：Anthropic 将阻止 Claude 被用于预训练新的人工智能模型：[阻止预训练](https://x.com/CNBC/status/2134716493493387373)。unusual_whales 周一 02:15 UTC：开发者在 `#DeClaude` 下取消 Claude，Yann LeCun 写“是时候 declaude 了”：[#DeClaude](https://x.com/unusual_whales/status/2134834993616609672)。路透周一 08:30 UTC：金融时报报道，Nscale 为 Anthropic 建设的数据中心在停工几天前发生局部坍塌：[局部坍塌](https://x.com/Reuters/status/2134929408888599032)。LiveSquawk 06:53 UTC 把这座数据中心写成 450 亿美元：[450 亿](https://x.com/LiveSquawk/status/2134909367744925822)。彭博商业 07:18 UTC 的标题没有写出金额：[彭博标题](https://x.com/business/status/2134911258818154659)。450 亿只在 LiveSquawk。

美光这个窗口没有新的现金价格。MarketWatch 周日仍在转发财报后的旧判断：展望只小幅超过预期，意外因素在消退；财报没能消除内存景气见顶的担心；标普 500 里明年营业利润只有英伟达预计高于美光：[见顶担心](https://x.com/MarketWatch/status/2134631793869439203)、[营业利润](https://x.com/MarketWatch/status/2134676585840017809)。The Street 周日 21:30 UTC 的标题是首席执行官说数据中心需求强于公司此前的预测。周一 07:30 UTC 的标题是美银对美光下一步的看法。帖面都没有新的收盘价，也没有新的目标价：[需求标题](https://x.com/TheStreet/status/2134763350709907896)、[美银标题](https://x.com/TheStreet/status/2134914302653943925)。上一份周六文章的 806.37 美元和 1,100 美元不要被这些标题改写。线外 WOLF Financial 写美光今年至今 +182.5%，和上一份的 +182.53% 接近：[+182.5%](https://x.com/WOLF_Financial/status/2134664046838227334)。

其他被点名的名字按帖留下。线外 amit 周一 00:43 UTC 列出摩根大通 2027 年三个首选：Palantir 目标价 262 美元，微软 625 美元，博通 600 美元：[三个首选](https://x.com/amitisinvesting/status/2134812055567741178)。262、625、600 是他转述的目标价，不是现价。Kobeissi 周日 13:18 UTC：NRG Energy 遭遇网络安全事件，客户姓名、地址和出生日期被拿走，受影响人数没有披露：[NRG](https://x.com/KobeissiLetter/status/2134639679475536053)。CNBC 12:33 UTC 和 WOLF Financial 15:20 UTC：伯克希尔对达美航空的持股升破 10%。WOLF 写 12 月 16 日到 18 日再买大约 380 万股，花费大约 3.08 亿美元，现在大约 6,960 万股、约 10.6%，按本周价格大约值 56 亿美元：[升破 10%](https://x.com/CNBC/status/2134628326492828053)、[10.6%](https://x.com/WOLF_Financial/status/2134670201308189000)。First Squawk 周一 10:03 UTC：X-energy、亚马逊和 Vistra 宣布在宾夕法尼亚做一个 1 吉瓦的先进小型模块化反应堆项目：[1 吉瓦](https://x.com/FirstSquawk/status/2134952966578917790)。上一份的十二座反应堆和大约 1.8 吉瓦不要和这张的 1 吉瓦收成同一个数。TrendSpider 周日：网络安全 ETF HACK 放量突破新高；甲骨文出现接近一年的看涨背离；SMH 周线从原先阻力上打出大阳线：[HACK](https://x.com/TrendSpider/status/2134767044889329747)、[ORCL](https://x.com/TrendSpider/status/2134691548243873908)、[SMH](https://x.com/TrendSpider/status/2134804793663058275)。这些帖没有现价。MarketWatch 周日 23:27 UTC：DEA 法官建议之后，一只大麻 ETF 周五收跌 25%：[大麻 ETF](https://x.com/MarketWatch/status/2134792731448820076)。

## 油价有两套周一报价，船讯没有收成一种状态

上一份的周五结算继续分开：WTI 81.25，布伦特 90.02。这个窗口没有新的原油结算。

周一报价按帖留下。First Squawk 04:23 UTC：布伦特升破 90 美元，WTI 在 81 美元附近，上周涨幅超过 6%。同一张写生产商出口大体仍接近冲突前水平，布伦特今年已上涨大约 49%：[升破 90](https://x.com/FirstSquawk/status/2134867240143266039)。04:29 UTC 的亚洲综述是另一套：布伦特 +0.6% 到 90.52 美元，WTI 升到 81.19 美元，上周涨幅超过 6%：[90.52 和 81.19](https://x.com/FirstSquawk/status/2134868925079060777)。90.52 和 81.19 不是结算。升破 90、在 81 附近，和 90.52、81.19 不要收成一套。Kobeissi 周日 22:19 UTC 写的是另一件事：彭博商品现货指数跌到 619.3，2026 年 1 月以来最低，13 周下跌 17%；最近这轮下跌主要由美国原油带动，美国原油自 9 月中旬以来下跌 28%：[619.3](https://x.com/KobeissiLetter/status/2134775609565807095)。-28% 是 9 月中旬以来，不是周一的涨跌。路透周一 06:20 UTC 的标题是油价上涨，中东袭击加剧供应不确定性，没有写出价格：[油价上涨](https://x.com/Reuters/status/2134896681355243993)。《华尔街日报》市场账号 01:19 UTC 的标题相同：[WSJ 油价](https://x.com/WSJmarkets/status/2134821126815519061)。

船讯按地点留下。First Squawk 周日 15:47 UTC：英国海上贸易行动办公室收到伊拉克法奥以南 22.5 海里的事件报告，一艘油轮被不明抛射物击中，船体受损，当时没有伤亡报告：[法奥](https://x.com/FirstSquawk/status/2134677188813394428)。17:41 UTC：伊拉克巴士拉港口的船对船过驳区，两艘油轮被无人机瞄准，来源是安全和港口消息：[巴士拉两艘](https://x.com/FirstSquawk/status/2134705830054473764)。路透 15:20 UTC 和 19:40 UTC 的标题相同：[路透巴士拉](https://x.com/Reuters/status/2134670204546265493)。23:47 UTC：一艘散货船在霍尔木兹被不明抛射物击中，右舷后部起火：[散货船](https://x.com/FirstSquawk/status/2134797879177019425)。路透 23:40 UTC 的标题相同：[路透散货船](https://x.com/Reuters/status/2134796015261597736)。周一 00:41 UTC：霍尔木兹又有事件报告，油轮船长说不明抛射物击中船头，起火后已被扑灭，没有伤亡，也没有环境影响：[船头起火](https://x.com/FirstSquawk/status/2134811546576703665)。路透 03:50 UTC 写成两艘船在霍尔木兹被抛射物击中：[两艘](https://x.com/Reuters/status/2134858918929043546)。法奥一艘、巴士拉两艘、散货船一艘、船头起火一艘、路透后来的两艘，按帖留下，不要加成一个艘数。

Hanke 周日 21:28 UTC 写的是另一句：两艘油轮在试图走霍尔木兹未授权航线时触雷爆炸。就实际效果而言，海峡仍然危险，并且在功能上关闭：[触雷](https://x.com/steve_hanke/status/2134762902834016674)。UKMTO 经 First Squawk 写的是不明抛射物，不是水雷。两句不要并成同一次已经确认的袭击原因。CNBC 周一 05:07 UTC 和 07:00 UTC：鲁比奥确认美国离结束伊朗战争还不近，霍尔木兹的油轮袭击仍在继续。他被问到是否更接近解决冲突时回答“不”，并说世界已经以一种很真实的方式适应了：[还不近](https://x.com/CNBC/status/2134878446379491725)、[还不近](https://x.com/CNBC/status/2134906751740690853)。上一份鲁比奥说航线大体重开，和这窗的“还不近”“功能上关闭”按日期留下。

胡塞和沙特也分开。Investing.com 周日 10:40 UTC：沙特说胡塞无人机击中吉达一家天然气公司：[吉达](https://x.com/Investingcom/status/2134599691853529442)。这是上一份已经引用过的事件，这个窗口 Investing.com 又写了一次。First Squawk 18:11 UTC：胡塞称袭击了吉达的天然气公司。18:12 UTC：胡塞称袭击了利雅得地区东西管道沿线的一座泵站：[泵站](https://x.com/FirstSquawk/status/2134713546080731617)。22:50 UTC：沙特领导的联军说，胡塞瞄准了吉赞港的一个海上码头：[吉赞码头](https://x.com/FirstSquawk/status/2134783525467587018)。LiveSquawk 周一 08:32 UTC：吉赞港码头周日遇袭造成一名工人死亡，作业未受影响，来源是沙特通讯社：[一人死亡](https://x.com/LiveSquawk/status/2134930101196235261)。First Squawk 08:35 UTC：沙特通讯社说，周日袭击吉赞港引起的有限火灾已被控制：[火灾受控](https://x.com/FirstSquawk/status/2134930624725340325)。吉达、泵站、吉赞码头、一人死亡、火灾受控，按帖留下。

First Squawk 周日 23:18 UTC：中央司令部说，截至 12 月 20 日，美军执行对伊朗的封锁，已让 174 艘商船改道，并使 7 艘试图违反封锁的船失去动力，另有 122 艘因人道原因获准通过：[174 和 7](https://x.com/FirstSquawk/status/2134790558015197550)。174、7、122 是封锁计数，不是霍尔木兹当天的过境船数。上一份 Hanke 的 2 对 38 这个窗口没有被重写。

## 住房、信用、黄金和比特币

住房按帖留下。Kobeissi 周日 20:28 UTC：11 月成屋销售环比下降 6.2%，年化 349 万套，有记录以来第三低。同比下降 14.7%，2023 年 9 月以来最大的年度降幅。西部环比 -7.8%，同比 -21.3%，年化 59 万套，1999 年有数据以来最低。成屋销售较高点 2021 年 11 月下降 44%，较 2019 年 11 月下降 33%：[349 万](https://x.com/KobeissiLetter/status/2134747885094793331)。unusual_whales 18:01 UTC：成屋签约销售再创历史新低，连续第三个月创 2001 年以来的新低，抵押贷款利率在 7% 附近：[签约新低](https://x.com/unusual_whales/status/2134710673917555176)。上一份席夫的签约指数 62.7 这个窗口没有被重写。349 万是成屋销售，不是签约指数。

其他宏观句子按帖留下。Kobeissi 周日 16:53 UTC：截至 12 月 2 日的一周，美国商业银行工商业贷款同比增加 3,160 亿美元，到 3.03 万亿美元，2020 年 5 月以来最高。他写成这轮上升主要由人工智能基础设施需求带动：[3.03 万亿](https://x.com/KobeissiLetter/status/2134693666547491074)。18:53 UTC：9 月把销售疲弱当成最重要问题的小企业比例上升 1 个百分点，到 11%，2021 年以来最高：[11%](https://x.com/KobeissiLetter/status/2134723928266281265)。23:47 UTC：10 月外国持有的美国国债增加 850 亿美元，到 9.33 万亿美元，2026 年 6 月以来最高。日本增加 310 亿美元，到 1.09 万亿美元。英国减少 410 亿美元，到 9,450 亿美元。中国减少 50 亿美元，到 5,590 亿美元，2008 年 7 月以来最低：[9.33 万亿](https://x.com/KobeissiLetter/status/2134797996432982068)。周一 02:56 UTC：标普科技板块今年至今涨幅从 10 月 6 日的 +31.9%，掉到 12 月 15 日的 -0.6%，是 1990 年以来任何板块从正收益翻成负收益的最大逆转。这段时间板块下跌 24.6%。自周二以来科技板块上涨 10.1%：[科技逆转](https://x.com/KobeissiLetter/status/2134845413983183029)。+10.1% 是周二以来，不是周一现金涨幅。

线外 Barchart 周一 03:34 UTC：美国车贷 90 天以上逾期率升到历史最高的 5.66%，超过全球金融危机时的高点：[5.66%](https://x.com/Barchart/status/2134854997204512969)。00:25 UTC：中国股票相对标普的落后幅度是历史上最大的：[中美差距](https://x.com/Barchart/status/2134807363404079210)。零对冲周日 21:00 UTC 的标题是黑石对一笔 20 亿美元的曼哈顿写字楼押注取消抵押品赎回权，人工智能和 5% 的收益率做完了疫情开始的事：[20 亿](https://x.com/zerohedge/status/2134755779630493829)。彭博商业周一 08:12 UTC：美国稻谷期货升到 18 年来最高，主要生产国供应收紧，构成新的通胀风险：[稻谷](https://x.com/business/status/2134924848677749019)。

黄金这个窗口没有现货结算。彭博商业周一 00:51 UTC：黄金企稳，交易员在评估美元走强的影响，并等待本周的美国通胀数据：[企稳](https://x.com/business/status/2134813867683250536)。《华尔街日报》市场账号 01:08 UTC 的标题是黄金因情绪改善而上涨，没有价格：[上涨](https://x.com/WSJmarkets/status/2134818286751645729)。“企稳”和“上涨”不要收成一个方向，也不要补一个现价。Robin Brooks 周日 13:09 UTC：央行购金今年加快了，但他不认为这是看多信号。这基本上是一家央行，也就是中国，而且中国倾向于逢低买入。金价回升之后，这种买入会减弱：[逢低买入](https://x.com/robin_j_brooks/status/2134637240298999974)。上一份他的 4,000 美元预期这个窗口没有被重写。零对冲周日 16:50 UTC 和 Barchart 周一 01:11 UTC：指数基金 1 月预计买入 38 亿美元黄金：[38 亿](https://x.com/zerohedge/status/2134692853322219884)、[38 亿](https://x.com/Barchart/status/2134818969592664108)。38 亿是预测，不是金价。

比特币这个窗口没有 First Squawk 的代码帖。上一份周六的 47,263 不要拿来填这个窗口。Kobeissi 周一 04:34 UTC：最大的美国比特币 ETF IBIT 的空头仓位升到流通股的大约 4.2%，2024 年 1 月成立以来最高，过去 3 个月几乎变成三倍。看跌期权相对看涨期权的未平仓比升到大约 0.9，接近有记录以来最高。他写成比特币的看空仓位越来越拥挤：[4.2%](https://x.com/KobeissiLetter/status/2134869993648984136)。席夫周日 13:16 UTC：比特币每一次大熊市低点都高于上一轮，2011 年 2 美元，2015 年 152 美元，2018 年 3,128 美元，2022 年大约 15,500 美元。若跌破 2022 年低点，这个形态就破了：[15,500](https://x.com/PeterSchiff/status/2134639015299293431)。15,500 是 2022 年的低点，不是这个窗口的价格。MarketWatch 周一 00:12 UTC 的周末阅读标题写比特币和黄金下跌，帖面没有价格：[下跌标题](https://x.com/MarketWatch/status/2134804161854099629)。

美元按帖留下。路透周一 01:40 UTC：美元离开高点，但仍有支撑，交易员准备在假期前收手：[离开高点](https://x.com/Reuters/status/2134826216603422925)。05:50 UTC：美元企稳：[企稳](https://x.com/Reuters/status/2134889119352262988)。First Squawk 的亚洲综述写美元对主要货币走弱。Barchart 06:56 UTC：欧元相对美元跌到 11 年多以来最超卖的位置：[欧元超卖](https://x.com/Barchart/status/2134905757262815681)。Brooks 周日写日元稳定在 160 附近，是因为反复大规模干预；没有干预的话，美元兑日元已经接近 180。日本 30 年期国债收益率至少低了 300 个基点：[160 和 180](https://x.com/robin_j_brooks/status/2134641688811335825)、[300 个基点](https://x.com/robin_j_brooks/status/2134639885587980412)。160、180、300 个基点是他的判断，不是这个窗口的新收盘汇率。

Ackman 周日 19:13 UTC 写，他走出一场访谈时，被告知沃伦·巴菲特已经去世：[被告知](https://x.com/BillAckman/status/2134728896327118951)。这个窗口抽到的其他样本账号没有确认这句话。巴菲特本人的可见时间线仍停在 2016 年。这句话只按 Ackman 的转述留下，不写成已经证实的事实。

## 要盯住的五件事

1. **周一现金还没开。** 能引用的期货是 CNBC 的“几乎没动”、Investing.com 的“上涨、VIX 回落”、WSJ 的“小幅走高”，以及 First Squawk 09:02 UTC 的标普期货 +0.4%、纳斯达克 100 +0.6%、道指 +0.1%。StockMKTNewz 的周五 +1.48% 和全周 +3.5% 不要改上一份的 +1.5%。纳斯达克 100 纳入和 Anthropic 的交易，都还没有变成新的收盘。
2. **7,250 仍是条件句。** SpotGamma 把升破 7,250、阻力 7,350、活板门 7,200 分开写。Deemer 经 fundstrat 的 738.91 是 SPY 的条件。Klement 的 30% 崩盘、22 位策略师的 8,250、The Street 路径里的 7,700，不要收成一个 2027 年目标。
3. **英伟达和 Anthropic 的隔夜价格要按时间读。** 英伟达先是隔夜 +2%，后来超过 +3% 并回到 145 美元。Anthropic 隔夜 -3.6%。市值 2 万亿是另一张。美光这个窗口没有新价格。出口管制法案还在等众议院。
4. **油价和船讯没有收成一套。** 布伦特有“升破 90”和 90.52 两套写法，WTI 有“81 附近”和 81.19。法奥、巴士拉、霍尔木兹散货船、船头起火、Hanke 的触雷，按帖留下。鲁比奥这窗说还不接近结束战争。没有新的原油结算。
5. **本周的数据比讲话密。** 周二消费者信心，周三 PCE、三季度 GDP、耐用品和新屋销售。Investing.com 写本周没有美联储讲话，也没有财报；StockMKTNewz 写 2 只财报，SJosephBurns 列出三只。周四提前收盘，周五休市。10 年期只有“5% 附近”和“保持平稳”，Barchart 另写曲线接近倒挂。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周一现金未开。期货、隔夜涨跌和标题都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 09:02 期货 | 标普、纳指、道指 | 标普电子盘 +0.4%，纳斯达克 100 +0.6%，道指 +0.1%。不是开盘 | [+0.4%](https://x.com/FirstSquawk/status/2134937642165059685) |
| 开盘后标题 | 股指期货 | CNBC 几乎没动。Investing.com 上涨、VIX 回落。WSJ 小幅走高。都没有百分比 | [几乎没动](https://x.com/CNBC/status/2134787836331127233) |
| 上周复盘 | 标普 | 周五 +1.48%，全周 +3.5%。不要改上一份的 +1.5% | [逐日](https://x.com/StockMKTNewz/status/2134635064415916324) |
| 条件句，线外 | 标普 | 7,250 是关键。阻力 7,350。低于 7,200 偏向向下。上周低点近 6,900，高点 7,300 | [7,250](https://x.com/spotgamma/status/2134782396042035606) |
| 2027 年平均 | 标普 | 22 位策略师平均 8,250，从当前水平 +13% | [8,250](https://x.com/business/status/2134653816825938189) |
| 预期，不是已发生 | 标普 | Klement 卖掉全部个人持股，看到明年 30% 崩盘 | [30%](https://x.com/BusinessInsider/status/2134642494956511553) |
| 预测买入，线外 | 美股 | 养老金本月预计买入 630 亿美元 | [630 亿](https://x.com/Barchart/status/2134884945952710704) |
| 盘前，按时间 | NVDA | 隔夜 +2%。后来超过 +3%，回到 145 美元。较 6 天前低点 +25% | [145 美元](https://x.com/KobeissiLetter/status/2134946309593301093) |
| 今年排名 | NVDA | 在一个主要芯片指数里排倒数第二。帖面没有百分比 | [倒数第二](https://x.com/MarketWatch/status/2134813910049955857) |
| 隔夜 | ANT | 跌幅扩大到 3.6%。现金未开，纳入纳斯达克 100 还没变成收盘 | [-3.6%](https://x.com/FirstSquawk/status/2134871606065553498) |
| 市值标题 | ANT | 市值升破 2 万亿美元。历史上另外七家美国公司越过这个门槛 | [2 万亿](https://x.com/MarketWatch/status/2134857674030219346) |
| 纳入名单，线外 | ANT、GM、HLT、KMB、MDLN | 开盘后正式成为纳斯达克 100 成员 | [五只](https://x.com/WOLF_Financial/status/2134643174668689653) |
| 只有标题 | MU | 美银对美光下一步的看法。帖面没有新价格，也没有新目标价 | [美银标题](https://x.com/TheStreet/status/2134914302653943925) |
| 2027 年首选 | PLTR、MSFT、AVGO | 目标价 262、625、600 美元。不是现价 | [三个首选](https://x.com/amitisinvesting/status/2134812055567741178) |
| 持股升破 10% | DAL | 伯克希尔再买约 380 万股。WOLF 写约 10.6%，约 56 亿美元 | [10.6%](https://x.com/WOLF_Financial/status/2134670201308189000) |
| 核电 | AMZN、VST | X-energy、亚马逊和 Vistra 宣布 1 吉瓦小型模块化反应堆项目 | [1 吉瓦](https://x.com/FirstSquawk/status/2134952966578917790) |
| 数据中心 | ANT | Nscale 为 Anthropic 建设的数据中心局部坍塌。LiveSquawk 写成 450 亿美元 | [坍塌](https://x.com/Reuters/status/2134929408888599032) |
| 出口管制 | NVDA、Megaspeed | 参议院通过芯片出口管制。新加坡对 Megaspeed 展开新调查 | [新调查](https://x.com/business/status/2134836517818216839) |
| 周一报价，不是结算 | 原油 | 布伦特 +0.6% 到 90.52，WTI 到 81.19。另一张写升破 90、WTI 在 81 附近 | [90.52](https://x.com/FirstSquawk/status/2134868925079060777) |
| 船讯分开 | 霍尔木兹、巴士拉 | 法奥油轮受损。巴士拉两艘被无人机瞄准。散货船起火。后来船头起火被扑灭 | [散货船](https://x.com/FirstSquawk/status/2134797879177019425) |
| 原因未合并 | 霍尔木兹 | Hanke 写两艘触雷爆炸，海峡功能上关闭。UKMTO 写的是不明抛射物 | [触雷](https://x.com/steve_hanke/status/2134762902834016674) |
| 战争未结束 | 伊朗、霍尔木兹 | 鲁比奥说美国离结束战争还不近，油轮袭击仍在继续 | [还不近](https://x.com/CNBC/status/2134878446379491725) |
| 住房 | 成屋销售 | 11 月环比 -6.2%，年化 349 万套。同比 -14.7% | [349 万](https://x.com/KobeissiLetter/status/2134747885094793331) |
| 曲线，线外 | 美债 | 10 年减 2 年接近 2022 年以来第一次倒挂。帖面没有利差水平 | [接近倒挂](https://x.com/Barchart/status/2134898040200737141) |
| 没有现价 | 黄金 | 彭博写企稳。WSJ 写上涨。Brooks 认为中国购金不是看多信号 | [企稳](https://x.com/business/status/2134813867683250536) |
| 仓位，不是现价 | 比特币、IBIT | IBIT 空头约 4.2%。看跌看涨未平仓比约 0.9 | [4.2%](https://x.com/KobeissiLetter/status/2134869993648984136) |
| 亚洲 | 日经、台积电、Kospi | 亚太 +1.6%，台积电 +3.5%。日经现货 +1.2%。Kospi +2.7% | [亚太](https://x.com/FirstSquawk/status/2134868925079060777) |

145 美元和 -3.6% 是隔夜或盘前。90.52 和 81.19 是周一亚洲时段的报价。8,250、262、625、600 是目标价。630 亿和 38 亿是预测买入。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周一清晨。现金还没有交易。已经写下来的锚是：期货有几套写法；7,250 仍是条件句；英伟达和 Anthropic 的隔夜价格按时间分开；油价有两套周一报价；船讯没有收成一种状态。

**09:02 的 +0.4% 会不会被写成开盘，+1.48% 会不会改上一份的 +1.5%。** 触发器是 CNBC 的几乎没动、Investing.com 的上涨、WSJ 的小幅走高、First Squawk 的 +0.4% / +0.6% / +0.1%、StockMKTNewz 的周五 +1.48%，仍然分开。它失败的条件，是有人把 09:02 的期货写成周一现金开盘，用 +1.5% 倒推周五点位，或者把亚太 +1.6% 写成美股已经收盘。

**7,250 会不会被写成现价，8,250 会不会和 7,700 取平均。** 触发器是 SpotGamma 的 7,250 / 7,350 / 7,200、Deemer 的 738.91、22 位策略师的 8,250、Klement 的 30%、The Street 路径里的 7,700，仍然并列。它失败的条件，是有人把 7,250 写成周一期货点位，把 30% 写成已经发生的跌幅，或者把路径里的 7,700 写成帖面已经公布的新目标。

**145 美元会不会盖掉 141.22 美元，Anthropic 的 -3.6% 会不会写成纳入后的收盘。** 触发器是隔夜 +2%、超过 +3% 和 145 美元、Anthropic -3.6%、市值 2 万亿、美光只有标题，仍然按时间分开。它失败的条件，是有人把 145 美元写成周五收盘，把 -3.6% 写成周一现金跌幅，或者给美光和英伟达的新标题补上上一份的目标价。

**90.52 会不会被写成结算，几套船讯会不会收成一个艘数。** 触发器是升破 90、90.52、81 附近、81.19、法奥、巴士拉、散货船、船头起火、Hanke 的触雷、鲁比奥的还不近，仍然分开。它失败的条件，是有人给这个窗口补一个新的 WTI 或布伦特结算，把不明抛射物和触雷写成同一次已确认的原因，或者把 174 艘改道写成霍尔木兹当天的过境数。

**5% 附近会不会被写成新的收盘收益率，4.2% 会不会被写成比特币跌幅。** 触发器是威廉姆斯的 2029 年和进一步收紧、10 年期 5% 附近、CNBC 的保持平稳、Barchart 的接近倒挂、黄金企稳和上涨、IBIT 空头 4.2%，仍然分开。它失败的条件，是有人给黄金和比特币补一个这个窗口没有的现价，把接近倒挂写成已经倒挂，或者把 4.2% 写成比特币已经下跌的幅度。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照周一现金开盘。它不决定仓位大小。这个窗口已经发生的是周日晚间期货、亚洲开盘、隔夜个股和船讯。现金还没有交易。

**开盘前只核对五样东西。** 指数是停在“期货几套写法分开，现金未开”，还是有人把 +0.4% 写成开盘。位置是停在“7,250 是条件，8,250 和 30% 并列”，还是被收成一个方向。芯片是停在“英伟达 145 美元和 Anthropic -3.6% 按时间读”，还是被写成新的收盘。原油是停在“90.52 和 81.19 不是结算，船讯分开”，还是被收成海峡已经关闭或已经重开。利率是停在“5% 附近、保持平稳、接近倒挂”，还是被收成一个收益率。五样里，周三的 PCE 和三季度 GDP 都还没公布。本周没有美联储讲话，是 Investing.com 的句子。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：09:02 期货 +0.4% / +0.6% / +0.1%。亚太 +1.6%，台积电 +3.5%。英伟达隔夜 +2%。Anthropic 隔夜 -3.6%。布伦特 90.52，WTI 81.19。霍尔木兹和巴士拉的船讯按条留下。
- CNBC：期货几乎没动。鲁比奥说还不接近结束伊朗战争。收益率保持平稳，帖面没有水平。
- Investing.com：周日晚间期货上涨，VIX 回落。本周没有美联储讲话，也没有财报。Kospi +2.7%。
- StockMKTNewz：上周标普周五 +1.48%，全周 +3.5%。周四提前收盘，周五休市。圣诞周只有 2 只财报。
- Kobeissi：本周日有消费者信心、PCE、GDP 和新屋销售。英伟达回到 145 美元。成屋销售 349 万套。科技板块 12 月 15 日今年至今 -0.6%，周二以来 +10.1%。IBIT 空头约 4.2%。
- SpotGamma，线外：7,250 是年底关键。阻力 7,350。低于 7,200 偏向向下。上周低点近 6,900，高点 7,300。
- Barchart，线外：养老金预计买入 630 亿美元。曲线接近倒挂。车贷逾期 5.66%。黄金 1 月预计买入 38 亿美元。
- 彭博商业：22 位策略师平均标普 2027 年底 8,250。威廉姆斯看到 2029 年才回到 2%，2027 年还要进一步收紧。10 年期在 5% 附近。黄金企稳。
- MarketWatch：美银说超卖后的反弹可能不持久。Anthropic 市值升破 2 万亿。英伟达在芯片指数里排倒数第二。美光的见顶担心还在。
- The Street：美光、英伟达和摩根大通 7,700 都只有标题或路径。Daniela 的持股 12 月 15 日大约 310 亿美元。
- Business Insider：Klement 卖掉全部个人持股，看到明年 30% 崩盘。
- fundstrat：科技领先。引用的是 QQQ 已收在 12 月 3 日高点上方，SPY 要收盘升破 738.91。
- 克拉默：英伟达整个早上被猛烈买入。
- Hanke：两艘油轮触雷爆炸，海峡功能上关闭。
- Brooks：中国购金不是看多信号。日元在 160 附近靠干预。没有干预则可能接近 180。
- WOLF Financial，线外：开盘后五只股票纳入纳斯达克 100。伯克希尔的达美持股约 10.6%。
- leadlagreport，线外：五个信号里四个风险偏好。HYG/IEF 只差 0.12% 就会翻成风险规避。
- Liz Ann、Nick Timiraos、Hedgeye、Cathie Wood、Gary Black 这个窗口没有原创。德意志银行时间线仍失败。DeItaone 的一条帖没有点位。

**数据和交易日的顺序。** 周一现金开盘前，先看有没有人把期货写成开盘，有没有人把 145 美元写成周五收盘，有没有人把 90.52 写成结算。开盘后才看纳斯达克 100 纳入和 Anthropic 的现金交易。周二有消费者信心。周三有 PCE、三季度 GDP 和耐用品。周四提前收盘。周五休市。众议院是否处理芯片出口管制，这个窗口还没有结果。这些都在抓取结束之后。这个窗口没有新的 PCE 数字，也没有新的原油结算。

**明确留在观察、不放进计划的东西。** 不把 +0.4% 写成周一开盘。不把 +1.48% 改成上一份的 +1.5%。不把 7,250 写成现价。不把 8,250、7,700 和 30% 收成一个 2027 年判断。不把 145 美元写回上一份的 141.22 美元。不把 -3.6% 写成 Anthropic 的现金收盘。不给美光补这个窗口没有的价格。不把 90.52 和 81.19 写成结算。不把几套船讯加成一个艘数。不把黄金企稳和上涨收成一个方向。不给比特币补这个窗口没有的价格。不把 Ackman 的转述写成巴菲特已经去世的确认。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是同一份：Dinesh、`#CapCutxMassive`、`#ToddGarnerNewFilm`、Islanders、Robyn、Four Seasons。结束时两边都是 Dinesh、`#CapCutxMassive`、`#ToddGarnerNewFilm`、Islanders、addison、Four Seasons。开始和结束的名单里都没有美股代码。

## 帖文索引

期货和上周：[几乎没动](https://x.com/CNBC/status/2134787836331127233)、[期货上涨](https://x.com/Investingcom/status/2134788055064105290)、[+0.4%](https://x.com/FirstSquawk/status/2134937642165059685)、[逐日](https://x.com/StockMKTNewz/status/2134635064415916324)、[亚太](https://x.com/FirstSquawk/status/2134868925079060777)。

位置和 2027 年：[7,250](https://x.com/spotgamma/status/2134782396042035606)、[8,250](https://x.com/business/status/2134653816825938189)、[30%](https://x.com/BusinessInsider/status/2134642494956511553)、[630 亿](https://x.com/Barchart/status/2134884945952710704)。

芯片和纳入：[145 美元](https://x.com/KobeissiLetter/status/2134946309593301093)、[-3.6%](https://x.com/FirstSquawk/status/2134871606065553498)、[2 万亿](https://x.com/MarketWatch/status/2134857674030219346)、[五只纳入](https://x.com/WOLF_Financial/status/2134643174668689653)。

原油和船讯：[90.52](https://x.com/FirstSquawk/status/2134868925079060777)、[散货船](https://x.com/FirstSquawk/status/2134797879177019425)、[触雷](https://x.com/steve_hanke/status/2134762902834016674)、[还不近](https://x.com/CNBC/status/2134878446379491725)。

数据和利率：[本周事件](https://x.com/KobeissiLetter/status/2134666634950287679)、[349 万](https://x.com/KobeissiLetter/status/2134747885094793331)、[5% 附近](https://x.com/business/status/2134749697986187357)、[接近倒挂](https://x.com/Barchart/status/2134898040200737141)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-21 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 199 条、彭博商业 167 条、经济学人 81 条、零对冲 57 条、The Street 48 条，是读穿窗口后的计数。First Squawk 第一次的 120 条是下限，线外补抓后的原创是 163。德意志银行的 0 不是确认没发帖，时间线仍是 500。沃伦·巴菲特的 0 是可见时间线停在 2016 年。Liz Ann、Nick Timiraos 的 0 是可见时间线早于窗口。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、Robin Brooks、WOLF Financial 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,464,164 | 199 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,355,477 | 81 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,291,067 | 46 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,269,686 | 22 |
| 5 | [@business](https://x.com/business) | 10,514,846 | 167 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,612,666 | 9 |
| 7 | [@FT](https://x.com/FT) | 7,152,391 | 38 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,278,920 | 25 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,359,353 | 22 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,730,434 | 3 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,659,863 | 23 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,466,380 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,345,713 | 17 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,447,574 | 4 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,440,234 | 57 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,168,926 | 8 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,058,374 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,824,070 | 13 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,630,534 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,590,747 | 3 |
| 21 | [@chamath](https://x.com/chamath) | 2,543,412 | 0 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,450,529 | 3 |
| 23 | [@BW](https://x.com/BW) | 2,287,878 | 2 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,101 | 15 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,760 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,143,360 | 1 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,096,277 | 2 |
| 28 | [@markets](https://x.com/markets) | 2,042,764 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,995,929 | 1 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,814,729 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,810,383 | 3 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,392 | 10 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,730,245 | 3 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,704,843 | 0 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,572 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,655,751 | 18 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,621,393 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,555,671 | 13 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,525,675 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,482,443 | 10 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,393,024 | 2 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,539 | 3 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,381,759 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,291,498 | 1 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,239,208 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,685 | 48 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,202,381 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,200,302 | 1 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,120 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,179,684 | 15 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,171,927 | 0 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,171,511 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,165,134 | 9 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,128 | 1 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,321 | 1 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,124,833 | 3 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,450 | 22 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,643 | 6 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,100 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,071,395 | 0 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,277 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,039,937 | 45 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,020,228 | 1 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 967,554 | 6 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,125 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 934,866 | 3 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 919,238 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 918,158 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 899,793 | 2 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 897,449 | 0 |
| 71 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,466 | 8 |
| 72 | [@charliebilello](https://x.com/charliebilello) | 880,418 | 0 |
| 73 | [@axios](https://x.com/axios) | 870,781 | 14 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 866,446 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 864,608 | 24 |
| 76 | [@Citi](https://x.com/Citi) | 852,371 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,563 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,608 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 837,444 | 1 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,085 | 2 |
| 81 | [@bgurley](https://x.com/bgurley) | 817,107 | 2 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,465 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 807,577 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,678 | 0 |
| 85 | [@biancoresearch](https://x.com/biancoresearch) | 790,775 | 2 |
| 86 | [@morganhousel](https://x.com/morganhousel) | 786,138 | 0 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,672 | 0 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,647 | 13 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 763,801 | 0 |
| 90 | [@CNBCnow](https://x.com/CNBCnow) | 749,840 | 0 |
| 91 | [@Nouriel](https://x.com/Nouriel) | 747,483 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,172 | 13 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,643 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,154 | 8 |
| 95 | [@fundstrat](https://x.com/fundstrat) | 672,965 | 3 |
| 96 | [@amitisinvesting](https://x.com/amitisinvesting) | 672,890 | 2 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 650,908 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,655 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,796 | 1 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,841 | 1 |
