# shadowrocket-rules

> **状态说明**：本仓库最初用于个人 Shadowrocket 路由规则配置。目前日常代理客户端已切换为 Stash、不再使用 Shadowrocket，但本仓库中的 **11 份规则清单**已被现行 Stash 配置继承，并通过 `jsDelivr` 定时自动拉取。
>
> **运维提醒（切勿误操作）**：
> * **请勿删除本仓库**；
> * **请勿重命名本仓库或修改主分支名称**；
> * **请勿将仓库可见性由 `Public`（公开）改为 `Private`（私有）**（`jsDelivr` 仅支持读取公开仓库，改私有会导致 Stash 拉取规则失败）。

## 文件说明

| 文件 | 原设计出口 | 当前 Stash 继承状态 | 用途 |
| :--- | :--- | :--- | :--- |
| `ai-service.list` | 住宅 | 已继承（境外 DNS 解析） | AI 服务（含 Google 生态） |
| `account-identity.list` | 住宅 | 已继承（境外 DNS 解析） | Google / Microsoft 登录端点 |
| `developer.list` | 住宅 | 已继承（境外 DNS 解析） | GitHub / Docker / npm / PyPI 等开发平台 |
| `finance.list` | 住宅 | 已继承（境外 DNS 解析） | 境外传统金融、支付、券商、银行 |
| `social.list` | 住宅 | 已继承（境外 DNS 解析） | 社交与带登录态的内容平台（YouTube / Reddit / Medium / TikTok 主站等） |
| `crypto.list` | 住宅 | 已继承（境外 DNS 解析） | 加密资产交易所与钱包 |
| `cloud.list` | 住宅 | 已继承（境外 DNS 解析） | 云平台管理后台 |
| `email.list` | 住宅 | 已继承（境外 DNS 解析） | 邮箱 |
| `commerce.list` | 住宅 | 已继承（境外 DNS 解析） | 海外电商 |
| `overseas-residential-exception.list` | 住宅 | 已继承（境外 DNS 解析） | 纠正第三方规则集（主要是 ChinaMax）对海外域名的误判，仅收录应走住宅出口的域名 |
| `china.list` | 直连 | 已继承（国内 DNS 解析与国内直连） | 国内域名补充清单，配合 ChinaMax 使用 |
| `content-delivery.list` | 机场 | 未被 Stash 引用（历史留存） | 原用于海外内容数据面（视频分片、音频、图片 CDN 等），现行 Stash 已改用内置规则集 |

## 历史分类原则（原 Shadowrocket 阶段）

原业务规则按“端点是否参与账号控制与风控判定”分类，而非按品牌或业务类型：

* **账号控制面**（登录、OAuth、账号 API、支付、用户中心）→ 住宅固定出口
* **内容数据面**（视频分片、音频文件、图片 CDN、安装包）→ `content-delivery.list`，允许走机场

同一品牌常常同时拥有两类端点（如 YouTube 主域 vs. `googlevideo.com`），按端点性质拆开归类。现行 Stash 阶段的完整路由与程序绑定原则，详见本地配套说明文档 `Stash_双轨主配置_*_代理需求说明书.md`（当前基线：`Stash_双轨主配置_V1.6.12_mac_代理需求说明书.md`）。
