# 仓库拓扑说明

## 四仓职责

### 1. `opencode-upstream`

官方最新代码基线仓库。

职责：

- 保持接近官方代码
- 提供升级对比参考
- 不承载你的业务改造

### 2. `opencode-web`

内部 Web 底座主仓。

职责：

- 吸收 `opencode-upstream` 的上游更新
- 沉淀你自己的通用 Web 能力
- 作为产品仓升级来源

### 3. `opencode-brain-app`

面向第三方应用快速集成 AI 的产品仓。

职责：

- 提供可集成的 AI 产品能力
- 对接第三方业务系统
- 复用 `opencode-web` 的底座能力

### 4. `opencode-workbench`

面向 AI 开发场景的工作台产品仓。

职责：

- 提供多会话、多窗口的开发工作台
- 复用 `opencode-web` 的通用能力
- 聚焦产品层交互和编排

## 关系图

```text
opencode-upstream
        |
        v
   opencode-web
     |      |
     v      v
brain-app  workbench
```

## 边界原则

- 上游兼容处理和通用能力，优先放在 `opencode-web`
- 某个产品专有逻辑，放在对应产品仓
- 能被两个产品同时复用的能力，应回流到底座仓
- 不把 `opencode-upstream` 当业务开发仓使用
