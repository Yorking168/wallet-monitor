钱包监控 PWA 更新版

部署：GitHub 仓库 wallet-monitor → Add file → Upload files，上传 index.html、manifest.webmanifest、sw.js、icon.svg；替换已有同名文件后 Commit changes。Pages 选择 main / root。

本版增加：主流 EVM 网络、TRON TRC20、Solana SPL 的常见 USDT 自动余额查询；交易记录显示发送地址、接收地址，并分别提供复制按钮；监控钱包地址和交易哈希也可复制。

限制：只查询已配置的主流 USDT 合约/铸币地址，不会自动发现所有桥接资产或同名代币。公共 RPC/API 可能限流。Bitcoin 网络不在此处查询 USDT。Solana 当前仅取签名列表，不解析交易双方，相关地址会显示“暂未解析”。TRON 对方地址字段可能需要进一步适配 API 返回格式。关闭网页期间不后台扫描。请勿输入私钥或助记词。
