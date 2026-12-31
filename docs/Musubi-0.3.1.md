# 新宿地图 53.1 · Musubi 适配版 0.3.1

原地图由团子制作，Musubi 适配由 SandManRe 维护。53.1 是地图版本，0.3.1 是 Musubi 插件版本。本文适用于《仁王 2》Steam 1.28.08、Windows x64。

## 适用范围

使用 Musubi Collection 1.1.2 的玩家可在合集中找到 `ShinjukuMap-0.3.1-win64.zip`。安装前需要 Musubi 和匹配的 3DMigoto 1.3.16。地图包不含图形前置。使用原版独立加载器或 API v1 插件入口的玩家请参阅 [r53 安装说明](../README.md#选择版本)。

## 从 0.3.0 到 0.3.1

- 取消地图启动时主动创建四个临时 D3D11 设备的操作。现在通过匹配的 3DMigoto 接入游戏的实际渲染上下文，再更新地图显示所需的缓冲区。
- 随包清单没有设置等待无尽深层就绪的条件。未安装无尽深层也可使用新宿地图。
- 已在同一台电脑上完成两次启动，均确认连接渲染上下文并更新地图缓冲区。其他显卡、浮层、插帧与 ReShade 组合下的启动稳定性仍需验证。

## 安装、升级与回退

1. 退出游戏，将已有的 `mods/ShinjukuMap` 整个移到游戏目录外备份。若使用过早期分散安装版，先确认旧地图专用的 SM、Scene 目录和旧插件入口，避免两套地图同时加载。
2. 保留已有图形配置。核对 `d3dx.ini` 的 `[Include]` 节已启用 `include_recursive = Mods` 和 `exclude_recursive = *.musubi.ini`。不要直接覆盖其他图形代理。
3. 将地图包内 `mods` 下的整个 `ShinjukuMap` 文件夹复制到游戏的 `mods` 目录中，使清单位于 `mods/ShinjukuMap/ShinjukuMap.musubi.ini`。入口与场景组件会校验配套文件，请勿混用旧版 DLL 或清单。
4. 启动游戏并进入新宿，检查地图显示、碰撞、战斗区域和镜头。需要回退时，退出游戏，移出新版地图目录并恢复备份。

## 校验与排查

以下 SHA-256 仅适用于上述独立地图 ZIP，不适用于合集总包或原版 r53 安装包。

```text
fb6944dd44f67bf7bb271f0d0a7895def0f90fc2c35e234bf9a91fd8dfdc6d71  ShinjukuMap-0.3.1-win64.zip
```

查看 `mods/ShinjukuMap/Scene/SceneCombatGate42.log` 中最近一次启动的记录。出现 `LIVE_WRAPPER_PS_CB_CONTEXT_CONNECTED` 表示已接入渲染上下文，出现 `FIRST_SCENE_GPU_PACKET_UPDATED` 表示地图缓冲区已完成首次更新。若出现 `PASSIVE_WRAPPER_UNAVAILABLE_DEFAULT_OPAQUE`，请先核对图形前置及版本。
