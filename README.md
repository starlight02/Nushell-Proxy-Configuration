# Nushell Proxy Configuration

A comprehensive Nushell configuration that provides intelligent proxy management with automatic detection and cross-platform support.

## Features

- 🌐 **Automatic Proxy Detection**: Automatically detects and configures proxy settings on startup
- 🔄 **Smart Port Scanning**: Scans common proxy ports to find available proxy services
- 🪟 **Cross-Platform Support**: Works on Windows, macOS, and Linux
- 🎯 **Multiple Proxy Software Support**: Compatible with Clash, V2Ray, Shadowsocks, and other popular proxy tools
- ⚡ **Quick Toggle Commands**: Easy-to-use commands for proxy management
- ✅ **Connectivity Testing**: Validates proxy functionality before applying settings
- 🎨 **Starship Integration**: Optional Starship prompt initialization

## Installation

1. Copy the `config.nu` file to your Nushell configuration directory:
   ```
   # Windows
   %APPDATA%\nushell\config.nu
   
   # macOS/Linux  
   ~/.config/nushell/config.nu
   ```

2. Restart Nushell or reload the configuration:
   ```nu
   source $nu.config-path
   ```

## Supported Proxy Software

The configuration automatically detects proxy services running on these common ports:

### Windows
- **Port 7890**: Clash for Windows, V2RayN
- **Port 1080**: SOCKS5 proxies, Shadowsocks
- **Port 8080**: HTTP proxies, Fiddler
- **Port 3128**: Squid proxy
- **Port 1087**: Clash premium
- **Port 10809**: V2Ray variants

### macOS/Linux
- **Port 7890**: ClashX, Clash premium
- **Port 1080**: SOCKS5 proxies, Shadowsocks

## Available Commands

### `proxy-status`
Check the current proxy configuration and test connectivity.

```nu
proxy-status
```

**Output examples:**
```
🌐 Current proxy: http://127.0.0.1:7890
✅ Proxy is working
```

```
🔗 Direct connection (no proxy configured)
```

### `proxy-on`
Automatically detect and enable the best available proxy.

```nu
proxy-on
```

**What it does:**
1. Prints "🔍 Scanning for available proxy servers..."
2. Scans common proxy ports and tests connectivity for each found service
3. Shows "🔍 Found service on port X, testing connectivity..." for each detected service
4. Automatically configures the first working proxy with "✅ Proxy enabled: http://127.0.0.1:X"
5. If no proxy found, shows "❌ No working proxy found on common ports" and "💡 Make sure your proxy software (like Clash, V2Ray, etc.) is running"

### `proxy-off`
Disable all proxy settings and use direct connection.

```nu
proxy-off
```

**Output:**
```
🚫 Proxy disabled - using direct connection
```

### `proxy-toggle`
Toggle between proxy and direct connection.

```nu
proxy-toggle
```

### `proxy-detect`
Force re-detection of proxy services (useful when proxy software starts after Nushell).

```nu
proxy-detect
```

**Output:**
```
🔄 Re-detecting proxy configuration...
🚫 Proxy disabled - using direct connection
🔍 Scanning for available proxy servers...
```

### `proxy-set <url>`
Manually set a custom proxy URL.

```nu
proxy-set "http://127.0.0.1:8080"
proxy-set "socks5://127.0.0.1:1080"
```

**Output examples:**
```
🔧 Setting custom proxy: http://127.0.0.1:8080
✅ Custom proxy set and tested successfully
```

```
🔧 Setting custom proxy: http://127.0.0.1:8080
❌ Custom proxy is not working or unreachable
💡 Please check the proxy URL and ensure the service is running
```

## Environment Variables

When a proxy is enabled, the following environment variables are automatically set:

- `HTTP_PROXY` / `http_proxy`
- `HTTPS_PROXY` / `https_proxy`  
- `ALL_PROXY` / `all_proxy`

## Startup Behavior

On each Nushell startup, the configuration:

1. **Creates necessary directories**: Sets up vendor/autoload directory
2. **Initializes Starship** (if available): Saves Starship configuration to autoload
3. **Detects proxy software**: Scans for running proxy services with platform-specific messages:
   - Windows: "🪟 Windows proxy service detected on port X"
   - macOS/Linux: "🐧 macOS/Linux proxy service detected on port X"
4. **Auto-configures proxy**: Automatically enables the first working proxy found with "✅ Proxy auto-enabled: http://127.0.0.1:X"
5. **Shows status**: Displays available proxy commands based on current state:
   - If proxy active: "💡 Proxy active. Available commands: 'proxy-status', 'proxy-off', 'proxy-toggle', 'proxy-detect', 'proxy-set <url>'"
   - If no proxy: "💡 Available proxy commands: 'proxy-status', 'proxy-on', 'proxy-off', 'proxy-toggle', 'proxy-detect', 'proxy-set <url>'"

## Troubleshooting

### Proxy Not Detected
- Ensure your proxy software is running
- Check if it's listening on a supported port
- Use `proxy-set` to manually specify the proxy URL

### Connectivity Issues
- Verify your proxy software configuration
- Check firewall settings
- Try `proxy-detect` to re-scan for services

### Starship Not Loading
- Install Starship: `cargo install starship` or download from [starship.rs](https://starship.rs/)
- Ensure Starship is in your PATH

### Windows-Specific Issues
- Some proxy software may require administrator privileges
- Windows Defender might block network scanning - add Nushell to exceptions

## Configuration Customization

### Adding Custom Proxy Ports
Edit the `common_proxy_ports` arrays in the configuration:

```nu
# For Windows
let common_proxy_ports = [7890, 1080, 8080, 3128, 1087, 10809, YOUR_PORT]

# For macOS/Linux  
let common_proxy_ports = [7890, 1080, YOUR_PORT]
```

### Disabling Auto-Detection
Comment out the proxy detection section at the end of the config file:

```nu
# try {
#     let detected_proxy = (detect-proxy-software)
#     if ($detected_proxy != "") {
#         $env.HTTP_PROXY = $detected_proxy
#         # ... rest of the auto-detection code
#     }
# } catch {
#     # Silently handle proxy detection errors
# }
```

## Requirements

- **Nushell** 0.80+ (tested with 0.106.1)
- **curl** (for connectivity testing)
- **Platform-specific tools**:
  - Windows: `netstat` and `findstr` (built-in)
  - macOS/Linux: `lsof` (usually pre-installed)

## Contributing

Feel free to submit issues and pull requests to improve cross-platform compatibility or add support for additional proxy software.

## License

This configuration is provided as-is for personal and educational use.