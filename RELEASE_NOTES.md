# HashCake v0.1.31

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **多币种加密隧道压缩率全面跃升**：
  - 内置基于 17 币种真实矿场流量重训的新一代多币种 Zstd 压缩字典，全面覆盖 BTC、LTC、ETC、ETC+ZIL、PRL、ZEC、KAS、CKB、ALPH、SC、BCH、XTM、GRIN、ALEO、DASH、XMR、XBT 等主流与小众币种；同时完整保留旧版内置字典兼容，已签发令牌与存量节点无需重新签发即可平滑滚动升级。
  - 配套升级 [CakeBox v0.1.15](https://github.com/hashultra/cakebox/releases/tag/v0.1.15) 时，自动协商启用新版双向协议级无损压缩（`CompactV2` + `HexPack`）：上行覆盖 `eth_submitWork` / `eth_submitHashrate` / `submit` / Base64 证明与整数数组等非 BTC 矿池方言，下行自动压缩高熵十六进制任务数据。实测跨币种总隧道带宽较上一代再降约 **16%**（其中 PRL 降幅约 **40%**、GRIN 约 **22%**、ALEO 约 **16%**、ETC 约 **14%**），编解码延迟控制在微秒级且 100% 比特级无损。
- **平滑滚动升级兼容**：
  - 服务端可同时识别新旧版本 CakeBox 与新旧内置字典，支持服务端或矿场端任意先后顺序无感升级，升级期间矿机不断链。

## 文件

- hashcake-0.1.31-linux-amd64：HashCake 服务端 linux-amd64 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.31-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

Release 资产只包含二进制文件。安装脚本位于仓库根目录 `install.sh`。

## 安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/hashultra/hashcake/main/install.sh)
```

首次安装会随机生成 Web 后台端口和安全访问路径，并默认开启自签 HTTPS。

首次登录令牌有效 10 分钟，只用于创建首个管理员账号；账号创建成功后立即失效，之后使用账号与密码登录。

国内服务器可使用下面的通用管理入口。该命令不绑定当前已安装版本；选择安装或更新时，安装器会自动查找官方最新稳定版，并根据 SHA256SUMS 校验下载文件：

```bash
HASHCAKE_RELEASE_MIRROR_BASE=https://cdn.jsdmirror.com/gh/hashultra/hashcake@main bash <(curl -fsSL https://cdn.jsdmirror.com/gh/hashultra/hashcake@b249a26199a0eb9a54d5729df4ebfe321d198afd/install.sh)
```

## 安装器可靠性

- 官方二进制下载会强制核对 `SHA256SUMS`，并在执行前检查实际版本与运行兼容性。
- 首次安装或更新失败会恢复旧二进制、服务文件、配置元数据和防火墙状态，避免留下半安装状态。
- 默认配置位于 `/opt/hashcake/config/hashcake.yaml`；旧路径会在更新时安全迁移。

## 配套项目

- CakeBox：https://github.com/hashultra/cakebox
