<p align="center"><img src="./icon.png" width="128" alt="暖阳照护软件图标"></p>

# 暖阳照护 · 养老照护管理平台

> 面向养老照护场景的单文件网页，覆盖老人档案、照护计划、用药提醒、任务打卡、风险评估与交接班。

![License](https://img.shields.io/badge/license-MIT-green)

## 功能

- 老人电子档案，按护理等级与疾病自动生成照护计划
- 用药医嘱与定时提醒，支持手动录入或粘贴文字自动识别导入
- 照护任务清单、打卡与超时提醒
- Morse 跌倒、Braden 压疮、Barthel ADL、MNA-SF 风险评估
- 突发情况处理指引与照护操作知识
- 交接班记录与照护数据导出
- 姓名 + 学号/工号登录，按账号隔离本人负责的老人
- 语音输入，便于手机填写记录

## 文件说明

- `index.html`：完整网页，CSS 与 JavaScript 已内联，无外部依赖
- `icon.png`：软件图标
- `favicon.ico`：浏览器标签图标
- `LICENSE`：MIT 开源协议
- `README.md`：项目说明与部署方法

## 本地使用

下载后双击 `index.html`，用浏览器打开即可。首次进入填写姓名和学号/工号，会自动建立本机账号。

## 发布到 GitHub Pages

1. 登录 GitHub，点击右上角 **+ → New repository**。
2. 仓库名可填 `elder-care`，选择 **Public**，点击 **Create repository**。不要勾选自动创建 README。
3. 在仓库页面点击 **Add file → Upload files**。
4. 上传本文件夹中的 `index.html`、`README.md`、`LICENSE`、`icon.png` 和 `favicon.ico`，点击 **Commit changes**。
5. 进入仓库 **Settings → Pages**：
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main**，目录选择 **/(root)**
   - 点击 **Save**
6. 等待 1～2 分钟，访问：
   `https://你的GitHub用户名.github.io/elder-care/`

## 更新网页

以后修改了 `index.html`，在仓库中重新上传并覆盖旧文件，提交后 GitHub Pages 会自动更新。

## 数据说明

- 数据只保存在当前浏览器的 localStorage 中，不会上传到 GitHub 或服务器。
- 换手机、换浏览器、清除浏览器数据后，记录会丢失；请定期用网页内的导出功能备份名单。
- 发布到 GitHub Pages 后是 HTTPS 地址，手机使用语音输入更容易获得麦克风权限。

## 开源声明

**作者：郭梓锐**  
**开发方式：本项目由作者郭梓锐主导设计与实现，部分代码与文档在豆包（Doubao）AI 的辅助下完成。**

本项目为全开源项目，完全免费公开，欢迎学习、参考、二次开发与分享。

### 使用约定

1. 可自由阅读、运行、修改、复制、分发本项目代码；
2. 可用于个人学习、课程设计、兴趣开发；
3. 使用时请保留原作者署名信息；
4. 禁止将本项目冒充为独家闭源商业产品进行售卖；
5. 本项目不提供任何担保，使用产生的风险由使用者自行承担。

### 致谢

感谢豆包（Doubao）在本项目开发过程中提供的辅助支持。

## 协议

本项目采用 [MIT License](./LICENSE) 开源协议。

> （注：部分内容由豆包 AI 生成）
