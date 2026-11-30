# 开发

安装与配置看 [README](../README.md)；这里放本地开发的流程与"怎么确认它真的生效"。"为什么是现在这样"在
[internals.md](internals.md)，发布在 [releasing.md](releasing.md)。

## 装依赖、构建、检查、测试

```sh
pnpm install               # 会顺带跑 prepare = prebuild + build，也就是一次完整构建
pnpm run build             # tsdown：lib/index.js（宿主）+ lib/client.js（Web Client 端）+ lib/types/
pnpm run typecheck         # 两个项目：tsconfig.test.json（src + test + 构建配置）与 tsconfig.client.json
pnpm test                  # 单元测试，离线
```

`pnpm run build` 出三个产物，分属 tsdown 的三份配置（`--filter "@he0119/dsh-tailnet-admin/<面>"` 可单独打）：
Host 端 `lib/index.js`、Web Client 端 `lib/client.js`（经典脚本，`window.__ModuleLoader__.load` 报名）、
逐模块声明 `lib/types/`。`test/client.test.ts` 直接读 `lib/client.js`（不存在时那组用例跳过），所以改了
`src/client/` 要先构建再测。客户端那半侧的样式表在 `src/client/styles.css`，构建时被内联进产物 ——
客户端模块系统没有旁挂 `.css` 的路由。

包管理器是 pnpm，版本由 `package.json` 的 `packageManager` 钉在 `pnpm@12.23.0`，经 corepack 生效。
两个与本仓库有关的坑：

- **从 pnpm 11 起，`pnpm-workspace.yaml` 只认 camelCase 键**。写成 `node-linker` 会被忽略并打一条 WARN，
  布局仍走 isolated；本仓库写的是 `nodeLinker: hoisted`。
- `pnpm install` 会跑 `prepare`。所以"改了 `src` 却看到旧行为"通常只是没重新构建，`pnpm run build` 一下。

`lib/` 不进 git（`.gitignore`），发布时由 `prepare` 现场编译。**因此"装进 profile 的 link 安装"依赖仓库
目录里存在 `lib/`** —— 拉下代码先 `pnpm install` 或 `pnpm run build`。

## 依赖与构建脚本

`pnpm-workspace.yaml` 里那两项的原因：

- `nodeLinker: hoisted`：pnpm 默认的 isolated 布局靠链接组织依赖树；这里改用扁平的真实目录，
  依赖树与 npm 一致、便于排查，CI 与本地一致。键名只认驼峰，见上一节。
- `minimumReleaseAgeExclude`：从 pnpm 11 起 `minimumReleaseAge` 默认 24 小时，发布当天就要跟的版本
  得逐条放行；列的是 0.2.3-alpha.2 那一代，放够 24 小时整段删掉即可。

本仓库的依赖都不带安装脚本，所以没有 `allowBuilds`。将来引入带脚本的依赖时：从 pnpm 11 起安装会
直接失败，届时按 pnpm 打印的模板逐条放行，并写清那个依赖为什么必须在安装时跑脚本。

## 装进一个 profile 手动验证

单元测试只覆盖到"钩子接对了没有"。真正的行为要在页面上看，最小路径是装进你自己的 web profile：

```sh
pnpm run build
npx @deepseek-ai/dsh plugin --profile web add link:/path/to/dsh-tailnet-admin
```

然后把包名写进 `~/.dsh/profiles/web/package.json` 的 `dsh.profile.bundles`（`dsh plugin add` 只做
`pnpm add`；设置 → 插件 里"启用"一次做的是同一件事），并在
`~/.dsh/profiles/web/cordis.patch.yml` 里给配置：

```yaml
- id: tailnet-admin
  name: '@he0119/dsh-tailnet-admin'
  config:
    allowedUsers: [alice@example.com]   # 你在 Tailscale 里的登录名；留空 = 不碰认证
```

重启 DSH（systemd：`systemctl --user restart dsh-web`），然后按下面五条逐一确认 —— 它们分别证明一件不同
的事，任何一条不过就还没到"能用"：

```sh
# ① 插件到位：启动日志里有 [dsh-tailnet-admin] 那几行
grep 'dsh-tailnet-admin' ~/.dsh/dsh-web.log | tail -5

# ② 栅栏还在：未声明的 Host 必须 403（填了 allowedUsers 之后这条依然要成立）
curl -s -o /dev/null -w '%{http_code}\n' -X POST -H 'Host: evil.example.com' \
  -H 'Content-Type: application/json' -d '{}' http://127.0.0.1:3080/api/whatever

# ③ 身份名单：名单内放行、名单外拒绝。注意这两个请求是**直接打到回环端口**的，
#    所以 Head 里的 Tailscale-User-Login 是手工伪造的；这正是插件要求 DSH 只监听回环的原因。
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: dsh.example.ts.net' \
  -H 'Tailscale-User-Login: alice@example.com' http://127.0.0.1:3080/api/nonexistent
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: dsh.example.ts.net' \
  -H 'Tailscale-User-Login: bob@example.com' http://127.0.0.1:3080/api/nonexistent
```

② 返回 403 才说明改动没有越过 [AGENTS.md](../AGENTS.md) 里的硬约束 2。③ 的第一条不该是 401，第二条必须是
401（路由不存在给 404 也没关系，关键是没在认证那一步被挡）。

④ 配置页（客户端半侧只有这一条能动行为，所以它必须真的走一遍）：**设置 → 插件 → dsh-tailnet-admin**
应当出现一个输入框与当前值；改一次 `allowedUsers` 并保存，`~/.dsh/profiles/web/cordis.patch.yml` 里
`tailnet-admin` 那一段当场变，日志里多一行 `[dsh-tailnet-admin] 配置已更新：…`，并且**不重启**就生效
（②③ 此时要依然成立）。配置页在登录后的公开地址上就能保存。

⑤ 桌面应用冷启动：第一次跨站顶层跳转先拿到跳板页，页面自己重载成同源请求。用 curl 伪造头只能看到
第一跳（真实的第二跳由浏览器发起，最直接是装成应用看一次）；返回体里应有 meta refresh，且没有应用
数据：

```sh
curl -s -H 'Host: dsh.example.ts.net' \
  -H 'Sec-Fetch-Site: cross-site' -H 'Sec-Fetch-Mode: navigate' -H 'Sec-Fetch-Dest: document' \
  -H 'Tailscale-User-Login: alice@example.com' http://127.0.0.1:3080/ \
  | grep -o 'http-equiv="refresh"'
```

名单外的人或没带身份头的同一个请求不该拿到跳板页：前者回 403，后者回登录页。

## 撤回

这个插件不留任何持久状态，撤回就是在配置页把 `allowedUsers` 清空并保存，立刻恢复原来的登录校验，
不需要重启。想彻底移除：从 `dsh.profile.bundles` 里删掉包名、重启，可选再
`npx @deepseek-ai/dsh plugin --profile web remove @he0119/dsh-tailnet-admin`。
