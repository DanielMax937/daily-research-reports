# 美股 Twitter 观点日报 · 2026-12-28

美东周一现金还没开。抓取结束时是美东周一清晨，上周四现金已经收过，周五圣诞和周末都休市。能分开引用的是：周日晚间期货开出后的几套跌幅、芯片出口法案从不签字改成不签署但让它生效、周一凌晨美国对古巴的打击、英伟达和芯片股的盘前跌幅、原油和黄金的几套周一报价，以及本周还没公布的数据和拍卖。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2026-12-28**。触发时刻约 10:02 UTC。时间线写到 **约 10:35 UTC（北京时间 18:35，美东周一 5:35）**。美国夏令时已经结束。观察窗口从上一份写明的 **2026-12-27 10:32 UTC** 接到这次结束。它覆盖美东周日白天、周日 18:00 期货重开、周日夜里，以及周一现金开盘以前。周一现金要到美东 9:30 才开。不要把周一期货或盘前写成周一已经开盘，也不要把上周四收盘写成周一的新收盘。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次可读。数字 id 路径 `/2/profile/id:{id}/statuses?with_replies=1&count=20` 开始探测时是 500，这次没有改走它。必须带浏览器 User-Agent，并加 `?_={ns}`。结果键是 `results`。空的 404 或 500 要原请求重试，不能当成这个账号已经发完。分页参数是 URL 编码的 `cursor`。时间线不是严格倒序，连续两页的最新帖都早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503，不能当成全站讨论。`/2/trends` 和美国地区 `id=23424977` 开始是 Western Hemisphere、Cuba、Havana、Austin reaves、EE. UU、Versailles。结束时两边都是 EEUU、Pickens、Havana、gerard gallant、Trump and Hegseth、Llora。见文末。
- 路透第一次停在窗口内，原创 52 条是下限。补抓后读穿，原创 **187** 条。彭博商业第一次停在窗口内，原创 40 条是下限。补抓后读穿，原创 **123** 条。经济学人 107 条、零对冲 63 条、The Street 49 条、南华早报 44 条、金融时报 43 条、Investing.com 34 条、《华尔街日报》29 条、财富 29 条、DeItaone 25 条、Business Insider 24 条、福布斯 21 条、StockMKTNewz 20 条、CNBC 15 条、unusual_whales 15 条、Kobeissi 15 条、MarketWatch 11 条、FinancialJuice 10 条，都读穿窗口。First Squawk 线外补抓后读穿，原创 **152** 条。LiveSquawk 线外窗口内原创 0，可见时间线最新原创停在 12 月 26 日。德意志银行时间线仍是 500，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。BBC Business 可见时间线最新帖仍在 2024 年。沃伦·巴菲特这次时间线返回空结果，0 不是确认沉默。Cathie Wood、高盛、美联储、Liz Ann Sonders、Cramer 的可见时间线最新帖都早于窗口，或窗口内没有原创。Michael Burry 本人这个窗口有 2 条原创，都不是美股点位。Bill Ackman 窗口内 3 条，其中 1 条写古巴。hmeisler 资料页是停用。JoeWeisenthal、BloombergMarkets 的资料页重试后仍是 404。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和名次都和 12-27 相同，没有对调。截止仍是 Eric Balchunas（623,862）。Morning Brew（595,079）仍在其下。Barchart（591,036）仍在线外。线外 `@garyblack00`（589,507）仍在 `@opinion`（588,749）前面。First Squawk（585,896）仍在线外。Cboe（578,330）更低。排序不代表预测准确度。60 个前 100 账号在窗口内有原创。

## 周一现金还没开，期货和盘前有几套跌幅

上一份留下的周四收盘继续分开，这个窗口没有改写成新的现金收盘。First Squawk 周四非官方收盘仍是标普 7,426.32、纳斯达克综合指数 25,175.44、道指 50,491.62。综述仍是标普 +0.7%、道指 +0.9%、纳斯达克 100 +0.5%。这些都不是周一的新价格。线外 RedDog 周日简报把标普周四收盘写成 7,430.93，把 SPY 写成 740.23、QQQ 写成 680.84、SMH 写成 448.65：[周末简报](https://x.com/RedDogT3/status/2137168576226132285)。7,430.93 是 RedDog 的写法，不要拿它改上一份 First Squawk 的 7,426.32。

期货按时间留下。StockMKTNewz 周日 23:11 UTC：股指期货回来了，离重新开市更近：[期货回来](https://x.com/StockMKTNewz/status/2137325460660879392)。CNBC 周日 23:10 UTC：股指期货在 2026 年最后一个交易周前几乎没动。链接标题没有百分比：[几乎没动](https://x.com/CNBC/status/2137325360651936211)。Kobeissi 周日 23:33 UTC：期货开盘下跌，标普 -0.3%、纳斯达克 100 -0.4%、道指 -0.3%、罗素 2000 -0.2%、VIX 期货 +1.5%。他把下跌写成投资者对美古紧张的反应：[开盘下跌](https://x.com/KobeissiLetter/status/2137331143741411639)。Investing.com 周一 00:05 UTC：周日夜盘期货下跌，投资者为 2026 年最后一周做准备，帖面没有百分比：[夜盘下跌](https://x.com/Investingcom/status/2137339195807195454)。“几乎没动”和开盘 -0.3% 按帖留下。Kobeissi 的古巴紧张是周日夜里的写法，当时打击还没有发生。

周一清晨继续分开。First Squawk 周一 00:34 UTC：亚洲股市和美国股指期货下跌，标普期货 -0.3%，纳斯达克 100 期货 -0.5%，KOSPI -1.2%。同一帖写油价跌 1% 到 89.90 美元，黄金滑到 3,624 美元，比特币在 49,200 附近，10 年期收益率回到 5.02%：[亚洲和期货](https://x.com/FirstSquawk/status/2137346375453196704)。89.90、3,624、49,200、5.02% 是这一帖的综述，不是结算。First Squawk 周一 07:17 UTC：纳斯达克 100 期货继续下滑，现在跌 1%：[纳指期货 -1%](https://x.com/FirstSquawk/status/2137447808366199100)。Investing.com 周一 07:44 UTC：纳斯达克 100 期货跌超 1%：[跌超 1%](https://x.com/Investingcom/status/2137454728476832115)。First Squawk 周一 08:35 UTC：标普电子盘期货 -0.5%，纳斯达克 100 期货 -1.1%，道指期货 -0.2%：[08:35 期货](https://x.com/FirstSquawk/status/2137467344863858849)。DeItaone 周一 09:02 UTC：标普电子盘期货 -0.5%，纳斯达克 100 期货 -1%，道指期货 -0.3%：[09:02 期货](https://x.com/DeItaone/status/2137474353302491491)。-1% 和 -1.1%、道指 -0.2% 和 -0.3%，按帖留下。

线外 RedDog 周一 10:05 UTC：美东 2:40 标普期货 -0.6%、纳斯达克 100 期货 -1.2%、道指期货 -0.2%。美东 4:39 盘前 SPY 735.95（-0.58%）、QQQ 673.22（-1.12%）、SMH 438.41（-2.28%），对照的是 12 月 24 日收盘。同一帖写 NVDA 盘前 -3.00% 到 137.57，INTC -3.08% 到 55.31：[周一早报](https://x.com/RedDogT3/status/2137490063093076401)。周一 10:12 UTC：标普期货 -40 点，此前连续七个交易日上涨，进入 741 阻力区。他说周四收盘已经卖掉一半 BOS 仓位并加了几笔对冲。接下来看 SPY 能不能守住 733.50：[期货 -40](https://x.com/RedDogT3/status/2137491887661498502)。-0.6%、-40 点、735.95、137.57，都是盘前或期货，不是周一现金收盘。First Squawk 周一 07:33 UTC：英伟达隔夜交易跌 3.5%，帖面没有美元价格：[隔夜 -3.5%](https://x.com/FirstSquawk/status/2137451755734725117)。-3.5% 和 RedDog 的 -3.00%、137.57 按帖留下。First Squawk 周一 09:14 UTC：盘前美国芯片股因人工智能芯片法案下跌，帖面没有点名，也没有百分比：[盘前芯片](https://x.com/FirstSquawk/status/2137477398560149583)。

亚洲按帖留下。《华尔街日报》市场账号周一 00:33 UTC：日经下跌 0.3%，投资者在权衡美国芯片出口立法：[日经 -0.3%](https://x.com/WSJmarkets/status/2137346177024573592)。Investing.com 周一 10:03 UTC：亚太市场本周开局多数下跌，韩国股市跌 2%，帖面没有其他点位：[韩国 -2%](https://x.com/Investingcom/status/2137489594002071910)。RedDog 早报写 KOSPI -1.6%、恒生 -1.0%、日经 -0.4%、上证 -0.1%。First Squawk 00:34 的 KOSPI -1.2% 和 RedDog 的 -1.6%、Investing.com 的韩国 -2%，按时间留下。这些都不是美股价格。

位置按帖留下。Kobeissi 周日 20:15 UTC：标普成分股站上 50 日均线的比例上周升 10 个百分点，到 52%，12 月 10 日以来最高。站上 200 日均线的比例升到 58%。他说标普本身自 10 月 29 日以来第一次同时收回 50 日和 200 日均线：[宽度改善](https://x.com/KobeissiLetter/status/2137281110853706169)。线外 Barchart 周一 01:14 UTC：SPY 重新站上 200 日均线：[站上 200 日](https://x.com/Barchart/status/2137356588629258569)。周一 05:05 UTC：SPY 最早可能在周二出现死亡交叉。上一次对应 2025 年 4 月的底部：[死亡交叉](https://x.com/Barchart/status/2137414693375349041)。零对冲周日 20:25 UTC：这种死亡交叉形态 1950 年以来只出现过 4 次，上一次在 1999 年，并给出周一要看的位置。帖面没有写出那些位置：[死亡交叉位置](https://x.com/zerohedge/status/2137283672671723546)。没有数字的位置帖，不补点位。线外 Keith 周一 10:04 UTC：罗素和纳斯达克距离周期高点仍分别低 12% 和 9%：[距高点](https://x.com/KeithMcCullough/status/2137489840576811195)。-12% 和 -9% 是他的周期写法，不是周一跌幅。

## 芯片法案改成不签署但让它生效，中国说实施后会采取措施

出口管制按帖留下。上一份写到样本账号没有重发“将签署”，也没有发出已经签字的帖。这个窗口改了。First Squawk 周日 21:50 UTC：特朗普说他不会签署 2026 年出口管制现代化法案，称它没有必要，并警告会严重伤害美中关系：[不会签署](https://x.com/FirstSquawk/status/2137305036053233717)。FinancialJuice 周日 21:32 UTC：特朗普说他会让这项他认为有问题的法案推进，但不会签字：[让它推进](https://x.com/financialjuice/status/2137300701089030395)。DeItaone 周日 22:25 UTC：特朗普让芯片出口管制法案在没有他签字的情况下成为法律。路透口径是他不会签字也不会否决。法案加强先进人工智能芯片和半导体设备限制，直接影响英伟达和 ASML：[不签字生效](https://x.com/DeItaone/status/2137313884809687509)。Investing.com 周日 22:23 UTC 写同一句：[Investing.com 不签字](https://x.com/Investingcom/status/2137313434785972567)。CNBC 周日 22:43 UTC 写同一句：[CNBC 不签字](https://x.com/CNBC/status/2137318561701839026)。线外 amit 周日 21:32 UTC：这不是否决，但不签字让特朗普可以公开和这项立法以及任何中国报复保持距离，即使它成为法律：[不是否决](https://x.com/amitisinvesting/status/2137300678070489111)。“不会签署”、“让它推进”、“不会否决”、“1 月 1 日生效”，按帖留下。RedDog 早报写管制 1 月 1 日生效。抓取结束时没有找到已经正式生效的执行帖。不要把“让它成为法律”写成周一已经开始执行。

白宫和中国反应按帖留下。DeItaone 周日 18:47 UTC：白宫警告芯片法案使中国攻打台湾变得不可避免，来源是 Axios：[台湾不可避免](https://x.com/DeItaone/status/2137259054007542177)。《华尔街日报》周日 21:53 UTC：特朗普警告国会通过芯片法案后，中国入侵台湾“不可避免”：[WSJ 台湾](https://x.com/WSJ/status/2137305994057207885)。这是法案推进前后的警告句，不要写成打击已经发生。First Squawk 周一 07:16 UTC：毛说美国芯片法案违背习近平和特朗普之间的理解：[违背理解](https://x.com/FirstSquawk/status/2137447569966178736)。周一 07:18 UTC：中国说如果芯片法案实施，将采取措施：[采取措施](https://x.com/FirstSquawk/status/2137447961860984933)。“如果实施”按帖留下。不要把它写成稀土禁令已经执行。彭博商业周一 10:21 UTC：谷物期货大跌，因为限制中国获取先进芯片的美国立法可能威胁两国农产品贸易：[谷物下跌](https://x.com/business/status/2137494029768012278)。帖面没有跌幅。

其他芯片句子按帖留下。路透周一 07:00 UTC：新加坡检方起诉 Megaspeed，案件与英伟达芯片有关：[Megaspeed](https://x.com/Reuters/status/2137443523343327580)。CNBC 周一 07:00 UTC：新加坡指控这家前英伟达客户合谋转移 576 台服务器，价值 1.6184 亿美元：[576 台](https://x.com/CNBC/status/2137443447892017608)。The Information 周日 16:00 UTC 再次写出官员调查戴尔出售的英伟达服务器是否被转运到中国，并写还查了技嘉和华硕：[服务器转运](https://x.com/theinformation/status/2137216989022048605)。这是上一份已经引用过的调查句，这个窗口是重发。DeItaone 周日 12:21 UTC：SK 海力士提前量产 8 层、32GB 的 HBM4E，功耗比 HBM4 好 20% 以上：[HBM4E](https://x.com/DeItaone/status/2137161877754949873)。DeItaone 周一 10:18 UTC：英伟达重组系统级测试团队，因为人工智能 GPU 更复杂，帖面没有股价：[测试团队](https://x.com/DeItaone/status/2137493316925038925)。The Street 周一 02:00 UTC：英伟达接下来可能怎样。链接标题写英伟达最大多头重置 2027 年目标价，帖面没有数字：[目标价重置](https://x.com/TheStreet/status/2137368004199383321)。没有数字的目标价帖，不补点位。TrendSpider 周日 23:00 UTC：英伟达 27 年历史里，1 月收涨的比例只有 41%，是全年最差月份：[1 月 41%](https://x.com/TrendSpider/status/2137322645238747369)。41% 是季节统计，不是周一跌幅。

## 美国打击古巴之后，期货跌幅和避险句子要分开

古巴按时间留下。周日仍是警告。路透周日 19:20 UTC：美国民主党人和部分共和党人警告特朗普不要打击古巴：[警告打击](https://x.com/Reuters/status/2137267315796230479)。First Squawk 周日 21:04 UTC：特朗普说古巴在造无人机和导弹，拒绝讨论可能的军事行动，并说美国有机会“解放古巴”：[拒绝讨论](https://x.com/FirstSquawk/status/2137293444347576741)。RedDog 周日简报写古巴噪音升高，但股市并不在意，很大程度上因为没有能源供应风险。这是打击前的句子。

打击按帖留下。First Squawk 周一 07:13 UTC：特朗普说美军和南方司令部对古巴发动了精确打击：[精确打击](https://x.com/FirstSquawk/status/2137446889725612452)。同一分钟：摧毁了哈瓦那港的军事设施和海军造船厂：[造船厂](https://x.com/FirstSquawk/status/2137446934361370719)。随后：如果古巴对美国有任何进攻动作，将遭到更强大、更严厉的打击：[更严厉打击](https://x.com/FirstSquawk/status/2137446982503567543)。DeItaone 周一 08:59 UTC：路透口径是精确打击哈瓦那军事目标，国防部长 Hegseth 说 F-35 打击了军事设施和海军造船厂：[F-35](https://x.com/DeItaone/status/2137473400448704667)。First Squawk 周一 07:26 UTC：哈瓦那四处仓库被击中，空袭美东凌晨 2 点开始：[四处仓库](https://x.com/FirstSquawk/status/2137450123336794340)。Fox Business 周一 08:51 UTC：特朗普告诉 Fox，美军战机向古巴投下 32 枚精确制导炸弹，全部命中，没有遇到古巴军方抵抗：[32 枚炸弹](https://x.com/FoxBusiness/status/2137471498809999682)。“军事设施和造船厂”、“四处仓库”、“32 枚炸弹”，按帖留下。

后续口径也分开。First Squawk 周一 07:32 UTC：CBS 报道有限行动之后没有进一步打击计划：[没有进一步打击](https://x.com/FirstSquawk/status/2137451586653913414)。周一 08:38 UTC：《华尔街日报》报道特朗普说美国“不寻求”再次打击古巴：[不寻求再打](https://x.com/FirstSquawk/status/2137468165068320834)。周一 08:49 UTC：打击不包括地面部队：[没有地面部队](https://x.com/FirstSquawk/status/2137471070395621756)。周一 09:05 UTC：特朗普告诉 Politico，美国准备和古巴谈判：[准备谈判](https://x.com/FirstSquawk/status/2137475127298392175)。DeItaone 周一 08:45 UTC：特朗普警告如果古巴报复，美国姿态可能改变：[报复则改变](https://x.com/DeItaone/status/2137469961983635805)。古巴外交部周一 10:24 UTC：美国攻击是无理侵略，古巴不构成威胁：[古巴谴责](https://x.com/FirstSquawk/status/2137494906759479389)。周一 10:29 UTC：古巴说美国攻击是无理侵略：[10:29 谴责](https://x.com/FirstSquawk/status/2137496154036371538)。“没有进一步打击”、“不寻求再打”、“准备谈判”、“更严厉打击”，按帖留下。不要收成打击已经结束，也不要收成战争已经扩大。

市场反应按帖留下。First Squawk 周一 07:15 UTC：美元在美国打击古巴后进一步上涨，帖面没有点位：[美元上涨](https://x.com/FirstSquawk/status/2137447395843821725)。Investing.com 周一 09:46 UTC：美元继续上涨，并创 52 周新高：[52 周新高](https://x.com/Investingcom/status/2137485360653307955)。彭博商业周一 08:48 UTC：稀薄交易里美元继续上涨，古巴空袭推动避险需求：[避险美元](https://x.com/business/status/2137470623026741428)。《华尔街日报》市场账号周一 09:33 UTC：特朗普说美国打击古巴之后，股指期货下跌，帖面没有百分比：[期货下跌标题](https://x.com/WSJmarkets/status/2137482038491967994)。彭博商业周一 09:51 UTC：美国股指期货下跌，原因同时包括特朗普不阻止芯片立法，以及美国空袭古巴：[期货下跌双因](https://x.com/business/status/2137486479160950963)。RedDog 把古巴打击写成延长了隔夜芯片出口带来的跌幅。这些都不是现金收盘。

## 油价、黄金、比特币和利率的几套周一写法

原油按时间留下。上一份的周四结算继续分开：WTI 80.93，布伦特 90.80。这个窗口没有找到新的官方结算帖。周日夜里和周一清晨是期货或现货报价。

《华尔街日报》市场账号周日 23:57 UTC：假期清淡交易里油价下跌，但中东紧张可能提供支撑，帖面没有价格：[假期油价下跌](https://x.com/WSJmarkets/status/2137337111208501432)。First Squawk 周一 00:04 UTC：布伦特跌 1% 到 89.89 美元，WTI 跌 0.9% 到 80.24 美元。交易员保持谨慎，尽管油轮袭击仍在继续，霍尔木兹紧张仍在。伊朗拒绝在条件未满足前重开霍尔木兹，同时 2027 年全球原油过剩预期限制了涨幅：[00:04 油价](https://x.com/FirstSquawk/status/2137338751135404217)。路透周一 05:30 UTC：美国寻求与伊朗直接谈判，降低中东紧张，油价下跌，帖面没有价格：[谈判降油价](https://x.com/Reuters/status/2137420833530228750)。打击之后，First Squawk 周一 07:52 UTC：美国原油期货涨 1% 到每桶 81.79 美元：[WTI 81.79](https://x.com/FirstSquawk/status/2137456534124925256)。《华尔街日报》市场账号周一 09:20 UTC：特朗普说美国打击古巴之后油价上涨，帖面没有价格：[古巴后油价上涨](https://x.com/WSJmarkets/status/2137478768750887417)。路透周一 09:35 UTC：布伦特期货小幅走低，美伊谈判希望抵消了油轮袭击，帖面没有价格：[布伦特小幅走低](https://x.com/Reuters/status/2137482452826271790)。RedDog 早报写周一早盘布伦特靠近 90.77、WTI 靠近 81.14，对照仍是周四结算 90.80 和 80.93。89.89、80.24、81.79、90.77、81.14，按帖留下。不要把 81.79 写成新的结算，也不要把路透的“小幅走低”和 First Squawk 的“涨 1%”收成同一个方向。

船讯和伊朗按帖留下。First Squawk 周日 15:37 UTC：英国海上贸易行动办公室说，一艘油轮在沙特朱拜勒东北约 69 海里处被不明抛射物击中，机舱起火，船员安全：[朱拜勒油轮](https://x.com/FirstSquawk/status/2137211359876256091)。First Squawk 周日 22:04 UTC：以色列打死真主党军事负责人，胡塞武装袭击沙特，两艘油轮遇袭，地区安全担忧上升：[两艘油轮](https://x.com/FirstSquawk/status/2137308618458624054)。“一艘朱拜勒附近”和“两艘油轮”按帖留下，不要加成一个总数，也不要和上一份霍尔木兹的四艘、两艘相加。DeItaone 周一 08:44 UTC：伊朗国家电视台援引安全官员说，如果伊朗的七项条件得到满足，谈判将开始，霍尔木兹海峡将重开：[七项条件](https://x.com/DeItaone/status/2137469609200714005)。First Squawk 周一 07:38 UTC：伊朗外长说要求很清楚，条件不满足就不会和美国谈判：[条件不满足不谈](https://x.com/FirstSquawk/status/2137453040366244018)。“将重开”是条件句，不是海峡已经重开。Hanke 这个窗口没有重写霍尔木兹功能上关闭。

黄金按帖留下。First Squawk 周一 00:34 UTC 综述写黄金滑到 3,624 美元。周一 02:33 UTC：现货黄金跌近 1%，到每盎司 3,604.13 美元：[现货 3,604.13](https://x.com/FirstSquawk/status/2137376462797975759)。路透周一 06:30 UTC：黄金下跌 1%，美联储加息押注和坚挺美元施压，帖面没有价格：[黄金跌 1%](https://x.com/Reuters/status/2137435950934356126)。《华尔街日报》市场账号周一 02:55 UTC：黄金下跌，因为市场预期还会加息，帖面没有价格：[加息预期](https://x.com/WSJmarkets/status/2137381801299493172)。线外 Keith 周日 18:31 UTC：黄金和白银上周再次下跌，过去三个月趋势跌幅分别到 -15% 和 -33%：[三个月跌幅](https://x.com/KeithMcCullough/status/2137255096882798796)。周一 10:11 UTC：做多美元、做空黄金的组合假期里继续赚钱：[多美元空黄金](https://x.com/KeithMcCullough/status/2137491640646586833)。3,624 和 3,604.13 按时间留下。上一份周四的 3,639.41 不要被这些周一报价改写。-15% 是三个月路径，不是周一跌幅。

比特币按帖留下。First Squawk 周一 00:34 UTC 综述写比特币在 49,200 附近。彭博商业周一 07:03 UTC：比特币没能守住 50,000 美元，周一和股票一起下跌，芯片出口限制前景压制风险偏好：[没守住 5 万](https://x.com/business/status/2137444199272243215)。49,200 和“没守住 50,000”按帖留下。上一份比特币回到 50,000、以及 12 月有望下跌 17%，这个窗口不要改写成同一个收盘价。Hanke 周日 14:00 UTC：比特币是没有基本价值的高度投机资产：[零基本价值](https://x.com/steve_hanke/status/2137186746076975411)。这是他的判断，不是价格。

利率按帖留下。First Squawk 周一 00:34 UTC：10 年期收益率回到 5.02%，仍在 5% 上方，等待周三美联储纪要。CNBC 周一 09:42 UTC：交易员假期归来后，国债收益率小幅走低，帖面没有点位：[收益率小幅走低](https://x.com/CNBC/status/2137484406860169268)。RedDog 早报写 10 年期隔夜回落约 1 个基点到 5.02%，并写 1 月加息定价 85%。85% 是 RedDog 引用的定价，样本里没有美联储自己的帖。特朗普周日把美联储写成美国最大、最危险的敌人，并要求拥有全球最低利率。Kobeissi 周日 21:28 UTC 转述了这句：[美联储是敌人](https://x.com/KobeissiLetter/status/2137299651623878771)。Nick Timiraos 周日 22:06 UTC 也转述了同一句：[Nick 转述](https://x.com/NickTimiraos/status/2137309178624397707)。CNBC 周一 04:00 UTC 写同一句，并提到更低利率：[CNBC 转述](https://x.com/CNBC/status/2137398149165556066)。这是利率立场，不是已经发生的降息。

## 本周日历、资金流和被点名的其他名字

日历按帖留下。Kobeissi 周日 16:09 UTC：本周有周二 API 原油库存、周三芝加哥 PMI、周三 EIA 原油库存、周三美联储纪要、周四初请，周五休市：[本周事件](https://x.com/KobeissiLetter/status/2137219289614602551)。Investing.com 周日 15:05 UTC：周一商品贸易差额、周二房价指数、周三芝加哥 PMI、周三 FOMC 纪要、周四初请、周五元旦：[Investing 日历](https://x.com/Investingcom/status/2137203189816467802)。周日 16:00 UTC：本周没有美联储讲话：[没有讲话](https://x.com/Investingcom/status/2137216943429951813)。周日 17:00 UTC：本周没有重大财报：[没有财报](https://x.com/Investingcom/status/2137232037476176314)。StockMKTNewz 周日 19:40 UTC：本周没有大型公司发财报：[零大型财报](https://x.com/StockMKTNewz/status/2137272477361320054)。周日 21:42 UTC：周四是 2026 年最后一个交易日，周五元旦休市：[周四收官](https://x.com/StockMKTNewz/status/2137303067100103052)。线外 WOLF 周日 14:05 UTC：2026 年税务亏损收割只剩 4 个交易日：[只剩 4 天](https://x.com/WOLF_Financial/status/2137188023465025941)。RedDog 早报还写周一 8:30 商品贸易、10:30 达拉斯联储、11:30 两年期 690 亿美元、13:00 五年期 700 亿美元。抓取结束时这些周一数据都还没有结果帖。不要把日历写成已经公布。

资金和季节性按帖留下。DeItaone 周一 10:15 UTC：截至 12 月 23 日当周，美国股票基金流入 344.5 亿美元，11 月 18 日以来最大单周流入。大盘基金流入 561.9 亿美元，小盘和中盘分别流出 71.5 亿和 20 亿美元。科技基金流出 59.8 亿美元：[基金流入](https://x.com/DeItaone/status/2137492729361834412)。这是截至上周三的周度统计，不是周一流向。Investing.com 周日 22:55 UTC：2026 年至今道指 +5.1%、标普 +8.5%、纳斯达克 +8.3%、纳斯达克 100 +10.9%、罗素 2000 +8.8%、VIX -0.8%：[年內涨幅](https://x.com/Investingcom/status/2137321510507249712)。这些是年內统计。Kobeissi 周日 17:12 UTC：1928 年以来标普 1 月平均上涨 1.2%，过去四年 1 月都收涨，包括 2026 年 1 月 +1.4%：[1 月季节性](https://x.com/KobeissiLetter/status/2137235057404244102)。unusual_whales 周日 21:01 UTC 列出各大银行 2026 年标普目标：德意志银行 8,000、摩根士丹利 7,800、瑞银 7,700、高盛 7,600、摩根大通 7,500、巴克莱 7,400、法兴 7,300、美银 7,100。帖面写这些目标都高于指数现在的位置：[银行目标](https://x.com/unusual_whales/status/2137292687388909899)。上一份周四非官方收盘是 7,426.32。巴克莱 7,400、法兴 7,300、美银 7,100 低于这个点位。按帖留下名单，不要改写成所有目标都还在现价上方。MarketWatch 周日 14:27 UTC：圣诞老人行情会不会连续第四年缺席，帖面没有点位：[圣诞老人缺席](https://x.com/MarketWatch/status/2137193568846360625)。StockMKTNewz 周日 15:42 UTC：Tom Lee 认为这次调整更接近结束：[调整近尾声](https://x.com/StockMKTNewz/status/2137212581593116851)。这是转述，fundstrat 本号这个窗口没有写点位。

其他被点名的名字按帖留下。The Information 周日 15:30 UTC：OpenAI 面临微软、甲骨文、亚马逊等合同带来的 900 亿美元算力账单，上市可能最早在明年春天：[900 亿算力](https://x.com/theinformation/status/2137209400246837293)。First Squawk 周一 05:04 UTC：金融时报称 OpenAI 收入增长放缓，没有达到自己的四季度目标：[收入放缓](https://x.com/FirstSquawk/status/2137414343428022648)。金融时报周一 08:00 UTC：马斯克能否证明 SpaceX 1.8 万亿美元估值：[1.8 万亿](https://x.com/FT/status/2137458711945793883)。彭博商业周日 18:00 UTC 的旧文标题写 SpaceX 2 万亿美元估值取决于 Starship：[2 万亿旧文](https://x.com/business/status/2137247185129361887)。1.8 万亿和 2 万亿按帖留下。The Street 周一 08:00 UTC：特斯拉在截止日期前向私人买家交付了 29,990 美元的 Cybercab：[Cybercab 交付](https://x.com/TheStreet/status/2137458590055051442)。Sawyer 周日写 Cybercab 体验改变了一些空头。Brian Feroldi 周日 15:00 UTC：Rocket Lab 在 56 美元是好生意、估值差：[RKLB 56](https://x.com/BrianFeroldi/status/2137201852832006587)。周日 21:35 UTC：联合健康在 350 美元是普通生意、估值偏好：[UNH 350](https://x.com/BrianFeroldi/status/2137301243726901328)。56 和 350 是他引用的价格。线外 RedDog 周日 18:21 UTC：特斯拉五年杯柄形态是真的，他会把它放进 2027 年观察名单，并愿意加仓：[特斯拉杯柄](https://x.com/RedDogT3/status/2137252640031736279)。The Street 周日 21:30 UTC：摩根士丹利在 SpaceX 里程碑后维持目标价，帖面没有数字：[大摩维持](https://x.com/TheStreet/status/2137300040515207285)。The Information 周日 19:30 UTC 再次写评级机构对 SpaceX 一笔 440 亿美元英伟达芯片交易看法不一：[440 亿芯片交易](https://x.com/theinformation/status/2137269796425076937)。unusual_whales 周一 00:01 UTC：美国住宅建筑商信心降到 15 年低点，近一半建筑商在降价：[建筑商信心](https://x.com/unusual_whales/status/2137337985976942642)。线外 Barchart 周日 22:51 UTC：Lennar 将连续第三年收跌：[Lennar](https://x.com/Barchart/status/2137320432290148627)。

## 要盯住的五件事

1. **周一现金还没开。** 能引用的最近现金收盘仍是上一份 First Squawk 周四非官方 7,426.32 / 25,175.44 / 50,491.62。RedDog 的 7,430.93 分开留。周日开盘期货 Kobeissi 写 -0.3% / -0.4% / -0.3%。周一 08:35 UTC First Squawk 写 -0.5% / -1.1% / -0.2%。RedDog 盘前 SPY 735.95、QQQ 673.22、SMH 438.41。这些都不是周一收盘。
2. **芯片法案已经从“将签署”改成“不签署但让它生效”。** 特朗普不会签字，也不会否决。RedDog 写 1 月 1 日生效。中国说实施后会采取措施。盘前芯片股下跌，英伟达隔夜 -3.5%，RedDog 写 NVDA 137.57。不要把生效日写成周一已经执行。
3. **古巴打击发生在周一凌晨。** 特朗普写精确打击哈瓦那军事设施和造船厂。CBS 写没有进一步打击计划。《华尔街日报》写不寻求再打。古巴谴责侵略。美元上涨，期货标题继续下跌。不要把有限打击写成战争已经扩大，也不要把“准备谈判”写成已经停火。
4. **油价几套报价没有收成一个方向。** 00:04 UTC 布伦特 89.89、WTI 80.24。打击后 WTI 期货 81.79。路透随后写布伦特小幅走低。伊朗说七项条件满足后霍尔木兹将重开，这不是已经重开。朱拜勒一艘和“两艘油轮”不要加成一个总数。
5. **黄金、比特币和本周日历还要分开看。** 现货黄金 3,604.13。比特币没守住 50,000，综述另有 49,200。10 年期 5.02%。本周没有大型财报，周三有美联储纪要，周四是 2026 年最后一个交易日。周一 8:30 的商品贸易和下午的国债拍卖，抓取结束时都还没有结果。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周一现金未开。期货、盘前、年度统计都不是新的收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 仍是周四收盘 | 标普、纳指、道指 | 这个窗口没有新的现金收盘。上一份非官方 7,426.32 / 25,175.44 / 50,491.62 不改写 | [亚洲和期货](https://x.com/FirstSquawk/status/2137346375453196704) |
| 另一套周四点位，线外 | 标普、SPY、QQQ | RedDog 写标普周四收 7,430.93，SPY 740.23，QQQ 680.84 | [周末简报](https://x.com/RedDogT3/status/2137168576226132285) |
| 周日开盘期货 | 标普、纳指 100、道指 | Kobeissi 写 -0.3% / -0.4% / -0.3%。CNBC 标题写几乎没动 | [开盘下跌](https://x.com/KobeissiLetter/status/2137331143741411639) |
| 周一清晨期货 | 标普、纳指 100、道指 | 08:35 UTC 是 -0.5% / -1.1% / -0.2%。09:02 的道指是 -0.3% | [08:35 期货](https://x.com/FirstSquawk/status/2137467344863858849) |
| 盘前，线外 | SPY、QQQ、SMH | 735.95 / 673.22 / 438.41。SPY 要看 733.50 | [周一早报](https://x.com/RedDogT3/status/2137490063093076401) |
| 盘前，线外 | NVDA、INTC | NVDA -3.00% 到 137.57。INTC -3.08% 到 55.31。隔夜另有 -3.5% | [隔夜 -3.5%](https://x.com/FirstSquawk/status/2137451755734725117) |
| 法案生效写法 | 芯片出口 | 不签署、不否决、让它成为法律。中国说实施后采取措施 | [不签字生效](https://x.com/DeItaone/status/2137313884809687509) |
| 打击 | 古巴 | 精确打击哈瓦那军事设施和造船厂。没有地面部队。古巴谴责 | [精确打击](https://x.com/FirstSquawk/status/2137446889725612452) |
| 亚洲 | 日经、韩国 | 日经 -0.3%。韩国另有 -2% 和 KOSPI -1.2% / -1.6% | [日经 -0.3%](https://x.com/WSJmarkets/status/2137346177024573592) |
| 位置 | SPY、标普宽度 | 站上 200 日。死亡交叉最早可能周二。50 日宽度 52% | [死亡交叉](https://x.com/Barchart/status/2137414693375349041) |
| 原油 | WTI、布伦特 | 00:04 是 80.24 / 89.89。打击后 WTI 期货 81.79。不是新结算 | [WTI 81.79](https://x.com/FirstSquawk/status/2137456534124925256) |
| 条件句 | 霍尔木兹 | 七项条件满足后将重开。不是已经重开 | [七项条件](https://x.com/DeItaone/status/2137469609200714005) |
| 现货 | 黄金 | 3,604.13，跌近 1%。综述另有 3,624 | [现货 3,604.13](https://x.com/FirstSquawk/status/2137376462797975759) |
| 关口 | 比特币 | 没守住 50,000。综述另有 49,200 附近 | [没守住 5 万](https://x.com/business/status/2137444199272243215) |
| 收益率 | 10 年期 | 回到 5.02%。CNBC 写收益率小幅走低 | [亚洲和期货](https://x.com/FirstSquawk/status/2137346375453196704) |
| 周度流向 | 股票基金 | 截至 12 月 23 日当周流入 344.5 亿美元。科技基金流出 59.8 亿 | [基金流入](https://x.com/DeItaone/status/2137492729361834412) |
| 目标价名单 | 标普 | 银行 2026 年目标从 7,100 到 8,000。帖面写都高于现价 | [银行目标](https://x.com/unusual_whales/status/2137292687388909899) |
| 估值句子 | RKLB、UNH | Rocket Lab 56 美元估值差。联合健康 350 美元估值偏好 | [RKLB 56](https://x.com/BrianFeroldi/status/2137201852832006587) |
| 交付 | TSLA | 29,990 美元 Cybercab 交给私人买家。RedDog 愿意加仓 | [Cybercab 交付](https://x.com/TheStreet/status/2137458590055051442) |
| 日历 | 本周 | 无大型财报。周三纪要。周四收官。周五休市 | [本周事件](https://x.com/KobeissiLetter/status/2137219289614602551) |

7,426.32 仍是周四非官方收盘。735.95 和 137.57 是盘前。81.79 是打击后的 WTI 期货。3,604.13 是周一现货黄金。5.02% 是 10 年期综述。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周一清晨。现金未开。已经写下来的锚是：没有新的现金收盘；期货和盘前偏软、芯片更弱；芯片法案不签署但让它生效；古巴打击已经发生但后续口径并列；油价几套报价没有收成一个方向。

**7,426.32 会不会被盘前或期货改写，7,430.93 会不会被收成官方收盘。** 触发器是上一份周四收盘、RedDog 的 7,430.93、Kobeissi 的开盘 -0.3%、First Squawk 的 -0.5% / -1.1%、RedDog 的 735.95 和 733.50，仍然分开。它失败的条件，是有人把期货或盘前写成周一现金收盘，或者用 7,430.93 替换 7,426.32。

**不签署会不会被写成法案已经在周一执行，中国“采取措施”会不会被写成报复已经开始。** 触发器是不签字生效、不会否决、1 月 1 日、实施后采取措施、盘前芯片下跌、NVDA 137.57，仍然按帖分开。它失败的条件，是有人把“让它成为法律”写成周一已经执行，或者把“如果实施”写成稀土或农产品报复已经落地。

**有限打击会不会被写成战争扩大，准备谈判会不会被写成已经停火。** 触发器是精确打击、没有进一步打击、不寻求再打、更严厉打击、准备谈判、古巴谴责，仍然并列。它失败的条件，是有人把 32 枚炸弹写成地面战争已经开始，或者把 Politico 的谈判句写成打击已经结束。

**81.79 会不会被写成新结算，七项条件会不会被写成霍尔木兹已经重开。** 触发器是周四结算 80.93 / 90.80、00:04 的 80.24 / 89.89、打击后 81.79、路透的布伦特小幅走低、七项条件，仍然分开。它失败的条件，是有人把 81.79 写成周一结算，把“将重开”写成已经重开，或者把朱拜勒一艘和两艘油轮加成一个总数。

**3,604.13 会不会被写成黄金已经回到上一份周四价，50,000 会不会被写成比特币已经收复。** 触发器是 3,624、3,604.13、黄金跌 1%、49,200、没守住 50,000、10 年期 5.02%，仍然分开。它失败的条件，是有人把 3,604.13 改回 3,639.41，或者把“没守住 50,000”写成已经重新站上 50,000。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照 12 月 28 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周日期货重开、芯片法案口径改变，以及周一凌晨的古巴打击。现金还没有开盘。周一 8:30 的商品贸易、达拉斯联储和两场国债拍卖都在抓取结束之后。

**开盘前只核对五样东西。** 指数是停在“没有新的现金收盘、期货和盘前偏软”，还是有人把 735.95 写成周一收盘。芯片是停在“不签署但让它生效、盘前芯片下跌、NVDA 137.57”，还是被写成周一已经执行或报复已经开始。古巴是停在“有限打击、后续口径并列”，还是被收成战争扩大或已经停火。原油是停在“80.24 之后又有 81.79、布伦特另有小幅走低”，还是被收成一个结算。利率和商品是停在“10 年期 5.02%、黄金 3,604.13、比特币没守住 50,000”，还是被收成一个现价。五样里，现金开盘和 8:30 数据都还没到。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周日夜盘油价 89.89 / 80.24。周一黄金 3,604.13。打击后美元上涨，纳指期货 -1%，WTI 81.79。08:35 期货 -0.5% / -1.1% / -0.2%。英伟达隔夜 -3.5%。盘前芯片股下跌。中国说芯片法案实施后采取措施。
- DeItaone：法案不签字成为法律。白宫警告台湾。09:02 期货 -0.5% / -1% / -0.3%。伊朗七项条件。股票基金上周流入 344.5 亿美元。
- RedDog，线外：周四标普 7,430.93。周一期货 -0.6% / -1.2% / -0.2%。盘前 SPY 735.95，要看 733.50。NVDA 137.57。期货 -40 点后靠近 741 阻力。周四已减仓并加对冲。特斯拉放进 2027 年观察名单。
- Kobeissi：周日开盘期货 -0.3% / -0.4% / -0.3%，VIX 期货 +1.5%。标普宽度改善。本周日历。1 月季节性偏强。特朗普称美联储是敌人。
- StockMKTNewz：期货重开。本周零大型财报。周四收官。Tom Lee 称调整近尾声。特朗普不签署芯片法案。
- Barchart，线外：SPY 站上 200 日。死亡交叉最早可能周二。期货被抛售。Lennar 连续第三年收跌。
- Keith，线外：罗素和纳斯达克距周期高点 -12% 和 -9%。黄金白银三个月 -15% 和 -33%。多美元空黄金继续赚钱。
- Investing.com：年內涨幅。韩国股市 -2%。纳指期货跌超 1%。美元 52 周新高。本周无重大财报、无美联储讲话。
- 《华尔街日报》市场账号：日经 -0.3%。黄金下跌。古巴打击后油价上涨、期货下跌。
- 路透：芯片法案不签字。黄金跌 1%。布伦特随后小幅走低。新加坡起诉 Megaspeed。
- 彭博商业：期货因芯片立法和古巴空袭下跌。比特币没守住 50,000。谷物期货下跌。美元避险上涨。
- CNBC：期货几乎没动是周日标题。特朗普称美联储是敌人。收益率小幅走低。Megaspeed 576 台服务器。
- unusual_whales：银行 2026 年标普目标名单。建筑商信心 15 年低点。特朗普打击哈瓦那。
- WOLF Financial，线外：税务亏损收割只剩 4 个交易日。HBM4E 量产。
- TrendSpider：英伟达 1 月收涨比例 41%。微软估值靠近 2020 和 2022 低点。英特尔在熟悉位置筑底。
- The Street：英伟达目标价标题没有数字。Cybercab 29,990 美元交付。大摩维持 SpaceX 目标价，没有数字。
- The Information：OpenAI 900 亿美元算力账单。服务器转运调查重发。SpaceX 440 亿芯片交易仍有评级分歧。
- Brian Feroldi：Rocket Lab 56 美元估值差。联合健康 350 美元估值偏好。
- amit，线外：不签字不是否决。随后转述古巴打击声明。
- Nick Timiraos，线外：转述特朗普称美联储是最大敌人。
- Hanke：比特币零基本价值。这个窗口没有重写霍尔木兹关闭。
- Burry 本人：两条都不是美股点位。Ackman 写古巴是社会主义的实证，没有点位。El-Erian 两条都是橄榄球。
- 巴菲特、美联储、高盛、Liz Ann、Cathie、Cramer 这个窗口没有原创。德意志银行和 Downtown 时间线失败。LiveSquawk 窗口内 0。

**数据和交易日的顺序。** 12 月 28 日现金开盘前，先看有没有人把 735.95 或期货跌幅写成周一收盘，有没有人把不签署写成法案已经执行，有没有人把古巴打击写成战争已经扩大。8:30 美东的商品贸易差额在开盘前公布。开盘后才看 SPY 能不能守住 RedDog 的 733.50，以及芯片股盘前跌幅会不会收窄。11:30 和 13:00 的两年期、五年期拍卖，以及 10:30 的达拉斯联储，都在开盘之后。周三才有美联储纪要。周四是 2026 年最后一个交易日。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 不把期货或盘前写成周一现金收盘。不把 RedDog 的 7,430.93 改写成上一份 7,426.32。不把 CNBC 的“几乎没动”改写成开盘没有下跌。不把 -1% 和 -1.1% 收成同一个纳指期货跌幅。不把隔夜 -3.5% 改写成 137.57。不把“让它成为法律”写成周一已经执行。不把“如果实施”写成报复已经开始。不把有限打击写成地面战争。不把 81.79 写成原油结算。不把七项条件写成霍尔木兹已经重开。不把 3,604.13 改回 3,639.41。不把“没守住 50,000”写成已经收复。不把银行目标名单里低于 7,426.32 的数字改写成仍高于现价。不把搜索当成全站讨论，这次搜索接口是 503。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Western Hemisphere、Cuba、Havana、Austin reaves、EE. UU、Versailles。结束时两边都是 EEUU、Pickens、Havana、gerard gallant、Trump and Hegseth、Llora。开始和结束的名单里都没有美股代码。`Cuba`、`Havana`、`EEUU`、`Trump and Hegseth` 和样本里的打击帖对得上，但趋势词本身不是股票代码。`Austin reaves`、`gerard gallant`、`Pickens` 是体育词。

## 帖文索引

期货和盘前：[开盘下跌](https://x.com/KobeissiLetter/status/2137331143741411639)、[08:35 期货](https://x.com/FirstSquawk/status/2137467344863858849)、[09:02 期货](https://x.com/DeItaone/status/2137474353302491491)、[周一早报](https://x.com/RedDogT3/status/2137490063093076401)、[期货 -40](https://x.com/RedDogT3/status/2137491887661498502)、[隔夜 -3.5%](https://x.com/FirstSquawk/status/2137451755734725117)、[盘前芯片](https://x.com/FirstSquawk/status/2137477398560149583)。

芯片和古巴：[不会签署](https://x.com/FirstSquawk/status/2137305036053233717)、[不签字生效](https://x.com/DeItaone/status/2137313884809687509)、[采取措施](https://x.com/FirstSquawk/status/2137447961860984933)、[精确打击](https://x.com/FirstSquawk/status/2137446889725612452)、[没有进一步打击](https://x.com/FirstSquawk/status/2137451586653913414)、[古巴谴责](https://x.com/FirstSquawk/status/2137494906759479389)。

原油和商品：[00:04 油价](https://x.com/FirstSquawk/status/2137338751135404217)、[WTI 81.79](https://x.com/FirstSquawk/status/2137456534124925256)、[布伦特小幅走低](https://x.com/Reuters/status/2137482452826271790)、[七项条件](https://x.com/DeItaone/status/2137469609200714005)、[现货 3,604.13](https://x.com/FirstSquawk/status/2137376462797975759)、[没守住 5 万](https://x.com/business/status/2137444199272243215)。

位置和日历：[宽度改善](https://x.com/KobeissiLetter/status/2137281110853706169)、[死亡交叉](https://x.com/Barchart/status/2137414693375349041)、[本周事件](https://x.com/KobeissiLetter/status/2137219289614602551)、[基金流入](https://x.com/DeItaone/status/2137492729361834412)、[银行目标](https://x.com/unusual_whales/status/2137292687388909899)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2026-12-28 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 187 条、彭博商业 123 条、经济学人 107 条、零对冲 63 条、The Street 49 条，是读穿窗口后的计数。路透和彭博商业第一次没有读穿，表内用的是补抓后的数字。First Squawk 线外补抓后的原创是 152。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。BBC Business 的 0 是可见时间线仍停在 2024 年。沃伦·巴菲特的 0 是这次时间线返回空结果。美联储、高盛、Liz Ann、Cathie、Cramer 的 0 是可见时间线早于窗口，或窗口内没有原创。Ackman 的 3 条里只有 1 条写古巴，没有点位。Burry 的 2 条不是美股点位。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Hedgeye、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,470,057 | 187 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,360,385 | 107 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,297,075 | 29 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,270,547 | 21 |
| 5 | [@business](https://x.com/business) | 10,519,934 | 123 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,620,935 | 0 |
| 7 | [@FT](https://x.com/FT) | 7,158,704 | 43 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,283,111 | 15 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,358,864 | 15 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,752,898 | 1 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,662,074 | 11 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,473,712 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,264 | 24 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,451,203 | 2 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,442,331 | 63 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,181,761 | 3 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,069,289 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,828,377 | 15 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,641,137 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,600,644 | 0 |
| 21 | [@chamath](https://x.com/chamath) | 2,553,827 | 0 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,454,029 | 6 |
| 23 | [@BW](https://x.com/BW) | 2,288,120 | 2 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,409 | 29 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,444 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,981 | 2 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,098,732 | 1 |
| 28 | [@markets](https://x.com/markets) | 2,042,578 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,997,993 | 25 |
| 30 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,815,990 | 0 |
| 31 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,814,366 | 0 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,775,952 | 2 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,735,613 | 2 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,037 | 0 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,329 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,662,155 | 13 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,623,651 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,557,978 | 34 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,529,194 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,484,314 | 10 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,399,895 | 0 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,393,019 | 2 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,385,469 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,297,871 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,246,771 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,791 | 49 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,204,368 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,201,509 | 2 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,183,049 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,181,750 | 20 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,344 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,105 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,167,899 | 4 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,165,706 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,567 | 3 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,126,008 | 2 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,480 | 28 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,099,836 | 1 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,566 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,529 | 2 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,192 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,040,637 | 44 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,023,662 | 2 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,304 | 10 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 945,027 | 0 |
| 66 | [@Teslarati](https://x.com/Teslarati) | 935,318 | 4 |
| 67 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 928,868 | 0 |
| 68 | [@tradingview](https://x.com/tradingview) | 918,912 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,152 | 3 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 898,532 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 881,549 | 1 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,625 | 9 |
| 73 | [@axios](https://x.com/axios) | 871,707 | 11 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,159 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,518 | 16 |
| 76 | [@Citi](https://x.com/Citi) | 852,345 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 845,209 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,573 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 838,230 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 823,048 | 1 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,145 | 0 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,488 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,108 | 0 |
| 84 | [@economics](https://x.com/economics) | 803,396 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 794,351 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,034 | 1 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 781,917 | 0 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,757 | 1 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 764,232 | 0 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 753,904 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,640 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 720,758 | 14 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 712,931 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,452 | 9 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,248 | 3 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 673,030 | 1 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 651,931 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,553 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,794 | 3 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,862 | 6 |
