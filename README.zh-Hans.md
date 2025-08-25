# Nushell 代理配置

一个全面的 Nushell 配置，提供智能代理管理、自动检测和跨平台支持。

## 功能特性

- 🌐 **自动代理检测**：启动时自动检测和配置代理设置
- 🔄 **智能端口扫描**：扫描常见代理端口以找到可用的代理服务
- 🪟 **跨平台支持**：支持 Windows、macOS 和 Linux
- 🎯 **多代理软件支持**：兼容 Clash、V2Ray、Shadowsocks 和其他流行的代理工具
- ⚡ **快速切换命令**：易于使用的代理管理命令
- ✅ **连接测试**：应用设置前验证代理功能
- 🎨 **Starship 集成**：可选的 Starship 提示符初始化

## 安装

1. 将 `config.nu` 文件复制到您的 Nushell 配置目录：
   ```
   # Windows
   %APPDATA%\nushell\config.nu
   
   # macOS/Linux  
   ~/.config/nushell/config.nu
   ```

2. 重启 Nushell 或重新加载配置：
   ```nu
   source $nu.config-path
   ```

## 支持的代理软件

配置自动检测在这些常见端口上运行的代理服务：

### Windows
- **端口 7890**：Clash for Windows、V2RayN
- **端口 1080**：SOCKS5 代理、Shadowsocks
- **端口 8080**：HTTP 代理、Fiddler
- **端口 3128**：Squid 代理
- **端口 1087**：Clash premium
- **端口 10809**：V2Ray 变体

### macOS/Linux
- **端口 7890**：ClashX、Clash premium
- **端口 1080**：SOCKS5 代理、Shadowsocks

## 可用命令

### `proxy-status`
检查当前代理配置和测试连接。

```nu
proxy-status
```

**输出示例：**
```
🌐 当前代理: http://127.0.0.1:7890
✅ 代理正常工作
```

```
🔗 直连（未配置代理）
```

### `proxy-on`
自动检测并启用最佳可用代理。

```nu
proxy-on
```

**功能说明：**
1. 打印 "🔍 Scanning for available proxy servers..."
2. 扫描常见代理端口并测试每个发现服务的连接性
3. 对每个检测到的服务显示 "🔍 Found service on port X, testing connectivity..."
4. 自动配置第一个工作的代理并显示 "✅ Proxy enabled: http://127.0.0.1:X"
5. 如果未找到代理，显示 "❌ No working proxy found on common ports" 和 "💡 Make sure your proxy software (like Clash, V2Ray, etc.) is running"

### `proxy-off`
禁用所有代理设置并使用直连。

```nu
proxy-off
```

**输出：**
```
🚫 Proxy disabled - using direct connection
```

### `proxy-toggle`
在代理和直连之间切换。

```nu
proxy-toggle
```

### `proxy-detect`
强制重新检测代理服务（当代理软件在 Nushell 启动后才启动时很有用）。

```nu
proxy-detect
```

**输出：**
```
🔄 Re-detecting proxy configuration...
🚫 Proxy disabled - using direct connection
🔍 Scanning for available proxy servers...
```

### `proxy-set <url>`
手动设置自定义代理 URL。

```nu
proxy-set "http://127.0.0.1:8080"
proxy-set "socks5://127.0.0.1:1080"
```

**输出示例：**
```
🔧 Setting custom proxy: http://127.0.0.1:8080
✅ Custom proxy set and tested successfully
```

```
🔧 Setting custom proxy: http://127.0.0.1:8080
❌ Custom proxy is not working or unreachable
💡 Please check the proxy URL and ensure the service is running
```

## 环境变量

启用代理时，以下环境变量会自动设置：

- `HTTP_PROXY` / `http_proxy`
- `HTTPS_PROXY` / `https_proxy`  
- `ALL_PROXY` / `all_proxy`

## 启动行为

每次 Nushell 启动时，配置会：

1. **创建必要目录**：设置 vendor/autoload 目录
2. **初始化 Starship**（如果可用）：将 Starship 配置保存到 autoload
3. **检测代理软件**：扫描运行中的代理服务，显示平台特定消息：
   - Windows："🪟 Windows proxy service detected on port X"
   - macOS/Linux："🐧 macOS/Linux proxy service detected on port X"
4. **自动配置代理**：自动启用找到的第一个工作代理并显示 "✅ Proxy auto-enabled: http://127.0.0.1:X"
5. **显示状态**：根据当前状态显示可用的代理命令：
   - 如果代理激活："💡 Proxy active. Available commands: 'proxy-status', 'proxy-off', 'proxy-toggle', 'proxy-detect', 'proxy-set <url>'"
   - 如果无代理："💡 Available proxy commands: 'proxy-status', 'proxy-on', 'proxy-off', 'proxy-toggle', 'proxy-detect', 'proxy-set <url>'"

## 故障排除

### 代理未检测到
- 确保您的代理软件正在运行
- 检查是否在支持的端口上监听
- 使用 `proxy-set` 手动指定代理 URL

### 连接问题
- 验证您的代理软件配置
- 检查防火墙设置
- 尝试 `proxy-detect` 重新扫描服务

### Starship 未加载
- 安装 Starship：`cargo install starship` 或从 [starship.rs](https://starship.rs/) 下载
- 确保 Starship 在您的 PATH 中

### Windows 特定问题
- 某些代理软件可能需要管理员权限
- Windows Defender 可能阻止网络扫描 - 将 Nushell 添加到例外

## 配置自定义

### 添加自定义代理端口
编辑配置中的 `common_proxy_ports` 数组：

```nu
# Windows
let common_proxy_ports = [7890, 1080, 8080, 3128, 1087, 10809, YOUR_PORT]

# macOS/Linux  
let common_proxy_ports = [7890, 1080, YOUR_PORT]
```

### 禁用自动检测
注释掉配置文件末尾的代理检测部分：

```nu
# try {
#     let detected_proxy = (detect-proxy-software)
#     if ($detected_proxy != "") {
#         $env.HTTP_PROXY = $detected_proxy
#         # ... 其余的自动检测代码
#     }
# } catch {
#     # 静默处理代理检测错误
# }
```

## 系统要求

- **Nushell** 0.80+（已在 0.106.1 版本测试）
- **curl**（用于连接测试）
- **平台特定工具**：
  - Windows：`netstat` 和 `findstr`（内置）
  - macOS/Linux：`lsof`（通常预安装）

## 贡献

欢迎提交问题和拉取请求以改进跨平台兼容性或添加对其他代理软件的支持。

## 许可证

此配置按原样提供，供个人和教育用途使用。