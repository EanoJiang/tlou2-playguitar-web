# Play Guitar · WebGPU

[**在浏览器中弹奏 →**](https://eanojiang.github.io/tlou2-playguitar-web/)

UE 5.9 · WebAssembly · Desktop SM5

推荐使用开启硬件加速、支持 WebGPU 的桌面 Chrome 或 Edge。首次访问时，页面会自动刷新一次以启用跨源隔离。首次下载资源较多，请保持标签页打开，加载完成后点击封面进入菜单并启用声音。

| 场景 | 操作 |
| --- | --- |
| 菜单 | ↑ / ↓ 选择，Enter 确认 |
| 自由弹奏 | 移动鼠标选择和弦，数字键 1–6 单独拨弦，左键拨动单弦，空格键扫弦，Q/E 换页，F 自定义 |
| 自由探索 | WASD 移动，鼠标调整视角 |

## v4 更新

- 更新键鼠和 Xbox、PlayStation 手柄的演奏操作及界面提示。
- 自由弹奏时左键拨动单弦，空格键扫弦，按 F 打开自定义面板。

## v3 更新

- 皮肤使用全分辨率次表面散射，修复手部和面部的色带。
- 鼠标左键按下即扫弦，也可按空格键。
- UE 预热清单共 211 条，网页端预热 236 个模块和 205 条管线，减少剧院场景的长帧。

## v2 更新

- 优化 1080p 下的毛发渲染与显存复用，减少重复分配。
- 加载时分两路预热管线，UE 清单包含 205 条，网页预热包包含 199 条。
- 点击右下角「清理缓存」可打开确认弹窗。清理后需重新下载资源。

## 部署

[Release v4](https://github.com/EanoJiang/tlou2-playguitar-web/releases/tag/v4) 保存当前网页归档，保留 [v3](https://github.com/EanoJiang/tlou2-playguitar-web/releases/tag/v3)、[v2](https://github.com/EanoJiang/tlou2-playguitar-web/releases/tag/v2) 和 [v1](https://github.com/EanoJiang/tlou2-playguitar-web/releases/tag/v1) 供回滚。GitHub Actions 在部署前核对归档 SHA-256，并逐项验证资源清单中的文件大小与 SHA-1。

[查看部署记录](https://github.com/EanoJiang/tlou2-playguitar-web/actions)
