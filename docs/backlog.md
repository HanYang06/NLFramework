# 待办与验收

这里只保留还没做完的事。已完成项和验收记录在 [history/backlog-archive.md](history/backlog-archive.md)，只是历史，不是当前队列。

前两个阶段已完成；`v0.1.0-alpha.4` 于 2026-12-19 发布。现在从 `0.2.0-rc.1` 开始：本表先排 hydration 首版的三项补齐，其余 GitHub issues 已挂到 `0.2.0-rc.1` milestone，按顺序再入表。

## 怎么用这份账

1. **从上往下做。** 表按「好干 → 难干、无依赖 → 有依赖」排；先做第一行，不用再问作者先做哪条。开工把状态改成 `进行`；做完就归档，再看下一行。
2. **编号不是优先级。** `P9-17` 这类编号是 2026-12-13 起旧记账留下的历史引用（P = 第几批），不是优先级、风险或事故等级。分组说明大多随归档丢失，编号只用来对提交和归档；不要新造 P 编号，新事项直接写清事项并链接来源 issue。
3. 每条必须写清验收：一个测试文件加用例名，或一条可执行的命令。
4. 做完：更新 [status.md](status.md) 对应行，把这一行移到 [history/backlog-archive.md](history/backlog-archive.md) 并标 `完成`，提交中文 conventional commit。
5. 只有外部条件卡住才标 `受阻`，写一句具体卡点；不把未做项标成暂缓。
6. 本表只放 `未做` / `进行` / `受阻` 三种状态；完成项不留在本表。
7. 新发现写进本表；编号引用已有记录或 GitHub issue，不复用、不改已归档编号。

## 当前未完成

| 编号  | 问题                                                                                                             | 证据                                                                                                  | 验收                                                                                                                                                                                                           | 状态 |
| ----- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| GH-67 | Hydration 不检测同结构的内容/属性漂移与游离节点，可能静默保留旧内容（GitHub #67）                                | `packages/engine/src/engine.ts`、`packages/engine/test/hydration.test.ts`、`docs/design/hydration.md` | `packages/engine/test/hydration.test.ts` 新增文本、`data-*` / aria / class / 静态属性漂移与多余/缺失带 id 节点的用例；`npm run verify:hydration` 增加对应浏览器场景；`docs/design/hydration.md` 更新处理策略。 | 未做 |
| GH-66 | Hydration 只支持核心 kind 子集，textarea/select/radio 与 card/table/item 等会 fault + install 回退（GitHub #66） | `packages/engine/src/kinds.ts`、`packages/engine/test/hydration.test.ts`、`docs/design/hydration.md`  | `packages/engine/test/hydration.test.ts` 覆盖 textarea/select/radio 与 card/table/item 认领不 create、后续事件与 data 更新；`npm run verify:hydration` 真浏览器覆盖；`docs/design/hydration.md` 写清支持边界。 | 未做 |
| GH-65 | Hydration 不支持 collection/pages，集合实例 id 在服务端与浏览器之间不稳定（GitHub #65）                          | `packages/engine/src/engine.ts`、`docs/design/hydration.md`、`docs/reference/static-tree.md`          | 先定稳定实例 id 契约；`packages/engine/test/hydration.test.ts` 覆盖 collection 认领与后续 data/重排/删除，重复 key 与模板切换有测试；`npm run verify:hydration` 真浏览器覆盖；pages 支持或明确排除。           | 未做 |

## 备注

- 顺序只看好不好做、有没有依赖；不按编号大小，也不把编号开头的数字当严重度。
- 第一阶段包含本表全部条目；原先的“受阻/暂缓”都是记账写法，现在全部按表内顺序做。`docs/status.md` 的账外缺口也纳入第一阶段：基础组件视觉回归并入 P4-09，Python 方法覆盖并入 P6-07；Dependabot 自动合并实测、Scorecard 首跑、CodeQL 告警研判已完成并回填 status，`dependabot-auto-merge` 已归档。
- 第二阶段 GitHub issues 已清零：#25、#26、#30–#33、#39、#41–#45 均已关闭并在对应 issue 留证据评论；#45 的生态地图已逐域研判后归档（不是路线图，未承诺领域不转成空泛子 issue）。已对应到本表的 #25、#30–#33 随本表第一阶段完成。
- P9-01..P9-11 来自两个 dogfood 站点（2026-12-15 的 #20–#38）；P9-17 是从 P9-01 顺带发现并已修复归档。
- 0.2.0-rc.1 的 14 个 GitHub issues 已统一挂 milestone；本表先排 hydration 三项（GH-67 → GH-66 → GH-65），做完再从 milestone 拉下一项入表，不一次性铺开。
