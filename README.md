# 3D 手势圣诞树（中文单文件版）

基于 [Timo8848/gesture-Christmas_tree-3d_with_photo](https://github.com/Timo8848/gesture-Christmas_tree-3d_with_photo) 改造的单文件版本，界面已中文化，全部代码合并在 `index.html` 内。

## 在线访问

开启 GitHub Pages 后访问：

https://wxh5199.github.io/christmas-tree-3d/

## 功能

- 树形 / 星云 / 聚焦照片三种形态切换
- 点击照片聚焦、双击切换形态、拖拽旋转、滚轮缩放
- 三套配色、自转开关
- 快捷键：R 复位视角、F 随机聚焦、空格暂停自转、T / S 切换形态、H 隐藏界面、D 显示调试信息
- 可上传本地照片挂到树上，一键导出干净截图
- MediaPipe 手势识别（握拳 / 张开手掌 / 捏合）；没有摄像头时鼠标操作完整可用

## 技术栈

Three.js r160 · MediaPipe Tasks Vision 0.10.3 · 纯前端，无构建步骤

## 本地运行

ES Module 不能直接用 `file://` 双击打开，需要起一个本地静态服务器：

```bash
python3 -m http.server 8000
```

然后浏览器打开 http://localhost:8000/index.html

### URL 参数

- `?demo=1`：演示模式，自动循环三种形态并隐藏界面
- `?quality=low|medium|high`：强制指定粒子画质档位

## 致谢

原作者 [Timo8848](https://github.com/Timo8848)，上游仓库见上方链接。
