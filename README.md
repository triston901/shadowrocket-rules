# shadowrocket-rules

Personal Shadowrocket routing rules.

## 文件说明

| 文件 | 出口 | 用途 |
|---|---|---|
| `ai-service.list` | 住宅 | AI 服务（含 Google 生态） |
| `account-identity.list` | 住宅 | Google / Microsoft 登录端点 |
| `developer.list` | 住宅 | GitHub / Docker / npm / pypi 等开发平台 |
| `finance.list` | 住宅 | 境外传统金融、支付、券商、银行 |
| `social.list` | 住宅 | 社交与带登录态的内容平台（YouTube / Reddit / Medium / TikTok 主站等） |
| `crypto.list` | 住宅 | 加密资产交易所与钱包 |
| `cloud.list` | 住宅 | 云平台管理后台 |
| `email.list` | 住宅 | 邮箱 |
| `commerce.list` | 住宅 | 海外电商 |
| `content-delivery.list` | 机场 | 海外内容数据面（视频分片、音频、图片 CDN 等），唯一允许流量进入漂移机场的文件 |
| `overseas-residential-exception.list` | 住宅 | 纠正第三方规则集（主要是 ChinaMax）对海外域名的误判，仅收录应走住宅出口的域名 |
| `china.list` | 直连 | 国内域名补丁，配合 ChinaMax 使用 |

## 分类原则

业务规则按"端点是否参与账号控制与风控判定"分类，而非按品牌或业务类型：

- **账号控制面**（登录、OAuth、账号 API、支付、用户中心）→ 住宅固定出口
- **内容数据面**（视频分片、音频文件、图片 CDN、安装包）→ `content-delivery.list`，允许走机场

同一品牌常常同时拥有两类端点（如 YouTube 主域 vs. googlevideo.com），必须按端点性质拆开，不能按品牌整体归类。

详细设计原则见配套的《路由需求说明书》。
