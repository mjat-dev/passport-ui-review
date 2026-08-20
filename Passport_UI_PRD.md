# Contributor Passport UI PRD

## 1. 页面要解决什么

Passport 是贡献者的只读汇总页，不是资料填写页。

页面按一条顺序回答五个问题：

1. **Identity**：我是谁。
2. **Proof**：我已经证明了什么。
3. **Reputation**：我当前的信誉如何。
4. **Contribution results**：我的贡献产生了什么结果。
5. **Next actions**：我下一步可以去哪里完成动作。

修改资料、身份验证、技能验证和查看完整记录，都跳到对应页面完成。

## 2. 页面状态怎么表达

| 页面状态 | UI 含义 | 呈现规则 |
|---|---|---|
| 真实值，例如 `51.0`、`R2 · Trusted` | 当前已有数据 | 直接展示，不在 UI 重新计算 |
| `0` | 当前确实没有记录 | 保留 0，不写成“未开发” |
| `Not provided` | 字段可用，但用户没有提供 | 明确显示未提供 |
| `—` + 说明文案 | 当前没有可以展示的结果 | 不能替换成 0、`$0` 或 `0%` |
| `Not available` | 当前没有明确可展示口径 | 不让 UI 自己计算或猜测 |

## 3. 页面结构

| 模块 | 默认呈现 | 可收起内容 |
|---|---|---|
| Identity | 姓名、Handle、角色、账号状态、Email、绑定账号、更新时间 | DID、可见性、Location、Bio、Qualification、Memberships |
| Proof | Credentials、Badges、Learning & skills | 不展开原始证明材料 |
| Reputation | Score、Level、Reward multiplier、Breakdown 摘要、角色信誉 | Main factors、Accept rate、Next tier guidance |
| Contribution results | Available balance、Pending rewards、Payout readiness | Recent activity、Data assets、Royalty、Last 30 days |
| Next actions | 四个操作入口 | 不收起 |

核心模块始终显示。低频详情默认收起，避免首屏字段过多。

## 4. 字段呈现

### Identity

| 字段 | 是什么 | 当前账号展示 | 有数据时 | 无数据时 | 交互 |
|---|---|---|---|---|---|
| Avatar | 用户头像 | `M` 字母头像 | 展示真实头像 | 展示姓名首字母，不出现破图 | 只读 |
| Display name | 用户显示名 | `maxdev` | 展示显示名 | 可回退到 Handle | 只读 |
| Handle | 账号标识 | `@maxdev` | 与显示名一起展示 | 显示安全占位 | 只读 |
| Role | 平台账号角色 | `contributor` | 展示真实角色 | `Unknown role` | 只读；不是信誉等级 |
| Account state | 账号当前状态 | `active` | 展示真实状态 | `Unknown` | 只读；不是活跃度 |
| Email | 账号邮箱 | `Not provided` | 展示邮箱 | `Not provided`，不能显示 0 | 只读；通过 Edit profile 修改 |
| Linked accounts | 已绑定账号数量 | `0` | 展示真实数量 | 没有绑定记录时显示 0 | 只读 |
| Last projected | Passport 最近更新时间 | `2026/8/19` | 展示真实日期 | `—` | 只读、弱化显示 |
| Projection | Passport 是否近期检查 | `Recently checked` | 展示真实状态 | `Last check unknown` | 只读、弱化显示 |

#### Identity and privacy details

默认收起，点击标题展开/收起。

| 字段 | 展示目的 | 当前展示 | 后续有数据时怎么展示 | UI 边界 |
|---|---|---|---|---|
| DID | 展示去中心化身份结果 | `Passport connection pending` | 显示真实 DID 或链上状态 | 不生成假 DID，不根据钱包地址推断 |
| Visibility | 谁可以看到 Passport | `Only you` | 展示真实可见范围 | 当前不是设置开关 |
| Location | 展示安全的区域摘要 | `Not displayed` | 只展示允许呈现的区域信息 | 不显示 KYC 地址，不根据 IP 推断 |
| Bio | 个人自述 | `Not supported` | 有正式字段后展示文本 | 不在 Passport 放输入框 |
| Qualification | 资格/个人信息的安全摘要 | `Summary not connected` | 只展示结果摘要 | 不展示证件号、生日、地址等原始信息 |
| Memberships | 团队和成员关系 | `No teams projected`；各类型为 0 | 按真实分组展示团队/角色 | 不把 contributor 账号角色当作团队身份 |

### Proof

| 字段 | 是什么 | 当前展示 | 有数据时 | 无数据时 | 交互 |
|---|---|---|---|---|---|
| Credentials | 凭证记录和验证状态 | Not checked `1`；Verified/Expired/Revoked 均为 `0` | 按状态展示真实数量 | 空列表显示 0 | 只读；Not checked 不等于失败 |
| Badges | 已获得的徽章 | `0`，No badge awards yet | 展示真实数量和正确图稿 | 显示 0，不放示例 Badge | 完整列表跳 All badges |
| Learning & skills | 学习与技能验证结果 | `—`，Proof is not projected yet | 展示课程/评估的结果摘要 | 显示 `—`，不虚构完成度 | 验证动作跳 Verify your skills |

Proof 只展示结果，不展示原始文件、个人资料、答题内容或 assessment transcript。

### Reputation

| 字段 | 是什么 | 当前展示 | 无数据时 | UI 规则 |
|---|---|---|---|---|
| Reputation score | 总体信誉分 | `51.0 / 100` | `— / 100` + Not projected | 数值和进度条使用同一个来源值，UI 不计算 |
| Level | 当前信誉等级 | `R2 · Trusted` | `—` | 同时展示等级代码和名称 |
| Reward multiplier | 当前奖励乘数 | `1.05x` | `—` | 直接展示来源值，不根据 Level 手工计算 |
| Breakdown | 主要影响因素摘要 | `Not projected` | No breakdown yet | 有几项显示几项，不固定三项，不放示例百分比 |
| Contributor reputation | Contributor 角色信誉 | `51.0`、Trusted、Not public yet | No role-scoped reputation projected yet | 只展示真实存在的角色结果 |

信誉等级名称：

| 等级 | 名称 |
|---|---|
| R0 | Newcomer |
| R1 | Active |
| R2 | Trusted |
| R3 | Established |
| R4 | Elite |

不要使用 A/B/C/D/E，也不要让 UI 根据分数自行判断等级。

#### More reputation details

默认收起，点击标题展开/收起。

| 字段 | 当前展示 | 有数据时 | 无数据时 |
|---|---|---|---|
| Main factors | No breakdown yet | 按真实数量展示因素名称和结果 | 不保留三条空栏 |
| Accept rate | Not available | 只有口径明确后才展示真实百分比 | 不显示 0%，不由 UI 计算 |
| Next tier guidance | View reputation hints | 展示来源系统提供的提示 | 不在 Passport 写死升级清单 |

### Contribution results

| 字段 | 是什么 | 当前展示 | 有数据时 | 无数据时 |
|---|---|---|---|---|
| Available balance | 当前可用收益 | `—`，Not projected yet | 展示真实金额和币种 | `—`，不能显示 `$0` |
| Pending rewards | 待结算奖励 | `—`，Not projected yet | 展示真实金额和币种 | `—`，不能显示 0 |
| Payout readiness | 是否满足发放条件 | `—`，No source result yet | 展示 Ready / Action required 等真实状态 | 不能根据 KYC 或余额自行判断 |

#### Connected result sources

默认收起。这里是辅助信息，不是四个新的主模块。

| 字段 | 当前展示 | 后续呈现规则 |
|---|---|---|
| Recent activity | Connecting | 有明确数据后展示近期活动摘要，不展示假事件 |
| Data assets | Separate system | 只展示安全摘要，不复制完整资产表 |
| Royalty earned | Separate system | 展示真实金额和币种，不与 Balance 混在一起 |
| Last 30 days | Not available | 只有指标含义明确后才展示，不由 UI 自行选择统计口径 |

## 5. 页面点击规则

普通字段全部只读，不点击。只有以下操作入口可跳转：

| 入口 | 目的 | 地址 |
|---|---|---|
| Edit profile | 修改资料 | `/home/profile` |
| Verify your skills | 完成技能验证 | `/home/verify-your-skills` |
| Verify your identity | 完成 KYC | `/home/kyc` |
| View all badges | 查看完整 Badge 页面 | `/home/badges` |
| Understand your score / How your score works | 查看信誉说明和改善提示 | `/home/reputation` |

## 6. UI 验收要点

- 页面能一眼看出 Identity → Proof → Reputation → Contribution results → Next actions 的关系。
- `0`、`—`、`Not provided`、`Not available` 的含义不会混在一起。
- 没有数据的金额不显示成 `$0`，没有百分比的数据不显示成 `0%`。
- Identity 没有输入框；编辑统一跳 Profile。
- Reputation 不在 UI 计算分数、等级、乘数或 Accept rate。
- Breakdown 不固定三项，不使用假数据演示。
- 低频详情默认收起，但展开后字段含义清楚。
- 只有明确的操作入口可点击，普通只读字段不做未知跳转。
