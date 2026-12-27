# Lucid（清醒）

Lucid 用「过去、现在、未来」帮你回顾经历、整理手头的事务和规划下一步。本文适用于 0.1.2。单机使用无需配置同步服务。

## 开始记录

1. 从 [GitHub Releases](https://github.com/sunyuboalisa/Lucid/releases) 下载适合系统的安装包。访问私有仓库需要相应权限。
2. 新建一项事务并保存。首页显示进行中和等待中的事务，其他记录可在「已完成」和「搁置」中查看。
3. 进度有变化时，点击标题编辑并保存。每次保存都会留下快照，打开「轨迹」可按保存顺序回顾变化。

「每日觉察」会根据星期切换问题，当前版本没有系统通知。

## 数据在哪里

记录保存在浏览器或桌面应用 WebView 的 IndexedDB 中。换设备、浏览器、域名或端口后，如果首页为空，先回到原来的应用或网址检查。

::: warning 清理数据前先备份
清理网站数据会删除本地记录。请在「更多」中导出 JSON 并妥善保存。导出文件是明文，当前版本暂不支持手动导入。
:::

## 在两台设备间同步

1. 先在两台设备上分别导出已有记录，核对系统时间。Lucid 按设备时间判断最新状态。
2. 在 WebDAV 上准备一个已有的私有目录，建议使用 HTTPS。远端快照也是明文 JSON，请限制目录访问权限。
3. 在第一台设备的「更多」中填写目录地址和凭据，点击「测试连接」。这一步只读取目录。
4. 点击「立即同步」保存配置并合并本地与远端快照。首次同步会逐条处理历史记录，请等待完成。
5. 在第二台设备上配置同一目录，测试并同步。回到第一台设备再次同步，即可查看第二台设备带来的记录。

记住密码和自动同步默认关闭。退出应用后自动同步会停止。

### 网页版连接失败

如果桌面端能连接而浏览器跨域请求失败，检查 WebDAV 的 CORS 配置。允许网页来源使用 `PROPFIND`、`GET`、`PUT`、`OPTIONS` 方法以及 `Authorization`、`Depth`、`Content-Type` 请求头。

本机开发时可在项目根目录的 `.env.local` 设置 `LUCID_DAV_ROOT=https://example.com/webdav/lucid/`，替换为实际目录，不写入密码。重启开发服务，并在界面填写同一地址。转发仅适用于本机回环地址上的同源请求和匹配的 HTTPS 目录。静态部署 `dist` 不包含转发服务，请勿将开发或预览服务暴露到公网。

## 本地开发

在 [Lucid 仓库](https://github.com/sunyuboalisa/Lucid) 根目录使用 Node.js 22.12+ 和 pnpm 10 运行以下命令。

```bash
pnpm install --frozen-lockfile
pnpm dev
```

打开 `http://localhost:1420`。开发 Windows 桌面版需安装 Rust MSVC、Visual Studio C++ 构建工具和 WebView2，运行 `pnpm tauri dev` 即可自动启动前端。Windows 安装包和 macOS DMG 的构建步骤见 [项目 README](https://github.com/sunyuboalisa/Lucid#readme)。
