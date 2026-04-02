# opencode-web

`opencode-web` 是基于 `opencode` 官方代码拆分维护的 Web 底座仓库。

## 仓库定位

- 作为你的内部 Web 基线仓库
- 承接 `opencode-upstream` 的上游更新
- 向 `opencode-brain-app` 和 `opencode-workbench` 输出可复用能力

## 仓库关系

- `opencode-upstream`: 官方最新代码基线，尽量保持接近上游
- `opencode-web`: 你的 Web 底座主仓，负责吸收上游和沉淀通用能力
- `opencode-brain-app`: 面向第三方项目快速集成 AI 的产品仓
- `opencode-workbench`: 面向多会话、多窗口 AI 开发工作台的产品仓

## 启动方式

```bash
bun install
bun run dev:web
```

## 校验命令

```bash
bun run typecheck
```

## 目录说明

- `packages/app`: 当前 Web 应用主体
- `packages/ui`: 共享 UI 能力
- `packages/util`: 通用工具能力
- `packages/sdk/js`: JavaScript SDK
- `docs/`: 你自己的仓库说明和同步流程文档

## 关键文档

- `docs/repository-topology.md`: 四仓职责和边界
- `docs/sync-flow.md`: `upstream -> web -> products` 的同步流程

## 当前说明

当前目录由原 `opencode-dev` 派生而来。
由于当前会话占用了 `opencode-dev` 路径，实际执行时采用了复制生成 `opencode-web` 的方式，旧目录已清理。
