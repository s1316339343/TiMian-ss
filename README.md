# 题面 · TiMian

把 PDF 变成可以随时开刷的题库。

纯静态站点，部署在 GitHub Pages：没有后端数据库，不收集账号，不存储任何答题记录。  
管理员登录后上传 PDF，由 AI 提取单选题、多选题、判断题、填空题、简答题并生成结构化 JSON；访客打开首页即可选择题库刷题。

![首页](docs/screenshots/home.webp)

## 目录

- [功能特性](#功能特性)
- [页面预览](#页面预览)
- [快速开始](#快速开始)
- [部署到 GitHub Pages](#部署到-github-pages)
- [管理员账号与安全边界](#管理员账号与安全边界)
- [配置 AI 解析](#配置-ai-解析)
- [独立题目编辑器](#独立题目编辑器)
- [发布题库](#发布题库)
- [题库 JSON 格式](#题库-json-格式)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [设计取舍与限制](#设计取舍与限制)

## 功能特性

**访客（无需登录）**

- 首页题库卡片：标题、简介、分类、题目数量、单选 / 多选 / 判断 / 填空 / 简答统计
- 搜索与分类筛选
- 驾考风格答题页：圆形选项（单选 / 判断）、多选勾选、填空输入自动判分、简答题参考答案自测
- 答题卡：已答 / 未答 / 当前题 / 不计分题一目了然，可随时跳题
- 两种判题方式（按题库设置）：交卷后统一判分，或作答后立即显示对错；即时模式下答题卡同步标绿 / 标红
- 交卷反馈：计分题得分、答对 / 答错 / 未答、正确率、用时、及格线；不计分题单独标注
- 逐题解析：你的答案、正确答案、解析与知识点；简答题展示参考答案与你的草稿
- 只练错题（仅计分题）/ 再做一遍
- PC 键盘快捷键：`A–D` 或 `1–4` 选择 / 切换选项，`←` `→` 切题，`Enter` 下一题
- 手机端底部答题卡抽屉，适配安全区

**管理员（唯一账号）**

- 上传文字版 PDF，或直接粘贴题目文本
- 调用任意 OpenAI 兼容接口解析题目（Base URL / 模型 / Key 可配置）
- AI 只返回题型、题干、选项、答案，不生成解析 / 知识点，降低长题库输出量和超时风险
- AI 解析完成后自动保存草稿，并进入独立的题目编辑器
- 独立题目编辑器 `#/editor`：手动新建题库，或选择线上 / 本机已有题库继续编辑
- 逐题编辑：题型、题干、选项、正确答案、简答题参考答案、解析、知识点、删除题目
- 逐题「计分」开关：不计分题仍可作答和查看答案，但不计入总分、错题和只练错题；简答题固定不计分
- 题库级「判题方式」：交卷后统一判分 / 作答后立即显示对错
- 自动标出「AI 待确认」的题目（原文没有答案或模型不确定）
- 保存为本地草稿、下载题库 JSON
- 本地脚本 `npm run add-bank` 写入题库并更新 `index.json`；手动 `git push` 后由 GitHub Actions 部署
- 题库管理：查看线上题库和本机草稿；本机草稿可直接删除，线上题库生成 `remove-bank` 命令

**工程**

- 纯前端：Vite 8 + TypeScript 7 + 原生 DOM，无框架、无后端
- 题库以静态 JSON 存放在 `public/data/banks/`
- Hash 路由，GitHub Pages 子路径（`https://user.github.io/repo/`）直接可用
- 移动端 + PC 自适应，单文件 CSS，无外部字体 / CDN 依赖
- 不引入任何统计脚本，不记录答题数据

## 页面预览

| 答题页 | 交卷结果 |
| --- | --- |
| ![答题页](docs/screenshots/quiz.webp) | ![交卷结果](docs/screenshots/result.webp) |

| 管理后台 | 手机端 |
| --- | --- |
| ![管理后台](docs/screenshots/admin.webp) | <img src="docs/screenshots/quiz-mobile.webp" width="240" alt="手机端答题" /> |

| 填空题 |
| --- |
| ![填空题](docs/screenshots/fill.webp) |

| 独立题目编辑器 |
| --- |
| ![题目编辑器](docs/screenshots/editor.webp) |

| 即时判题 |
| --- |
| ![即时判题](docs/screenshots/instant.webp) |

> 填空题输入答案后按文本比对判分，计入总分；简答题只展示参考答案、不计分。
> 管理员可以在题目编辑器里取消任意一道客观题的计分，取消后它仍可作答，但不进入总分和错题。

## 快速开始

先在**项目目录**里执行命令。Windows `cmd` 切换盘符必须加 `/d`，否则当前目录不会变，
npm 会在原来的目录找 `package.json`，报 `Could not read package.json`：

```bat
cd /d D:\codeProject\TiMian-ss
dir package.json
```

项目不绑定包管理器，**没有安装 pnpm 就直接用 npm**（两条命令效果完全一样）：

```bash
# 方式一：npm（Node 自带，无需额外安装）
npm install
npm run dev

# 方式二：pnpm
pnpm install
pnpm dev
```

打开 `http://localhost:5173`。

> Windows PowerShell 如果提示「无法加载文件 npm.ps1，因为在此系统上禁止运行脚本」，
> 请改用 `npm.cmd run dev`，或者在 cmd.exe 里执行。

### 想用 pnpm？

```bash
npm install -g pnpm@11.7.0
# 或者（使用 Node 自带的 corepack，可能要求管理员权限）
corepack enable pnpm
```

CI 使用 pnpm（`.github/workflows/deploy.yml`），本地用 npm 不影响部署。

默认管理员账号：

| 账号 | 密码 |
| --- | --- |
| `admin` | `TiMian@2026` |

> 这是公开的示例密码，**部署前一定要修改**：
>
> ```bash
> # npm
> npm run hash-password -- "你的新密码"
> npm run build
>
> # pnpm
> pnpm hash-password "你的新密码"
> pnpm build
> ```
>
> 脚本会重写 `src/admin.config.ts`，使用 PBKDF2-HMAC-SHA256（150,000 次迭代 +
> 随机盐）保存派生密钥，仓库里不会出现明文密码。

生产构建：

```bash
npm run build     # 类型检查 + 构建到 dist/
npm run preview   # 本地预览构建结果

# 或者 pnpm build / pnpm preview
```

## 部署到 GitHub Pages

### 方式 A：GitHub Actions（推荐）

1. 把仓库推送到 GitHub，默认分支为 `main`（如果是 `master`，请同步修改
   `.github/workflows/deploy.yml` 里的分支名）。
2. 打开仓库 **Settings → Pages → Build and deployment**，把 **Source** 设为
   **GitHub Actions**。
3. 推送代码后，`.github/workflows/deploy.yml` 会自动安装依赖、构建并部署。
4. 站点地址通常是 `https://<用户名>.github.io/<仓库名>/`。

`vite.config.ts` 使用 `base: './'`，所以项目子路径、自定义域名都不需要改配置。

### 方式 B：手动把 dist 推到 `gh-pages` 分支

```bash
npm run build
# 将 dist/ 的内容推到 gh-pages 分支根目录
```

如果采用这种方式，仍然把题库 JSON 放在 `public/data/banks/`，构建时会被复制到
`dist/data/banks/`；不需要修改源码里的题库目录。

## 管理员账号与安全边界

这是一个**没有后端**的静态站点。管理员登录校验在浏览器里完成，作用是限制
「上传 PDF / 调用 AI / 导出题库」这些入口，**不是真正的服务端鉴权**。

因此请理解以下边界：

- 密码哈希会随 JS 一起下载到浏览器。懂技术的人可以离线暴力破解一个弱密码。
  请使用足够长的密码，并通过脚本重新生成配置。
- **AI API Key 只保存在管理员本机的 `localStorage` 里**，不会进入代码仓库。
- 本项目**不收集、不保存 GitHub Token**。更新线上的方式是你在本地执行
  `git commit` / `git push`，使用本机已有的 Git 凭据或 SSH Key；GitHub Actions
  用仓库自己的 `GITHUB_TOKEN` 构建部署。
- 不要把配置过 AI Key 的浏览器借给别人；不要在公共电脑上保存 Key。
- 登录态存在 `sessionStorage`，关闭标签页或 12 小时后失效。

如果你需要真正的多用户鉴权，请改用带后端 / Serverless 的方案；本项目刻意保持纯静态。

## 配置 AI 解析

登录后台，在「AI 接口」里填写：

| 字段 | 说明 |
| --- | --- |
| 服务预设 | OpenRouter / Gemini / 阿里云百炼 / SiliconFlow / DeepSeek / OpenAI / 自定义 |
| 接口地址 | OpenAI 兼容的 Base URL，程序会请求 `{Base URL}/chat/completions` |
| 模型 | 例如 `qwen-plus`、`google/gemini-2.5-flash`、`deepseek-chat`、`gpt-4o-mini` |
| API Key | 仅保存在本机浏览器 `localStorage` |
| JSON 模式 | 请求 `response_format: { type: "json_object" }`，失败会自动回退重试 |

填好后点 **测试连接**，成功后即可上传 PDF 解析。

### 关于浏览器跨域（CORS）

这是纯静态方案最常遇到的问题：**很多 AI 官方接口不允许网页直接调用**。

| 服务 | 浏览器直连 | 建议 |
| --- | --- | --- |
| OpenRouter | ✅ 支持 | 推荐，无需代理 |
| Google Gemini（OpenAI 兼容） | ✅ 支持 | 有免费额度 |
| 阿里云百炼 DashScope | ✅ 支持（`dashscope.aliyuncs.com` 实测） | 可直接用；专属域名异常时改回该地址或走代理 |
| SiliconFlow | ⚠️ 视服务策略 | 失败时改用代理 |
| DeepSeek 官方 | ❌ 通常被拦截 | 需要代理 |
| OpenAI 官方 | ❌ 被拦截 | 需要代理 |

如果「测试连接」提示无法连接或跨域失败，有两个选择：

1. 换一个支持 CORS 的服务（OpenRouter / Gemini / 百炼）；
2. 部署 `deploy/cloudflare-worker.js` 里的 Cloudflare Worker 代理：
   - 免费额度足够个人使用；
   - 可以把 API Key 放在 Worker 环境变量里，浏览器端只填 `proxy`；
   - 部署步骤和配置项都写在文件顶部注释里；
   - 在「AI 接口」里把 Base URL 填成 `https://<worker>.workers.dev/v1`（按你代理的路径调整）。

### 使用阿里云百炼（DashScope）

百炼的千问模型提供 OpenAI 兼容接口，实测 `dashscope.aliyuncs.com` 允许浏览器跨域，
可以直接在这个静态站里使用。

**1. 创建 API Key**

打开[百炼控制台 → API Key](https://bailian.console.aliyun.com/cn-beijing/model/settings/api-key)，
先确认右上角地域，再创建 / 复制 API Key（`sk-...`）。API Key 与地域绑定，不能跨地域混用。

**2. 在「AI 接口」中填写**

| 字段 | 值 |
| --- | --- |
| 服务预设 | 阿里云百炼 DashScope（Qwen） |
| 接口地址 | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| 模型 | `qwen-plus`（推荐）/ `qwen-max` / `qwen-turbo` / `qwen-long` |
| API Key | 你的 `sk-...` |
| JSON 模式 | 勾选（不兼容时会自动回退） |

点「测试连接」，成功后即可上传 PDF。

**地域与 Base URL**

| 地域 | Base URL |
| --- | --- |
| 华北2（北京） | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| 北京（业务空间专属） | `https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1` |
| 新加坡 | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` |
| 新加坡（业务空间专属） | `https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/compatible-mode/v1` |

`{WorkspaceId}` 在百炼控制台的「业务空间详情」里查看。专属域名性能更好；如果浏览器直连时报
CORS，换回 `dashscope.aliyuncs.com` / `dashscope-intl.aliyuncs.com`，或使用 Worker 代理。

**模型怎么选**

- `qwen-plus`：性价比最好，推荐日常题库解析
- `qwen-max`：准确率更高，适合排版复杂 / 答案容易错的题目
- `qwen-turbo`：更便宜、更快，适合简单题库
- `qwen-long`：超长上下文，适合一次喂很长的文本（本站会分段，通常用不到）
- 具体可用模型以控制台「模型列表」为准；新模型直接填模型名即可

**安全提醒（重要）**

阿里云官方明确建议不要在前端代码 / 浏览器里使用长期有效的 API Key。这个项目是纯静态站，
Key 会存在管理员浏览器的 `localStorage` 中，因此建议：

1. **首选**：部署 [Cloudflare Worker 代理](#关于浏览器跨域cors)，把 Key 放在 Worker 环境变量里，
   网页里只填 `proxy`；
2. 或使用**专用 Key**，在百炼控制台把权限限制为只允许需要的 Qwen 模型，必要时配置 IP 白名单；
3. 不要用主账号的通用 Key，定期轮换，发现异常立即删除；
4. 临时 Key（最长 1800 秒）更安全，但每次都要重新生成，适合一次性导入。

> 用 Worker 代理百炼时：`UPSTREAM_ORIGIN` 填 `https://dashscope.aliyuncs.com`，
> 网页里的 Base URL 填 `https://<worker>.workers.dev/compatible-mode/v1`。

### AI 输出约定

为了减少长题库的输出量和超时，AI 只负责提取题目本身：`type`、`stem`、`options`、`answer`。
**不再要求返回解析、知识点、confidence 或解释**，这些字段留空，可在题目编辑器里补写。

系统提示词要求模型只输出如下 JSON（`answer` 规则见后文）：

```json
{
  "questions": [
    {
      "type": "single",
      "stem": "机动车驾驶人初次申领机动车驾驶证后的实习期是多长时间？",
      "options": ["6 个月", "12 个月", "18 个月", "24 个月"],
      "answer": "B"
    },
    {
      "type": "multiple",
      "stem": "下列哪些属于操作系统？",
      "options": ["Windows", "Linux", "macOS", "Photoshop"],
      "answer": ["A", "B", "C"]
    },
    {
      "type": "judge",
      "stem": "雾天行车应当开启雾灯和危险报警闪光灯。",
      "options": ["正确", "错误"],
      "answer": "正确"
    },
    {
      "type": "fill",
      "stem": "计算机中，CPU 的中文名称是____。",
      "answer": "中央处理器"
    },
    {
      "type": "short",
      "stem": "请简述 CPU 的主要功能。",
      "answer": "CPU 负责运算和控制，由运算器、控制器等组成，协调计算机各部件工作。"
    }
  ]
}
```

程序会做这些归一化处理：

- 去掉题号、`【单选题】` 等前缀；去掉选项的 `A.` / `B、` 前缀
- 选择题答案支持 `"B"`、`"b"`、`"B."`、`"答案：B"`、选项原文等写法
- 多选题答案支持 `["A","C"]`、`"A,C"`、`"AC"`、`"A、C"` 等写法，统一存成 `"A,C"`
- 判断题答案归一化为 `A`（正确）/ `B`（错误），选项固定为「正确 / 错误」
- 填空题的 `answer` 是标准答案文本，会去掉「答案：」前缀，参与自动判分
- 简答题的 `answer` 是参考答案原文，可以留空；不参与自动判分
- 每道题可以带 `scored: false`，表示不计分；缺省时选择题 / 填空题计分、简答题不计分
- 材料分析题、论述题、计算题会被跳过，不进入题库
- 按题干去重（分块重叠造成的重复题会合并）
- AI 不返回解析、知识点和 confidence；原文没有答案的题目会由程序标记为 `confidence: low`，在编辑器里显示「AI 待确认」，可以手动补答案和解析

### 判分规则

- **判题方式（按题库）**：题库可以设为 `submit`（交卷后统一判分，默认）或 `immediate`（作答后立即显示对错）。两者最终都计算总分；即时模式下每道题在作答 / 确认后立即锁定并展示正确答案与解析，答题卡同步标绿 / 标红
- **即时判题细节**：单选 / 判断选择后立即判题；多选和填空需要点「确认答案」后判题；简答题仍然只展示参考答案
- **单选 / 判断**：答案完全一致得分
- **多选**：必须与正确答案完全一致才得分；少选、错选、多选都算错
- **填空**：用户输入与标准答案比对，忽略空格、大小写和首尾标点；一致即得分
- **简答**：不参与自动判分；答题页可以写草稿、查看参考答案，成绩页单独标注「不计分」
- **计分开关**：管理员可以在题目编辑器里取消任意客观题的「计分」。取消后仍可作答、仍展示正确答案和解析，但不计入总分、答对 / 答错、错题和只练错题；简答题固定不计分
- **总分** = 计分题（单选 + 多选 + 判断 + 填空中 `scored !== false` 的题）答对数 ÷ 计分题总数 × 100；不计分题不计入分母
- 不及格线默认为 90 分，可在 `src/config.ts` 的 `PASS_SCORE` 调整

> 当前四个题库中，「传感器 选择题判断题合集」设置为即时判题；其他三个保持交卷后统一判分。

> **AI 给出的答案不保证正确。** 请在题目编辑器里逐题检查，尤其是「AI 待确认」的题目。
> 下载 JSON 前会提示「没有设置答案」「选项为空」等未完善项。

## 独立题目编辑器

题目编辑已经和 AI 解析分开：

- 首页 / 管理后台的「新建题库」→ `#/editor` 空白编辑器。
- AI 解析成功后会自动保存草稿并跳转到编辑器。
- 编辑器顶部「当前题库」可以切换线上题库、本机草稿，或新建一套。
- 支持手动添加 单选 / 多选 / 判断 / 填空 / 简答；逐题设置题型、题干、选项、答案、解析、知识点、是否计分。
- 题库信息里有「判题方式」：交卷后统一判分 / 作答后立即显示对错；切换后保存并重新发布即可生效。
- 保存为本地草稿；下载 JSON 后用 `add-bank` + `git push` 上线。
- 编辑线上题库时，实际是在本地建立一份副本；保存草稿后「下载 JSON」，
  再运行 `npm run add-bank -- "下载路径"` 覆盖同名文件，push 后线上更新。
- 简答题没有自动评分，计分勾选框固定禁用/不勾选。

## 发布题库

本项目**不在网页里保存 GitHub Token**，也不通过 GitHub API 提交。
发布方式和 `ssyundua.xyz` 一样：本地生成静态 JSON → 写入项目 → 手动 `git push`
→ GitHub Actions 自动构建部署。

### 一次性准备

- 本机能运行 Node 18+；
- 本机已有仓库写权限（SSH Key 或 Git 凭据）；
- 仓库 **Settings → Pages → Build and deployment** 的 Source 已设为
  **GitHub Actions**（第一次部署时设置）。

### 每次新增 / 更新题库

1. AI 解析完成后会自动进入题目编辑器；也可以从首页 / 后台手动新建或选择已有题库。
   在编辑器里校对后，点 **保存本地草稿** 或 **下载题库 JSON**。
2. 在项目根目录执行（路径换成实际下载位置）：

   ```bash
   npm run add-bank -- "C:\Users\你\Downloads\bank-xxxx.json"
   ```

   脚本会：

   - 写入 `public/data/banks/<file>.json`；
   - 更新 `public/data/banks/index.json`；
   - 同一个 `id` 会覆盖旧版本，不会重复添加。

3. 提交并推送：

   ```bash
   git add public/data/banks
   git commit -m "add question bank: 题库名称"
   git push
   ```

4. GitHub Actions 会自动构建，约 **1–2 分钟** 后刷新首页即可看到新题库。

### 不跑脚本时的手动做法

1. 下载题库 JSON，放到 `public/data/banks/`；
2. 在 `public/data/banks/index.json` 的 `banks` 数组里加一条对应 meta；
3. `git add public/data/banks && git commit -m "add bank" && git push`。

建议用 `add-bank` 脚本，避免手写 `index.json` 时漏掉 `fillCount`、`shortCount` 等字段。

### 删除题库

后台「题库管理」会列出线上题库和本机草稿：

- **本机草稿**：点垃圾桶 → 直接删除当前浏览器里的副本，不影响仓库。
- **线上题库**：点垃圾桶 → 复制命令，在项目根目录执行：

  ```bash
  npm run remove-bank -- <题库 id>
  # 输入 yes 确认；脚本会删除 JSON 并更新 index.json

  git add -A public/data/banks
  git commit -m "remove bank: 题库名称"
  git push
  ```

`remove-bank` 会先显示题库标题和文件路径，输入 `yes` 才真正删除；推送后 GitHub Actions
自动重建，线上首页就不再显示这套题库。

### 本地草稿

「保存为本地草稿」只写入当前浏览器、当前域名的 `localStorage`，用于临时保存解析结果。
它不会出现在其他设备或访客的首页上；**localhost 和线上 GitHub Pages 属于不同域名，草稿也不会自动互通**。
草稿可以继续编辑、下载或删除；要让线上首页出现，必须下载 JSON，用 `npm run add-bank`
写入项目后手动 `git push`。

## 题库 JSON 格式

### `public/data/banks/index.json`

首页只加载这个索引文件，题库详情按需加载，保持首屏轻量。

```json
{
  "version": 1,
  "updatedAt": "2026-02-10T09:00:00.000Z",
  "banks": [
    {
      "id": "traffic-rules",
      "title": "科目一 · 交通法规精选",
      "description": "覆盖实习期、记分、酒驾、高速公路与灯光使用等高频考点。",
      "category": "科目一",
      "emoji": "🚦",
      "color": "blue",
      "source": "示例数据",
      "file": "traffic-rules.json",
      "questionCount": 25,
      "singleCount": 18,
      "multipleCount": 0,
      "judgeCount": 7,
      "fillCount": 0,
      "shortCount": 0,
      "createdAt": "2026-02-10T09:00:00.000Z",
      "updatedAt": "2026-02-10T09:00:00.000Z"
    }
  ]
}
```

`color` 可选：`blue` / `violet` / `emerald` / `amber` / `rose` / `cyan` / `indigo` / `slate`。

### `public/data/banks/<file>.json`

```json
{
  "id": "traffic-rules",
  "title": "科目一 · 交通法规精选",
  "description": "覆盖实习期、记分、酒驾等高频考点。",
  "category": "科目一",
  "emoji": "🚦",
  "color": "blue",
  "source": "示例数据",
  "judgeMode": "submit",
  "createdAt": "2026-02-10T09:00:00.000Z",
  "updatedAt": "2026-02-10T09:00:00.000Z",
  "questions": [
    {
      "id": "q1",
      "type": "single",
      "stem": "题干文本",
      "options": [
        { "key": "A", "text": "选项 A" },
        { "key": "B", "text": "选项 B" },
        { "key": "C", "text": "选项 C" },
        { "key": "D", "text": "选项 D" }
      ],
      "answer": "B",
      "analysis": "解析（可选）",
      "knowledge": "知识点（可选）",
      "scored": true,
      "confidence": "high"
    },
    {
      "id": "q2",
      "type": "multiple",
      "stem": "多选题题干",
      "options": [
        { "key": "A", "text": "选项 A" },
        { "key": "B", "text": "选项 B" },
        { "key": "C", "text": "选项 C" },
        { "key": "D", "text": "选项 D" }
      ],
      "answer": "A,C",
      "analysis": "解析（可选）"
    },
    {
      "id": "q3",
      "type": "judge",
      "stem": "判断题题干",
      "options": [
        { "key": "A", "text": "正确" },
        { "key": "B", "text": "错误" }
      ],
      "answer": "A",
      "analysis": "解析（可选）"
    },
    {
      "id": "q4",
      "type": "fill",
      "stem": "填空题题干，空格用 ____ 表示",
      "options": [],
      "answer": "标准答案",
      "analysis": "解析（可选）",
      "knowledge": "知识点（可选）",
      "scored": true
    },
    {
      "id": "q5",
      "type": "short",
      "stem": "简答题题干",
      "options": [],
      "answer": "参考答案原文（可为空）",
      "analysis": "评分要点（可选）",
      "scored": false
    }
  ]
}
```

约定：

- `type` 支持 `single`（单选）、`multiple`（多选）、`judge`（判断）、`fill`（填空）、`short`（简答）
- 单选 / 判断：`answer` 为单个选项 key；判断题用 `A` 表示正确、`B` 表示错误
- 多选：`answer` 为逗号分隔的 key（如 `"A,C"`），**全部选对才得分**
- 填空：`options` 为空数组，`answer` 为标准答案文本，**参与自动判分**；比对时忽略空格、大小写和首尾标点
- 简答：`options` 为空数组，`answer` 为参考答案文本（可为空），不参与判分
- `scored` 可选：`false` 表示这道题不计分；不写时选择题 / 填空题默认计分，简答题固定不计分。不计分题仍可作答和查看答案，但不进入总分、错题、只练错题
- `judgeMode` 可选：`"submit"` 表示交卷后统一判分（默认），`"immediate"` 表示作答后立即显示对错。答题页读取题库 JSON 里的这个字段；`index.json` 里的同名字段只用于后台列表展示
- 加载时会过滤「选择题没有合法答案」「选择题选项少于 2 个」「填空题没有标准答案」的题目；简答题只要求有题干
- 选择题支持 2–6 个选项，选项 key 会按顺序重新编号为 A–F
- 旧版 `index.json` 没有 `multipleCount` / `fillCount` / `shortCount` 时按 0 处理
- 不存储任何用户作答数据，答题过程只在内存中

## 项目结构

```text
.
├─ .github/workflows/deploy.yml   # GitHub Pages 自动构建部署
├─ deploy/cloudflare-worker.js    # 可选的 AI 接口 CORS 代理
├─ public/
│  ├─ .nojekyll
│  ├─ favicon.svg
│  └─ data/banks/                 # 静态题库：index.json + 每套题库一个 JSON
├─ scripts/set-admin-password.mjs # 重新生成管理员密码哈希
├─ scripts/add-bank.mjs           # 把下载的题库 JSON 写入 public/data/banks 并更新 index.json
├─ scripts/remove-bank.mjs        # 按 id 删除线上题库 JSON 并更新 index.json
├─ src/
│  ├─ pages/                      # 首页 / 登录 / 答题 / 管理后台 / 题目编辑器
│  ├─ services/                   # AI、PDF、题库仓库、登录
│  ├─ ui/layout.ts                # 页头 / 页脚 / 品牌
│  ├─ utils/                      # DOM、格式化、加密、存储、路由工具
│  ├─ admin.config.ts             # 管理员账号哈希（由脚本生成）
│  ├─ config.ts                   # 应用配置、AI 预设、配色
│  ├─ router.ts                   # hash 路由
│  ├─ types.ts                    # 数据模型
│  ├─ styles.css                  # 全站样式（含响应式）
│  └─ main.ts
├─ index.html
├─ vite.config.ts
└─ package.json
```

## 常见问题

**Q：上传 PDF 后提示没有提取到文字？**  
A：大概率是扫描件（图片型 PDF）。请先用 OCR 工具转成文字版 PDF，或在后台改用
「粘贴文本」模式。文字版 PDF 的识别效果最好。

**Q：AI 解析很慢 / 报 429？**  
A：题目较多时会按约 1800 字符分段顺序请求。现在 AI 只返回题型、题干、选项和答案，不再生成解析 / 知识点，单段输出更短，也更不容易触发超时。429 表示限流或额度不足，请稍后重试或更换 Key；免费模型可能不稳定。

**Q：一直卡在「AI 正在解析题目 · 已识别 0 题」？**  
A：这表示第一段请求还没有返回。新版状态栏会显示已等待秒数，单次请求超过 120 秒会自动中止并报错，不会无限卡住。先点「测试连接」：30 秒内失败 → 检查接口 / CORS / 网络 / Key；测试成功但解析超时 → 换 `qwen-plus` / `gemini-2.5-flash`，或减少 PDF 页数。长题库已经拆成更小的段，每段只提取题目，通常不会因为输出过长被截断。

**Q：解析结果少了题目？**  
A：材料分析题、论述题、计算题会被主动跳过；单选、多选、判断、填空、简答都已支持。
如果某段 JSON 被截断，程序会自动把该段拆成两半重试；仍失败时可以换一个输出更稳定的模型。

**Q：多选题怎么判分？**  
A：必须与正确答案完全一致才得分，少选、错选、多选都算错。例如正确答案是 A、C，
只选 A 不得分；只练错题时也会把这道多选重新拿出来。

**Q：填空题怎么判分？**  
A：用户输入与标准答案比对，忽略空格、大小写和首尾标点，一致即得分，并计入总分。
填空题不做同义词匹配，所以标准答案要尽量写成最常见的形式；标点、空格差异不会影响判分。

**Q：简答题为什么不计分？**  
A：纯静态站没有可靠的主观题自动判卷能力，所以简答题只展示参考答案，不参与总分。
答题时可以写草稿并查看参考答案自测。管理员也可以在题目编辑器里取消任意客观题的「计分」，
取消后这道题同样不计入总分、错题和只练错题，成绩页会统一标注「N 题不计分」。

**Q：怎么手动加题 / 改题？**  
A：管理员登录后点首页或后台的「新建题库」进入 `#/editor`；也可以从后台「题库管理」里
点已有题库的「编辑」。逐题改完后先「保存本地草稿」，再「下载题库 JSON」，
运行 `npm run add-bank -- "文件路径"`，最后 `git add -A public/data/banks && git commit && git push`。
线上题库在编辑器里打开的是本地副本，push 后才会真正替换线上文件。

**Q：为什么有些题答了却不计分？**  
A：题目在编辑器里被取消了「计分」，或本身是简答题。答题页仍可作答、交卷后仍展示正确答案
和解析，但成绩只统计计分题；答题卡里这类题会以「不计分」样式标出。

**Q：为什么「传感器 选择题判断题合集」选完就显示对错？**  
A：这个题库的 `judgeMode` 设置为 `immediate`（即时判题）：单选 / 判断选择后立即判题，多选和填空点「确认答案」后判题，答题卡同步标绿 / 标红；最终交卷仍会统计总分。
其他三个题库保持默认的 `submit`（交卷后统一判分）。

**Q：怎么给某个题库切换判题方式？**  
A：管理员进入题目编辑器，在「题库信息 → 判题方式」选择「交卷后统一判分」或「作答后立即显示对错」，
保存本地草稿后下载 JSON，运行 `npm run add-bank -- "文件路径"` 并 `git push`。线上题库同样先生成本地副本，push 后生效。

**Q：提示 CORS / 无法连接 AI？**  
A：参考[关于浏览器跨域](#关于浏览器跨域cors)。OpenRouter、Gemini、阿里云百炼支持浏览器直连；
DeepSeek、OpenAI 官方接口需要 Worker 代理。

**Q：git push 报 401 / 403 / 404？**  
A：这是本机 Git 凭据 / SSH Key 的问题，不是项目里的 Token。确认本机对
`s1316339343/TiMian-ss` 有写权限，或重新配置 SSH Key / Git Credential Manager。
404 通常是仓库地址写错或没有该仓库权限。

**Q：push 成功了，但首页没有新题库？**  
A：先确认 `public/data/banks/` 里确实有新 JSON，并且 `index.json` 的 `banks`
数组里有对应条目（用 `npm run add-bank` 会自动处理）。再打开仓库的
[Actions](https://github.com/s1316339343/TiMian-ss/actions) 看构建是否成功；
成功后 1–2 分钟刷新页面，必要时强制刷新。

**Q：登录一直失败？**  
A：确认使用的是 `src/admin.config.ts` 里配置的账号密码。修改密码后需要重新构建部署。
如果浏览器之前登录过，会话最多保留 12 小时；可以清除站点数据后重试。

**Q：为什么访客看不到我在后台看到的题库？**  
A：那是「本地草稿」，只存在你的浏览器里（而且 localhost 和线上域名的存储不互通）。
在后台点「下载题库 JSON」，用 `npm run add-bank` 写入项目，再 `git push` 后访客才能看到。

**Q：会保存做题记录吗？**  
A：不会。答题状态只在当前页面内存中，刷新即丢失。`localStorage` 只存两类东西：
本地题库草稿、AI 接口配置；`sessionStorage` 只存管理员登录态。

## 设计取舍与限制

- **纯静态优先**：没有数据库、没有服务端，因此无法做真正的账号体系、无法跨设备同步草稿、
  也无法在服务端保存答题记录。这是刻意的取舍。
- **AI 解析是辅助**：模型可能漏题、改错题意或给出错误答案，必须由管理员在题目编辑器里校对后发布。
- **主观题不计分**：简答题只能展示参考答案，无法可靠自动评分；管理员也可以取消任意客观题的计分，总分只统计计分题。
- **线上题库编辑需要 push**：静态站不能在浏览器里直接改仓库文件；编辑器里改线上题库会先生成本地副本，下载 JSON → `add-bank` → `git push` 后才真正更新线上。
- **填空按文本判分**：只看标准答案文本是否一致，不做同义词 / 语义判断；标准答案由管理员校对。
- **多选全对才得分**：与常见考试规则一致，不做部分给分，避免分数虚高。
- **浏览器内调用 AI**：API Key 暴露在管理员本机浏览器中，这也是使用自己的 Key 的代价。
  如需多人共用，建议改为 Serverless 代理并在服务端鉴权。
- **单管理员**：只支持一个固定账号。需要多用户时请扩展后端。
- **规模**：单次 PDF 最多解析 300 页 / 40 万字符，文件不超过 30 MB；
  单套题库建议控制在几百题以内，静态 JSON 加载会更快。
- **兼容性**：面向现代浏览器（Chrome / Edge / Safari / Firefox 近两年版本）。
  PDF 解析使用 pdf.js 的 ES Module Worker，需要 HTTPS 或 localhost。

## License

本项目的示例题库仅用于演示。请自行确认上传 PDF 的版权与使用授权。
