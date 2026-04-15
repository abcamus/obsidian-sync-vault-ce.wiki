### 云盘授权失败

请检查是否开启了网络代理。或者打开终端，参考 [查看终端错误日志](https://sync-vault.com/docs/zh/guides/faq#%E6%9F%A5%E7%9C%8B%E7%BB%88%E7%AB%AF%E9%94%99%E8%AF%AF%E6%97%A5%E5%BF%97)。

### 新设备未同步文件 & 云盘上没有仓库文件夹

请验证仓库名称是否有效。关于百度网盘文件名符号限制的详情，请参考 [此链接](https://www.zhihu.com/question/401747378)。
在 **最近同步** 中检查是否有 **创建文件夹失败** 记录

### 部分文件同步失败

检查文件路径是否包含 Emoji —— Emoji 被视为无效字符。
在自动模式下，由于网络波动可能会导致同步失败。系统将在下一个同步周期自动重试。
尝试切换到受限模式进行手动同步。如果手动同步仍然失败，请在 [Github](https://github.com/abcamus/obsidian-sync-vault-ce) 或 [Gitee](https://gitee.com/abcamus/obsidian-sync-vault-release) 上提交 Issue，或在社区群中讨论。

### 中途修改密码，或者切换网盘帐号

卸载插件，重新触发授权流程，登陆正确的网盘帐号。