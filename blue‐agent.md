#消息发布订阅

```
kp-manager-service
   │ 订阅 Redis Pub/Sub + 对账 current key
   ▼
Redis 7.4  ◀──── SET current + PUBLISH ──── kp-blue-agent
                                             │
                                             │ 事务执行 DML
                                             ▼
                                         MySQL 8.4
                                      ├─ 业务表
                                      ├─ config_history
                                      └─ outbox
```


e2e测试组网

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