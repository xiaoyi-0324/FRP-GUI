[README.md](https://github.com/user-attachments/files/31634517/README.md)
# FRP GUI Client

> A simple, cross-platform desktop client for [frp](https://github.com/fatedier/frp), built for Windows and macOS.

[English](#features) | [中文](#中文说明)

FRP GUI Client makes it easier to connect your computer to an frp relay server without manually editing configuration files. Set your relay server, port, authentication token, and proxy mappings in a graphical interface, then start or stop the connection with one click.

## Features

- Works on Windows and macOS
- Custom relay server address and server port
- Optional authentication token and client user name
- TLS enabled by default
- Multiple TCP, UDP, HTTP, and HTTPS mappings
- Connection test before starting
- Generated `frpc.toml` preview
- Start, stop, saved settings, and real-time logs
- Built-in official frpc packages for supported platforms

## Downloads

| Platform | Package | How to start |
| --- | --- | --- |
| Windows | `FRP-GUI客户端` folder | Double-click `启动客户端.bat` |
| macOS (Apple Silicon / Intel) | `FRP-GUI客户端-macOS.zip` | Double-click `首次运行.command` after extracting |

## Before you start

You need access to an **frp server (`frps`)**. This app is the client (`frpc`) and does not create a relay server by itself.

Ask your server administrator for:

- Relay server address (IP address or domain)
- Relay server port (usually `7000`, but it can be different)
- Authentication token, if enabled
- The external port or domain assigned to you

## Quick start

1. Open the application for your platform.
2. Enter the relay server address and server port.
3. Enter the authentication token when your server uses one.
4. Click **Add** to create a mapping.
5. For a TCP or UDP mapping, enter your local service port and the assigned remote port.
6. Click **Test connection** to make sure the relay server is reachable.
7. Click **Start connection**.

### Example: share a local web service

If a website is running locally at `127.0.0.1:8080` and your server administrator assigned remote port `18080`:

| Field | Value |
| --- | --- |
| Type | TCP |
| Local address | `127.0.0.1` |
| Local port | `8080` |
| Remote port | `18080` |

After starting the connection, visitors can access it through `your-relay-server:18080`.

## Mapping types

| Type | Use it for |
| --- | --- |
| TCP | Websites, SSH, game servers, databases, and other TCP services |
| UDP | DNS, games, and other UDP services |
| HTTP | Websites exposed through a domain name |
| HTTPS | Secure websites exposed through a domain name |

For HTTP and HTTPS, your frp server must have the relevant virtual-host settings enabled and your domain must point to that server.

## Platform notes

### Windows

The Windows version uses the Python installation already available on the computer. If it does not open, install Python 3 from [python.org](https://www.python.org/downloads/windows/) and run `启动客户端.bat` again.

### macOS

The macOS package contains official frpc archives for both Apple Silicon and Intel Macs. On first launch, `首次运行.command` verifies the archive checksum and extracts only the correct version. macOS may ask for confirmation when opening a downloaded script; right-click the script and choose **Open** if necessary.

Install Python 3 from [python.org](https://www.python.org/downloads/macos/) if the app reports that Python or Tkinter is missing.

## Where settings are stored

- Windows: `%LOCALAPPDATA%\FrpGuiClient`
- macOS: `~/Library/Application Support/FrpGuiClient`

The saved profile includes the token in plain text. Keep your computer account secure and do not share the profile file.

## Security

- Only expose services you are authorized to publish.
- Do not expose databases, remote desktop, or administration panels directly to the public internet unless they are protected with strong authentication and firewall rules.
- Use a unique token and keep TLS enabled whenever your frp server supports it.
- Stop mappings you no longer need.

## Credits

This project is a graphical launcher for [fatedier/frp](https://github.com/fatedier/frp). frp is distributed under the Apache License 2.0.

## 中文说明

这是一个适用于 Windows 和 macOS 的 frp 图形化客户端。你可以在界面中填写中继服务器地址、端口、Token，并添加 TCP、UDP、HTTP 或 HTTPS 映射，无需手动编辑配置文件。

开始前，请向中继服务器管理员取得服务器地址、服务器端口、Token（如启用）以及可用的公网端口或域名。应用本身是 `frpc` 客户端，不提供 `frps` 中继服务端。

请仅公开你有权限开放的服务；不要在没有强认证和防火墙规则的情况下，把数据库、远程桌面或管理后台暴露到公网。

