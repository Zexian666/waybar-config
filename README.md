# waybar-config

![Waybar Preview](sc.png)

My Waybar 桌面状态栏美化配置，适用于 Raspberry Pi OS（Wayland）。

## 使用方法

1. 确保你的 Raspberry Pi OS 已启用 Wayland 会话，并已安装 Waybar。
2. 备份原有配置（如果有）：

   ```bash
   mv ~/.config/waybar ~/.config/waybar.bak
   ```

3. 克隆本仓库：

   ```bash
   git clone https://github.com/Yukki73/waybar-config.git
   ```

4. 将配置文件复制到 Waybar 配置目录：

   ```bash
   cp waybar-config/config.jsonc ~/.config/waybar/
   cp waybar-config/style.css ~/.config/waybar/
   ```

5. 重启 Waybar：

   ```bash
   killall waybar
   waybar &
   ```

## 依赖

- 字体：Nerd Font（请根据实际修改）
- 额外模块/脚本：无
- 测试环境：Raspberry Pi OS（Wayland）

## 备注

- 如果仓库里有 `scripts/` 文件夹，也需要一并复制，并赋予执行权限：

  ```bash
  cp -r waybar-config/scripts ~/.config/waybar/
  chmod +x ~/.config/waybar/scripts/*
  ```

- 如果不使用 git，也可以点击仓库右上角的 **Code → Download ZIP**，解压后手动复制 `config.jsonc` 和 `style.css` 到 `~/.config/waybar/`。
