# blue-agent 详细设计

## 蓝绿消息发布

```text
manager-service
   ▲
   │ 订阅 Redis Pub/Sub + 对账 current key
Redis 7.4  ◀──── SET current + PUBLISH ──── kp-blue-agent
                                             │
                                             │ 事务执行 DML
                                             ▼
                                         MySQL 8.4
                                             ├─ 业务表
                                             ├─ config_history
                                             └─ outbox
```

Redis 当前键固定为 `kp-blue-agent:blue-green:<clusterId>:current`，Pub/Sub 主题固定为 `kp-blue-agent:blue-green:switch:v1`。尖括号部分替换为通过标识符校验的实际集群 ID。

| 字段 | JSON 类型 | 格式与约束 | 当前 envelope | 通知 envelope |
| --- | --- | --- | :---: | :---: |
| `schemaVersion` | integer | 固定为 `1` | ✓ | ✓ |
| `operationId` | string | 小写 canonical UUIDv4 | ✓ | ✓ |
| `requestId` | string | 长度为 1–128 个字符；只允许 ASCII 字母、数字、`.`、`_`、`:`、`-` | ✓¹ | ✓¹ |
| `clusterId` | string | 长度为 1–128 个字符；字符集与 `requestId` 相同 | ✓ | ✓ |
| `action` | string | 枚举值：`apply`、`force`、`rollback` | ✓ | ✓ |
| `configHash` | string | 32 字节（256 bit）SHA-256 摘要的小写十六进制编码，长度必须为 64 个字符 | ✓ | ✓ |
| `configKey` | string | 该集群的 Redis 当前键：`kp-blue-agent:blue-green:<clusterId>:current` |  | ✓ |
| `config` | object | 包含 `schemaVersion`、`clusterId`、`targetColor`、`values` 和 `sqlStatements` 的完整规范配置 | ✓ |  |
| `updatedAt` | string | UTC RFC3339-compatible 时间 | ✓ |  |
| `occurredAt` | string | UTC RFC3339-compatible 时间 |  | ✓ |

¹ `requestId` 为条件字段：`apply` 时必须省略，`force` 和 `rollback` 时必须存在；不得用 JSON `null` 代替省略。

### 当前 envelope示例

```json
{
  "schemaVersion": 1,
  "operationId": "38123ea6-f38c-4f07-8286-94976e0ed307",
  "clusterId": "static-web-blue-demo",
  "action": "apply",
  "configHash": "60ec3992d3ad364218f1ae1ac4f115819e10e4ab636b0dc130363ed88753c278",
  "config": {
    "schemaVersion": 1,
    "clusterId": "static-web-blue-demo",
    "targetColor": "green",
    "values": {
      "publishedAt": "2026-08-26T03:39:20Z",
      "schemaVersion": 1,
      "sites": {
        "static.example.test": {
          "cookie": {
            "maxAgeSeconds": 3600,
            "name": "bg_vid"
          },
          "failover": {
            "enabled": false
          },
          "health": {
            "healthyThreshold": 2,
            "intervalMs": 1000,
            "path": "/healthz",
            "retryableStatuses": [
              502,
              503,
              504
            ],
            "timeoutMs": 500,
            "unhealthyThreshold": 3
          },
          "routingSeed": "kp-blue-agent-demo-seed",
          "upstreams": {
            "blue": {
              "host": "web-blue.static-web-blue-demo.svc.cluster.local",
              "port": 443,
              "serverName": "web-blue.static-web-blue-demo.svc.cluster.local"
            },
            "green": {
              "host": "web-green.static-web-blue-demo.svc.cluster.local",
              "port": 443,
              "serverName": "web-green.static-web-blue-demo.svc.cluster.local"
            }
          },
          "weights": {
            "blue": 5000,
            "green": 5000
          }
        }
      },
      "version": 3
    },
    "sqlStatements": [
      "UPDATE demo_route SET target_color='green', config_version=3 WHERE id=1"
    ]
  },
  "updatedAt": "2026-08-26T03:39:20.917533094Z"
}
```

### 通知 envelope示例

```json
{
  "schemaVersion": 1,
  "operationId": "38123ea6-f38c-4f07-8286-94976e0ed307",
  "clusterId": "static-web-blue-demo",
  "action": "apply",
  "configHash": "60ec3992d3ad364218f1ae1ac4f115819e10e4ab636b0dc130363ed88753c278",
  "configKey": "kp-blue-agent:blue-green:static-web-blue-demo:current",
  "occurredAt": "2026-08-26T03:39:20.917533094Z"
}
```

通知不携带完整配置。订阅者收到通知后读取 `configKey` 指向的当前 envelope，并校验两者的 `operationId`、`clusterId` 和 `configHash` 一致。完整的 wire 合同见[蓝绿切换操作与订阅协议](blue-green-protocol.md)。

### 幂等

```text
操作发起方
  │ requestId：防止一次 force/rollback 被重复落库、重复执行 SQL
  ▼
agent + MySQL
  │ operationId：标识已经落库的实际操作
  ▼
outbox + Redis
  │ 相同 operationId 可能投递多次
  ▼
订阅者按 operationId 去重
```

## 健康状态观测

健康观测默认关闭。启用后，agent 通过显式配置和可选的 Kubernetes Pod 发现获取目标，周期性请求各目标的 `/healthz` 端点，并聚合蓝绿实例的健康状态。目标响应必须符合版本 1 合同；目标发现、超时、TLS、NetworkPolicy 和响应字段约束见[健康观测接入协议](health-observation-protocol.md)。

| 字段 | JSON 类型 | 格式与约束 |
| --- | --- | --- |
| `schemaVersion` | string | 固定为 `"v1"` |
| `service` | string | 服务标识 |
| `instance` | string | 实例标识 |
| `healthy` | boolean | 健康状态 |
| `color` | string | 枚举值：`"blue"`、`"green"`、`"unknown"` |
| `activeSessions` | integer | 范围为 `0..MaxInt64`；不接受字符串、小数、负数或越界值 |

健康观测示例

```json
{
  "schemaVersion": "v1",
  "service": "static-web",
  "instance": "web-blue",
  "healthy": true,
  "color": "blue",
  "activeSessions": 0
}
```

## E2E 测试组网

```mermaid
flowchart TB
    subgraph MAC["本机 Mac"]
        CLIENT["浏览器 / curl<br/>Host: static.example.test"]
        PF["kubectl port-forward<br/>127.0.0.1:18080"]

        subgraph K8S["Docker Desktop · 单节点 Kubernetes"]
            subgraph NS["Namespace: static-web-blue-demo"]
                GW["Gateway · 2 个 Pod<br/>业务端口 8080<br/>管理端口 9090"]

                BLUE["Blue 站点 · 1 个 Pod<br/>web-blue:443 → Pod:8443"]
                GREEN["Green 站点 · 1 个 Pod<br/>web-green:443 → Pod:8443"]

                AGENT["kp-blue-agent · 1 个 Pod<br/>健康端口 8080"]
                MYSQL[("MySQL · 1 个 Pod<br/>mysql:3306<br/>配置历史 / SQL / Outbox")]
                REDIS[("Redis · 1 个 Pod<br/>redis:6379<br/>配置快照 / 发布订阅")]

                GW -->|"HTTPS · 蓝色权重"| BLUE
                GW -->|"HTTPS · 绿色权重"| GREEN

                AGENT -.->|"执行事务 / 记录 Outbox"| MYSQL
                AGENT -.->|"写配置快照 / 发布通知"| REDIS
                GW -.->|"读快照 / 订阅通知 / 轮询"| REDIS

                AGENT -.->|"HTTPS /healthz"| BLUE
                AGENT -.->|"HTTPS /healthz"| GREEN
            end
        end

        CLIENT -->|"HTTP"| PF
        PF -->|"gateway:8080<br/>转发至一个网关 Pod"| GW
    end
```
