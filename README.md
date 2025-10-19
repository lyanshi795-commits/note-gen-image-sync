# n8n 工作流：公众号文章二次创作（配图图文生成并提交到仓库）

本仓库提供一份可直接导入 n8n 的工作流，用于将微信公众号文章 URL 抓取、二次创作为“科普版”中文图文，并将 Markdown 与配图自动提交回本仓库指定目录。

- 工作流文件：`/n8n/wechat_article_remix.json`
- 示例输出：`/output/sample/example.md` 与 `output/assets/example/` 占位图

功能流程（节点链路）
- Webhook → HTTP Request（抓取）→ HTML Extract（Cheerio）→ Function（正文清洗与结构化）
- → OpenAI Chat（摘要 + 大纲 JSON + 每节图片提示词）
- → OpenAI Chat（整体科普风格重写为 Markdown，内含图片占位符）
- → OpenAI Images（按小节生成图片，base64）
- → HTTP Request（GitHub REST API：提交图片）
- → Function（组装 Markdown，替换占位符、加致谢与来源）
- → HTTP Request（GitHub REST API：提交 Markdown）

输出规范
- Markdown：`/output/YYYY/MM/dd/<slug>.md`
- 图片：`/output/assets/<slug>/<n>.png`
- 文末自动添加“来源链接与致谢”

注意：本工作流使用 HTTP Request 直连 OpenAI 与 GitHub API，通过环境变量注入凭据，无需在 n8n 中单独创建 OpenAI/GitHub 凭据节点。

---

## 一、前置准备

1) 部署 n8n（自托管或 n8n Cloud 均可）。
2) 在运行 n8n 的环境中配置以下环境变量（Docker/容器的方式可在启动时 `-e` 指定，或在平台 UI 中配置）：

必需
- `OPENAI_API_KEY`：OpenAI API Key（文本与图片生成）
- `GITHUB_TOKEN`：GitHub Personal Access Token（repo 权限，用于提交文件）
- `GITHUB_REPO_OWNER`：GitHub 仓库 owner（如 `your-org` 或 `your-username`）
- `GITHUB_REPO_NAME`：GitHub 仓库名（如 `your-repo`）

可选
- `GITHUB_BRANCH`：提交目标分支（默认 `main`）
- `HTTP_PROXY` / `HTTPS_PROXY`：网络代理
- `NO_PROXY`：直连白名单

示例（Docker Compose）
```
environment:
  - OPENAI_API_KEY=sk-***
  - GITHUB_TOKEN=ghp_***
  - GITHUB_REPO_OWNER=your-org
  - GITHUB_REPO_NAME=your-repo
  - GITHUB_BRANCH=main
  - TZ=Asia/Shanghai
```

---

## 二、导入工作流

1) 打开 n8n，点击右上角 Import，选择本仓库文件 `n8n/wechat_article_remix.json` 导入。
2) 打开工作流，确认各节点存在且连线完整（名称见下文“节点说明”）。
3) 打开 Webhook 节点，复制 Test URL 或 Production URL（激活后）备用。

> 本工作流已在节点中开启了基本的重试与超时设置（抓取/生成/提交均为 3 次重试，带延迟）。可按需在节点 Options 中调整。

---

## 三、运行与验收

触发方式
- 方式 A：在浏览器直接访问 Webhook URL，携带查询参数：`?url=<公众号文章链接>`
- 方式 B：POST JSON 到 Webhook，形如：`{"url": "https://mp.weixin.qq.com/s/..."}`

示例
```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"url":"https://mp.weixin.qq.com/s/XXXXXXXX"}' \
  "https://<your-n8n-host>/webhook/wechat-article-remix"
```

验收标准
- 成功执行后：
  - 仓库新增 Markdown：`/output/YYYY/MM/dd/<slug>.md`
  - 仓库新增配图：`/output/assets/<slug>/<n>.png`
- 打开 Markdown：
  - 标题、目录、小节结构完整，每个小节前有 1 张图片
  - 文末包含来源链接与致谢

如需在 Webhook 响应中快速查看路径，工作流的 Respond 节点会返回 JSON：slug、markdownPath、images 等。

---

## 四、节点说明与关键配置

以下为工作流中主要节点与要点（名称以导入后的节点名为准）：

- Webhook（路径：`/wechat-article-remix`，POST）
  - 接受参数：`url`（query 或 body 皆可）
  - Response Mode：responseNode（末尾 Respond 节点统一返回）

- HTTP Request: Fetch Article
  - 抓取目标 URL（跟随跳转、字符串响应、3 次重试）
  - User-Agent 已在请求头中配置（可按需添加）

- HTML Extract（Cheerio）
  - 从响应 HTML 中抽取标题、正文、作者/时间等（多选择器兜底）

- Function: Clean & Structure（正文清洗与结构化）
  - 清洗规则：
    - 去脚本/样式/注释
    - 去水印与分享引导（如 `阅读原文`、`赞赏`、`在看` 等）
    - 合并碎段、保留列表（将 `li` 转为 `- `）

- HTTP Request: OpenAI（Outline + Prompts JSON）
  - Chat Completions 接口，要求输出 JSON：`title / slug / summary / sections[{ title, key_points[], image_prompt }]`
  - 使用 `response_format: { type: "json_object" }` 以提高结构化稳定性

- Function: Parse Outline JSON
  - 解析上一步 JSON，生成 `title/slug/sections/summary`

- Function: Prepare Section Items → HTTP Request: OpenAI Images → HTTP Request: GitHub Create Image File
  - 按小节逐条生成图片（`gpt-image-1`，1024x1024，`b64_json`）
  - 直接用 GitHub REST API `PUT /repos/{owner}/{repo}/contents/{path}` 提交图片（内容传 base64）

- HTTP Request: OpenAI（Rewrite to Markdown）
  - 将清洗后的正文 + 大纲，整体科普风格重写为 Markdown
  - 要求在每个小节开头插入占位符：`{{IMAGE_序号}}`

- Function: Assemble Markdown
  - 将占位符替换为真实图片路径：`output/assets/<slug>/<n>.png`
  - 顶部保留标题与目录；底部追加“来源链接与致谢”
  - 生成文件路径：`output/YYYY/MM/dd/<slug>.md`

- HTTP Request: GitHub Create Markdown
  - 以 base64 字符串提交 Markdown 到仓库

- Respond to Webhook
  - 返回 JSON：`slug, markdownPath, images[]`

失败重试与限流
- 所有对外 HTTP 请求节点均启用 3 次重试与超时；如需更严格限流，可在图片生成/提交前增加 Wait 节点做节流（1–2s）。

---

## 五、所需权限与安全

- OpenAI：需具备 Chat 与 Images 模型访问权限
- GitHub Token：建议 `repo` 范围（创建/更新内容）
- 凭据通过环境变量注入；不要将 Token 写入工作流 JSON 中

---

## 六、自定义与扩展

- 文风：在 `OpenAI: Rewrite to Markdown` 节点中可调整提示词（科普风格、面向人群、是否加示例等）
- 图片风格：在 `Prepare Section Items` 节点内补充/修改提示词（如改为写实/3D/扁平线稿等）
- 输出路径：在 `Assemble Markdown` 节点中修改 `mdPath` 或图片路径结构
- 分支：可添加 IF 节点以根据输入参数选择不同文风/图片风格/输出目录

---

## 七、示例输出

- 示例 Markdown：`/output/sample/example.md`
- 示例图片目录：`/output/assets/example/`（占位）

该示例用于说明输出结构，实际运行后生成内容以工作流产物为准。

---

## 八、故障排查

- 403/401（GitHub 提交失败）：
  - 检查 `GITHUB_TOKEN`/owner/repo/branch 是否正确，Token 是否具备 `repo` 权限
- 400（OpenAI 请求失败）：
  - 检查 `OPENAI_API_KEY` 与模型名称（`gpt-4o-mini`/`gpt-image-1`）是否可用
- 422（内容已存在且未提供 sha）：
  - 重复 slug/路径导致；可删除目标文件或更换 slug/标题后重试
- 编码问题：
  - n8n 以 UTF-8 base64 提交；若 Markdown 渲染异常，请检查文件内容是否被第三方流程二次处理

---

## 版权与合规

请确保对来源文章的引用与二次创作遵守版权与平台规范。本工作流默认在文末添加来源链接与致谢，实际使用中请根据作者授权与平台规则合规运营。
