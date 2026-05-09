在 Sync Vault 实时同步中，需要首先在设备之间建立点对点数据通道。当两台设备各自位于局域网内部时，往往会遇到数据通道建立失败的情况，这时候，`Relay Worker` 就发挥作用了。

```mermaid
graph LR
设备A -- "❌ 断开" --> 设备B
```

```mermaid
graph LR
设备A <--> RelayWorker
设备B <--> RelayWorker
```

## 在 Cloudflare 上部署

