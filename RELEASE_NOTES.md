# HashCake v0.1.32

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **大型上行工作量证明（Base64 / Gzip Proof）无损深度压缩（`CompactV3`）**：
  - 配套升级 [CakeBox v0.1.16](https://github.com/hashultra/cakebox/releases/tag/v0.1.16) 时，自动协商启用 `tunnel-stratum-compact-v3` 能力：针对 PRL 等携带大体积 Base64 证明负载的 `mining.submit` 上行帧，在隧道侧自动执行确定性字节级无损重压缩（突破单帧 32 KiB 滑窗限制并消除无填充 Base64 冗余），解码端逐字节严格还原并内置自检回退保护。
  - 实测在重度大体积证明场景下，PRL 上行隧道压缩率由约 **5.1x** 跃升至 **11.2x–12.1x**（单币种隧道带宽再降超过 **52%**），跨 17 币种综合流量在上一代基础上继续显著下降，单条大证明编解码耗时仅约 1 毫秒级且 100% 比特级无损。
- **平滑滚动升级兼容**：
  - 服务端向下完整兼容旧版 CakeBox（`v1` / `v2` 字典与 `CompactV2`），支持中心服务端或矿场客户端按任意顺序无感滚动升级，升级期间矿机连接与份额提交不受影响。

## 文件

- hashcake-0.1.32-linux-amd64：HashCake 服务端 linux-amd64 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.32-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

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
