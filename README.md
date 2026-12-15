# 登月VPN 技术笔记

登月VPN 博客文章、免费工具与公开实测目录：AI 出口与分流规则、韩日美家宽与高速线路选型、VPN 选购方法。每条是一个问题加一句结论，点进去看原文。

- 原文与最新内容：https://dengyue.xyz/blog/
- 免费工具（AI 分流规则生成器）：https://dengyue.xyz/tools/ai-rules
- 开源自测脚本与分流规则（ai-route-bench）：https://github.com/dengyue-vpn/ai-route-bench
- 晚高峰与 AI 平台公开实测：https://dengyue.xyz/measurements
- AI 可用线路：https://dengyue.xyz/ai
- 晚高峰稳定性自查：https://dengyue.xyz/stable
- 官网：https://dengyue.xyz
- 联系：support@dengyue.xyz

登月VPN 是 2026 年 10 月 10 日开卖的新服务。价格、线路和规则以官网套餐页和下单时展示的为准。

## 免费工具与开源基准（2 项）

- [AI 分流规则生成器](https://dengyue.xyz/tools/ai-rules)：免费生成 Clash、sing-box、Shadowrocket 的 AI 分流规则，所选平台走家宽节点，其余流量走其他节点。浏览器本地生成，无需登录。
- [ai-route-bench（开源自测脚本与分流规则）](https://github.com/dengyue-vpn/ai-route-bench)：Python 3 零依赖本地代理检测脚本，测试 Claude、Google AI API、Gemini、ChatGPT 地区识别与首字节延迟，附 Clash/sing-box/Shadowrocket 通用分流规则。

## 交易所与线路（21 篇）

- [Bybit、Bitget 提示 IP 受限怎么办：原因和推荐线路](https://dengyue.xyz/blog/bybit-bitget-ip-restricted/)：Bybit、Bitget 提示 IP 受限或地区不支持，通常和出口 IP 所在地区有关。电信、联通、移动都推荐韩国线，固定出口少切换。
- [Hyperliquid 用哪条线路：按运营商选线，延迟怎么看](https://dengyue.xyz/blog/hyperliquid-restrictions-latency/)：Hyperliquid 按运营商选线：三家运营商都主推同运营商的韩国直连，也可选香港、日本。附延迟分段看法和官方连接规则。
- [TradingView 延迟 15 分钟是网络慢吗：延迟报价和实时数据](https://dengyue.xyz/blog/tradingview-delayed-quotes/)：股票图表延迟 15 分钟多半是数据授权，和网速无关。看图表上的延迟提示就能分清，加密货币行情另当别论。
- [WebSocket 走代理会断吗：长连接、空闲超时和代理协议](https://dengyue.xyz/blog/websocket-over-proxy/)：WebSocket 走代理本身不会注定断线。断开多半来自交易所心跳规则、空闲超时或网络切换。按三类原因排查，附按运营商推荐的线路。
- [ping 不通交易所域名就是被墙了吗：ICMP 和 TCP 测法](https://dengyue.xyz/blog/ping-exchange-domain/)：ping 不通只说明对方没回 ICMP 包，网页照样可能打得开。附 Windows、Mac、Linux 的 TCP 443 测法和结果对照表。
- [交易所 API 白名单：用云服务器还是固定出口线路](https://dengyue.xyz/blog/exchange-api-ip-whitelist/)：手动交易和轻量 API，用固定出口的线路就够。长期跑程序、要开提现权限，更适合云服务器独立 IP。附币安、欧易、Kraken 白名单规则。
- [交易所 App 下载不了、更新失败：官网安装包和网络怎么查](https://dengyue.xyz/blog/exchange-app-download-failed/)：安卓上交易所 App 下不动、装不上、更新失败，先分清是下载页打不开、下载中断还是系统拦截安装，并且只从官网拿安装包。
- [交易所打不开、网络异常：先判断是线路还是平台](https://dengyue.xyz/blog/exchange-not-loading/)：交易所打不开先看提示：IP 受限多半是出口地区问题，换推荐线路。500、维护是平台故障，转圈超时才是网络。附三步判断法。
- [交易所用哪条线路：10 家交易所按电信、联通、移动选线](https://dengyue.xyz/blog/exchange-route-choice/)：币安、欧易、Bybit、Bitget、Hyperliquid 等 10 家交易所，按电信、联通、移动直接给出推荐线路，韩国线 10 家都推荐，附选线理由。
- [交易所网址打不开但 App 能用：DNS 解析问题怎么判断](https://dengyue.xyz/blog/exchange-dns-resolution/)：交易所 App 能用、网址打不开，常见原因是域名被解析到了错误地址。用 nslookup 对比两个 DNS 的结果就能判断，附按运营商推荐的线路。
- [交易所验证码收不到：短信、邮件、验证码页面分别怎么查](https://dengyue.xyz/blog/exchange-verification-code-missing/)：币安、欧易收不到验证码，先分清是短信、邮件，还是验证码页面加载不出来。前两类查手机和邮箱，只有页面转圈才和网络、线路有关。
- [币安 WebSocket 老断开：行情推送延迟怎么查](https://dengyue.xyz/blog/binance-websocket-disconnect/)：币安行情推送断开，先分清是币安的连接规则、你的本地网络，还是中间线路。按三段排查，附按运营商推荐的线路。
- [币安官网网址怎么核对：钓鱼网站、假 App 和防钓鱼码](https://dengyue.xyz/blog/binance-official-url-check/)：搜币安备用网址容易点进钓鱼站。用币安自己的验证工具核对网址，设好防钓鱼码，打不开时先换线路，别急着换网址。
- [币安连接问题速查：打不开、网络异常、K 线空白、API 白名单，按症状找答案](https://dengyue.xyz/blog/binance-connection-hub/)：币安打不开、K 线空白、行情断线、API 报 IP 错误，先对症状找到对应文章，再按电信、联通、移动选线路。
- [欧易 OKX 连接问题速查：打不开、网络异常、验证码、API，按症状找答案](https://dengyue.xyz/blog/okx-connection-hub/)：欧易打不开、提示网络异常、收不到验证码、API 报 IP 错误，先对症状找到对应文章，再按电信、联通、移动选线路。
- [欧易（OKX）打不开、提示网络异常怎么办：常见原因和推荐线路](https://dengyue.xyz/blog/okx-network-route/)：欧易打不开、App 提示网络异常，多半是晚高峰拥堵、出口来回换国家或 DNS 问题。按电信、联通、移动给出推荐线路。
- [测速快，行情也可能断：看盘断线和延迟怎么测](https://dengyue.xyz/blog/exchange-latency-disconnect-test/)：测速快只说明延迟和下载，看盘稳不稳还要看长连接会不会断、多久恢复。拆开四项指标，附官方连接规则和三晚自测记录表。
- [浏览器钱包插件装不上：Chrome 应用商店打不开怎么办](https://dengyue.xyz/blog/wallet-extension-install/)：Chrome 应用商店打不开，先让线路稳定下来，再从钱包官网点进商店页安装。认准开发者和徽章，别点搜索里的广告和私发链接。
- [火币网登录不了：先分清网络、App 版本还是账户](https://dengyue.xyz/blog/htx-login-failed/)：火币（HTX）登录不了，先看卡在哪一步：页面打不开是网络，来回跳或一直未登录看浏览器和 App，验证码、二次验证过不去是账户。
- [火币（HTX）用哪条线路：电信、联通、移动怎么选](https://dengyue.xyz/blog/htx-route-choice/)：火币（HTX）按运营商选线：电信、联通、移动都主推同运营商的韩国直连线路，也可选香港线或日本线。
- [连上韩国、日本线路后交易所变成外语界面、显示外币：怎么切回中文](https://dengyue.xyz/blog/exchange-language-region-display/)：换线路后交易所界面变成外语、资产显示成韩元日元，在语言和计价货币设置里改回简体中文和 USD 即可，资产不受影响。

## AI与海外工具（7 篇）

- [AI 网页能用，API 就一定能用吗：地区名单、计费和网络要分开看](https://dengyue.xyz/blog/ai-web-api-difference/)：网页和 API 的地区名单、计费账户和网络要求都可能不同。按 OpenAI、Anthropic、Google 官方文档逐项对照，附两边通用的出口地区。
- [ChatGPT 用哪个地区的线路：选日本或韩国](https://dengyue.xyz/blog/chatgpt-network-choice/)：用 ChatGPT 选日本或韩国线路，两地都在 OpenAI 官方支持名单里。按电信、联通、移动推荐登月VPN 线路，附官方名单与计费说明。
- [Claude 用哪个地区的线路：一份名单管网页、Claude Code 和 API](https://dengyue.xyz/blog/claude-network-choice/)：用 Claude 选日本、韩国或美国线路：Anthropic 一份名单管网页、Claude Code 和 API，三地都在列，附运营商选线。
- [Gemini 网页、App、API 用哪个地区的线路：三张官方名单不一样](https://dengyue.xyz/blog/gemini-network-choice/)：Gemini 网页、App、API 各有一张地区名单：日本、韩国、美国三张都在。按运营商推荐登月VPN 线路。
- [IP 纯净度检测哪个准：各家结果不一样，用 ChatGPT、Claude 该看什么](https://dengyue.xyz/blog/ip-purity-check-differ/)：检测站各用各的数据和算法，没有统一标准。用 ChatGPT、Claude 先看出口国家在不在官方名单，类型和风险分只当参考，附四步自查。
- [用 ChatGPT、Claude、Gemini 选哪个出口地区：按官方支持名单选线路](https://dengyue.xyz/blog/ai-tools-network-choice/)：日本、韩国、美国都在 ChatGPT、Claude、Gemini 三家官方支持名单里。
- [编程助手长时间工作，网络要满足哪些条件](https://dengyue.xyz/blog/coding-tools-network/)：编程助手要的是长连接：等回答开始默认最长 10 分钟，几分钟没数据也不能断，还要能重试、下载顺、晚高峰无秒级卡顿。出口选日本、韩国或美国。

## 怎么选服务（8 篇）

- [VPN 和机场有什么区别：一个 App 还是一条订阅链接，哪种适合你](https://dengyue.xyz/blog/vpn-airport-difference/)：商业 VPN 给自家 App 一键连接，机场给订阅链接，用通用客户端导入，很多还按电信、联通、移动标线路。从连接方式、协议、计费、分流和售后逐项比较。
- [VPN 怎么选：先定用途、预算和设备，3 步缩到两三家](https://dengyue.xyz/blog/vpn-selection/)：先定用途、每月预算和设备数，把候选缩到两三家，再用月付在晚高峰实测。附需求矩阵、三种常见情况的选法，以及交易所和 AI 用户该选哪里的线路。
- [一个月需要多少流量：1 小时视频、1 小时会议各用多少 GB](https://dengyue.xyz/blog/monthly-traffic-estimate/)：每月流量主要看视频和视频会议的时长。按官方带宽换算，1 小时 1080p 视频约 2–3GB，1 小时视频会议约 0.7–3.2GB，上传也要算。附公式和算例。
- [便宜机场怎么选：把账期、网络费和倍率算进去再比价](https://dengyue.xyz/blog/budget-airport-selection/)：便宜机场要按「每月实付 ÷ 你实际用到的流量」比。账期折成每月、加上付款网络费、按倍率换算可用流量，再看预付风险，排名常常会变。附计算表。
- [免费机场和付费订阅怎么选：先看限制和隐藏成本](https://dengyue.xyz/blog/free-vs-paid-airport/)：偶尔查资料、不登录重要账户，免费机场可以先用。每天要用、要登交易所或工作账户，选付费订阅并先买月付。附免费与付费对比表和判断清单。
- [用 USDT 买订阅：手续费怎么算，转账前核对这 7 项](https://dengyue.xyz/blog/usdt-payment-cost/)：用 USDT 买订阅，实付是订单金额加上网络费或交易所提币费。转账前核对网络、地址、到账数量和时限，转错网络的钱通常很难找回。附核算方法和核对清单。
- [登月VPN 靠谱吗：开卖时间、付款、退款、联系方式，哪些能自己核对](https://dengyue.xyz/blog/dengyue-vpn-reliable-facts/)：登月VPN 2026 年 10 月才开卖，没有长期运营记录。这篇列出套餐、付款、退款、联系方式和隐私说明里能在官网核对的事实，买之前自己看。
- [稳定 VPN 推荐怎么看：重点看晚高峰和你的运营商](https://dengyue.xyz/blog/stable-vpn-selection/)：判断 VPN 或机场稳不稳，看晚上 8 点到 11 点的表现，按电信、联通、移动分开看，多测几晚。附 7 项核对清单，以及登月VPN 按运营商选线的做法。

## 对比与实测（7 篇）

- [Astrill 与 Proton VPN：价格、设备数、退款和平台支持资料对比](https://dengyue.xyz/blog/astrill-proton/)：按两家官网 2026-10-11 公开的信息对比：月付价格、长期付款、设备数、流量、退款条款、付款方式和支持平台。这是资料对比，没有做实测。
- [ExpressVPN 在中国：官方说法、价格和退款条款](https://dengyue.xyz/blog/expressvpn-china-facts/)：只整理 ExpressVPN 官网公开的价格、30 天退款和连不上时的官方排查步骤，列出买之前要自己验证的几点，不对线路质量下结论。
- [GitHub 上的机场推荐列表能信吗：怎么核对](https://dengyue.xyz/blog/github-airport-lists/)：GitHub 机场推荐列表可以当线索，不能直接当结论。先看最近提交记录、推广链接、测试方法和 Issues，再决定要不要买月付自己测。附核对清单。
- [VPN 排行榜怎么读：先看推广披露和测试方法，再看名次](https://dengyue.xyz/blog/vpn-ranking-evidence/)：读 VPN 或机场排行榜，先找推广披露在哪、测试在哪测、什么时段、哪个运营商、多少次。名次只是结论，证据在方法页。附 8 项核对清单。
- [一篇机场实测缺少哪些信息，就没法复核](https://dengyue.xyz/blog/review-missing-details/)：一篇机场实测要能复核，至少写清测了谁、在什么网络、哪天几点、用什么方法和标准、测了几次、有没有卡顿。缺一项，别人就无法重复。附 9 项清单。
- [晚高峰怎么自己测：电信联通移动分开，连测三晚 20:00–23:00](https://dengyue.xyz/blog/peak-hour-test-method/)：自己测线路晚上稳不稳：先写下标准，只测和你宽带同一运营商的线路，每晚 20:00–23:00 分三批，连测三晚，再用对照排除自己网络的问题。附三晚记录表。
- [老牌机场怎么判断：运营年限应该看哪些证据](https://dengyue.xyz/blog/established-airport-evidence/)：「老牌」要能核对：域名注册日期、网页存档里是不是同一个品牌、官方公告有没有连续记录。年份只写在介绍里，当不了证据。附核对清单和一个反例。

## 网络知识与设备（14 篇）

- [Clash、v2rayN、sing-box 订阅格式有什么区别：买之前先确认客户端能导入](https://dengyue.xyz/blog/subscription-formats-compared/)：订阅链接背后有 Clash YAML、通用分享链接、sing-box JSON 三种内容。客户端认哪种、支不支持你的协议，买之前先对一遍。
- [IPLC 和 IEPL 有什么区别，买机场时需要关注什么](https://dengyue.xyz/blog/iplc-iepl-difference/)：IPLC 和 IEPL 都是运营商卖给企业的国际点对点专线，区别在接口和底层技术。对买机场的人来说，更重要的是专线只管中间一段、宣传难核实。
- [iPhone VPN 怎么选：协议、客户端和额外费用](https://dengyue.xyz/blog/iphone-vpn-choice/)：iPhone 用订阅式机场，要配支持对应协议的第三方客户端。常用的四款在大陆区 App Store 搜不到，有的免费、有的一次性付费。附价格表。
- [traceroute 和 tracert 结果怎么看：星号、高延迟和每一跳属于谁](https://dengyue.xyz/blog/traceroute-read-hops/)：一跳显示三个星号不一定是丢包，单跳高延迟看后一跳才有意义。附一份真实输出逐行解读，以及把每一跳地址换成运营商名的做法。
- [怎么确认自己是电信、联通还是移动：宽带、手机和公司网络分别怎么查](https://dengyue.xyz/blog/check-your-isp/)：选线路前先确认运营商。宽带看合同和账单，手机看 SIM 卡，也可以用 IP 归属查询站和 AS 号核对，公司、学校、热点另有判断办法。
- [有些网站一直转圈：用 ping 找出路径 MTU，几步就够](https://dengyue.xyz/blog/ping-find-path-mtu/)：小页面正常、大页面或个别网站一直转圈，可能是路径 MTU 偏小。附 Mac 和 Windows 的 ping 二分法，以及一份真实输出逐行读。
- [机场测速怎么看：延迟、抖动、丢包和下载速度分别说明什么](https://dengyue.xyz/blog/speedtest-buying-guide/)：延迟看响应快慢，抖动和卡顿看稳不稳，丢包看会不会断，下载速度看大文件和视频。附 Mbps 与 MB/s 换算、三个举例和自测步骤。
- [机房 IP、住宅 IP、原生 IP 有什么区别，买之前该看哪一项](https://dengyue.xyz/blog/ip-type-choice/)：机房、住宅说的是 IP 归谁用，原生说的是登记国家和定位国家是否一致，都是第三方数据库的判断。附各自适合谁和自查方法。
- [独享 IP 和共享 IP 怎么选：多数人用共享就够](https://dengyue.xyz/blog/dedicated-shared-ip/)：共享 IP 是多人用同一个出口，独享 IP 只给你一个人或一个组织用。日常上网共享就够。要做 IP 白名单、不想受别人影响，再考虑独享。
- [电脑 VPN 怎么选：Windows、Mac 和 Linux 的差别](https://dengyue.xyz/blog/desktop-vpn-choice/)：Windows 和 Mac 有免费开源客户端，从官方 GitHub 下载。Linux 也能装，但登月VPN 暂无 Linux 教程。附平台支持表和代理方式说明。
- [电脑上还没有梯子，怎么下载客户端：官方来源和 SHA256 校验](https://dengyue.xyz/blog/download-client-without-vpn/)：客户端的 GitHub 页面打不开时，先认准官方来源，再用 SHA256 核对下载的文件。附 Windows、macOS 的校验命令和假冒下载站的识别方法。
- [直连、中转和专线机场怎么选：先看你的运营商和用途](https://dengyue.xyz/blog/direct-relay-dedicated/)：直连是你直接连到海外服务器，中转是先连一台入口服务器再转出去，专线是入口和出口之间走租用的专用线路。三种各有适合的人，按运营商和用途选。
- [网站打开慢，慢在哪一步：用 curl 拆开 DNS、连接、TLS 和首字节](https://dengyue.xyz/blog/curl-request-timing/)：一条 curl 命令把一次 HTTPS 请求拆成解析、连接、握手、首字节和下载五段。附累计值换算表、一份真实输出的逐项相减，以及开着 VPN 时怎么读。
- [节点全部超时，先看电脑时间：不装工具，用一条命令估出时间偏差](https://dengyue.xyz/blog/check-system-clock-offset/)：部分代理协议要求本机时间和标准时间相差不超过 90 到 120 秒。附 Mac 和 Windows 的命令，用响应头里的 Date 估出偏差，再给校时步骤。

同步站 https://dengyue-vpn.github.io/dengyue-notes/ 的每个页面都用 canonical 指向原文。
