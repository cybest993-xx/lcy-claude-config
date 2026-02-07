# OpenClaw 架构模式 Skill

从 OpenClaw 项目提取的设计模式和最佳实践，适用于构建本地优先的 AI 助手系统。

## 适用场景

当你需要构建以下系统时使用这些模式：
- 多通道消息集成系统
- 本地优先的 AI 助手
- 多智能体协调系统
- 需要安全隔离的 AI 应用

## 核心架构模式

### 1. 单一网关控制平面 (Gateway Pattern)

所有外部通道通过单一长驻 Gateway 进程管理，提供统一的控制入口。

```typescript
// gateway/index.ts
interface Gateway {
  // 通道注册
  registerChannel(channel: Channel): void

  // 会话管理
  createSession(channelId: string, userId: string): Session
  getSession(sessionId: string): Session | null

  // 事件分发
  emit(event: GatewayEvent): void
  on(eventType: string, handler: EventHandler): void

  // 生命周期
  start(): Promise<void>
  stop(): Promise<void>
}

class OpenClawGateway implements Gateway {
  private channels = new Map<string, Channel>()
  private sessions = new Map<string, Session>()
  private eventBus = new EventEmitter()

  async start() {
    // 启动 WebSocket 服务器
    // 初始化所有注册的通道
    // 开始心跳检测
  }
}
```

### 2. 通道适配器模式 (Channel Adapter)

统一不同消息平台的接口，实现即插即用。

```typescript
// channels/base.ts
interface Channel {
  readonly name: string
  readonly type: ChannelType

  connect(): Promise<void>
  disconnect(): Promise<void>

  send(message: OutboundMessage): Promise<void>
  onMessage(handler: (msg: InboundMessage) => void): void

  // 平台特定能力
  getCapabilities(): ChannelCapabilities
}

interface ChannelCapabilities {
  supportsMedia: boolean
  supportsReactions: boolean
  supportsThreads: boolean
  supportsVoice: boolean
  maxMessageLength: number
}

// channels/telegram/index.ts
class TelegramChannel implements Channel {
  readonly name = 'telegram'
  readonly type = ChannelType.MESSAGING

  getCapabilities() {
    return {
      supportsMedia: true,
      supportsReactions: true,
      supportsThreads: true,
      supportsVoice: true,
      maxMessageLength: 4096
    }
  }
}
```

### 3. 分层安全模型 (Layered Security)

"Identity first, Scope next, Model last" - 在 AI 介入之前完成访问控制。

```typescript
// security/layers.ts

// 第一层: 身份验证
interface IdentityLayer {
  // DM 配对 - 新联系人需要审批
  requiresPairing(contact: Contact): boolean
  approvePairing(contactId: string): Promise<void>

  // 群组门控 - 需要 @ 才响应
  requiresMention(channel: GroupChannel): boolean

  // 本地连接自动批准
  isLocalConnection(connection: Connection): boolean
}

// 第二层: 权限范围
interface ScopeLayer {
  // 最小权限原则
  getMinimalPermissions(task: Task): Permission[]

  // 沙箱执行
  runInSandbox<T>(fn: () => T): Promise<T>

  // 可信代理列表
  trustedProxies: string[]
}

// 第三层: 模型能力限制
interface ModelLayer {
  // 工具白名单
  allowedTools: string[]

  // 上下文限制
  maxContextTokens: number

  // 敏感操作需要确认
  requiresConfirmation(action: Action): boolean
}

// 安全审计
async function securityAudit(): Promise<AuditReport> {
  return {
    exposedSecrets: await scanForSecrets(),
    unsafePermissions: await checkPermissions(),
    recommendations: generateRecommendations()
  }
}
```

### 4. 多智能体路由 (Multi-Agent Routing)

根据任务类型路由到专门的智能体。

```typescript
// routing/router.ts
interface AgentRouter {
  // 注册智能体
  register(agent: Agent, patterns: RoutingPattern[]): void

  // 路由决策
  route(message: Message): Agent | null

  // 多智能体协调
  coordinate(agents: Agent[], task: Task): Promise<Result>
}

interface RoutingPattern {
  // 意图匹配
  intents?: string[]

  // 关键词匹配
  keywords?: string[]

  // 通道匹配
  channels?: string[]

  // 优先级
  priority: number
}

class DefaultRouter implements AgentRouter {
  private agents = new Map<string, { agent: Agent; patterns: RoutingPattern[] }>()

  route(message: Message): Agent | null {
    const scores = this.scoreAgents(message)
    const best = scores.sort((a, b) => b.score - a.score)[0]
    return best?.score > 0 ? best.agent : null
  }

  private scoreAgents(message: Message) {
    // 基于意图、关键词、通道计算匹配分数
  }
}
```

### 5. 事件驱动通信 (Event-Driven Communication)

WebSocket + JSON 帧的实时通信模式。

```typescript
// gateway/protocol.ts

// 连接握手
interface ConnectFrame {
  type: 'connect'
  version: string
  capabilities: string[]
}

// 事件类型
type GatewayEvent =
  | { type: 'agent'; payload: AgentEvent }
  | { type: 'chat'; payload: ChatMessage }
  | { type: 'presence'; payload: PresenceUpdate }
  | { type: 'health'; payload: HealthCheck }
  | { type: 'heartbeat'; timestamp: number }
  | { type: 'cron'; payload: CronTrigger }

// 协议处理
class ProtocolHandler {
  private connected = false

  handleFrame(frame: string): void {
    const event = JSON.parse(frame) as GatewayEvent

    // 首帧必须是 connect
    if (!this.connected) {
      if (event.type !== 'connect') {
        throw new ProtocolError('First frame must be connect')
      }
      this.handleConnect(event)
      return
    }

    this.dispatch(event)
  }
}
```

### 6. 插件系统 (Plugin Architecture)

可扩展的能力系统。

```typescript
// plugin-sdk/types.ts
interface Plugin {
  name: string
  version: string

  // 生命周期钩子
  onLoad?(context: PluginContext): Promise<void>
  onUnload?(): Promise<void>

  // 能力声明
  capabilities: PluginCapability[]

  // 工具注册
  tools?: Tool[]
}

interface PluginCapability {
  type: 'tool' | 'channel' | 'memory' | 'skill'
  name: string
  description: string
}

// 插件加载器
class PluginLoader {
  async load(pluginPath: string): Promise<Plugin> {
    const manifest = await this.readManifest(pluginPath)
    const plugin = await this.instantiate(manifest)

    // 沙箱化执行
    return this.sandbox(plugin)
  }
}
```

## 目录结构模板

```
my-ai-assistant/
├── src/
│   ├── gateway/           # 网关核心
│   │   ├── index.ts
│   │   ├── protocol.ts
│   │   └── events.ts
│   │
│   ├── agents/            # 智能体
│   │   ├── base.ts
│   │   └── [agent-name]/
│   │
│   ├── channels/          # 通道适配器
│   │   ├── base.ts
│   │   └── [platform]/
│   │
│   ├── routing/           # 路由逻辑
│   │   ├── router.ts
│   │   └── patterns.ts
│   │
│   ├── security/          # 安全层
│   │   ├── identity.ts
│   │   ├── scope.ts
│   │   └── audit.ts
│   │
│   ├── sessions/          # 会话管理
│   ├── memory/            # 记忆系统
│   ├── plugins/           # 插件管理
│   ├── hooks/             # 生命周期钩子
│   └── utils/             # 工具函数
│
├── skills/                # 可扩展能力
├── plugins/               # 第三方插件
├── apps/                  # 平台特定应用
└── ui/                    # 控制面板
```

## 安全检查清单

在部署前使用此清单：

```markdown
## 身份层
- [ ] DM 配对已启用
- [ ] 群组需要 @ 才响应
- [ ] 本地连接规则已配置

## 权限层
- [ ] 遵循最小权限原则
- [ ] 敏感操作在沙箱中执行
- [ ] trustedProxies 列表已审查

## 模型层
- [ ] 工具白名单已配置
- [ ] 上下文长度已限制
- [ ] 危险操作需要确认

## 通用
- [ ] 运行 `security audit` 命令
- [ ] 无硬编码密钥
- [ ] 日志不包含敏感数据
```

## 测试策略

```typescript
// 遵循项目的测试结构
// 每个模块有对应的 .test.ts 文件

// 单元测试: vitest.unit.config.ts
// 集成测试: vitest.gateway.config.ts
// E2E 测试: vitest.e2e.config.ts
// 扩展测试: vitest.extensions.config.ts

// 示例测试结构
describe('Gateway', () => {
  describe('channel registration', () => {
    it('should register new channel', () => {})
    it('should reject duplicate channel', () => {})
  })

  describe('session management', () => {
    it('should create session for new user', () => {})
    it('should restore existing session', () => {})
  })
})
```

## 开发工作流

```bash
# 推荐使用 pnpm
pnpm install

# 开发模式 - 热重载
pnpm gateway:watch

# 运行测试
pnpm test:unit
pnpm test:e2e

# 安全审计
openclaw security audit

# 新建通道
# 1. 在 src/channels/[platform]/ 创建目录
# 2. 实现 Channel 接口
# 3. 在 gateway 注册
# 4. 添加测试
```

## 关键设计原则

1. **Local-first**: 数据和控制都在本地，云端可选
2. **Privacy by Default**: 默认不共享任何数据
3. **Security before Intelligence**: 访问控制在 AI 之前
4. **Channel Agnostic**: 通道无关的核心逻辑
5. **Plugin Everything**: 能力通过插件扩展
6. **Event-Driven**: 异步事件驱动架构
