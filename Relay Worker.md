`Sync Vault` 支持通过 Relay 进行实时同步（最低版本要求 1.13.7）。

## 开启Relay

有两种方式使用 Relay，一是 `Sync Vault` 维护的 公共Relay；二是自部署 Relay。两者都通过【同步与协作】-【服务提供商】进行配置。

配置方法：

1. 在【服务提供商】下拉框中选择 `Cloudflare Worker`。
2. 在下方 Relay 地址输入框填入：

    - `https://relay.sync-vault.com/relay` (公共Relay，负责房间信息维护和请求转发，不额外存储数据)。
    - 自部署 Relay 地址，部署方法见下文。

3. Relay 令牌（可选）：用于控制加入房间的设备，相同令牌才能加入。

## 查看实时同步状态

桌面端：点击右下角 👥 状态按钮，打开视图，如图所示：

<img src="asset/peer-view.png" width="400" alt="peer-view">

移动端：点击 Obsidian 右下角 功能菜单按钮，选择【协作详情】

## 自部署 Relay

- Sync Vault 提供的Relay Worker，地址为： https://relay.sync-vault.com/relay 位于 Cloudflare，可能出现网络不稳定的情况。

- 自部署 Relay：根据自己的需求独立部署Relay，由于 Relay 部署服务目前暂未上线，如需协助部署，请 向我 [提Issue](https://github.com/abcamus/obsidian-sync-vault-ce/issues/new/choose)

## 演示

### 图片传输中

<img src="asset/relay-in-progress.png" width="500" alt="relay-in-progress">