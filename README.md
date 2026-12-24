

NSSM (Non-Sucking Service Manager) is a lightweight Windows service wrapper designed to run standard .exe files, scripts, and background daemons as native Windows services. Unlike sc.exe or srvany.exe, NSSM monitors process health in real time, automatically restarts crashed applications, and captures stdout / stderr logs with built-in rotation.


Download from releases                
https://github.com/nonsxxtm/NSSM/releases

✨ Core Capabilities

• 🔄 Auto-Restart Crashed Windows Services — Monitors child processes and restarts failed applications automatically with configurable crash-loop throttling.
• 🧩 Run Any Executable or Script as a Service — Wraps .exe, .bat, .cmd, Python, Node.js, PowerShell, Go, PHP, and Java .jar applications without code changes.
• 📝 Stdout & Stderr Log Rotation — Redirects console output to plain-text files with automatic size-based and time-based log rotation.
• 🖥️ GUI Service Editor & CLI Support — Provides a visual configuration interface alongside full command-line management for automated deployments.
• 🛑 Graceful Shutdown Signals — Sends Ctrl+C, WM_CLOSE, and WM_QUIT signals before terminating processes to prevent data loss.
• 🎛️ Custom Environment & CPU Affinity — Configures isolated environment variables, working directories, process priority, and CPU core affinity per service.
• 🔐 Windows Service Account Control — Runs background services under LocalSystem, NetworkService, LocalService, or custom domain user accounts.

🎯 Supported Runtimes & Use Cases

• 🐍 Python & Node.js Background Workers — Run FastAPI, Django, Flask, Express, or NestJS apps 24/7 on Windows Server.
• 🤖 Discord & Telegram Bots — Keep long-running automation bots active with instant crash recovery.
• ☕ Java (JAR) & .NET Binaries — Deploy standalone backend services without Docker or container overhead.
• 🌐 Reverse Proxies & Tunnels — Manage Nginx, Caddy, Traefik, Cloudflare Tunnels, and Prometheus exporters at system boot.

❓ Frequently Asked Questions


How do I run an .exe or script as a Windows service?

NSSM wraps any standard executable or interpreter (python.exe, node.exe, java.exe) and registers it with the Windows Service Control Manager (SCM) so it starts automatically on boot before user login.

Is NSSM compatible with Windows 11 and Windows Server 2022/2025?

Yes. NSSM uses native Windows SCM APIs and supports both x86 and x64 architectures across Windows 7, 8, 10, 11, and Windows Server 2008 R2 through 2025.

What is the difference between NSSM and Windows Task Scheduler?

Task Scheduler is built for scheduled jobs, whereas NSSM is a dedicated daemon manager featuring continuous process monitoring, instant crash restarts, graceful shutdown handling, and console log rotation.

🏷️ Related Topics & Keywords

windows-service service-wrapper nssm windows-server daemon-manager process-monitor auto-restart log-rotation background-service run-exe-as-service sc-alternative srvany-alternative devops-windows
