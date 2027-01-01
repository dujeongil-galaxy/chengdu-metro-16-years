> 语言：**中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
> **README 同步规则（2026-12-05 新增，长期有效）**：中文 README 一旦更新，其他语言 README（English / 日本語 / 한국어）必须同步翻译并更新；不允许只改中文源文、让译文停在旧版本。
> **CI 推送规则（2026-12-07 新增，长期有效）**：每次推送前必须先在本地跑一遍全量校验、确认所有 CI 检查项全绿，全绿才准推送；禁止推完再补验、等 CI 红了再修——「推完才出问题」会不断触发邮件告警。README 改动也要四语同步后再推。
> **推送硬规则（机器强制，2026-12-07 定）**：本机 `.git/hooks/pre-push` 已装好，推送时自动跑全量校验；任一校验项判红，push 直接被拒——这不是靠自觉，是钩子拦截。禁止用 `--no-verify` 绕过，禁止推完再补验。


# 成都地铁16年 · 线网生长全记录

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

一个基于抖音视频《刻度》的数据可视化网页：按真实开通时间，把成都地铁从 1 条线到 18 条线、758 公里的生长过程重新「播放」一遍。

纯前端单文件（`index.html`），无构建、无依赖、无外部字体，双击就能看。

## 页面里有什么

### 2026-12-04 · 友链新增 crab-pain（二次改名 one-crab-note → crab-pain）
- 站长要求改名后重新挂友链；本站友链列表新增「螃蟹有痛觉吗？」→ https://dujeongil-galaxy.github.io/crab-pain/ ，位置在投资理财之前（按建仓时间，crab-pain 2026-12-04 最晚）。
- 旧域名 one-crab-note 已 404，本站从无该链接，无需回潮处理。


- **线网生长动画**：浅色成都地图底图上，按官方线路标识色逐条「画」出真实走向的线路，车站以白底彩圈逐段点亮；左上角日期与事件、右上角里程/线路/车站随每一步滚动，左下角图例同步点亮已开通线路。可拖动时间轴、可播放/单步。
- **里程曲线**：2010—2026 累计运营里程，带光滑曲线绘制动画、关键节点标注、五线齐发高亮。
- **客流**：650 万人次/日、2025 全年 22.56 亿、单日峰值 1003.09 万、累计 180 亿，滚动到视口时数字补间。
- **在建**：18 号线三期、S11 成德线、S5 成眉线。
- **里程碑列表**：15 个节点，点任意一行，上面的线网会回到那一天。

## 数据节点

| 时间 | 里程 | 线路 | 车站 | 事件 |
| --- | --- | --- | --- | --- |
| 2010.09.27 | 18.5 km | 1 | — | 1 号线一期开通（升仙湖—世纪城） |
| 2013.06.08 | 49.7 km | 2 | 41 | 2 号线接入 |
| 2016.07.31 | 101.4 km | 4 | 75 | 3、4 号线开通，里程破百 |
| 2017.12.06 | 161.8 km | 6 | 112 | 7 号线成环、10 号线一期 |
| 2018.12.26 | 217.8 km | 6 | 150 | 3 号线二三期、1 号线三期 |
| 2019.12.27 | 275.2 km | 8 | 196 | 5 号线一二期 |
| 2019.12.27 | 341.2 km | 8 | 235 | 同日继续扩容 |
| 2020.12.18 | 442.2 km | 10 | 273 | 6 号线、8 号线 |
| 2020.12.18 | 510.0 km | 12 | 300 | 同日突破 500 公里 |
| 2020.12.18 | 556.3 km | 14 | 315 | 五线齐发，一天 +114 公里 |
| 2023.11.28 | 598.7 km | 14 | 323 | 19 号线二期 |
| 2024.09.29 | 637.4 km | 15 | 329 | 资阳线开通 |
| 2025.09.17 | 674.0 km | 16 | 356 | 10 号线三期 |
| 2025.12.16 | 735.6 km | 18 | 383 | 30 号线一期 |
| 2026.10.30 | 758.0 km | 18 | 383 | 最终画面 |

客流：日均约 650 万人次；2025 年全年 22.56 亿人次；2025.12.31 单日 1003.09 万人次；截至 2026.10 累计突破 180 亿人次。

## 说明

- 数据取自视频画面中的字幕与图表，用于可视化复现，可能与官方口径存在细微差异。
- 线网图**参照真实地理走向绘制**（环线、水系、主要走廊、市域轮廓），但为示意底图，非测绘级精度，车站位置与线形均有简化。
- 线路颜色取官方标识色（1 号线深蓝、2 号线橙、3 号线洋红、4 号线绿、7 号线浅青等）。
- 2021、2022 两年没有新线开通，所以里程在这两年是平的，动画里也如实保留了这个停顿。
- 同一天内多次开通的节点（如 2020.12.18 五线齐发）在动画里拆成连续几步，便于观察。

## 本地预览

```bash
# 直接打开
open index.html        # macOS
explorer index.html    # Windows

# 或起一个本地服务
python3 -m http.server 8000
```

## 原视频

抖音《刻度》：[v.douyin.com/THbBlZ_4pL8](https://v.douyin.com/THbBlZ_4pL8/)

数据复刻与可视化实现：本项目作者。仅作学习与展示用途。

## 变更记录

- 2026-12-04：首页友情链接「哈韩的一个理由」指向的仓库由 `a-reason-for-korea` 改名 `why-i-like-korea`，旧 Pages 路径 404，链接同步改新域名。仅改 `index.html` 一处 href。

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
