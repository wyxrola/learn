# MEMORY.md - 长期记忆

## Git / GitHub 配置
- **GitHub 账号**：wyxrola
- **本项目远程仓库**：https://github.com/wyxrola/learn.git（origin）
- **Git 用户**：wyxrola / 1547339199@qq.com
- **凭据方式**：Git Credential Manager（system 级 `manager`），HTTPS 推送可直接认证，无需额外配置。
- **GitHub CLI (`gh`)**：本机未安装。创建远程仓库需用户手动在 github.com 完成，或安装 `gh` 后自动创建。
- **SSH**：`~/.ssh/config` 仅配置内网主机（192.168.31.72、192.168.31.112/113 等），无 GitHub SSH 密钥；GitHub 操作走 HTTPS。

## 开发环境
- **本地**：Windows（用户名 15473），Git Bash，工作目录 `C:\Users\15473\Desktop\git`。
- **远程**：Ubuntu NUC（IP 192.168.31.72，用户名 zhp）通过 SSH 协作，用于无人机项目（uav_mission_ws、PX4/px4_ws）。
