# Minecraft 建筑师

用于 Codex 的 Minecraft 建筑重建 Agent。它会查看参考图，估算场地尺寸，确认还原方式，再调用 [minecraft-photo-world](https://github.com/xingbaiawa/minecraft-photo-world) 生成基岩版世界，按原图视角复核并回读存档。

## 安装

1. 准备 Python 3.9 或更高版本。构建脚本仅使用标准库。
2. 将 [minecraft-photo-world](https://github.com/xingbaiawa/minecraft-photo-world) 仓库放到 `~/.codex/skills/minecraft-photo-world/`，确保该目录直接包含 `SKILL.md`。
3. 将本仓库的 [minecraft_architect.toml](minecraft_architect.toml) 放到 `~/.codex/agents/`，在新的 Codex 会话中调用 `minecraft_architect`。

也可以将两个仓库放在同一父目录下，在本仓库中按 [AGENTS.md](AGENTS.md) 使用。更新建造工具时，单独更新 Skill 仓库即可。

## 使用

提供一张或多张建筑图片，指定严格还原或创意拓展。若未指定尺寸，建筑师会先根据图中构件估算宽、深、高，待确认后建造。

严格还原会保留可辨认的建筑数量、位置和朝向。室内图能帮助确定布局和陈设，缺少依据的部分会单独说明。成品为带坐标范围的 `.mcworld` 存档，附预览和检查报告。

## 许可

本项目与 minecraft-photo-world 均采用 [GNU Affero General Public License v3.0](LICENSE)（`AGPL-3.0-only`）。
