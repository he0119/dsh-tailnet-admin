# AGENTS.md

本仓库的协作约定，给 AI 助手与贡献者看。安装与用法在 [README](README.md)（英文版
[README.en.md](README.en.md) 与它对齐），决策的依据与被放弃的做法在
[.agents/notes/](.agents/notes/AGENTS.md)，当前机制与跨插件分工在 [docs/internals.md](docs/internals.md)，
怎么构建与本地验证在 [docs/development.md](docs/development.md)，发布在
[docs/releasing.md](docs/releasing.md)。文档、提交信息、给维护者的报告一律用中文。

## 文档分工

每条信息只写一处，别处放链接或一句话指过去：

| 文档 | 写什么 |
| --- | --- |
| `README.md` / `README.en.md` | 装什么、怎么装、配置表、安全边界；两份的键与结构保持对齐 |
| `AGENTS.md` | 本文件：协作约定、硬约束、提交信息口径、验证清单 |
| `.agents/notes/` | 决策的依据、被否决的做法与代价；一条决策一篇，格式由 `test/notes.test.ts` 核 |
| `docs/AGENTS.md` | `docs/` 这一层的文档规范与写作规则 |
| `docs/internals.md` | 决策地图，以及没有记录承载的部分：跨插件的分工查表 |
| `docs/development.md` | 怎么构建、怎么测、怎么装进一个 profile 手动验证 |
| `docs/releasing.md` | 发布流程、包名与 scope、首版为什么必须手动发 |

一次改动**引入了新的决策**（安全边界、默认值、对外契约、修掉一个有现象可查的缺陷）时，与代码同一个
提交里写一篇记录，判据见 [.agents/notes/AGENTS.md](.agents/notes/AGENTS.md)；已经有一篇记录持有该
决策就更新它，不新建重复记录。措辞调整与纯局部实现细节豁免。

## 说人话

文档、提交信息、PR 描述和给维护者的报告都写清谁做什么、条件、结果；术语第一次出现先解释。不用
「收口」「闭环」这类词代替动作，不写只表态度的句子；技术术语照 DSH 官方口径保留，不为了口语化把
准确说法换掉。

## 官方文档

上游说法以官方文档站为准（<https://deepseek-harness.github.io/deepseek-harness/>，中英双语）。
与本插件关系最近的几页：

- [Web Client](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web-client)：
  包边界的规矩，以及页面两侧「Host 半侧 / 浏览器半侧」的叫法。
- [客户端模块](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/client-modules)：
  浏览器产物的经典脚本契约，以及 `dsh.client` 里 `inject` 与 `external` 的分工。
- [客户端 Slots](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/slots)：
  插件挂到页面上的位置怎么注册、什么时候渲染。
- [新增设置卡片](https://deepseek-harness.github.io/deepseek-harness/reference/cookbook/adding-a-settings-card)：
  设置卡怎么按命名空间配对两侧。

本插件的设置卡在设置页里；术语跟着官方走，代码、注释、界面文案与文档同一套。
## 硬约束

改动不得越过这几条；越过之前先在这里说清楚理由：

1. **认证边界默认不做事。** `allowedUsers` 默认空表，也就是不碰认证。空名单是"不做事"，不是
   "拒绝所有人"——别把一个手滑变成全员被挡。
2. **不动 Host/Origin 栅栏。** 认证那层可以按名单放行：向宿主的
   `connection.authentication.register` 注册校验器（要求 DSH `0.2.3-alpha.2` 及以上）；栅栏那层
   （`isTrustedApiRequest` / `trustedHosts`）不许碰，也不许在文档里暗示它可以放宽。
3. **名单只做精确匹配。** `allowedUsers` 在 schema 层是 `z.array(String)`，判断是「转小写后整串相等」；
   不许加通配符、后缀、正则或显示名匹配。登录名只接受可打印 ASCII（Tailscale 对非 ASCII 值做 RFC2047
   编码，整串对不上）。空串与重复项在读取时丢掉，但 schema 不许把单个字符串猜成一项。
4. **不引入运行时依赖。** 产物里只允许出现宿主提供的模块（peerDependencies）：Host 端是包依赖，Web Client
   端是平台基线模块表（`react` / `react/jsx-runtime` 与 `@deepseek-ai/dsh-client-ui-primitives`），其余一律
   内联。插件在宿主进程与页面里跑，多一个依赖就是多一份来源与版本风险。
5. **不往产物里写死任何机器相关的值。** 主机名、路径、端口只能来自配置。

## 提交信息

**只写这个提交做了什么、为什么这么做、有什么取舍。** 明确不要写：

- 维护者/作者本人的使用面或口述（「我完全没机会用这个东西」这类）；
- 谁报的（「用户报的」「用户截图报的」）——把现象与量到的数字写出来就够了；
- 演化过程（「原本是…后来改成…」）——直接写最终形态。

其余规矩：

- 语言按上面的「说人话」：标题和正文直接写动作与结果，不用「收口」「闭环」这类词。
- 中文 conventional commits：`feat / fix / docs / refactor / test / build / chore`；破坏性变更加
  `!`，并在正文单独写一段 **破坏性**（对外契约、装过旧版的人会遇到什么）。
- **PR 标题照约定式提交写**：Release 日志的分组靠它自动补标签，标题写歪就落进「其它改动」，
  规则表见 [docs/releasing.md](docs/releasing.md)。
- 正文手折行，每行 ≤ 100 字符；一段一件事；一次逻辑改动一个提交，连带改动的文档与测试并入同一提交。
- 数字只写实测值：测试条数（`tests / pass / fail / skipped`）、量出来的文件数或字节数。
  机制细节可以引用文件与函数名，但不要复述 diff。
- **标题一句话说完「改了什么」，不写解释性括号**。main 只走 squash，PR 标题就是 main 上那一句提交
  主题，所以标题得自己站得住；「（补充说明）」会让它变成一句正文带脚注。要补充的东西——现象、
  原因、量到的数字、代价——都进正文；塞不下说明这件事该**拆成两个提交或两个 PR**。

## 验证（提交前必须全绿）

改完至少跑这一串；涉及行为改动时再补上 [docs/development.md](docs/development.md) 里那条手动验证：

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm run typecheck
pnpm run build
pnpm run check:package
```

- `lib/` 不进 git，由 `prepare` 构建；因此**改了 `package.json` 的 `main`/`exports`/`dsh.client` 就要跑一次
  `pnpm run build` 再看效果**。`lib/client.js` 是 Web Client 端唯一的入口，`test/client.test.ts` 直接读它
  （产物不在时那组用例跳过），所以改了 `src/client/` 也要先构建再测。
- `test/notes.test.ts` 只核**声明**：`.agents/notes/` 下的路径形状、三行头部、`Status:` 与所在目录
  是否一致、`## Problem` 是不是第一个二级标题、必备章节在不在、`implemented/` 里有没有混进提案
  用语、相对链接能不能解析。改记录格式就同一次改动里改它。
- 改了配置语义（名字、默认值、取值来源），README 两份、`cordis.patch.yml` 的注释、`src/config.ts` 的
  schema、以及配置页那个字段（`src/client/rules.ts` 的规格与 `src/client/locales.ts` 的文案）必须一起改
  —— 这几处任何一处落后都是错的。
- 配置页的设置命名空间（`src/client/form.ts` 的 `SETTINGS_NS`）必须等于 profile 里那一行的 entry id：
  `test/client.test.ts` 拿 `cordis.patch.yml` 核这一条。

## Git

- **main 走 PR**：服务端有一条启用的 `default` ruleset——禁删除、禁强推、要求线性历史
  （`merge` 这类会留下 merge commit 的方式被拒）、改动必须经 PR、必须名为 `check` 的检查通过；
  没有 bypass，管理员也绕不过，`git push origin main` 会被 `GH013` 拒掉，`--force` 更不行。
  所以改动一律「推分支 → 开 PR → 合并」，检查名就是 `.github/workflows/ci.yml` 里的 job id
  `check`，PR 会自动触发同一个工作流。
- **合并方式用 squash**：ruleset 要求线性历史；仓库设置里只开了 squash 这一种合并方式，所以
  main 上每个 PR 只留一笔，提交信息就是 PR 标题，分支内部怎么切、有几个提交都不影响 main 的
  形状。
- **PR 小而单一**：squash 之后 main 上只剩 PR 标题，所以那个标题必须是这一笔改动的完整说明，
  一个 PR 一件事；凑了几件事就拆成多个 PR，后面的改动依赖前面的改动时**叠成 stacked PR**
  （各自以它前面那个分支为 base，前一个合了再把自己的 base 改回 main），不要为了少开 PR 把它们
  压进同一个标题里。
- **PR 标题按约定式提交写**：`.github/workflows/autolabeler.yml` 按 PR 标题给 PR 打标签，
  Release 日志的分组（`.github/release.yml`）只认标签，所以标题要是 `feat: …` / `fix: …`
  这种形状。
- **没有明确指示不合并**：推分支、开 PR、把 PR 链接与验证结果交出来是默认动作；合并这件事要等
  维护者明说——`check` 绿了也只说明「可以合」，不说明「该我合」。
- **分支名带类型前缀**：`fix/…`、`chore/…`、`docs/…` 这种，前缀用这个分支最终要合的那个提交
  的类型。
- **改写历史前先留一个备份 ref**，并在报告里给出新旧 sha 的对应关系，以及「树有没有变化」的
  核对方式。
- 发布只由 `v` 开头的标签触发，见 [发布流程](docs/releasing.md)。
