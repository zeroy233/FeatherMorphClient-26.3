# FeatherMorphClient · Minecraft 26.3

适用于 **Minecraft 26.3 + Fabric** 的非官方客户端移植版，配合服务器端 FeatherMorph 插件使用。单独安装客户端无法提供服务器变身功能。

**[下载 0.18.0-beta.2（JAR）](https://github.com/zeroy233/FeatherMorphClient-26.3/releases/download/v0.18.0-beta.2-mc26.3/feathermorph_client-fabric-26.3-0.18.0-beta.2.jar)** · [查看所有版本](https://github.com/zeroy233/FeatherMorphClient-26.3/releases)

## 安装

1. 使用 Java 25 或更高版本启动 Minecraft 26.3，安装 Fabric Loader 0.20.1 或更高版本。
2. 下载适配 Minecraft 26.3 的 [Fabric API](https://modrinth.com/mod/fabric-api) 和 [Cloth Config](https://modrinth.com/mod/cloth-config)。本构建要求 Cloth Config ≥ 26.1.154。
3. 将两个前置 Mod 和 `feathermorph_client-fabric-26.3-0.18.0-beta.2.jar` 放入当前游戏实例的 `mods` 文件夹，避免重复安装旧版。
4. 启动游戏，进入已安装 FeatherMorph 的服务器，按 **N** 打开变身菜单。

已确认客户端在 Fabric Loader 0.20.1、Fabric API 0.168.0+26.3 和 Cloth Config 26.3.161 环境中加载。尚未验证全部服务端交互。

## 默认按键

| 按键 | 功能 |
| --- | --- |
| N | 打开变身选择菜单 |
| V | 释放当前生物的主动技能 |
| ↓ | 取消变身 |
| → | 切换自身模型显示 |
| G | 生物动作或表情 |
| B | 打开快捷变身栏 |

可在「选项 → 控制 → 按键绑定」修改。若 V 与 Simple Voice Chat 冲突，可将主动技能改为 R。

## 来源与校验

本仓库分发编译成品和安装说明。上游项目为 [NiFeather/FeatherMorphClient](https://github.com/NiFeather/FeatherMorphClient/tree/26.1/main)（`26.1/main` 分支），原作者 MATRIX-feather。保留 [MIT 许可证](LICENSE)。

JAR 的 SHA-256 校验值为

```text
c93a7e1dc3ba6dcbd6d96a33c4743f87b624548ae210c9e701919d68c4d69c9e
```
