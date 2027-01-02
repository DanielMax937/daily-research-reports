# 美股 Twitter 观点日报 · 2027-01-02

美东周六现金不开。抓取结束时是美东周六清晨，周五元旦也已经休市。能分开引用的是：周四收盘之后的周末复述、周五芯片限制仍停在“将在没有签字的情况下成为法律”、加拿大汽车关税的 35%、周五夜里美国和以色列重新打击伊朗、伊朗对海湾国家的导弹反击、周末场外原油和比特币的几套报价，以及周日夜里期货重开、周一现金再开之前的几套看法。这是公开帖文的整理，不是投资建议。

下面每一条归纳都附有帖文链接。

## 抓取口径

- 报告日期按北京时间 **2027-01-02**。触发时刻约 10:04 UTC。时间线写到 **约 11:05 UTC（北京时间 19:05，美东周六 6:05）**。美国夏令时已经结束。观察窗口从上一份写明的 **2027-01-01 10:54 UTC** 接到这次结束。它覆盖美东周五元旦休市后半段、周五夜里的打击，以及周六清晨。周五和周六现金都不开。股指期货要到周日美东傍晚才重开。下一个现金交易日是 1 月 4 日星期一。不要把周末场外原油写成新的期货结算，也不要把周六亚洲或欧洲标题写成美股已经开盘。特朗普定在美东周六上午 9:00 的记者会，抓取结束时还没有开始。
- X 的官方连接器这次仍然没有搜索和时间线工具。粉丝数用 `https://api.fxtwitter.com/{handle}`。用户名路径 `/2/profile/{handle}/statuses?count=20` 这次返回 500。时间线改走 `with_replies=1`。必须带浏览器 User-Agent，并加 `?_={ns}`，`Connection: close`。空的 404 或 500 要原请求重试。分页参数是 URL 编码的 `cursor.bottom`。时间线不是严格倒序，最老一条早于窗口再停。带 `reposted_by` 的帖算转发，不进原创计数。作者不是该账号的帖也不进原创计数。全站搜索这次仍是 503。`/2/trends` 和美国地区 `id=23424977` 开始是 Tucker、MoMA、Iran、#nsfxtxt、Israel、Starry Night。结束时两边都是 FINISH、MoMA、Iran、Durk、Persian Gulf、OTF Jam。见文末。
- 路透读穿后原创 188 条。FinancialJuice 补抓后 156 条。经济学人 98 条。DeItaone 77 条。彭博商业 74 条。零对冲 61 条。The Street 61 条。《华尔街日报》补抓后 47 条。金融时报 43 条。南华早报补抓后 41 条。First Squawk 第一次只读到周六清晨，补抓后读穿，原创 253 条。德意志银行时间线失败，0 不是确认沉默。Downtown 时间线失败，0 不是确认沉默。BBC Business 可见时间线仍停在 2024 年。CNN Business 仍停在更早年份。沃伦·巴菲特可见时间线仍停在更早年份。Cathie Wood、Liz Ann Sonders、高盛、美联储的可见时间线最新帖都早于窗口，或窗口内没有原创。Michael Burry 本人这个窗口没有原创。Bill Ackman 窗口内 3 条，其中 1 条写打击策略，没有点位。Luke Gromen 窗口内 1 条，是 2027 年展望链接，没有指数点位。Gary Black 线外窗口内 0。SpotGamma 线外窗口内 0。Nick Timiraos 线外窗口内 0。hmeisler 资料页是停用。JoeWeisenthal、BloombergMarkets 的资料页重试后仍失败。
- 不存在官方的“美股 Top 100”。这次沿用上一份已经排过的金融候选，成功读到粉丝数之后重新排序。前 100 的账号集合和 01-01 相同。有两处对调：Peter Schiff（1,817,254）到沃伦·巴菲特（1,817,022）前面；Liz Ann Sonders（936,223）到 Teslarati（935,541）前面。截止仍是 Eric Balchunas（623,801）。Morning Brew（594,856）仍在其下。Barchart（591,876）仍在线外。线外 `@garyblack00`（589,926）仍在 `@opinion`（588,959）前面。First Squawk（587,150）仍在线外。Cboe（578,354）更低。排序不代表预测准确度。57 个前 100 账号在窗口内有原创。

## 周五和周六现金都不开，没有新的美股收盘

上一份留下的周四收盘继续分开，这个窗口没有改写。线外 First Squawk 周四非官方收盘仍是标普 7,262.64、纳斯达克综合指数 24,486.72、道指 49,488.68：[周四标普收盘](https://x.com/FirstSquawk/status/2138742368044306931)。线外 RedDog 仍是 7,265.50 / 24,493.16 / 49,517.98：[RedDog 收盘铃](https://x.com/RedDogT3/status/2138755693624836132)。线外 WOLF 的标普仍是 7,265.61，全年 +6.14%：[WOLF 收盘](https://x.com/WOLF_Financial/status/2138773302089068693)。这些都不是周五或周六的新价格。

这个窗口没有找到新的美股现金开盘帖、收盘帖或股指期货百分比。线外 RedDog 周六 01:43 UTC：离周一交易还有很多时间，并写去年年底已经改成战术仓位，免得交易员在复杂局面里暴露太多：[周一之前](https://x.com/RedDogT3/status/2139175697952149595)。Bianco 周五 23:34 UTC：48 小时后期货重开，并按他过去的观察，写特朗普可能会在那之前半小时宣布伊朗来电求和、停止攻击：[48 小时后期货](https://x.com/biancoresearch/status/2139143293577359390)。这是他的讽刺性预期，不是已经发生的停火。彭博商业周六 05:42 UTC：分析师预计亚洲股市周一开盘将面临抛售，打击对油市的影响会决定回撤持续多久、有多深。帖面没有点位：[亚洲周一抛售](https://x.com/business/status/2139235756568694842)。线外 Barchart 周六 01:54 UTC 只问标普今年会不会收绿，没有点位：[今年会不会收绿](https://x.com/Barchart/status/2139178603929846171)。

年度复述按帖留下。El-Erian 周五 23:41 UTC：美国股市 12 月失去动能，但录得连续第四年上涨。帖面没有点位：[连续第四年上涨](https://x.com/elerianm/status/2139145068053492148)。上一份的 WOLF +6.14% 和 7,265.61 这个窗口没有改写。StockMKTNewz 列出 2026 年大型股：苹果 +24.1%，谷歌 -10.1%，微软 -5.4%，英伟达 -27.7%，亚马逊 +17.0%，博通 +11.8%，Meta +6.5%，特斯拉 -13.3%：[大型股 2026](https://x.com/StockMKTNewz/status/2139039195352174838)。TrendSpider 写芯片股 2026 年大涨，但英伟达 -28%；SanDisk +182%，美光 +138%，AMD +118%：[芯片股分化](https://x.com/TrendSpider/status/2139077950570140039)。-27.7% 和 -28% 按帖留下。这些是年度路径，不是周末新收盘。The Street 周六 04:00 UTC 复述高盛看 8,700、摩根大通看 7,700，并写另外 16 家的目标。帖面没有把这些收成一个共识：[2027 年目标复述](https://x.com/TheStreet/status/2139210156785209690)。The Street 周六 09:00 UTC 另写 Main Street Research 的 James Demmert 讨论标普 2027 年到 9,100。这是他的看法，不是点位共识：[9,100](https://x.com/TheStreet/status/2139285618911769081)。

## 打击已经开始，但“不是一次打完”和停火预期仍分开

上一份写伊朗打击仍停在“还没有决定”、“没有迫在眉睫”。这个窗口改了。

周五夜里按时间留下。Kobeissi 周五 18:01 UTC：Axios 口径是特朗普在考虑恢复对伊朗的“重大作战行动”：[考虑恢复作战](https://x.com/KobeissiLetter/status/2139059473717096913)。周五 21:51 UTC：《纽约邮报》口径是特朗普预计将授权“激进的新空袭”，谈判陷入僵局：[预计授权空袭](https://x.com/KobeissiLetter/status/2139117209448538406)。周五 22:41 UTC：伊朗官媒称德黑兰传出多次爆炸：[德黑兰爆炸](https://x.com/KobeissiLetter/status/2139129937688748416)。周五 22:48 UTC：美国和以色列对伊朗多个目标发动大规模空袭，正式恢复重大作战行动。帖面写最初报道有 50 多处爆炸：[恢复重大作战](https://x.com/KobeissiLetter/status/2139131781957730318)。线外 Barchart 周五 23:35 UTC：美国和以色列对伊朗发动联合打击：[联合打击](https://x.com/Barchart/status/2139143618443014568)。Kobeissi 周五 23:12 UTC：伊朗向以色列发射一大波弹道导弹，以色列全国进入紧急状态：[伊朗导弹反击](https://x.com/KobeissiLetter/status/2139137635520032898)。“考虑恢复”、“预计授权”、“正式恢复”，按时间留下。不要把上一份周五清晨的“还没有决定”写成这个窗口仍未动手。

周六的打击和反击按帖留下。线外 First Squawk 周六 02:36 UTC：美军说行动第一个小时向伊朗一座革命卫队使用的岛屿投下 GBU-43：[GBU-43](https://x.com/FirstSquawk/status/2139189157851509016)。unusual_whales 写中央司令部确认投下“炸弹之母”，这是 2017 年以来第一次使用：[炸弹之母](https://x.com/unusual_whales/status/2139196366249406965)。线外 First Squawk 周六 03:08 UTC：伊朗原子能机构说美国和以色列攻击了福尔多核设施：[福尔多遇袭](https://x.com/FirstSquawk/status/2139197199091458060)。同一时段：伊朗原子能组织说没有辐射污染风险：[无辐射风险](https://x.com/FirstSquawk/status/2139197595612549424)。线外 First Squawk 周六 07:46 UTC：国际原子能机构援引伊朗核监管机构，说场外辐射水平没有上升：[场外辐射未升](https://x.com/FirstSquawk/status/2139267045346935288)。线外 First Squawk 周六 10:59 UTC：伊朗国家电视台援引胡齐斯坦副省长，阿巴丹炼油厂在美国和以色列攻击中被击中：[阿巴丹炼厂](https://x.com/FirstSquawk/status/2139315617396371617)。这是周六后段的新句子，不是周五夜里的第一波。

领导层口径按帖留下。Kobeissi 周五 23:08 UTC：Axios 口径是美国和以色列试图暗杀伊朗最高领袖穆杰塔巴·哈梅内伊：[试图暗杀](https://x.com/KobeissiLetter/status/2139136610398568715)。周六 03:21 UTC：美国高级官员说，以色列告诉美国，它认为哈梅内伊已在空袭中死亡；伊朗没有确认：[以色列认为已死亡](https://x.com/KobeissiLetter/status/2139200335382286549)。unusual_whales 写特朗普把哈梅内伊和革命卫队负责人艾哈迈德·瓦希迪已死的概率说成“五五开，也许七三开”：[五五开](https://x.com/unusual_whales/status/2139210725801554379)。线外 LiveSquawk 周六 08:58 UTC：一名未具名高级官员告诉 KAN，伊朗领导人已在马什哈德的以色列打击后死亡：[KAN 称已死亡](https://x.com/LiveSquawk/status/2139285077456486882)。Kobeissi 周六 03:46 UTC：伊朗议长卡利巴夫在有报道称他遇袭数小时后仍在 X 上发帖：[卡利巴夫仍发帖](https://x.com/KobeissiLetter/status/2139206690901733789)。DeItaone 写伊朗国家电视台称前核谈判代表赛义德·贾利利在打击中死亡：[贾利利](https://x.com/DeItaone/status/2139180931986358298)。“试图暗杀”、“以色列认为已死亡”、“伊朗没有确认”、“五五开”、“KAN 称已死亡”、“卡利巴夫仍发帖”，按帖留下。不要收成最高领袖已经确认死亡。

地区反击按帖留下。线外 First Squawk 周六 03:11 UTC：科威特说正在应对伊朗导弹攻击：[科威特](https://x.com/FirstSquawk/status/2139197754505359419)。周六 03:50 UTC：约旦武装部队说拦截了伊朗发射的七枚弹道导弹：[约旦七枚](https://x.com/FirstSquawk/status/2139207577653424613)。周六 04:27 UTC：沙特拦截五枚飞向哈尔吉的伊朗导弹，并警告可能报复：[沙特五枚](https://x.com/FirstSquawk/status/2139216916262867365)。周六 08:16 UTC：沙特国防部说防空系统拦截并摧毁两枚飞向利雅得地区的弹道导弹：[利雅得两枚](https://x.com/FirstSquawk/status/2139274528316596426)。七枚、五枚、两枚是不同时间和地点，不要加成一个总数。线外 First Squawk 周六 09:58 UTC：伊朗陆军说打击了科威特和沙特军事基地里的美国雷达和爱国者防空系统：[陆军雷达说法](https://x.com/FirstSquawk/status/2139300322120253607)。同一分钟：美国、科威特和沙特没有立即确认：[陆军说法未确认](https://x.com/FirstSquawk/status/2139300647963119639)。路透周六 09:30 UTC：《华尔街日报》口径是利雅得的美国使馆被击中，没有人员伤亡：[利雅得使馆](https://x.com/Reuters/status/2139293189991203141)。金融时报周六 10:04 UTC 也写利雅得美国使馆遭无人机袭击：[FT 利雅得使馆](https://x.com/FT/status/2139301769528107235)。线外 First Squawk 周六 11:03 UTC：卡塔尔说多哈的美国使馆建筑遭到瞄准：[多哈使馆遇袭](https://x.com/FirstSquawk/status/2139316687950545388)。同一分钟：卡塔尔说没有人员伤亡：[多哈无伤亡](https://x.com/FirstSquawk/status/2139316715867836747)。线外 First Squawk 周六 10:59 UTC：伊拉克武装部队总司令办公室说，周六伊拉克各地遇袭造成 28 人死亡、120 人受伤：[伊拉克 28 死](https://x.com/FirstSquawk/status/2139315684240924906)。这是伊拉克口径，不是伊朗或以色列的死亡总数。利雅得和多哈是两处使馆，不要收成一处。

后续长度按帖留下。Kobeissi 周六 00:33 UTC：以色列军方说准备好对伊朗进行“持久、多战线行动”，总理艾森科特说未来几天会很难：[持久行动](https://x.com/KobeissiLetter/status/2139158134480412795)。DeItaone 写特朗普告诉福克斯，对伊朗的攻击远未结束：[远未结束](https://x.com/DeItaone/status/2139178117403189578)。unusual_whales 写美国准备进行数日打击，以色列官员说必要时这场战役可能持续很长时间：[数日打击](https://x.com/unusual_whales/status/2139233068288479570)。El-Erian 周六 09:38 UTC：从美国和以色列官员的初步说法看，昨天对伊朗的攻击看起来不像“一次打完”。他还在等特朗普当天稍晚的记者会：[不是一次打完](https://x.com/elerianm/status/2139295158298653123)。DeItaone 写记者会定在美东周六上午 9:00，地点马阿拉歌，赫格塞思和拉特克利夫将出席：[记者会 9 点](https://x.com/DeItaone/status/2139172142189265096)。抓取结束时这场记者会还没有开始。Bianco 的“48 小时后期货重开前会宣布停火”仍是他的预期，这个窗口没有对应的停火帖。

## 油轮禁令、霍尔木兹和周末场外油价要分开看

原油按时间留下。上一份的周四结算继续分开：WTI 80.87，布伦特 90.33：[WTI 结算](https://x.com/FirstSquawk/status/2138720040719688065)、[布伦特结算](https://x.com/FirstSquawk/status/2138724302858207502)。这个窗口没有新的常规交易结算。

线外 First Squawk 周六 04:40 UTC：美国和以色列再次打击伊朗后，场外交易油价大涨，比特币跌破 47,000。Hyperliquid 上的原油合约涨超 6%，到大约 85 美元，对照的是美国基准原油期货此前结算价 80.87：[场外原油约 85](https://x.com/FirstSquawk/status/2139220158493393132)。Kobeissi 周六 04:07 UTC：代币化美国原油价格涨 18%。他说市场现在暗示美国油价周日开盘将升破每桶 95 美元：[代币化 +18%](https://x.com/KobeissiLetter/status/2139211832812347796)。线外 Javier Blas 周六 08:19 UTC：在 24 小时交易的加密交易所里，布伦特和 WTI 的替代合约涨超 8%，分别接近 98 美元和 89 美元。他写这些合约不完美、流动性差，只是常规油市如果开着大概会在哪里交易的指示：[替代合约 98 和 89](https://x.com/JavierBlas/status/2139275451227050419)。线外 First Squawk 周六 08:02 UTC：WTI 原油期货在周末交易里涨了将近 8%。同一帖又写布伦特在 2026 年最后一个交易日已经涨 7.1%，到 90.33 美元，并写如果紧张升级，布伦特可能到 100 美元或更高：[周末 WTI 近 +8%](https://x.com/FirstSquawk/status/2139271130125074653)。90.33 和 7.1% 是上一份已经引用过的周四结算，不是周六新结算。大约 85、涨超 6%、+18%、升破 95、接近 98 和 89、将近 8%，按帖留下。MarketWatch 只写原油在 Hyperliquid 这类场外平台上跳涨，帖面没有给出这些美元价格：[场外跳涨](https://x.com/MarketWatch/status/2139175598622695866)。彭博商业周六 09:39 UTC 写同一件事，帖面也没有百分比：[彭博场外原油](https://x.com/business/status/2139295398057419252)。线外零对冲周六 02:30 UTC 标题写布伦特跳涨 7%。这和周四结算涨幅同一量级，不要改写成周六新结算：[标题跳涨 7%](https://x.com/zerohedge/status/2139187465046905319)。

供应路径按帖留下。线外 Robin Brooks 周六 01:52 UTC：重新轰炸本身不会改变供应。他说革命卫队的袭击本来已经升高，供应仍在战前的 80%。因此他认为布伦特最坏到 100 美元，然后很快回落：[最坏到 100](https://x.com/robin_j_brooks/status/2139177891820867818)。100 美元是他的上限情景，不是已经成交的价格。线外 Brooks 另写 2026 年 12 月革命卫队平均每天袭击 1.5 艘船，比 9 月明显上升：[每天 1.5 艘](https://x.com/robin_j_brooks/status/2139175273048453187)。这是 12 月均值，不是这个周末的新艘数。

油轮和港口按帖留下。线外 First Squawk 周六 05:04 UTC：伊朗国家电视台称革命卫队从德黑兰时间下午 5 点起，禁止油轮停靠海湾和阿曼湾码头：[下午 5 点禁停](https://x.com/FirstSquawk/status/2139226262103364030)。线外 Blas 写同一禁令从德黑兰时间下午 5 点、也就是格林尼治时间下午 1:30 开始，并引伊朗军方：违反禁令的石油码头将成为合法打击目标：[1:30 GMT](https://x.com/JavierBlas/status/2139270192689741832)。抓取结束时大约 11:05 UTC，还没有到 13:30 GMT。这个窗口没有找到禁令开始执行后的新船讯。线外 First Squawk 周六 08:09 UTC：美国暂停霍尔木兹通行支援：[暂停通行支援](https://x.com/FirstSquawk/status/2139272899454451960)。路透写彭博口径是美军暂停对寻求穿越霍尔木兹的航运公司的安全支援：[路透转述](https://x.com/Reuters/status/2139280561868771793)。线外 First Squawk 周六 08:57 UTC：卡塔尔能源公司要求包括油气船在内的所有船只立即离开拉斯拉凡和梅赛义德港：[卡塔尔清港](https://x.com/FirstSquawk/status/2139284819851059468)。周六 11:02 UTC：卡塔尔能源公司因伊朗威胁暂停波斯湾港口运营：[卡塔尔暂停港口](https://x.com/FirstSquawk/status/2139316343254208623)。清港和暂停港口按时间留下。周六 09:55 UTC：两名石油消息人士称，伊拉克巴士拉油港附近一座平台上空有两架无人机爆炸后，原油装载停止：[巴士拉停装](https://x.com/FirstSquawk/status/2139299521343660125)。周六 09:22 UTC：库尔德斯坦电力部说，美国和以色列恢复对伊朗的战争后，阿联酋 Dana Gas 停止产出：[Dana Gas 停产](https://x.com/FirstSquawk/status/2139291172661277034)。FinancialJuice 周六 10:20 UTC：一名伊朗高级官员说，如果对伊朗的攻击继续，伊朗已决定打击港口基础设施、石油码头、海底互联网设施，并加强对船只的攻击：[扩大打击目标](https://x.com/financialjuice/status/2139305874254442675)。“禁止停靠”、“暂停通行支援”、“清港”、“暂停港口”、“巴士拉停装”、“Dana Gas 停产”、“扩大打击目标”，按帖留下。不要把禁令写成霍尔木兹已经关闭，也不要把周四的七艘触雷加成这个窗口的新总数。

航线和需求侧按帖留下。路透周六写美国和以色列恢复打击后，中东航班中断：[航班中断](https://x.com/Reuters/status/2139290620640235638)。线外 First Squawk 周六 11:00 UTC：欧洲航空安全局建议航空公司不要在中东空域运营：[EASA 建议](https://x.com/FirstSquawk/status/2139315894769922398)。线外 First Squawk 周六 07:11 UTC：韩国产业部说，如果油价大涨，将考虑重新实施全国燃油价格上限：[韩国油价上限](https://x.com/FirstSquawk/status/2139258146430611593)。周六 08:02 UTC：韩国预计伊朗战争对能源和原料供应的即时影响有限，但在为长期危机做准备：[即时影响有限](https://x.com/FirstSquawk/status/2139271010398691699)。“考虑上限”和“即时影响有限”按帖留下。

## 芯片限制仍停在“将成法律”，比特币、收益率和周二解锁继续分开

芯片按帖留下。上一份周五清晨 CNBC 只写芯片法案 1 月生效，没有写成已经执行。这个窗口仍没有找到“限制已经执行”的帖。

DeItaone 周五 14:33 UTC：路透口径是美国对华先进芯片和芯片设备出口的全面限制，预计周五在特朗普不签字的情况下成为法律。北京已警告反制，并据报在考虑彻底禁止稀土出口：[将成法律](https://x.com/DeItaone/status/2139007174122606810)。路透周五 14:35 UTC 标题相同：[路透将成法律](https://x.com/Reuters/status/2139007507058033139)。路透周五 19:21 UTC：如果特朗普坚持不否决，这些限制很可能成为法律；如果不否决，法案将在没有他签字的情况下成为法律：[若不否决](https://x.com/Reuters/status/2139079527716286935)。经济学人周六 01:20 UTC：科技公司和芯片设备制造商可能受损，中国官员据报在考虑限制稀土出口：[稀土考虑中](https://x.com/TheEconomist/status/2139169822483022321)。线外彭博观点周五写黄仁勋进入 2027 年时，对立法者的说服力已经不如从前：[黄仁勋](https://x.com/opinion/status/2138991151461835094)。The Information 周五写博通向甲骨文最多出借 157 亿美元，用于购买和 OpenAI 一起设计的芯片：[157 亿](https://x.com/theinformation/status/2139028983693856871)。“将成法律”、“很可能成为法律”、“若不否决”，按帖留下。抓取结束前，样本账号没有发出“已经执行”的帖。稀土仍是“据报考虑”，不是禁令已经落地。

加拿大和汽车按帖留下。StockMKTNewz 周五 14:47 UTC：《华尔街日报》口径是特朗普已着手把美国对加拿大汽车的关税提高到 35%：[加拿大汽车 35%](https://x.com/StockMKTNewz/status/2139010506375725105)。Investing.com 周五 11:19 UTC：卡尼说加拿大正在仔细评估这些新关税，如果实施，不会犹豫采取行动：[卡尼评估](https://x.com/Investingcom/status/2138958180570874095)。线外零对冲周五 18:30 UTC 写同一组 35% 和卡尼“不会犹豫”：[零对冲 35%](https://x.com/zerohedge/status/2139066670924619904)。上一份的 50%、1 月 4 日、1 月 1 日、未说明生效日，这个窗口没有改写成已经执行。StockMKTNewz 周五另写橱柜和浴室柜关税升到 50%：[橱柜 50%](https://x.com/StockMKTNewz/status/2139003589523636628)。这是另一类商品，不和加拿大汽车 35% 合成。这个窗口没有找到精炼铜 15% 关税的新执行帖。线外 First Squawk 周六 06:10 UTC：IRNA 报道伊朗克尔曼的铜矿和钛厂遇袭：[克尔曼铜矿](https://x.com/FirstSquawk/status/2139242808041193545)。那是打击目标，不是美国铜关税。

比特币和黄金按帖留下。Kobeissi 周五 21:25 UTC：比特币跌破 48,000，当时的背景是特朗普在考虑轰炸伊朗：[跌破 48,000](https://x.com/KobeissiLetter/status/2139110753760370779)。周五 22:45 UTC：比特币跌向 47,000，以太坊跌破 1,550：[跌向 47,000](https://x.com/KobeissiLetter/status/2139130911723765907)。线外 First Squawk 周六 04:40 UTC 写比特币跌破 47,000，并跌超 4%：[跌破 47,000](https://x.com/FirstSquawk/status/2139220158493393132)。Peter Schiff 写元旦当天比特币跌 4%，是它历史上最大的一次元旦跌幅：[元旦 -4%](https://x.com/PeterSchiff/status/2139158613633691856)。Charlie Bilello 写比特币 2026 年跌 44%，黄金跌 18%，这是主要资产里第一次在同一个日历年同时成为最差的两个：[BTC -44%，黄金 -18%](https://x.com/charliebilello/status/2139126718111572367)。上一份 Investing.com 的比特币全年 -45%、Schiff 的 -52%，这个窗口没有改写。线外 Barchart 周六 10:49 UTC：黄金遭遇 2013 年以来最大年度跌幅，帖面没有新的美元价格：[黄金年度跌幅](https://x.com/Barchart/status/2139313192182394895)。48,000、47,000、-4%、-44%、-18%，按帖留下。

收益率和加息按帖留下。上一份的 10 年期 5.197%、5.2%、5.21% 继续分开。线外 Barchart 周五 23:26 UTC：美国 10 年期国债收益率 2026 年收在 5.21%，是本世纪最高的年末水平：[年末 5.21%](https://x.com/Barchart/status/2139141224015470653)。线外 Hanke 写 25 年来第一次，10 年期收益率以 5% 上方结束一年：[年末过 5%](https://x.com/steve_hanke/status/2139187424697712727)。线外 Barchart 周六 01:12 UTC：这个月加息的概率现在是 90%：[加息 90%](https://x.com/Barchart/status/2139167824769609808)。上一份的 2027 年加息次数一次 26%、两次 31%、三次 23%，不要收成这个 90%。MarketWatch 周六 03:59 UTC：Tom Lee 预计美联储 2027 年先回到中性，再开始放松。帖面没有新的点位：[Tom Lee 中性](https://x.com/MarketWatch/status/2139209823174451607)。El-Erian 周六写利率已经更高，库存缓冲比上次打击时更窄，滞胀取舍会更尖锐：[滞胀取舍](https://x.com/elerianm/status/2139295158298653123)。这是他的宏观判断，不是新的收益率点位。

其他股票事件按帖留下。TrendSpider 周五 21:45 UTC：最多 3.03 亿股 Anthropic 股票周二解禁，大约 450 亿美元股票进入市场：[周二解锁](https://x.com/TrendSpider/status/2139115699733713367)。路透周五 11:20 UTC 写 Anthropic 在隐私事件后审计数据做法和供应商关系：[隐私审计](https://x.com/Reuters/status/2138958432371646687)。CNBC 周五 14:23 UTC 写同一件事：[CNBC 隐私审计](https://x.com/CNBC/status/2139004602980643080)。DeItaone 周五 14:16 UTC 写 Anthropic 启动隐私审计，并写聊天数据被分享给第三方：[DeItaone 隐私审计](https://x.com/DeItaone/status/2139002800201781622)。这些是公司事件，不是周末股价。Cramer 周五只写希望新年平静，但如果人工智能被叫停会很糟，没有点位：[Cramer 新年](https://x.com/jimcramer/status/2139099273476096188)。Ackman 周六写有一篇文章有助于理解这次打击的策略，没有买卖方向：[打击策略](https://x.com/BillAckman/status/2139207649212383577)。

## 要盯住的五件事

1. **周五和周六现金都不开，周四收盘没有被改写。** 能引用的最近现金收盘点位仍是三套：线外 First Squawk 非官方收盘 7,262.64 / 24,486.72 / 49,488.68；线外 RedDog 7,265.50 / 24,493.16 / 49,517.98；线外 WOLF 的标普 7,265.61。这个窗口没有新的期货百分比。Bianco 写 48 小时后期货重开。下一个现金日是 1 月 4 日。
2. **伊朗打击已经从“还没有决定”变成已经恢复作战，但结束时间和领导层死活还没有收成一句。** 周五夜里样本账号写下正式恢复重大作战。周六有持续数日、远未结束、不是一次打完。最高领袖有试图暗杀、以色列认为已死亡、伊朗没有确认、五五开。卡利巴夫在遇袭报道后仍发帖。记者会在美东周六上午 9:00，抓取结束时还没有开始。
3. **油价只有场外和周末写法，没有新的常规结算。** 周四结算仍是 WTI 80.87、布伦特 90.33。周末有 Hyperliquid 涨超 6% 到大约 85、代币化 +18% 并暗示升破 95、替代合约接近 98 和 89、WTI 周末将近 +8%。Brooks 的最坏 100 美元是情景。伊朗从德黑兰时间下午 5 点禁止油轮停靠，美国暂停霍尔木兹通行支援，巴士拉附近装载停止。这些都还不是新的周一开盘价。
4. **芯片限制仍停在“将成法律”，没有写成已经执行。** 路透周五写若不否决，法案将在没有签字的情况下成为法律。周六样本里没有“已经执行”。稀土仍是据报考虑。加拿大汽车关税这个窗口的主写法是 35%，卡尼说如果实施将行动。上一份的 50% 和几套生效日没有被这个窗口改写成已经落地。
5. **比特币、收益率和周二解锁还要分开看。** 比特币有跌破 48,000、跌向 47,000、跌破 47,000、元旦 -4%。10 年期有 Barchart 的年末 5.21%，Hanke 只写收在 5% 上方。Barchart 写这个月加息概率 90%。Anthropic 周二最多 3.03 亿股解禁，大约 450 亿美元。亚洲股市被写成周一可能先跌，深度取决于油市。

## 尤其值得看的名字

下表只收本窗口里被点名、并带有方向、价格或事件的名字。粉丝数在前 100 之外的账号单独标出。周五和周六现金不开。年度统计、场外原油和代币化价格都不是新的现金收盘。

| 方向 | 名字 | 帖文里的说法 | 链接 |
|---|---|---|---|
| 周四收盘，沿用 | 标普、纳指、道指 | 非官方 7,262.64 / 24,486.72 / 49,488.68。这个窗口没有新收盘 | [周四收盘仍沿用](https://x.com/FirstSquawk/status/2138742368044306931) |
| 日历 | 期货、周一 | RedDog 写周一才交易。Bianco 写 48 小时后期货重开。彭博写亚洲股市周一可能先跌 | [亚洲周一抛售](https://x.com/business/status/2139235756568694842) |
| 打击 | 伊朗 | 周五夜里恢复重大作战。周六写远未结束、不是一次打完。记者会 9:00 ET 尚未开始 | [恢复重大作战](https://x.com/KobeissiLetter/status/2139131781957730318) |
| 领导层 | 哈梅内伊、卡利巴夫 | 以色列认为最高领袖已死亡，伊朗没有确认。卡利巴夫仍发帖 | [以色列认为已死亡](https://x.com/KobeissiLetter/status/2139200335382286549) |
| 反击 | 科威特、沙特、约旦、卡塔尔 | 约旦七枚、沙特五枚、利雅得两枚，不要加成。利雅得使馆被击中，无伤亡。卡塔尔使馆建筑遇袭，无伤亡 | [沙特五枚](https://x.com/FirstSquawk/status/2139216916262867365) |
| 场外油价，线外 | WTI、Hyperliquid | 涨超 6% 到大约 85，对照结算 80.87。另一帖写周末 WTI 将近 +8% | [场外原油约 85](https://x.com/FirstSquawk/status/2139220158493393132) |
| 场外油价 | 代币化原油 | +18%，并暗示周日开盘升破 95 | [代币化 +18%](https://x.com/KobeissiLetter/status/2139211832812347796) |
| 场外油价，线外 | 布伦特、WTI 替代合约 | 涨超 8%，接近 98 和 89。Brooks 写最坏到 100 后回落 | [替代合约 98 和 89](https://x.com/JavierBlas/status/2139275451227050419) |
| 航运 | 霍尔木兹、卡塔尔、巴士拉 | 下午 5 点禁停油轮，抓取结束时还没到点。美国暂停通行支援。卡塔尔清港后暂停港口。巴士拉附近停装。Dana Gas 停产 | [暂停通行支援](https://x.com/FirstSquawk/status/2139272899454451960) |
| 芯片 | NVDA、AMD、AVGO、ASML | 周五仍写将在没有签字的情况下成为法律。没有写成已经执行 | [将成法律](https://x.com/DeItaone/status/2139007174122606810) |
| 关税 | 加拿大汽车 | 这个窗口主写法是升到 35%。卡尼说如果实施将行动 | [加拿大汽车 35%](https://x.com/StockMKTNewz/status/2139010506375725105) |
| 加密 | 比特币 | 跌破 48,000，随后跌向或跌破 47,000。元旦 -4%。全年 Bilello 写 -44% | [跌破 48,000](https://x.com/KobeissiLetter/status/2139110753760370779) |
| 收益率，线外 | 10 年期 | Barchart 写 2026 年收在 5.21%。这个月加息概率 90% | [年末 5.21%](https://x.com/Barchart/status/2139141224015470653) |
| 解锁，线外 | ANT | 周二最多 3.03 亿股解禁，大约 450 亿美元 | [周二解锁](https://x.com/TrendSpider/status/2139115699733713367) |
| 年度 | AAPL、NVDA、MU | El-Erian 写美股连续第四年上涨。StockMKTNewz 写苹果 +24.1%、英伟达 -27.7%。TrendSpider 写英伟达 -28%、美光 +138% | [大型股 2026](https://x.com/StockMKTNewz/status/2139039195352174838) |
| 目标 | 标普 2027 | The Street 复述高盛 8,700、摩根大通 7,700。另有 9,100 的个人看法 | [2027 年目标复述](https://x.com/TheStreet/status/2139210156785209690) |

7,262.64 仍是周四非官方收盘点位。80.87 仍是周四 WTI 结算。大约 85、95、98、89 都是周末场外或情景价格。5.21% 是 Barchart 的 10 年期年末写法。

## 后续走势：五套可以证伪的剧本

抓取结束时是美东周六清晨。现金不开。已经写下来的锚是：周四收盘没有新价格；伊朗打击已经恢复；油价只有场外报价；芯片限制仍写将成法律；期货要到周日才重开。

**7,262.64 会不会被周末复述改写成新的收盘。** 触发器是三套周四收盘、RedDog 的周一交易、Bianco 的 48 小时、彭博的亚洲周一抛售，仍然分开。它失败的条件，是有人把周四收盘写成周五或周六的新价格，或者把亚洲周一预期写成美股已经开盘。

**“远未结束”会不会被写成已经停火，最高领袖会不会被写成已经确认死亡。** 触发器是恢复重大作战、持续数日、不是一次打完、记者会尚未开始、以色列认为已死亡、伊朗没有确认、卡利巴夫仍发帖，仍然并列。它失败的条件，是有人把 Bianco 的停火预期写成已经发生，或者把“以色列认为”写成官方确认。

**大约 85 会不会被写成新的 WTI 结算，几套周末油价会不会被收成一个数。** 触发器是周四结算 80.87 / 90.33、Hyperliquid 大约 85 和涨超 6%、代币化 +18% 和升破 95、替代合约接近 98 和 89、周末 WTI 将近 +8%、Brooks 的 100，仍然分开。它失败的条件，是有人把场外价格写成周六结算，或者把 90.33 的周四涨幅写成周六新涨幅。

**“将成法律”会不会被写成已经执行，“据报考虑稀土”会不会被写成禁令已经落地。** 触发器是周五的将成法律、若不否决、没有签字、经济学人的稀土考虑、157 亿，仍然分开。它失败的条件，是有人把尚未被样本写成已执行的芯片限制写成已经执行。同时，如果有人把加拿大汽车 35% 和上一份的 50%、几套生效日收成一套已经执行的关税，这条也失败。

**比特币的 48,000 和 47,000 会不会被收成一个价格，5.21% 会不会被写成周末新的收益率。** 触发器是跌破 48,000、跌向 47,000、跌破 47,000、元旦 -4%、全年 -44%、10 年期年末 5.21%、加息 90%、Anthropic 周二解锁，仍然分开。它失败的条件，是有人把其中一套比特币价格写成唯一报价，或者把年末收益率写成周六盘中点位。

## 从这些帖归纳的交易计划

这一节只整理上述账号已经公开的条件和价位，方便对照周日夜里期货和 1 月 4 日现金开盘。它不决定仓位大小。这个窗口已经发生的是周五夜里的打击和周六的反击。现金仍未开。

**开盘前只核对五样东西。** 指数是停在“周四收盘没有新价格、周一才有亚洲和美国现金”，还是有人把 7,262.64 写成周末新收盘。伊朗是停在“已经恢复作战、结束时间和领导层死活未确认”，还是被写成已经停火或已经确认死亡。原油是停在“周四结算 80.87 / 90.33，周末只有场外报价”，还是被收成一个现价。芯片和关税是停在“将成法律、加拿大汽车 35%”，还是被写成已经执行。比特币和利率是停在“47,000 到 48,000 一带、10 年期年末 5.21%”，还是被收成一个报价。五样里，特朗普周六上午的记者会都在抓取结束之后。

**已经公开的方向，按账号而不是按共识。**

- First Squawk，线外：周四收盘没有被改写。周六场外原油涨超 6% 到大约 85，比特币跌破 47,000 并跌超 4%。另一帖写周末 WTI 将近 +8%，并把 90.33 写成周四布伦特。油轮下午 5 点禁停，抓取结束时还没到点。美国暂停霍尔木兹通行支援。卡塔尔清港后暂停港口。巴士拉附近停装。Dana Gas 停产。阿巴丹炼厂遇袭。卡塔尔使馆建筑遇袭，无伤亡。克尔曼铜矿和钛厂遇袭。
- Kobeissi：周五比特币先跌破 48,000，再跌向 47,000。周五夜里恢复重大作战。代币化原油 +18%，暗示升破 95。最高领袖有试图暗杀和以色列认为已死亡两套。卡利巴夫仍发帖。
- Javier Blas，线外：替代合约涨超 8%，接近 98 和 89。油轮禁令从 13:30 GMT 开始。
- Robin Brooks，线外：重新轰炸本身不改变供应。布伦特最坏到 100 后很快回落。12 月平均每天 1.5 艘船遇袭。
- RedDog，线外：周一才交易。年底已改成战术仓位。
- Bianco：48 小时后期货重开。他预期停火声明可能出现在那之前，这不是已经发生的事实。
- El-Erian：这次攻击看起来不像一次打完。能源、借贷成本和二轮通胀会再压生活成本。库存和利率缓冲比 2026 年 2 月更窄。
- Barchart，线外：10 年期 2026 年收在 5.21%。这个月加息概率 90%。油市周一可能剧烈反应。黄金年度跌幅是 2013 年以来最大。
- DeItaone：芯片限制将在没有签字的情况下成为法律。记者会 9:00 ET。特朗普说攻击远未结束。
- 路透：芯片限制若不否决将成为法律。中东航班中断。霍尔木兹通行支援暂停。利雅得美国使馆被击中，无伤亡。
- 彭博商业：亚洲股市周一可能先跌，深度取决于油市。Hyperliquid 原油合约跳涨。
- StockMKTNewz：加拿大汽车关税 35%。苹果 2026 年 +24.1%，英伟达 -27.7%。
- TrendSpider：英伟达 2026 年 -28%。Anthropic 周二解锁大约 450 亿美元。
- Bilello：比特币 2026 年 -44%，黄金 -18%。
- Schiff：比特币元旦 -4%，是历史上最大的一次元旦跌幅。
- Hanke：10 年期 25 年来第一次以 5% 上方结束一年。
- The Street：高盛 8,700、摩根大通 7,700 只是复述。9,100 是 Demmert 的看法。
- The Information：博通对甲骨文最多 157 亿美元芯片融资。
- Ackman：三条里只有一条谈打击策略，没有点位。Burry、Cathie、Liz Ann、高盛、美联储这个窗口没有原创。德意志银行和 Downtown 时间线失败。

**数据和交易日的顺序。** 周日夜里期货重开前，先看记者会有没有把“远未结束”改成停火，有没有人确认最高领袖死活，有没有人把场外原油写成结算。周一现金开盘前，再看亚洲是否按彭博所写先跌，油轮禁令和霍尔木兹支援有没有进一步收紧。周二还要看 Anthropic 解锁。这些都在抓取结束之后。

**明确留在观察、不放进计划的东西。** 周四收盘的三套点位分开。场外原油的大约 85、涨超 6%、+18%、升破 95、接近 98 和 89、将近 8%、最坏 100 分开。周四布伦特 90.33 和 7.1% 不改写成周六价格。比特币的 48,000、47,000、-4%、-44% 分开。10 年期的 5.21% 和“5% 上方”分开。加息的 90% 和上一份的次数概率分开。芯片的将成法律和已经执行分开。加拿大汽车的 35% 和上一份的 50% 分开。约旦七枚、沙特五枚、利雅得两枚分开。最高领袖的几套死活口径分开。伊拉克 28 死不写成伊朗或以色列的总数。搜索这次是 503，全站讨论只按样本时间线整理。

## 趋势

`/2/trends` 和美国地区 `id=23424977` 开始时是 Tucker、MoMA、Iran、#nsfxtxt、Israel、Starry Night。结束时两边都是 FINISH、MoMA、Iran、Durk、Persian Gulf、OTF Jam。开始和结束的名单里都没有美股代码。`Iran`、`Israel`、`Persian Gulf` 对得上这个窗口的打击和油轮帖，但趋势词本身不是股票代码。`Tucker`、`MoMA`、`Starry Night`、`#nsfxtxt`、`FINISH`、`Durk`、`OTF Jam` 在样本里没有对应的美股收盘帖。

## 帖文索引

休市和周一：[亚洲周一抛售](https://x.com/business/status/2139235756568694842)、[周一之前](https://x.com/RedDogT3/status/2139175697952149595)、[48 小时后期货](https://x.com/biancoresearch/status/2139143293577359390)、[大型股 2026](https://x.com/StockMKTNewz/status/2139039195352174838)。

打击和反击：[恢复重大作战](https://x.com/KobeissiLetter/status/2139131781957730318)、[不是一次打完](https://x.com/elerianm/status/2139295158298653123)、[以色列认为已死亡](https://x.com/KobeissiLetter/status/2139200335382286549)、[卡利巴夫仍发帖](https://x.com/KobeissiLetter/status/2139206690901733789)、[记者会 9 点](https://x.com/DeItaone/status/2139172142189265096)、[利雅得使馆](https://x.com/Reuters/status/2139293189991203141)、[多哈使馆遇袭](https://x.com/FirstSquawk/status/2139316687950545388)。

原油和航运：[场外原油约 85](https://x.com/FirstSquawk/status/2139220158493393132)、[代币化 +18%](https://x.com/KobeissiLetter/status/2139211832812347796)、[替代合约 98 和 89](https://x.com/JavierBlas/status/2139275451227050419)、[最坏到 100](https://x.com/robin_j_brooks/status/2139177891820867818)、[暂停通行支援](https://x.com/FirstSquawk/status/2139272899454451960)、[巴士拉停装](https://x.com/FirstSquawk/status/2139299521343660125)、[Dana Gas 停产](https://x.com/FirstSquawk/status/2139291172661277034)。

芯片、比特币和利率：[将成法律](https://x.com/DeItaone/status/2139007174122606810)、[若不否决](https://x.com/Reuters/status/2139079527716286935)、[加拿大汽车 35%](https://x.com/StockMKTNewz/status/2139010506375725105)、[跌破 48,000](https://x.com/KobeissiLetter/status/2139110753760370779)、[年末 5.21%](https://x.com/Barchart/status/2139141224015470653)、[加息 90%](https://x.com/Barchart/status/2139167824769609808)、[周二解锁](https://x.com/TrendSpider/status/2139115699733713367)。

## 附录：按粉丝数排列的 100 个账号

粉丝数是 2027-01-02 抓取时的公开读数。原创条数是窗口内、作者就是该账号、且接口没有标成回复或转发的帖。带 `reposted_by` 的帖算转发，不进这列。路透 188 条、FinancialJuice 156 条、经济学人 98 条、DeItaone 77 条、彭博商业 74 条，是读穿或补抓后的计数。First Squawk 线外第一次不完整，补抓后读穿，原创 253。德意志银行和 Downtown 的 0 不是确认没发帖，时间线失败。BBC Business 的 0 是可见时间线仍停在 2024 年。沃伦·巴菲特的 0 是可见时间线仍停在更早年份。Cathie、Liz Ann、高盛、美联储的 0 是可见时间线早于窗口，或窗口内没有原创。Ackman 的 3 条里只有 1 条谈打击策略。Cramer 的 1 条没有点位。Burry 这个窗口没有原创。Gary Black、First Squawk、Barchart、LiveSquawk、SpotGamma、WOLF Financial、RedDog、Keith McCullough、Bespoke、Nick Timiraos、Robin Brooks、Javier Blas 不在这张表里。

| # | 账号 | 粉丝 | 窗口内原创 |
|---|---|---:|---:|
| 1 | [@Reuters](https://x.com/Reuters) | 26,478,812 | 188 |
| 2 | [@TheEconomist](https://x.com/TheEconomist) | 26,364,777 | 98 |
| 3 | [@WSJ](https://x.com/WSJ) | 22,302,764 | 47 |
| 4 | [@Forbes](https://x.com/Forbes) | 20,271,296 | 16 |
| 5 | [@business](https://x.com/business) | 10,524,728 | 74 |
| 6 | [@mcuban](https://x.com/mcuban) | 8,626,871 | 1 |
| 7 | [@FT](https://x.com/FT) | 7,164,449 | 43 |
| 8 | [@CNBC](https://x.com/CNBC) | 6,286,330 | 12 |
| 9 | [@unusual_whales](https://x.com/unusual_whales) | 5,357,891 | 21 |
| 10 | [@IMFNews](https://x.com/IMFNews) | 4,768,976 | 1 |
| 11 | [@MarketWatch](https://x.com/MarketWatch) | 4,663,856 | 22 |
| 12 | [@paulkrugman](https://x.com/paulkrugman) | 4,479,418 | 0 |
| 13 | [@BusinessInsider](https://x.com/BusinessInsider) | 4,346,243 | 18 |
| 14 | [@ReutersBiz](https://x.com/ReutersBiz) | 3,454,458 | 1 |
| 15 | [@zerohedge](https://x.com/zerohedge) | 3,444,592 | 61 |
| 16 | [@BillAckman](https://x.com/BillAckman) | 3,191,223 | 3 |
| 17 | [@CathieDWood](https://x.com/CathieDWood) | 3,077,106 | 0 |
| 18 | [@KobeissiLetter](https://x.com/KobeissiLetter) | 2,831,287 | 20 |
| 19 | [@RayDalio](https://x.com/RayDalio) | 2,650,719 | 1 |
| 20 | [@jimcramer](https://x.com/jimcramer) | 2,607,631 | 1 |
| 21 | [@chamath](https://x.com/chamath) | 2,561,516 | 1 |
| 22 | [@APompliano](https://x.com/APompliano) | 2,456,464 | 1 |
| 23 | [@BW](https://x.com/BW) | 2,288,324 | 5 |
| 24 | [@FortuneMagazine](https://x.com/FortuneMagazine) | 2,243,532 | 19 |
| 25 | [@BBCBusiness](https://x.com/BBCBusiness) | 2,152,177 | 0 |
| 26 | [@michaeljburry](https://x.com/michaeljburry) | 2,144,929 | 0 |
| 27 | [@YahooFinance](https://x.com/YahooFinance) | 2,101,059 | 8 |
| 28 | [@markets](https://x.com/markets) | 2,042,293 | 0 |
| 29 | [@DeItaone](https://x.com/DeItaone) | 1,999,626 | 77 |
| 30 | [@PeterSchiff](https://x.com/PeterSchiff) | 1,817,254 | 2 |
| 31 | [@WarrenBuffett](https://x.com/WarrenBuffett) | 1,817,022 | 0 |
| 32 | [@WSJbusiness](https://x.com/WSJbusiness) | 1,776,461 | 0 |
| 33 | [@RampCapitalLLC](https://x.com/RampCapitalLLC) | 1,739,121 | 5 |
| 34 | [@NYSE](https://x.com/NYSE) | 1,705,027 | 1 |
| 35 | [@CNNBusiness](https://x.com/CNNBusiness) | 1,689,153 | 0 |
| 36 | [@theinformation](https://x.com/theinformation) | 1,667,344 | 17 |
| 37 | [@federalreserve](https://x.com/federalreserve) | 1,625,899 | 0 |
| 38 | [@Investingcom](https://x.com/Investingcom) | 1,559,948 | 21 |
| 39 | [@RaoulGMI](https://x.com/RaoulGMI) | 1,531,228 | 1 |
| 40 | [@WSJmarkets](https://x.com/WSJmarkets) | 1,485,772 | 0 |
| 41 | [@PeterLBrandt](https://x.com/PeterLBrandt) | 1,404,976 | 0 |
| 42 | [@RobinhoodApp](https://x.com/RobinhoodApp) | 1,392,771 | 1 |
| 43 | [@Bloomberg](https://x.com/Bloomberg) | 1,388,303 | 0 |
| 44 | [@kevinolearytv](https://x.com/kevinolearytv) | 1,302,751 | 2 |
| 45 | [@andrewrsorkin](https://x.com/andrewrsorkin) | 1,252,480 | 0 |
| 46 | [@TheStreet](https://x.com/TheStreet) | 1,226,922 | 61 |
| 47 | [@SquawkCNBC](https://x.com/SquawkCNBC) | 1,205,839 | 0 |
| 48 | [@Stocktwits](https://x.com/Stocktwits) | 1,202,447 | 1 |
| 49 | [@bbgoriginals](https://x.com/bbgoriginals) | 1,182,986 | 4 |
| 50 | [@StockMKTNewz](https://x.com/StockMKTNewz) | 1,182,566 | 26 |
| 51 | [@nntaleb](https://x.com/nntaleb) | 1,172,606 | 2 |
| 52 | [@USTreasury](https://x.com/USTreasury) | 1,172,501 | 0 |
| 53 | [@SawyerMerritt](https://x.com/SawyerMerritt) | 1,169,607 | 11 |
| 54 | [@GoldmanSachs](https://x.com/GoldmanSachs) | 1,166,175 | 0 |
| 55 | [@LynAldenContact](https://x.com/LynAldenContact) | 1,143,792 | 0 |
| 56 | [@elerianm](https://x.com/elerianm) | 1,127,202 | 5 |
| 57 | [@SJosephBurns](https://x.com/SJosephBurns) | 1,103,552 | 28 |
| 58 | [@Scaramucci](https://x.com/Scaramucci) | 1,100,550 | 5 |
| 59 | [@BlackRock](https://x.com/BlackRock) | 1,087,689 | 0 |
| 60 | [@aleabitoreddit](https://x.com/aleabitoreddit) | 1,074,910 | 0 |
| 61 | [@Downtown](https://x.com/Downtown) | 1,042,046 | 0 |
| 62 | [@SCMPNews](https://x.com/SCMPNews) | 1,041,336 | 41 |
| 63 | [@SecScottBessent](https://x.com/SecScottBessent) | 1,032,640 | 0 |
| 64 | [@financialjuice](https://x.com/financialjuice) | 968,944 | 156 |
| 65 | [@BankofAmerica](https://x.com/BankofAmerica) | 944,914 | 0 |
| 66 | [@LizAnnSonders](https://x.com/LizAnnSonders) | 936,223 | 0 |
| 67 | [@Teslarati](https://x.com/Teslarati) | 935,541 | 13 |
| 68 | [@tradingview](https://x.com/tradingview) | 919,332 | 0 |
| 69 | [@BloombergTV](https://x.com/BloombergTV) | 900,631 | 0 |
| 70 | [@nytimesbusiness](https://x.com/nytimesbusiness) | 899,460 | 0 |
| 71 | [@charliebilello](https://x.com/charliebilello) | 882,231 | 2 |
| 72 | [@FoxBusiness](https://x.com/FoxBusiness) | 880,901 | 4 |
| 73 | [@axios](https://x.com/axios) | 878,778 | 21 |
| 74 | [@jpmorgan](https://x.com/jpmorgan) | 867,481 | 0 |
| 75 | [@steve_hanke](https://x.com/steve_hanke) | 865,845 | 16 |
| 76 | [@Citi](https://x.com/Citi) | 852,318 | 0 |
| 77 | [@HindenburgRes](https://x.com/HindenburgRes) | 844,784 | 0 |
| 78 | [@themotleyfool](https://x.com/themotleyfool) | 839,557 | 1 |
| 79 | [@ecb](https://x.com/ecb) | 838,604 | 0 |
| 80 | [@ARKInvest](https://x.com/ARKInvest) | 822,975 | 0 |
| 81 | [@bgurley](https://x.com/bgurley) | 818,899 | 1 |
| 82 | [@SECGov](https://x.com/SECGov) | 810,506 | 0 |
| 83 | [@markminervini](https://x.com/markminervini) | 808,466 | 1 |
| 84 | [@economics](https://x.com/economics) | 803,106 | 0 |
| 85 | [@morganhousel](https://x.com/morganhousel) | 800,635 | 0 |
| 86 | [@biancoresearch](https://x.com/biancoresearch) | 791,385 | 2 |
| 87 | [@NasdaqExchange](https://x.com/NasdaqExchange) | 782,021 | 0 |
| 88 | [@leadlagreport](https://x.com/leadlagreport) | 766,496 | 11 |
| 89 | [@MorganStanley](https://x.com/MorganStanley) | 765,057 | 0 |
| 90 | [@Nouriel](https://x.com/Nouriel) | 758,935 | 0 |
| 91 | [@CNBCnow](https://x.com/CNBCnow) | 749,453 | 0 |
| 92 | [@TrendSpider](https://x.com/TrendSpider) | 721,303 | 13 |
| 93 | [@CMEGroup](https://x.com/CMEGroup) | 713,062 | 0 |
| 94 | [@BrianFeroldi](https://x.com/BrianFeroldi) | 676,541 | 7 |
| 95 | [@amitisinvesting](https://x.com/amitisinvesting) | 673,854 | 4 |
| 96 | [@fundstrat](https://x.com/fundstrat) | 672,780 | 0 |
| 97 | [@Carl_C_Icahn](https://x.com/Carl_C_Icahn) | 652,752 | 0 |
| 98 | [@DeutscheBank](https://x.com/DeutscheBank) | 636,482 | 0 |
| 99 | [@LukeGromen](https://x.com/LukeGromen) | 635,711 | 1 |
| 100 | [@EricBalchunas](https://x.com/EricBalchunas) | 623,801 | 0 |
