# Make-VV-great-again-assets

`Make-VV-great-again` 仓库 `radar/`（VortexWare DF Radar）的运行时大素材，以 Git submodule 挂在主仓库 `radar/assets/`。
本仓库根目录就是雷达的 `assets` 根目录。

- `VortexWareAssets.pak`：2D 地图瓦片、物品图标、干员头像（Git LFS 管理；克隆前先执行 `git lfs install`）
- `models/`：3D 白模 GLB + `manifest.json`
- `ytpmaps/`：彩色 3D 地形分块（可省略，缺失时 3D 回退白模）

素材很少变化，日常开发不需要拉取。首次使用：

```bash
git lfs install
git submodule update --init radar/assets   # 在主仓库根目录执行
```

更新素材（例如新增/重烘焙地图）：直接在本仓库提交并推送到 `main`，再把主仓库的 submodule 指针一并提交。
