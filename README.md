<h1 align="center">你好，我是 Saikio 👋</h1>

<br>

<p align="center"><strong>Java 后端开发 · AI 应用 · 自动化工具</strong></p>

<p align="center">
  我喜欢把编程中反复遇到的问题做成小工具。
  最近在研究怎样让编程助手记住项目背景，也在练习处理并发写入冲突。
</p>

<p align="center">
  <a href="https://github.com/zcxc77777-beep?tab=repositories"><img src="badges/github.svg" alt="GitHub · zcxc77777-beep"></a>
  <a href="#user-content-projects"><img src="badges/focus.svg" alt="Focus · Java and AI Tools"></a>
  <a href="https://github.com/zcxc77777-beep/zcxc77777-beep/issues"><img src="badges/talk.svg" alt="Let's talk · GitHub Issues"></a>
</p>

<p align="center">
  <a href="#user-content-about">关于我</a> · <a href="#user-content-projects">代表项目</a> · <a href="#user-content-engineering">技术与工程</a> · <a href="#user-content-experiments">动手体验</a>
</p>

<a name="about"></a>

---

## ⚡ 关于我

- **后端开发**　用 Java 和 Spring Boot 开发过在线音乐系统，支持歌曲搜索和用户管理，熟悉 MySQL 基础操作。
- **AI 工具**　切换编程助手时，我希望少重复交代项目背景。这是我做 [栖木](https://github.com/zcxc77777-beep/Qimu-AI) 的起点。
- **日常自动化**　用 Python 整理实验记录，把生成 Word 报告和核对结果放到同一个工具里。
- **工程实践**　用自动化测试复现超时、并发冲突和分页边界问题，在 GitHub Actions 中验证。

<a name="projects"></a>

---

## 🚀 代表项目

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>🌿 <a href="https://github.com/zcxc77777-beep/Qimu-AI">栖木 Qimu</a></h3>
      <p><strong>AI 项目记忆检索</strong></p>
      <p><img src="badges/qimu.svg" alt="Python、FastAPI、asyncio"></p>
      <p>并发检索文档和项目记忆，合并重复结果并保留来源。记忆服务超时，仍能查看本地文档。</p>
      <p><a href="https://github.com/zcxc77777-beep/Qimu-AI/blob/6d64fde4da11f1c8c06eb763f02bbae2327d2145/qimu.py#L66-L109">源码</a> · <a href="https://github.com/zcxc77777-beep/Qimu-AI/blob/6d64fde4da11f1c8c06eb763f02bbae2327d2145/test_qimu.py#L46-L62">测试</a> · <a href="https://github.com/zcxc77777-beep/Qimu-AI/blob/main/preview.png">预览</a></p>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>🖥️ <a href="https://github.com/zcxc77777-beep/LanGate">LanGate</a></h3>
      <p><strong>模拟设备控制台</strong></p>
      <p><img src="badges/langate.svg" alt="Go、React、TypeScript"></p>
      <p>两个窗口同时编辑设备，保存时核对版本号。过期请求返回 HTTP 409，页面加载最新配置。</p>
      <p><a href="https://github.com/zcxc77777-beep/LanGate/blob/2db019b4aa7af69a69ef31dc6559be8213a07dbc/main.go#L57-L85">源码</a> · <a href="https://github.com/zcxc77777-beep/LanGate/blob/2db019b4aa7af69a69ef31dc6559be8213a07dbc/main_test.go#L38-L53">测试</a> · <a href="https://github.com/zcxc77777-beep/LanGate/blob/main/preview.png">预览</a></p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>📄 <a href="https://github.com/zcxc77777-beep/LabReport-Kit">LabReport-Kit</a></h3>
      <p><strong>实验报告生成与校验</strong></p>
      <p><img src="badges/report.svg" alt="Python、python-docx"></p>
      <p>从实验记录生成 Word 报告，标出与预期不符的结果。打包后逐行核对报告和原始记录。</p>
      <p><a href="https://github.com/zcxc77777-beep/LabReport-Kit/blob/main/report.py">源码</a> · <a href="https://github.com/zcxc77777-beep/LabReport-Kit/blob/main/sample.json">样例</a> · <a href="https://github.com/zcxc77777-beep/LabReport-Kit/blob/main/preview.png">预览</a></p>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>📦 <a href="https://github.com/zcxc77777-beep/Vue-Inventory">Vue-Inventory</a></h3>
      <p><strong>木屿商品管理</strong></p>
      <p><img src="badges/inventory.svg" alt="Vue 3、Element Plus"></p>
      <p>按多个条件筛选商品，标记库存不足的条目。删掉末页最后一件商品后，自动回到有效页。</p>
      <p><a href="https://github.com/zcxc77777-beep/Vue-Inventory/blob/main/inventory.js">源码</a> · <a href="https://github.com/zcxc77777-beep/Vue-Inventory/blob/main/inventory.test.js">测试</a> · <a href="https://github.com/zcxc77777-beep/Vue-Inventory/blob/main/preview.png">预览</a></p>
    </td>
  </tr>
</table>

<a name="engineering"></a>

---

## 🛠️ 技术与工程

- **请求共享**　栖木按项目、关键词和故障模式合并并发查询。一个调用方取消等待，其他调用方仍能拿到结果。[查看取消测试](https://github.com/zcxc77777-beep/Qimu-AI/blob/6d64fde4da11f1c8c06eb763f02bbae2327d2145/test_qimu.py#L72-L94)
- **并发写入**　LanGate 在写锁内校验版本号。10 个请求并发更新同一版本，只有 1 个成功。[查看竞态检测](https://github.com/zcxc77777-beep/LanGate/actions/workflows/verify.yml)
- **回归验证**　栖木的 13 项测试在 Python 3.11 和 3.12 下运行，覆盖项目隔离、缓存过期和服务恢复。[查看测试记录](https://github.com/zcxc77777-beep/Qimu-AI/actions/workflows/tests.yml)

<a name="experiments"></a>

---

## 🧪 动手体验

两个项目都能在本地用虚构数据运行。

**[栖木](https://github.com/zcxc77777-beep/Qimu-AI#快速运行) · 记忆服务超时，文档还能查到吗？**<br>
在 Atlas 搜索「发布」，把服务状态切换为「记忆服务超时」。每个来源的超时上限为 250 ms，页面仍会显示本地文档。切换到 Reef，同一个关键词会命中地图项目的发布清单。

**[LanGate](https://github.com/zcxc77777-beep/LanGate#启动) · 旧页面能覆盖新配置吗？**<br>
用两个窗口打开 Studio 设备。在第一个窗口停用设备并保存，再去第二个窗口修改带宽。旧版本请求会收到 `HTTP 409`，页面随即加载最新配置。

<p align="center"><a href="https://github.com/zcxc77777-beep?tab=repositories">浏览全部仓库</a> · <a href="https://github.com/zcxc77777-beep/zcxc77777-beep/issues">在 GitHub Issues 交流</a></p>
