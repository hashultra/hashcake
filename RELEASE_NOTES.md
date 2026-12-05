# HashCake v0.1.32

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **隧道流量进一步大幅下降**：配合 [CakeBox v0.1.17](https://github.com/hashultra/cakebox/releases/tag/v0.1.17) 使用时，PRL 等币种上行压缩率提升至 **11x–12x**（单币种流量再省超过 **52%**），混合矿场实测综合压缩率由约 **5x** 提升至 **10.6x 以上**，总隧道带宽再省超过 **53%**。
- **平滑升级兼容**：支持中心服务端与矿场端按任意顺序升级，升级期间矿机正常在线不受影响。

## 文件

- hashcake-0.1.32-linux-amd64：HashCake 服务端 Linux 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.32-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

Release 资产只包含二进制文件。安装脚本位于仓库根目录 `install.sh`。

## 安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/hashultra/hashcake/main/install.sh)
```

首次安装会随机生成 Web 后台端口和安全访问路径，并默认开启加密访问。

首次登录令牌有效 10 分钟，只用于创建首个管理员账号；账号创建成功后立即失效，之后使用账号与密码登录。

国内服务器可使用下面的通用管理入口。该命令不绑定当前已安装版本；选择安装或更新时，安装器会自动查找官方最新稳定版，并根据 SHA256SUMS 校验下载文件：

```bash
HASHCAKE_RELEASE_MIRROR_BASE=https://cdn.jsdmirror.com/gh/hashultra/hashcake@main bash <(curl -fsSL https://cdn.jsdmirror.com/gh/hashultra/hashcake@b249a26199a0eb9a54d5729df4ebfe321d198afd/install.sh)
```

## 安装器可靠性

- 官方二进制下载会强制核对 `SHA256SUMS`，并在执行前检查实际版本与运行兼容性。
- 首次安装或更新失败会恢复旧程序、服务配置和防火墙状态，避免留下半安装状态。
- 默认配置位于 `/opt/hashcake/config/hashcake.yaml`；旧路径会在更新时安全迁移。

## 配套项目

- CakeBox：https://github.com/hashultra/cakebox
