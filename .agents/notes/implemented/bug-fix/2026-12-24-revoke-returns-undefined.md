# Agent Note: 撤销注册不能假定宿主返回 Promise

Status: implemented

## Problem

在配置页清空 `allowedUsers`、保存，再把同一个登录名填回去：名单里的人一直拿到 401，直到重启 DSH。日志里有
「配置已更新」，却没有「已撤销连接鉴权注册」和「已注册连接鉴权」。在 DSH 0.4.0-alpha.1 上实测如此；0.3.0-rc.3 的
Cordis 清理代码（`fiber.ts`）与它逐字节相同，按代码推断一样会出现。

原因是宿主 `connection.authentication.register()` 的类型写着返回 `() => Promise<void>`，而清理本身是同步的
时候，Cordis 的撤销函数实际返回 `undefined`。插件直接在返回值上接 `.catch()`，抛出 TypeError：校验器已经撤掉
（所以清空是立即生效的），但 `src/index.ts` 里的句柄没有清成 `undefined`，之后每次更新都以为还装着，不再注册。

## Decision

`src/connection-auth.ts` 的 `restore()` 用一个 `async` 函数包住撤销调用，返回 `undefined`、返回 Promise、直接抛错
都不会传给调用方；函数体当场执行，同步的撤销仍然立即生效。接口声明改成 `() => Promise<void> | void`。

测试替身的撤销函数改成与真实宿主一样同步返回 `undefined`。

## Alternatives considered

**写成 `entry.dispose()?.catch(...)`。** 接得住 `undefined`，接不住撤销函数直接抛错，句柄照样清不掉。

**先清句柄再撤销。** 只挡住 `src/index.ts` 这一处；作用域销毁时的清理函数仍会抛错。

**相信宿主的类型，等宿主修。** 类型与实现对不上的版本已经发布，名单失效又没有任何提示。

## Consequences

- 清空再填回、换人，都不用重启。
- 撤销失败会被忽略，不写日志；校验器每次请求都现读名单，所以清空后即使没撤掉也不会放行任何人。
- 替身曾经写成 `async`，单元测试全绿而功能是坏的；以后改替身要对照宿主的实现，不能只看类型。
