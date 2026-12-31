# 你好，我是 zcxc77777-beep

我主要学习 **Java 后端开发**，也在做 **AI 编程助手的检索工具**。平时用 Spring Boot 写接口，用 MySQL 练习数据管理。

我喜欢把开发中遇到的问题做成能复现的小实验。点击下图可以查看运行方法，两个项目都自带示例数据。

<p align="center">
  <a href="https://github.com/zcxc77777-beep/LanGate"><img src="https://raw.githubusercontent.com/zcxc77777-beep/LanGate/main/preview.png" width="48%" alt="LanGate 设备控制台，点击查看仓库"></a>
  <a href="https://github.com/zcxc77777-beep/Qimu-AI"><img src="https://raw.githubusercontent.com/zcxc77777-beep/Qimu-AI/main/preview.png" width="48%" alt="栖木跨来源检索，点击查看仓库"></a>
</p>

### [LanGate · 设备控制台](https://github.com/zcxc77777-beep/LanGate)　`Go` `React` `TypeScript`

**两个窗口编辑同一台设备，旧页面会覆盖新配置吗？**

在窗口 A 停用模拟设备，再从窗口 B 修改带宽。服务端在写锁内核对版本号，拒绝过期提交并返回 `HTTP 409`。窗口 B 会重新加载最新配置，方便核对后再改。

[写入逻辑](https://github.com/zcxc77777-beep/LanGate/blob/2db019b4aa7af69a69ef31dc6559be8213a07dbc/main.go#L57-L85) · [并发测试（10 个请求，1 次写入成功）](https://github.com/zcxc77777-beep/LanGate/blob/2db019b4aa7af69a69ef31dc6559be8213a07dbc/main_test.go#L38-L53) · [构建与竞态检测](https://github.com/zcxc77777-beep/LanGate/actions/workflows/verify.yml)

### [栖木 Qimu AI · 项目记忆检索](https://github.com/zcxc77777-beep/Qimu-AI)　`Python` `FastAPI` `asyncio`

**切换编程助手时，怎样复用项目背景，又避免混入别的项目记录？**

在订单和地图两个项目里分别搜索「发布」，就能看到各自的文档和记忆。公开版用虚构数据演示关键词检索，按项目隔离缓存，合并相同的并发查询。

把记忆服务切到超时模式，仍能读到本地文档。每个来源的超时上限为 **250 ms**，只有完整结果会写入缓存，服务恢复后即可重新检索。

[请求合并与缓存](https://github.com/zcxc77777-beep/Qimu-AI/blob/6d64fde4da11f1c8c06eb763f02bbae2327d2145/qimu.py#L66-L109) · [超时降级测试](https://github.com/zcxc77777-beep/Qimu-AI/blob/6d64fde4da11f1c8c06eb763f02bbae2327d2145/test_qimu.py#L46-L62) · [多版本 Python 测试](https://github.com/zcxc77777-beep/Qimu-AI/actions/workflows/tests.yml)

### 其他作品

- [LabReport-Kit](https://github.com/zcxc77777-beep/LabReport-Kit)　用 Python 把实验记录整理成 Word 报告，标出预期值和实测值的差异，逐行核对导出结果。
- [Vue-Inventory](https://github.com/zcxc77777-beep/Vue-Inventory)　用 Vue 3 和 Element Plus 做的商品管理页，支持组合筛选和库存提醒。删除末页最后一条商品后，自动回到有效页。
