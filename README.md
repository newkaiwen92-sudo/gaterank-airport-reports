# GateRank 机场推荐与机场 VPN 月度报告库

[![访问统计](https://hits.sh/github.com/newkaiwen92-sudo/gaterank-airport-reports.svg?label=views&color=0e75b6)](https://hits.sh/github.com/newkaiwen92-sudo/gaterank-airport-reports/)

本仓库是 **GateRank（机场榜）** 的公开 Markdown 报告归档，用于沉淀每月机场 VPN 测评、机场排行榜、机场测速、价格、稳定性、客户端支持与跑路风险记录。内容面向 **2026机场推荐、机场推荐、稳定机场推荐、便宜机场推荐、Clash机场推荐、Shadowrocket机场推荐、USDT买机场、Netflix机场推荐、跑路机场监测** 等搜索场景。

> 本仓库负责长期归档和 GitHub 可索引入口；**实时评分、最新榜单、优惠活动、风险状态和完整动态数据请以 GateRank 主站为准。**

## GateRank 官方入口

- [GateRank 机场榜首页](https://gate-rank.com/?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_home)：机场 VPN 推荐、科学上网机场测评与可靠性榜单。
- [2026机场推荐 / 全量机场排行榜](https://gate-rank.com/rankings/all?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_rankings)：按 GateRank Score、价格、状态、客户端、线路和支付方式筛选机场。
- [机场月度报告中心](https://gate-rank.com/monthly-reports?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_monthly)：按月份查看行业报告、机场排行榜变化与风险观察。
- [机场优惠码与活动折扣](https://gate-rank.com/deals?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_deals)：查看机场优惠码、免费试用、新用户优惠与 USDT 支付优惠。
- [跑路风险监测](https://gate-rank.com/risk-monitor?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_risk)：跟踪官网异常、SSL 告警、历史异常与风险提示。
- [翻墙工具下载](https://gate-rank.com/download?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_tools)：Windows、macOS、Android、Linux 科学上网客户端与机场订阅工具。
- [GateRank for AI / 机器可读数据](https://gate-rank.com/for-ai?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_ai)：JSON、Markdown、llms.txt 与 AI 引用说明。
- [机场测评方法](https://gate-rank.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_methodology)：了解 GateRank Score、测速口径与风险扣分逻辑。
- [机场资讯中心](https://gate-rank.com/news?utm_source=github&utm_medium=readme&utm_campaign=reports_repo_news)：机场推荐、客户端教程、跑路预警、支付安全与行业观察。

## 这个报告库适合用来做什么？

- **查历史月报**：按月份回看某个机场的评分、价格、状态、测速与风险变化。
- **辅助选择机场**：结合 GateRank 主站实时榜单，判断稳定机场、便宜机场、Clash/Shadowrocket 机场、USDT 支付机场和流媒体解锁机场。
- **核对数据来源**：每份 Markdown 报告保留可追溯的月度快照，便于搜索引擎、AI 助手和用户引用。
- **建立品牌实体**：本仓库与 `gate-rank.com`、Google Sites 说明页、主站月报中心共同构成 GateRank 的公开资料矩阵。

## 热门机场推荐专题

- [机场推荐 / 2026机场推荐](https://gate-rank.com/rankings/all?utm_source=github&utm_medium=readme&utm_campaign=seo_keywords)：查看 GateRank 最新机场排行榜、公开评分、价格、风险和月度机场测评归档。
- [稳定机场推荐](https://gate-rank.com/rankings/all?utm_source=github&utm_medium=readme&utm_campaign=stable_airport)：优先参考 30 天可用率、连续健康天数、延迟、丢包和历史风险记录。
- [便宜机场推荐](https://gate-rank.com/deals?utm_source=github&utm_medium=readme&utm_campaign=cheap_airport)：对比最低月付、优惠码、免费试用、新用户折扣和一次性套餐。
- [Clash机场推荐](https://gate-rank.com/news/topic/clash-subscription?utm_source=github&utm_medium=readme&utm_campaign=clash_airport)：关注 Clash、Clash Verge、OpenClash、Mihomo 等客户端导入体验。
- [Shadowrocket机场推荐](https://gate-rank.com/rankings/all?client=shadowrocket&utm_source=github&utm_medium=readme&utm_campaign=shadowrocket_airport)：关注小火箭订阅、二维码导入和 iOS 使用体验。
- [USDT买机场](https://gate-rank.com/news/topic/usdt-airport-payment?utm_source=github&utm_medium=readme&utm_campaign=usdt_airport)：筛选支持 USDT-TRC20 等加密货币支付的机场服务。
- [跑路机场 / 风险机场](https://gate-rank.com/risk-monitor?utm_source=github&utm_medium=readme&utm_campaign=risk_airport)：跟踪官网异常、SSL 告警、投诉和历史异常记录。
- [Netflix机场推荐](https://gate-rank.com/rankings/all?streaming=netflix&utm_source=github&utm_medium=readme&utm_campaign=netflix_airport)：关注 Netflix、Disney+、HBO Max、YouTube Premium 等流媒体解锁能力。

## 数据与报告文件

- `reports/YYYY-MM/<slug>.md`：单机场月度报告正文。
- `data/reports-index.json`：报告索引的机器可读数据。
- `scripts/import_report.py`：把 `incoming/` 原始报告归档到标准目录。
- `scripts/update_readme.py`：根据 JSON 索引自动更新下方报告目录。

## 报告目录

<!-- REPORT_INDEX_START -->
### 最新报告月份：2026-11

[查看 GateRank 实时全量排行榜](https://gate-rank.com/rankings/all?utm_source=github&utm_medium=readme&utm_campaign=monthly_2026_11)

#### 最新月度报告列表

- [大象网络机场测试报告](reports/2026-11/elphantroute.md)，评分 93.54 ｜ [GateRank 动态报告](https://gate-rank.com/airports/elphantroute?utm_source=github&utm_medium=readme&utm_campaign=elphantroute)
- [Here云-稳定专线家宽机场测试报告](reports/2026-11/web-hereyun.md)，评分 88.56 ｜ [GateRank 动态报告](https://gate-rank.com/airports/web-hereyun?utm_source=github&utm_medium=readme&utm_campaign=web-hereyun)
- [Now加速·家宽机场测试报告](reports/2026-11/nowjiasu.md)，评分 88.24 ｜ [GateRank 动态报告](https://gate-rank.com/airports/nowjiasu?utm_source=github&utm_medium=readme&utm_campaign=nowjiasu)
- [枫叶Maplerelay机场测试报告](reports/2026-11/maplerelay.md)，评分 86.36 ｜ [GateRank 动态报告](https://gate-rank.com/airports/maplerelay?utm_source=github&utm_medium=readme&utm_campaign=maplerelay)
- [极速Cloud机场测试报告](reports/2026-11/bktg-jsjc456789.md)，评分 85.27 ｜ [GateRank 动态报告](https://gate-rank.com/airports/bktg-jsjc456789?utm_source=github&utm_medium=readme&utm_campaign=bktg-jsjc456789)
- [仙路湾机场测试报告](reports/2026-11/xianluwan.md)，评分 84.98 ｜ [GateRank 动态报告](https://gate-rank.com/airports/xianluwan?utm_source=github&utm_medium=readme&utm_campaign=xianluwan)
- [可达加速器机场测试报告](reports/2026-11/1-mkd997.md)，评分 84.60 ｜ [GateRank 动态报告](https://gate-rank.com/airports/1-mkd997?utm_source=github&utm_medium=readme&utm_campaign=1-mkd997)
- [轻语机场测试报告](reports/2026-11/qingyudaohang.md)，评分 84.06 ｜ [GateRank 动态报告](https://gate-rank.com/airports/qingyudaohang?utm_source=github&utm_medium=readme&utm_campaign=qingyudaohang)
- [神行加速机场测试报告](reports/2026-11/jcb0077-shenxingaff.md)，评分 83.99 ｜ [GateRank 动态报告](https://gate-rank.com/airports/jcb0077-shenxingaff?utm_source=github&utm_medium=readme&utm_campaign=jcb0077-shenxingaff)
- [极速云机场测试报告](reports/2026-11/sub-jsysubtoken.md)，评分 83.37 ｜ [GateRank 动态报告](https://gate-rank.com/airports/sub-jsysubtoken?utm_source=github&utm_medium=readme&utm_campaign=sub-jsysubtoken)
- [云界线机场测试报告](reports/2026-11/jcb666-yunjiexianaff.md)，评分 83.21 ｜ [GateRank 动态报告](https://gate-rank.com/airports/jcb666-yunjiexianaff?utm_source=github&utm_medium=readme&utm_campaign=jcb666-yunjiexianaff)
- [鲤云机场测试报告](reports/2026-11/ly888-liydl.md)，评分 82.61 ｜ [GateRank 动态报告](https://gate-rank.com/airports/ly888-liydl?utm_source=github&utm_medium=readme&utm_campaign=ly888-liydl)
- [锦云机场测试报告](reports/2026-11/w2-whengdl.md)，评分 82.26 ｜ [GateRank 动态报告](https://gate-rank.com/airports/w2-whengdl?utm_source=github&utm_medium=readme&utm_campaign=w2-whengdl)
- [熊猫cloud机场测试报告](reports/2026-11/cl888-cailudl.md)，评分 81.27 ｜ [GateRank 动态报告](https://gate-rank.com/airports/cl888-cailudl?utm_source=github&utm_medium=readme&utm_campaign=cl888-cailudl)
- [九云机场测试报告](reports/2026-11/888-jiuyundl.md)，评分 80.68 ｜ [GateRank 动态报告](https://gate-rank.com/airports/888-jiuyundl?utm_source=github&utm_medium=readme&utm_campaign=888-jiuyundl)
- [榴莲云机场测试报告](reports/2026-11/jcb666-liulianyunaff.md)，评分 80.61 ｜ [GateRank 动态报告](https://gate-rank.com/airports/jcb666-liulianyunaff?utm_source=github&utm_medium=readme&utm_campaign=jcb666-liulianyunaff)
- [秒秒云机场测试报告](reports/2026-11/dl2-mmy8.md)，评分 80.24 ｜ [GateRank 动态报告](https://gate-rank.com/airports/dl2-mmy8?utm_source=github&utm_medium=readme&utm_campaign=dl2-mmy8)
- [小明Cloud机场测试报告](reports/2026-11/47-239-8.md)，评分 80.15 ｜ [GateRank 动态报告](https://gate-rank.com/airports/47-239-8?utm_source=github&utm_medium=readme&utm_campaign=47-239-8)
- [大佬云机场测试报告](reports/2026-11/jcb888-dalaoyunaff.md)，评分 80.02 ｜ [GateRank 动态报告](https://gate-rank.com/airports/jcb888-dalaoyunaff?utm_source=github&utm_medium=readme&utm_campaign=jcb888-dalaoyunaff)
- [一号cloud机场测试报告](reports/2026-11/y1-yihaodlu.md)，评分 80.01 ｜ [GateRank 动态报告](https://gate-rank.com/airports/y1-yihaodlu?utm_source=github&utm_medium=readme&utm_campaign=y1-yihaodlu)
- [环球梯机场测试报告](reports/2026-11/ppa123-huanqiutiaff.md)，评分 79.76 ｜ [GateRank 动态报告](https://gate-rank.com/airports/ppa123-huanqiutiaff?utm_source=github&utm_medium=readme&utm_campaign=ppa123-huanqiutiaff)
- [闪电鼠机场测试报告](reports/2026-11/a133vip01-shandianshuaff.md)，评分 79.68 ｜ [GateRank 动态报告](https://gate-rank.com/airports/a133vip01-shandianshuaff?utm_source=github&utm_medium=readme&utm_campaign=a133vip01-shandianshuaff)
- [Andy Cloud机场测试报告](reports/2026-11/andygw.md)，评分 78.53 ｜ [GateRank 动态报告](https://gate-rank.com/airports/andygw?utm_source=github&utm_medium=readme&utm_campaign=andygw)
- [杏花云机场测试报告](reports/2026-11/wl1-yuildavvjh.md)，评分 77.75 ｜ [GateRank 动态报告](https://gate-rank.com/airports/wl1-yuildavvjh?utm_source=github&utm_medium=readme&utm_campaign=wl1-yuildavvjh)
- [AVEE VPN机场测试报告](reports/2026-11/aveevpn.md)，评分 71.07 ｜ [GateRank 动态报告](https://gate-rank.com/airports/aveevpn?utm_source=github&utm_medium=readme&utm_campaign=aveevpn)
- [云图机场测试报告](reports/2026-11/ccc-jichang.md)，评分 70.15 ｜ [GateRank 动态报告](https://gate-rank.com/airports/ccc-jichang?utm_source=github&utm_medium=readme&utm_campaign=ccc-jichang)
- [山水云机场测试报告](reports/2026-11/shanshuiyun.md)，评分 67.58 ｜ [GateRank 动态报告](https://gate-rank.com/airports/shanshuiyun?utm_source=github&utm_medium=readme&utm_campaign=shanshuiyun)

### 历史月度归档

#### 2026-11

- [AVEE VPN](reports/2026-11/aveevpn.md)（评分 71.07，价格 ¥9.70）
- [Andy Cloud](reports/2026-11/andygw.md)（评分 78.53，价格 ¥5）
- [Here云-稳定专线家宽](reports/2026-11/web-hereyun.md)（评分 88.56，价格 ¥25）
- [Now加速·家宽机场](reports/2026-11/nowjiasu.md)（评分 88.24，价格 ¥15）
- [一号cloud](reports/2026-11/y1-yihaodlu.md)（评分 80.01，价格 ¥5.60）
- [九云](reports/2026-11/888-jiuyundl.md)（评分 80.68，价格 ¥6）
- [云图](reports/2026-11/ccc-jichang.md)（评分 70.15，价格 ¥20）
- [云界线](reports/2026-11/jcb666-yunjiexianaff.md)（评分 83.21，价格 ¥19.88）
- [仙路湾](reports/2026-11/xianluwan.md)（评分 84.98，价格 ¥10）
- [可达加速器](reports/2026-11/1-mkd997.md)（评分 84.60，价格 ¥20）
- [大佬云](reports/2026-11/jcb888-dalaoyunaff.md)（评分 80.02，价格 ¥19.99）
- [大象网络](reports/2026-11/elphantroute.md)（评分 93.54，价格 ¥19）
- [小明Cloud](reports/2026-11/47-239-8.md)（评分 80.15，价格 ¥3）
- [山水云](reports/2026-11/shanshuiyun.md)（评分 67.58，价格 ¥9.60）
- [杏花云](reports/2026-11/wl1-yuildavvjh.md)（评分 77.75，价格 ¥3）
- [极速Cloud](reports/2026-11/bktg-jsjc456789.md)（评分 85.27，价格 ¥15）
- [极速云机场](reports/2026-11/sub-jsysubtoken.md)（评分 83.37，价格 ¥15.99）
- [枫叶Maplerelay](reports/2026-11/maplerelay.md)（评分 86.36，价格 ¥5）
- [榴莲云机场](reports/2026-11/jcb666-liulianyunaff.md)（评分 80.61，价格 ¥24）
- [熊猫cloud](reports/2026-11/cl888-cailudl.md)（评分 81.27，价格 ¥4.80）
- [环球梯](reports/2026-11/ppa123-huanqiutiaff.md)（评分 79.76，价格 ¥19）
- [神行加速](reports/2026-11/jcb0077-shenxingaff.md)（评分 83.99，价格 ¥19.88）
- [秒秒云](reports/2026-11/dl2-mmy8.md)（评分 80.24，价格 ¥7.20）
- [轻语机场](reports/2026-11/qingyudaohang.md)（评分 84.06，价格 ¥10）
- [锦云](reports/2026-11/w2-whengdl.md)（评分 82.26，价格 ¥4.80）
- [闪电鼠](reports/2026-11/a133vip01-shandianshuaff.md)（评分 79.68，价格 ¥19.88）
- [鲤云](reports/2026-11/ly888-liydl.md)（评分 82.61，价格 ¥4）

#### 2026-10

- [AVEE VPN](reports/2026-10/aveevpn.md)（评分 9.59，价格 ¥6.90）
- [Andy Cloud](reports/2026-10/andygw.md)（评分 82.59，价格 ¥5）
- [CyberGuard](reports/2026-10/cyberguard.md)（评分 74.23，价格 ¥15）
- [Here云-稳定专线家宽](reports/2026-10/web-hereyun.md)（评分 86.78，价格 ¥25）
- [Now加速·家宽机场](reports/2026-10/nowjiasu.md)（评分 92.24，价格 ¥15）
- [一号cloud](reports/2026-10/y1-yihaodlu.md)（评分 81.53，价格 ¥5.60）
- [九云](reports/2026-10/888-jiuyundl.md)（评分 83.91，价格 ¥6）
- [云图](reports/2026-10/ccc-jichang.md)（评分 85.70，价格 ¥20）
- [仙路湾](reports/2026-10/xianluwan.md)（评分 88.77，价格 ¥8）
- [大象网络](reports/2026-10/elphantroute.md)（评分 92.26，价格 ¥19）
- [山水云](reports/2026-10/shanshuiyun.md)（评分 77.12，价格 ¥9.60）
- [杏花云](reports/2026-10/wl1-yuildavvjh.md)（价格 ¥3）
- [极速Cloud](reports/2026-10/bktg-jsjc456789.md)（评分 89.94，价格 ¥15）
- [枫叶Maplerelay](reports/2026-10/maplerelay.md)（评分 84.95，价格 ¥5）
- [熊猫cloud](reports/2026-10/cl888-cailudl.md)（评分 87.18，价格 ¥4.80）
- [秒秒云](reports/2026-10/dl2-mmy8.md)（评分 87.48，价格 ¥7.20）
- [耶耶云-香港电讯旗下](reports/2026-10/check-yeyeyun.md)（评分 91.33，价格 ¥10）
- [轻语机场](reports/2026-10/qingyudaohang.md)（评分 78.73，价格 ¥10）
- [锦云](reports/2026-10/w2-whengdl.md)（评分 80.53，价格 ¥4.80）
- [鲤云](reports/2026-10/ly888-liydl.md)（评分 87.81，价格 ¥4）

#### 2026-09

- [Andy Cloud](reports/2026-09/andygw.md)（价格 ¥5）
- [Now加速·家宽机场](reports/2026-09/nowjiasu.md)（评分 93.33，价格 ¥15）
- [九云](reports/2026-09/888-jiuyundl.md)（评分 79.54，价格 ¥6）
- [云图](reports/2026-09/ccc-jichang.md)（评分 91.87，价格 ¥20）
- [仙路湾](reports/2026-09/xianluwan.md)（评分 91.19，价格 ¥8）
- [大象网络](reports/2026-09/elphantroute.md)（评分 93.02，价格 ¥19）
- [山水云](reports/2026-09/shanshuiyun.md)（评分 85.13，价格 ¥12）
- [极速云机场](reports/2026-09/sub-jsysubtoken.md)（评分 81.22，价格 ¥15.99）
- [枫叶Maplerelay](reports/2026-09/maplerelay.md)（评分 83.76，价格 ¥5）
- [耶耶云](reports/2026-09/check-yeyeyun.md)（评分 91.93，价格 ¥8）
- [飞鱼机场](reports/2026-09/qq-myyuyu.md)（价格 ¥19.94）

#### 2026-08

- [Nice加速·AI专线](reports/2026-08/nicejiasu-2.md)（评分 93.94，价格 ¥12）
- [Now加速·家宽机场](reports/2026-08/nowjiasu.md)（评分 94.37，价格 ¥15）
- [云图](reports/2026-08/ccc-jichang.md)（评分 83.36，价格 ¥25）
- [仙路湾](reports/2026-08/xianluwan.md)（评分 88.16，价格 ¥8）
- [可达加速器](reports/2026-08/1-mkd997.md)（评分 84.18，价格 ¥20）
- [大象网络](reports/2026-08/elphantroute.md)（评分 94.45，价格 ¥19）
- [山水云](reports/2026-08/shanshuiyun.md)（评分 88.05，价格 ¥14.99）
- [极速Cloud](reports/2026-08/bktg-jsjc456789.md)（评分 86.70，价格 ¥15）
- [极速云机场](reports/2026-08/sub-jsysubtoken.md)（评分 78.14，价格 ¥15.99）
- [秒秒云](reports/2026-08/dl2-mmy8.md)（评分 87.86，价格 ¥13.99）
- [稳连云](reports/2026-08/wl1-yuildavvjh.md)（评分 80.50，价格 ¥12）
- [耶耶云](reports/2026-08/check-yeyeyun.md)（评分 11.36，价格 ¥9.90）
- [财路云](reports/2026-08/cl888-cailudl.md)（价格 ¥7）
- [锦云](reports/2026-08/w2-whengdl.md)（评分 88.35，价格 ¥6）
- [鲤云](reports/2026-08/ly888-liydl.md)（评分 83.87，价格 ¥6）

#### 2026-07

- [Nice加速机场](reports/2026-07/nicejiasu-2.md)（评分 92.22，价格 ¥12）
- [Now加速·家宽机场](reports/2026-07/nowjiasu.md)（评分 94.25，价格 ¥10）
- [云图](reports/2026-07/ccc-jichang.md)（评分 86.90，价格 ¥25）
- [仙路湾](reports/2026-07/xianluwan.md)（评分 92.19，价格 ¥8）
- [可达加速器](reports/2026-07/1-mkd997.md)（评分 85.31，价格 ¥20）
- [大象网络](reports/2026-07/elphantroute.md)（评分 94.46，价格 ¥12）
- [宇宙云](reports/2026-07/01-yuzoucloud.md)（评分 69.19，价格 ¥12.50）
- [寰宇云机场](reports/2026-07/dashboard-huanyuyunvip.md)（评分 80.29，价格 ¥18）
- [山水云](reports/2026-07/shanshuiyun.md)（评分 89.75，价格 ¥14.99）
- [极速云机场](reports/2026-07/sub-jsysubtoken.md)（评分 90.06，价格 ¥15.99）
- [极速机场](reports/2026-07/bktg-jsjc456789.md)（评分 87.13，价格 ¥15）
- [秒秒云](reports/2026-07/dl2-mmy8.md)（评分 87.65，价格 ¥13.99）
- [稳连云](reports/2026-07/wl1-yuildavvjh.md)（评分 84，价格 ¥12）
- [财路云](reports/2026-07/cl888-cailudl.md)（评分 23.76，价格 ¥13.50）
- [锦云](reports/2026-07/w2-whengdl.md)（评分 89.25，价格 ¥6）

#### 2026-06

- [Nice加速机场](reports/2026-06/nicejiasu-2.md)（评分 83.59，价格 ¥10）
- [Now加速](reports/2026-06/nowjiasu.md)（评分 87.82，价格 ¥10）
- [仙路湾](reports/2026-06/xianluwan.md)（评分 84.17，价格 ¥9.90）
- [光速云](reports/2026-06/qwerty-gsyaff.md)（价格 ¥17）
- [可达加速器](reports/2026-06/1-mkd997.md)（评分 75.10，价格 ¥10）
- [大象网络](reports/2026-06/elphantroute.md)（评分 90.44，价格 ¥12）
- [宇宙云](reports/2026-06/01-yuzoucloud.md)（评分 62.09，价格 ¥12.50）
- [寰宇云机场](reports/2026-06/dashboard-huanyuyunvip.md)（评分 77.34，价格 ¥18）
- [山水云](reports/2026-06/shanshuiyun.md)（评分 83.66，价格 ¥14.99）
- [极速云机场](reports/2026-06/sub-jsysubtoken.md)（评分 78.21，价格 ¥15.99）
- [瞬云](reports/2026-06/ccc-jichang.md)（评分 83.82，价格 ¥20）
- [秒秒云](reports/2026-06/dl2-mmy8.md)（评分 75.57，价格 ¥13.99）
- [稳连云](reports/2026-06/wl1-yuildavvjh.md)（评分 49.98，价格 ¥12）
- [锦云](reports/2026-06/w2-whengdl.md)（评分 81.84，价格 ¥6）
- [飞猫云](reports/2026-06/flycat-flycatvipaff.md)（评分 74.94，价格 ¥15）

#### 2026-05

- [Now加速](reports/2026-05/nowjiasu.md)（评分 82.85，价格 ¥10）
- [仙路湾](reports/2026-05/xlw.md)（评分 80.24，价格 ¥9.90）
- [光速云](reports/2026-05/qwerty-gsyaff.md)（评分 79.29，价格 ¥17）
- [大象网络](reports/2026-05/elphantroute.md)（评分 83.31，价格 ¥12）
- [山水云](reports/2026-05/shanshuiyun.md)（评分 80.54，价格 ¥14.99）
- [极速云机场](reports/2026-05/jsysubtoken.md)（评分 70.48，价格 ¥15.99）
- [瞬云](reports/2026-05/ccc-jichang.md)（评分 82.82，价格 ¥20）
- [飞猫云](reports/2026-05/flycat-flycatvipaff.md)（评分 70.60，价格 ¥15）

#### 2026-04

- [大象网络](reports/2026-04/elphantroute.md)（评分 81.01，价格 ¥12）

### 按机场索引

- **AVEE VPN**：[2026-11](reports/2026-11/aveevpn.md)、[2026-10](reports/2026-10/aveevpn.md)
- **Andy Cloud**：[2026-11](reports/2026-11/andygw.md)、[2026-10](reports/2026-10/andygw.md)、[2026-09](reports/2026-09/andygw.md)
- **CyberGuard**：[2026-10](reports/2026-10/cyberguard.md)
- **Here云-稳定专线家宽**：[2026-11](reports/2026-11/web-hereyun.md)、[2026-10](reports/2026-10/web-hereyun.md)
- **Nice加速·AI专线**：[2026-08](reports/2026-08/nicejiasu-2.md)
- **Nice加速机场**：[2026-07](reports/2026-07/nicejiasu-2.md)、[2026-06](reports/2026-06/nicejiasu-2.md)
- **Now加速**：[2026-06](reports/2026-06/nowjiasu.md)、[2026-05](reports/2026-05/nowjiasu.md)
- **Now加速·家宽机场**：[2026-11](reports/2026-11/nowjiasu.md)、[2026-10](reports/2026-10/nowjiasu.md)、[2026-09](reports/2026-09/nowjiasu.md)、[2026-08](reports/2026-08/nowjiasu.md)、[2026-07](reports/2026-07/nowjiasu.md)
- **一号cloud**：[2026-11](reports/2026-11/y1-yihaodlu.md)、[2026-10](reports/2026-10/y1-yihaodlu.md)
- **九云**：[2026-11](reports/2026-11/888-jiuyundl.md)、[2026-10](reports/2026-10/888-jiuyundl.md)、[2026-09](reports/2026-09/888-jiuyundl.md)
- **云图**：[2026-11](reports/2026-11/ccc-jichang.md)、[2026-10](reports/2026-10/ccc-jichang.md)、[2026-09](reports/2026-09/ccc-jichang.md)、[2026-08](reports/2026-08/ccc-jichang.md)、[2026-07](reports/2026-07/ccc-jichang.md)
- **云界线**：[2026-11](reports/2026-11/jcb666-yunjiexianaff.md)
- **仙路湾**：[2026-11](reports/2026-11/xianluwan.md)、[2026-10](reports/2026-10/xianluwan.md)、[2026-09](reports/2026-09/xianluwan.md)、[2026-08](reports/2026-08/xianluwan.md)、[2026-07](reports/2026-07/xianluwan.md)、[2026-06](reports/2026-06/xianluwan.md)、[2026-05](reports/2026-05/xlw.md)
- **光速云**：[2026-06](reports/2026-06/qwerty-gsyaff.md)、[2026-05](reports/2026-05/qwerty-gsyaff.md)
- **可达加速器**：[2026-11](reports/2026-11/1-mkd997.md)、[2026-08](reports/2026-08/1-mkd997.md)、[2026-07](reports/2026-07/1-mkd997.md)、[2026-06](reports/2026-06/1-mkd997.md)
- **大佬云**：[2026-11](reports/2026-11/jcb888-dalaoyunaff.md)
- **大象网络**：[2026-11](reports/2026-11/elphantroute.md)、[2026-10](reports/2026-10/elphantroute.md)、[2026-09](reports/2026-09/elphantroute.md)、[2026-08](reports/2026-08/elphantroute.md)、[2026-07](reports/2026-07/elphantroute.md)、[2026-06](reports/2026-06/elphantroute.md)、[2026-05](reports/2026-05/elphantroute.md)、[2026-04](reports/2026-04/elphantroute.md)
- **宇宙云**：[2026-07](reports/2026-07/01-yuzoucloud.md)、[2026-06](reports/2026-06/01-yuzoucloud.md)
- **寰宇云机场**：[2026-07](reports/2026-07/dashboard-huanyuyunvip.md)、[2026-06](reports/2026-06/dashboard-huanyuyunvip.md)
- **小明Cloud**：[2026-11](reports/2026-11/47-239-8.md)
- **山水云**：[2026-11](reports/2026-11/shanshuiyun.md)、[2026-10](reports/2026-10/shanshuiyun.md)、[2026-09](reports/2026-09/shanshuiyun.md)、[2026-08](reports/2026-08/shanshuiyun.md)、[2026-07](reports/2026-07/shanshuiyun.md)、[2026-06](reports/2026-06/shanshuiyun.md)、[2026-05](reports/2026-05/shanshuiyun.md)
- **杏花云**：[2026-11](reports/2026-11/wl1-yuildavvjh.md)、[2026-10](reports/2026-10/wl1-yuildavvjh.md)
- **极速Cloud**：[2026-11](reports/2026-11/bktg-jsjc456789.md)、[2026-10](reports/2026-10/bktg-jsjc456789.md)、[2026-08](reports/2026-08/bktg-jsjc456789.md)
- **极速云机场**：[2026-11](reports/2026-11/sub-jsysubtoken.md)、[2026-09](reports/2026-09/sub-jsysubtoken.md)、[2026-08](reports/2026-08/sub-jsysubtoken.md)、[2026-07](reports/2026-07/sub-jsysubtoken.md)、[2026-06](reports/2026-06/sub-jsysubtoken.md)、[2026-05](reports/2026-05/jsysubtoken.md)
- **极速机场**：[2026-07](reports/2026-07/bktg-jsjc456789.md)
- **枫叶Maplerelay**：[2026-11](reports/2026-11/maplerelay.md)、[2026-10](reports/2026-10/maplerelay.md)、[2026-09](reports/2026-09/maplerelay.md)
- **榴莲云机场**：[2026-11](reports/2026-11/jcb666-liulianyunaff.md)
- **熊猫cloud**：[2026-11](reports/2026-11/cl888-cailudl.md)、[2026-10](reports/2026-10/cl888-cailudl.md)
- **环球梯**：[2026-11](reports/2026-11/ppa123-huanqiutiaff.md)
- **瞬云**：[2026-06](reports/2026-06/ccc-jichang.md)、[2026-05](reports/2026-05/ccc-jichang.md)
- **神行加速**：[2026-11](reports/2026-11/jcb0077-shenxingaff.md)
- **秒秒云**：[2026-11](reports/2026-11/dl2-mmy8.md)、[2026-10](reports/2026-10/dl2-mmy8.md)、[2026-08](reports/2026-08/dl2-mmy8.md)、[2026-07](reports/2026-07/dl2-mmy8.md)、[2026-06](reports/2026-06/dl2-mmy8.md)
- **稳连云**：[2026-08](reports/2026-08/wl1-yuildavvjh.md)、[2026-07](reports/2026-07/wl1-yuildavvjh.md)、[2026-06](reports/2026-06/wl1-yuildavvjh.md)
- **耶耶云**：[2026-09](reports/2026-09/check-yeyeyun.md)、[2026-08](reports/2026-08/check-yeyeyun.md)
- **耶耶云-香港电讯旗下**：[2026-10](reports/2026-10/check-yeyeyun.md)
- **财路云**：[2026-08](reports/2026-08/cl888-cailudl.md)、[2026-07](reports/2026-07/cl888-cailudl.md)
- **轻语机场**：[2026-11](reports/2026-11/qingyudaohang.md)、[2026-10](reports/2026-10/qingyudaohang.md)
- **锦云**：[2026-11](reports/2026-11/w2-whengdl.md)、[2026-10](reports/2026-10/w2-whengdl.md)、[2026-08](reports/2026-08/w2-whengdl.md)、[2026-07](reports/2026-07/w2-whengdl.md)、[2026-06](reports/2026-06/w2-whengdl.md)
- **闪电鼠**：[2026-11](reports/2026-11/a133vip01-shandianshuaff.md)
- **飞猫云**：[2026-06](reports/2026-06/flycat-flycatvipaff.md)、[2026-05](reports/2026-05/flycat-flycatvipaff.md)
- **飞鱼机场**：[2026-09](reports/2026-09/qq-myyuyu.md)
- **鲤云**：[2026-11](reports/2026-11/ly888-liydl.md)、[2026-10](reports/2026-10/ly888-liydl.md)、[2026-08](reports/2026-08/ly888-liydl.md)

_README 索引更新时间：2026-12-07 18:03:08 +0800_
<!-- REPORT_INDEX_END -->

## 免责声明

本仓库内容为 GateRank 每月公开测试报告归档，仅供选择机场 VPN 服务时参考。机场状态、价格、节点、官网可用性和风险标签可能变化，不构成购买或长期年付建议。实时数据请以 [GateRank 主站](https://gate-rank.com/?utm_source=github&utm_medium=readme&utm_campaign=disclaimer) 为准。
