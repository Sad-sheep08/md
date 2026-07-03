# 深圳技术大学足球协会系统 (SZTUFA) —— 开发经验与规则总结

本文档总结了从会话开始至今，在开发、调试、提交以及合并过程中积累的宝贵经验与规范规则，用以指导后续的迭代开发。

---

## 1. Git 分支管理与推送规范

### 1.1 Fork 仓库权限隔离
* **背景与经验**：
  在本次协作中，由于对主仓库（`Vw1n/sztu-fa-web.git`）没有直接写入权限，推送代码时遇到了 `403 Permission Denied` 错误。
* **规则**：
  * **必须推送至个人 Fork 仓库**：所有推送命令必须指定 `fork` 远程源（如 `git push fork main`），不可强行推送到 `origin`（即主仓）。
  * **合并流程**：本地开发完后，推送到自己的 Fork 仓，再在 GitHub 网页端点击 **`Contribute -> Open Pull Request`**，向主仓提交合并请求，等待管理员审核合并。

### 1.2 Git 中文 Commit 规范
* **背景与经验**：
  用户要求使用标准的中文 Git 备注描述修改的内容。
* **规则**：
  * 使用规范的 Angular 提交格式：`<type>(<scope>): <subject>`（使用中文描述）。
    * `feat`: 新增功能
    * `fix`: 修复 Bug
    * `refactor`: 重构代码
    * `style`: 样式调整（不影响逻辑）
  * **Windows PowerShell 提交规避 pathspec 错误**：
    在 Windows 环境下，直接在单引号中换行或包含中文字符双引号 `“` 会引发 PowerShell 的解析失败。
    * **避坑写法**：使用多个连续的 `-m` 标志来表达多行内容，且中英文引号要区分。
    * **标准命令示例**：
      ```powershell
      git commit -m "feat: 官网展示端实现赛事回顾卡片及时间轴" `
                 -m "- 修复详情弹窗中比赛时间/地点字体过大的问题" `
                 -m "- 主队事件靠左，客队事件靠右，居中单轴时序排布"
      ```

---

## 2. CSS 样式污染与隔离规则

* **背景与经验**：
  在 Vite React 项目中，若直接使用非 CSS Modules 方式编写 `.modalHeader`、`.modalOverlay` 等极高重复率的类名，会造成全局样式渗透污染（如 Teams 详情弹窗的样式污染了 Matches 详情弹窗的头部）。
* **规则**：
  * **命名强隔离前缀**：所有组件内的 CSS 命名必须加上该组件的前缀。例如，比赛模块的弹窗一律命名为 `.matchModalOverlay`、`.matchModalHeader`，以绝对避开全局或其他模块的同名冲突。
  * **不要在全局样式中定义具体业务样式**：全局 `index.css` 仅用于放置颜色、字体的 CSS 变量（Variables）及基础 Reset，严禁写入具体卡片或弹窗的布局样式。

---

## 3. 前端交互与排版精美规则

* **背景与经验**：
  “比赛地点”和“比赛时间”的文字在不同屏幕宽度下极易换行或重叠，原先的字体设计过大显得笨重。
* **排版规则**：
  * **垂直堆叠流**：采用 Emoji + 0.75rem 浅灰色小标签 + 0.9rem 内容文字的**垂直三层堆叠**。避免使用横向 Flex 布局导致文字由于容器宽度不够而被截断或强行换行。
  * **时间轴时序精准计算**：对于足球赛事中带加号的伤停补时（例如 `"45+2'"`），常规 `parseInt` 会解析为 `45`，导致与常规 45 分钟的事件发生顺序错乱。
    * **算法规则**：编写精准的 `parseTime` 函数，解析带 `+` 号的分钟数并加上对应的微小浮点数（例如 `"45+2'"` 转换为 `45.02`），确保在时间轴上做 `sort` 时的排序绝对正确。
  * **双侧时间轴分流**：时间轴指示器在正中央对齐，主队事件靠左，客队事件靠右。使用 Media Queries 编写响应式降级（`max-width: 600px`），使得在小屏（如手机端）时，时间轴自动退化为左侧单边流式排列。

---

## 4. 后端及 API 架构适配规则

### 4.1 JWT 令牌异步加载防御
* **背景与经验**：
  在 NestJS + TypeORM/Prisma 中，如果 JWT 模块在配置异步读取环境变量时未处理好时序，容易在本地启动时引起签名密钥未初始化，进而导致持续报 `401 Unauthorized` 认证失败错误。
* **规则**：
  * JWT 注册应始终采用 `JwtModule.registerAsync` 结合 `ConfigService` 注入的方式，保障配置项加载完毕后再加载 Auth服务。

### 4.2 接口动态域名自适应
* **背景与经验**：
  为了避免本地开发调试（`localhost`）与线上生产环境切换时手动修改 API 地址的繁琐过程，需要实现服务端的动态切换。
* **规则**：
  * 在管理端 API 封装中（如 `axios` 拦截器），引入自适应规则：
    ```typescript
    const getBaseUrl = () => {
      const hostname = window.location.hostname;
      if (hostname === 'localhost' || hostname === '127.0.0.1') {
        return 'http://localhost:3001/api/v1'; // 本地开发
      }
      return 'https://sztufa-server.yourdomain.com/api/v1'; // 线上生产
    };
    ```

### 4.3 静态资源 WebP 图片直传
* **背景与经验**：
  直接保存 Base64 图片或大图会使数据库体积暴增并拖慢前台渲染。
* **规则**：
  * 前台/后台应配合后端提供流式直传功能（使用 `FormData` 替代 Base64 JSON 串）。
  * 后端采用 `sharp` 对上传的球队 Logo 和球员头像进行 WebP 高损压缩重绘，保障前台页面加载多图时的首屏渲染性能。

---

## 5. 项目整合开发流程规则

1. **功能审计**：每次接收大型重构需求，必须先通读全局代码、审计 `Prisma Schema`，找出是否存在底层关联约束。
2. **渐进式实施**：严格按照 **后端数据结构重构 -> 后端 API 实现 -> 后台管理页面录入逻辑实现 -> 普通展示端对接呈现** 的生命周期开展开发。
3. **本地合并回归**：分支推送前，必须在本地依次将开发分支（`dev-*`）合入 `main`，并在本地环境中运行 `npm run build` 以验证构建是否有语法或类型错误，防止污染主分支代码。

---

## 6. Serverless 部署与云端数据库切换规则

### 6.1 解决 Vercel 临时只读文件系统崩溃 (Failed to Fetch)
* **背景与经验**：
  在本次上线中，由于后端最初配置的是本地 SQLite 数据库（`file:./dev.db`），而 Vercel 的运行容器在生产环境是**完全只读的（Read-Only）**。这导致在进行 `PATCH` / `POST` / `DELETE` 写入操作时，SQLite 写入抛出异常使服务崩溃，并最终因跨域错误在前端浏览器表现为 `Failed to fetch`（列表能看，保存崩溃）。
* **规则**：
  * **禁止在 Serverless 环境下使用本地 SQLite 进行写入**。生产环境必须采用远程云端数据库（如 PostgreSQL、MySQL 等）。
  * 在 `prisma/schema.prisma` 中将 datasource 驱动动态配置为 PostgreSQL：
    ```prisma
    datasource db {
      provider = "postgresql"
      url      = env("DATABASE_URL")
    }
    ```
  * 开发时若需要在本地与线上做切换，在本地开发分支临时将 provider 和 url 还原为本地 SQLite，但确保**不要**将此测试行提交到 production 分支中。

### 6.2 跨仓库拉取请求 (Cross-Fork Pull Requests)
* **背景与经验**：
  如果用户是项目的协作者（使用 Fork 方式贡献代码），直接比较主分支时可能因为“源仓库”和“目标仓库”在同一个主仓中而无法创建 PR。
* **规则**：
  * 在 GitHub 创建 Pull Request 页面时，必须点击 **`比较不同分支`（compare across forks）** 链接。
  * 将 `base repository` 设为主仓，`head repository` 设为自己的个人 Fork 仓库，随后方可建立并顺利合并 PR。

### 6.3 Prisma 类型编译顺序规则 (Build Sequence)
* **背景与经验**：
  由于 NestJS 代码中引用了 Prisma 生成的代码类型（例如新加的 `MatchEvent` 和 `Goal`），如果在 Vercel 的构建阶段先运行 `npx nest build` 再运行 `npx prisma generate`，编译器会因为找不到新增的类型而报错导致构建失败。
* **规则**：
  * **编译顺序必须严格为：先生成 Prisma 数据库类型，再执行项目 Nest 编译**。
  * 在 `package.json` 的 `vercel-build`（或常规构建）脚本中，确保顺序为：
    ```json
    "vercel-build": "npx prisma generate && npx nest build && node copy-swagger.js"
    ```

### 6.4 云端数据库比对同步 (Prisma DB Push)
* **背景与经验**：
  更改数据库类型（SQLite 切换为 PostgreSQL）后，先前的 SQLite 迁移历史（Migrations）会直接失效。
* **规则**：
  * 对不涉及繁琐历史留存的 Serverless 或小团队项目，无需强行重新生成 migration，直接将本地 `.env` 的连接串暂时指向云数据库，并在本地运行 `npx prisma db push`。
  * 该命令会直接扫描最新的 `schema.prisma` 并同步到云数据库的表结构中，高效且不易出错。

