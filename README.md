# Bilibili 多倍速调节

这个用户脚本扩展 Bilibili 播放器的倍速菜单，支持视频、番剧以及 B 站国内版的播放列表。适合观看课程和长视频时微调速度、查看按当前倍速折算的剩余时长。

## 安装与使用

1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 或 [Violentmonkey](https://violentmonkey.github.io/)。
2. 打开 [bilibili-playback-rate.user.js](https://raw.githubusercontent.com/ccawmiku/bilibili-playback-rate/main/bilibili-playback-rate.user.js)，按脚本管理器提示安装。
3. 打开 Bilibili 视频，展开播放器倍速菜单。选择 `1×`、`1.25×`、`1.5×`、`1.6×`、`1.75×`、`1.8×`、`2×`，也可在「自定义」中输入 `0.1×` 到 `16×` 并按回车。
4. 倍速菜单中的「持续」默认开启，切换视频或分 P 时沿用已保存的速度。关闭后，当前速度只在当前视频中生效，下一视频从 `1×` 开始。

播放器时间栏旁的「实际剩」按剩余视频时长除以当前速度更新。脚本依赖播放器的倍速菜单 DOM 和标准视频元素，站点更换播放器结构后可能需要适配。

## 实现与数据

[bilibili-playback-rate.user.js](./bilibili-playback-rate.user.js) 是完整的发行文件。脚本监听页面导航、播放器 DOM 和视频事件，在站点重建播放器时重新绑定。倍速与「持续」开关分别保存在站点的 `localStorage` 键 `lgldl_rate_key` 和 `lgldl_rate_persist_key` 中，按站点来源隔离。

## 开发与测试

使用 Node.js 20 或更新版本。运行语法检查、单元测试与模拟播放器 DOM 测试，再查看覆盖率。

```bash
npm ci
npm run verify
npm run test:coverage
```

手动验证时，从脚本管理器加载编辑后的 `.user.js` 文件，测试倍速菜单、切换分 P 和剩余时间显示。

## 许可证

代码采用 [MIT 许可证](./LICENSE)，基于 lgldlk 的 B 站多倍速调节脚本。
