# Play Guitar · WebGPU

[**在浏览器中弹奏 →**](https://eanojiang.github.io/tlou2-playguitar-web/)

UE 5.9 · WebAssembly · Desktop SM5

推荐使用开启硬件加速、支持 WebGPU 的桌面 Chrome 或 Edge。首次访问时，页面会自动刷新一次以启用跨源隔离。首次下载资源较多，请保持标签页打开，加载完成后点击封面进入菜单并启用声音。

| 场景 | 操作 |
| --- | --- |
| 菜单 | ↑ / ↓ 选择，Enter 确认 |
| 自由弹奏 | 移动鼠标选择和弦，数字键 1–6 单独拨弦，↑ / ↓ 扫弦 |
| 自由探索 | WASD 移动，鼠标调整视角 |

## 部署

[Release v1](https://github.com/EanoJiang/tlou2-playguitar-web/releases/tag/v1) 保存网页归档。GitHub Actions 在部署前核对归档 SHA-256，并逐项验证资源清单中的文件大小与 SHA-1。

[查看部署记录](https://github.com/EanoJiang/tlou2-playguitar-web/actions)
