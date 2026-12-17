# 免费档可用模型分工表（2026-12-17 调研，仅按免费档）

**选型只以“免费账号当前能选到/能用到的官方模型”为准。** 官方最新最强但需要 Pro/Plus/会员/订阅的型号，只能作为“不要误算进免费产能”的排除项，不能拿它们的榜单分数给免费档贴金。

## 先排掉不能算免费产能的旗舰

以下模型/分数**不进入**分工依据：

- 千问 App：**Qwen4-Max**（2026-11-16 发布；普通免费主线是 Qwen3.8-Max，Qwen4-Max 在千问 App 是会员限免/活动体验，不能当稳定免费）。
- MiniMax：**M4**（12/3 发布；M Plan Free 不含 M4，免费/轻量主要是 M3.1 Flash。官方 M4 coding/agent 分数很亮，但免费账号不能据此排第一）。
- 智谱清言：**GLM-5.4**（Coding Plan/付费旗舰；免费档长期可依赖的是 GLM-5.3 Flash）。
- 豆包：**Seed 2.2 Preview**（12/14 豆包工作/订阅额度入口，0.05×扣订阅额度，非订阅免费可用性不明确）、**Seedream 5.5 / Seedance 2.5** 等榜单顶配。实测免费账号的生图入口显示 **Seedream 4.5**，带水印。
- Kimi：**K3.1 Pro Highspeed / Kimi Code** 属更高付费档；普通 K3.1 Pro 在 Free 档是“限量使用”，可以用但别假设无限；Kimi K3 (Max) 榜单分数也不直接等于免费默认档。

## 免费档当前可用的官方模型

| App | 免费档当前可依赖的模型（最新可确认） | 可用的能力/客观信号 | 最适合的活 | 尽量别交给它 |
|---|---|---|---|---|
| **DeepSeek** | **DeepSeek-V4.1-Flash-1214**。官方更新日志写：官方网页端、App、API 已同步切到新模型；`deepseek-flash` 可访问 | **1M 上下文、最多 384K 输出、文本+图像输入**（官方模型页）。官方自测：Terminal Bench 4.1 **61.1**、Terminal Bench Science **46.5**、SWE-sweep **13.1**、OSWorld V2.1 **83.3\***（\*官方称是无网子集 82 题）、THU-ResearchMath **65.7**。强项是长程 Agent、并行工具调用、电脑操作；不是聊天天花板，但综合性价比高 | **复杂多步推理、代码方案/排错、长程任务拆解、审稿反驳、最终自检；自动剪辑里做技术诊断和质检** | 生图/生视频；低价值重复文案（省额度）；无脑超长闲聊 |
| **Kimi** | **Kimi K3.1 Pro**（App Store 页面列；官方付费页写明 Free 档对“网页版 Kimi 和 Kimi Work 的 K3.1 Pro”是**限量使用**） | K3 家族 2.8T 参数、**原生视觉、1M 上下文**；K3.1 Pro 是其 post-training 升级版，主打编程、3D、金融研究、Agent、PPT。Arena 周榜（12/7–12/13）综合文本 K3 (Max) **1488**、K3.1 Pro (Max) **1483**，是国产最高一档（榜单是偏好的 Elo，不等于正确率） | **超长文档/论文/课程综述、深度研究、长程规划、长篇中文写作、PPT/报告、读图表/截图、作为 DeepSeek 的独立复核** | 生图/生视频（没有证据）；短日常问答不必用掉限量额度；不要默认免费可无限用 Highspeed/Kimi Code |
| **千问** | **Qwen3.8-Max** 是免费用户可用的主线（2026-08 起普通用户可免费体验；Qwen4-Max 不算免费常驻） | 综合旗舰：官方宣传编程、办公、深度研究/办公助理/智能体等；Arena 周榜综合文本 **1484**（国产前列，1M 上下文）。免费账号当前是否还能选 Qwen3.7-Plus/Qwen4-Max 试用，要开 App 看模型菜单；不要默认有 Qwen4-Max | **中文百科/综合问答、办公文档/表格/PPT、联网研究、前端与通用编程、简单图像理解** | 不要按 Qwen4-Max 的榜单/会员体验给它算分；生图/生视频免费入口未验证；超长复杂代码优先 DeepSeek/Kimi |
| **豆包** | 免费主干 **Doubao 2.1 Turbo**（2026-06 起基础办公/免费用户可用；专家模式仅少量试用，额度/模型随活动）；**已实测免费图片生成：Seedream 4.5**；视频入口可见但未验证免费可用型号 | 普通对话/快速任务是轻量档，不能当硬核推理旗舰。免费实测输出图片 1664×2496，有“豆包 AI 生成”水印；这是图像/视频多模态工作流中最实在的免费加工能力。Seed2.2 Preview、Seedream5.5、Seedance2.5 等付费/高阶不算免费 | **生成插画/封面/配图、参考图改图（实测免费生图）；口语化初稿、标题、日常轻问答；视频生成只作待验证候选** | 复杂代码、长链 Agent、严密数学/推理；不要承诺免费视频、去水印或商用授权 |
| **MiniMax（原海螺 AI）** | 免费档可用的是 **M3.1 Flash** 等 Flash/轻量档（有限额度）；**不是 M4** | M3.1 Flash：官方/资料称约 1M 上下文、文本+图像输入，主打较低成本下的 Agent/编程；独立指数口径不一（Artificial Analysis 页面抓取值约 29，早期宣传另有更高值，不能和旗舰分数混比）。M4 的 SWE-Marathon 44 / Frontend 1733 / Agent 1187 都属于付费旗舰，不算免费 | **轻量文本/日常问答、创意写作与广告脑洞、中文润色；语音/视频入口可先看免费积分再决定**。有免费额度时当“额外一家”抽卡，不当主力 | 默认当免费最强代码/Agent；用 M4 的分数衡量它；高价值长代码；未验证的“免费视频”不要先承诺 |
| **智谱清言** | 免费可长期使用的是 **GLM-5.3-Flash** 等 Flash 系（GLM-5.4 不算） | 官方称 GLM-5.3-Flash 是 320B 总参、AA Intelligence Index **57**（厂商口径，测试版本/日期未统一，仅作方向）；公开独立榜单没有把它放在免费档最前。定位是高效轻量、中文办公和工具调用；免费额度/次数看 App | **中文轻办公：总结、改写、结构化列提纲、翻译润色、日常知识问答、代码解释的备用意见** | 把它当免费满血 GLM-5.4；高难数学/代码；生视频 |

## 默认任务路由（只看免费档）

| 任务 | 第一选择 | 第二选择 | 第三选择 | 说明 |
|---|---|---|---|---|
| 复杂方案、难 bug、代码架构、关键自检 | **DeepSeek 1214** | **Kimi K3.1 Pro（限量）** | 千问 Qwen3.8-Max | 两家免费档里最值得托付硬任务的；DeepSeek 偏 Agent/工具/诊断，Kimi 偏综合、长程、长上下文 |
| 超长资料、论文/课程/书籍综述、长程研究 | **Kimi K3.1 Pro（限量）** | DeepSeek 1214 | 千问 Qwen3.8-Max | Kimi 原生视觉、1M、综合文本榜单国产最高；DeepSeek也1M但更适合做验证/技术分析 |
| 中文前端/UI 原型、办公文档/表格、综合问答 | **千问 Qwen3.8-Max** | Kimi K3.1 Pro | DeepSeek 1214 | 千问免费档是通用/办公/研究型；注意不是 Qwen4-Max |
| 中文口播稿、标题、分镜文案 | **Kimi K3.1 Pro** | **DeepSeek 1214** | 豆包 2.1 Turbo（口语快稿） | 前两者质量高；豆包快但轻量，适合要配图/日常短稿 |
| 看图/截图/表格图片理解 | **Kimi K3.1 Pro**（原生视觉） | **DeepSeek 1214**（支持图像输入） | 千问 Qwen3.8-Max | 图像输入不等于生图；高精度数字要让它复述依据 |
| 生成图片/封面/插画 | **豆包 Seedream 4.5**（实测免费出图） | 千问（免费入口/模型待验证） | — | 豆包实测有水印；其他家不要未测就承诺免费生图 |
| 生成视频/短片 | **待验证：豆包入口** | 待验证：MiniMax（免费额度/模型未知） | 待验证：千问 | 目前没有任何一家在免费档通过我们的实测；不得按 Seedance2.5/Hailuo H3/Wan3.0 旗舰榜排名宣传 |
| 日常快问、轻改写、标题、翻译 | **豆包 2.1 Turbo / GLM-5.3-Flash / MiniMax M3.1 Flash** | 千问 Qwen3.8-Max | — | 把轻量档留给轻活，省 Kimi/DeepSeek 的有限高质量额度 |
| 独立复核/红队 | **DeepSeek 1214 审 Kimi 的答案**，或反向 | 千问 Qwen3.8-Max | 智谱 GLM-5.3-Flash | 用不同厂商交叉核验；不让同一家自己检查自己 |

## 双开与使用

- 主空间 + XSpace（user 999）都登录的：豆包、千问、Kimi、MiniMax、智谱清言；**DeepSeek 只在主空间**。详见 [`free-ai-apps.md`](free-ai-apps.md)。
- 同一 App 先消耗一个已授权实例的免费额度，出现用尽/限流/付费提示再换它的另一个已登录实例；两个都没额度再按上表降级到其他免费模型。不绕过限制、不新注册账号。
- “免费档可选模型”随版本/账号/活动变化很快。每次实际切换前先在 App 界面看模型名和额度提示，以 UI 为准；不把以上调研当永久合同。

## 来源与日期（均为 2026-12-17 检索）

- [DeepSeek 更新日志](https://api-docs.deepseek.com/zh-cn/updates/)：V4.1-Flash-1214 同步到网页/App/API 及官方基准；[模型页](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)：1M/384K/图像支持；第三方对比：Sebastian Raschka, “Kimi Wins on Intelligence, DeepSeek on Efficiency”（2026）。
- [Kimi K3.1 Pro 定价与免费档](https://www.kimi.ai/zh-hans/resources/kimi-k3-1-pro-pricing)（更新 2026-12-08）：Free 为限量使用；[Kimi K3.1 Pro 技术博客](https://www.kimi.ai/blog/kimi-k3-1-pro)；App Store Kimi 页面（K3.1 Pro、PPT、Agent）。
- 千问：2026-08-07 公开报道，Qwen3.8-MAX 所有用户免费体验；2026-11-16 新浪报道，Qwen4-Max 在千问 App 是会员限免/会员体验；[Qwen3.8-Max 官方博客](https://qwen.ai/blog?id=qwen3.8&lang=zh)；Arena 周榜见下。
- 豆包：2026-06-24 多家报道，免费基础版是 豆包2.1 Turbo，Pro/更高额度需付费，专家模式有少量免费月额度；12-14 Seed2.2 Preview 是豆包工作/订阅额度（0.05×）；本轮实机在豆包 AI 创作免费生成图显示 Seedream 4.5。
- MiniMax：官方 [M4 博客](https://minimax.cn/blog/m4)（12/3 付费旗舰）；[M3.1 Flash 官方博客](https://www.minimax.cn/blog/minimax-m31f) 与 [Artificial Analysis 页面](https://artificialanalysis.ai/models/minimax-m3-1-flash)（AA 页面抓取29；宣传与不同日期口径混杂，仅作低阶参考）；M Plan Free 不含 M4 的公开对比。
- 智谱：官方 [GLM-5.3-Flash](https://www.zhipuai.cn/zh/news/163)（320B、AA57 为官方口径）；GLM-5.4 属 Coding Plan 付费档。
- [IT之家 Arena 周榜（2026-12-14，引用 arena.ai 第50周）](https://www.ithome.com/1/041/580.htm)：综合文本 Kimi K3 Max 1488、Qwen3.8 Max 1484、Kimi K3.1 Pro Max 1483。Arena 名称里的 (Max)/(xHigh) 是推理档位，不是会员套餐；但前端/智能体/生图/视频榜所列仍多为付费旗舰档，未用于免费档路由（除明确标出是免费可用的 K3.1 Pro 外）。
