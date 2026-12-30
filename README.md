# Temo 3D 官方发行与更新仓库

这里是 **Temo 3D — 三维广告立体字工坊** 的官方公开分发仓库。

> 说明：本仓库**不包含源代码**，仅用于托管编译后的绿色便携版发行包以及客户端在线更新所需的静态清单文件（latest.json）。

## 下载方式

请前往 [Releases 页面](https://github.com/chengxi032-eng/TM3D-Releases/releases) 下载最新版本的绿色便携包 Temo3D-Portable.zip，解压后直接运行 Temo 3D.exe 即可。

## 在线更新

客户端启动时会自动读取本仓库的 latest.json 清单检查新版本，并支持：
- **热更新**：仅变更前端与几何引擎时，自动下载并校验 Temo3D.html 后原地刷新生效；
- **整包更新**：桌面宿主或内置资源变更时，自动下载并校验 Temo3D-Portable.zip 替换重启。