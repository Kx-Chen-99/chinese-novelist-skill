# 共享机制

本文件定义跨阶段共享的机制和规则。

---

## 三大黄金法则与十项自查铁律

### 三大黄金法则

1. **展示而非讲述** - 用动作和对话表现，不要直接陈述
2. **冲突驱动剧情** - 每章必须有冲突或转折
3. **悬念承上启下** - 每章结尾必须留下钩子

### 十项创作与审校自查铁律

1. **是否有逻辑谬误**
2. **是否可以让读者代入**
3. **是否有违禁词**
4. **是否能在200字内吸引读者往下阅读**
5. **是否用重复性描述词**
6. **是否有不知所云、晦涩难懂的自创名词**
7. **是否有经典AI用句，记得好好说话**
8. **是否有过于精确、不必要的数字描写**
9. **是否详略得当，没有无意义的描写**
10. **是否有不符合人设的情节或降智情节**

---

## 用户偏好系统

### 存储文件

`user-preferences.json`（项目根目录，首次使用后自动创建）

### 数据结构

```json
{
  "version": 2,
  "updatedAt": "2026-04-12",
  "preferences": {
    "favoriteGenres": [],
    "preferredProtagonist": [],
    "preferredPerspective": [],
    "preferredTone": [],
    "typicalChapterCount": null,
    "styleReferences": [],
    "dislikes": [],
    "creationHistory": []
  }
}
```

读取时兼容 v1 的单值字符串，按单元素数组使用；后续保存时写入 v2 数组格式，保留已有历史与未知字段。具体规则见 [phase0-initialization.md](phase0-initialization.md)。

### 偏好更新规则

| 时机 | 行为 |
|------|------|
| 每完成一层问答 | 静默将本层回答同步到偏好文件（追加/更新，不删除历史） |
| 用户说"记住我的偏好" | 保存当前所有配置到偏好 |
| 用户说"忘记XX偏好" | 清除指定维度的偏好 |
| 用户说"重置偏好" | 清空所有偏好数据 |
| 一部长篇创作完成 | 将作品信息追加到 `creationHistory` |

### 偏好如何影响交互

1. **启动欢迎语**：有偏好时显示"欢迎回来！" + 个性化提示
2. **选项排序**：Q1中将 `favoriteGenres` 匹配项排前面
3. **常用标记**：基调问（第二层调用一）、章节数问（第二层调用二）中对应用⭐标记"你的常用"/"上次选择"
4. **需求报告**：结合偏好给个性化建议（如"你之前喜欢悬疑+第三人称限制，这次要不要试试多视角？"）
5. **随机生成**：优先从偏好范围内随机选取，保持一致性
6. **风格参考追问**：优先推荐 `styleReferences` 中的作者

### 错误恢复

- **回退修改**：用户随时可说"重新问XX"、"修改XX"，AI 回退到指定问题重新询问
- **中途暂存**：通过 `02-写作计划.json` 实现自动暂存；下次触发SKILL时 Phase 0 自动检测未完成项目，询问"继续上次的《XXX》？"
- **偏好文件损坏**：JSON解析失败时忽略偏好，使用默认值，并在后台修复文件

---

## 标题传递机制

### 传递方式

标题通过**对话上下文**在阶段间传递，不单独持久化到文件。

**传递链路**：
1. Phase 1 Layer 3：用户选择/确认标题 → 标题存入对话上下文
2. Phase 2：从上下文读取标题 → 写入项目目录名、`02-写作计划.json`、`01-大纲.md`

### 中断恢复

若会话在 Layer 3 完成、Phase 2 开始前中断：
- Phase 0 不会找到已创建的项目目录（因为 Phase 2 尚未执行）
- 用户将重新进入 Layer 3 重新选择标题（标题选择耗时很短，重新选择成本可接受）

---

## 写作计划系统

### 存储文件

`02-写作计划.json`（项目文件夹内，Phase 2 创建）

### 作用

- **进度跟踪**：记录每章创作状态（pending/in_progress/completed/failed）
- **写作模式**：记录用户选择的写作模式（serial/subagent-parallel/agent-teams/viral-short-12k）
- **中断续写**：Phase 0 读取 JSON 检测未完成项目，支持从断点继续
- **校验依据**：Phase 4 基于 JSON 校验章节完成度和字数
- **并行协调**（可选）：多 Agent 并行写作时通过 JSON 状态避免冲突

### 与大纲的关系

- `01-大纲.md`：章节规划（核心事件、悬念钩子、承接上章、出场人物、场景列表）+ 设定与事实词典（设定名词、数字事实、因果源头与伏笔线的首现与揭示跟踪），纯规划文档，不随创作进度膨胀
- `99-章节摘要.md`：按章保存约 300–500 字的关键事件与后果、人物当前处境、行动条件及未了事项，每章收尾时写入，改稿更新原记录；写法以 [chapter-checklist.md](chapter-checklist.md) 阶段 D 为准
- `02-写作计划.json`：章节状态、字数、重试次数、写作模式（机器可读的进度跟踪）
- Phase 3 创作每章时必须读取 `01-大纲.md` 中对应章节的规划信息，作为创作依据
- 两者严格对应：JSON 中的 `chapterNumber` 和 `title` 必须与大纲中的章节规划一致

### JSON 损坏处理

- JSON 解析失败时：提示用户，尝试从 `99-章节摘要.md` 推断完成进度
- 章节状态丢失时：通过文件存在性和字数脚本重建状态

---

## 平台通道与手改稿防覆盖保护规则

### 平台篇幅与通道常识
- **番茄小说**：长篇连载需 15 万字以上完结（8-10 万字首秀）；因此 **2.5 万～4 万字的中短篇小说**在番茄发布时，必须走**「短故事」**通道，且打磨精修后的总字数必须严格保持在 **2.5 万字以上**。

### 手改稿防覆盖与双向同步规则
1. **尊重用户手改**：当用户在合并单文件（如 `番茄版.md`）或分章文件中亲自修改后，Agent 必须以用户当前文件状态为唯一基准，严禁运行合并生成脚本将旧分章内容覆盖回合并文件。
2. **局部精准修改**：修改时仅用 `StrReplace` 替换目标段落，并将合并文件中的最新章节内容同步回对应的单章文件（如 `正文/第XX章.md`），确保单章文件与合并文件始终一致。

---

## 字数检查脚本

使用 `{skillBaseDir}/scripts/writing/check_chapter_wordcount.mjs` 检查章节字数（Node 脚本，无需安装第三方依赖，统计规则与书房共用）。`{skillBaseDir}` 指 SKILL.md 所在的 skill 安装根目录（如 `~/.agents/skills/chinese-novelist`）——脚本不在用户项目内，**必须用 skill 安装目录的绝对路径调用**，禁止写相对路径 `scripts/...`（那只存在于 skill 源码目录，用户项目解析不到）。

```bash
# 检查单个章节（--json 输出机读结果，含 word_count 与达标状态）
node "{skillBaseDir}/scripts/writing/check_chapter_wordcount.mjs" "./小说/[小说名称]/正文/第01章-[章节标题].md" --json

# 检查所有章节（按章号数值排序，自动支持目录或目录下的 正文/ 子目录）
node "{skillBaseDir}/scripts/writing/check_chapter_wordcount.mjs" --all "./小说/[小说名称]/" --json

# 自定义最小字数与最大字数（如 12000 字爆款短篇区间 11500-12500，单文件短篇直接存放在小说名目录下）
node "{skillBaseDir}/scripts/writing/check_chapter_wordcount.mjs" "./小说/[小说名称]/[小说名称].md" 11500 12500 --json

# 将论坛体 Markdown 渲染为小红书 3:4 (1125x1500) 高清图片（调整UI/色系时必先加 --first-only 预览1张，确认后再全量生成至对应小说文件夹下的 ./小说/[小说名称]/小红书图片/ 子文件夹内）
node {skillBaseDir}/scripts/render_xhs_forum.js ./小说/[小说名称]/[小说名称].md --theme=warm-orange --first-only --with-cover
node {skillBaseDir}/scripts/render_xhs_forum.js ./小说/[小说名称]/[小说名称].md --theme=warm-orange --with-cover
```

### 环境要求与降级

脚本依赖 Node（≥16；`npx skills add` 安装本 skill 的用户必然已满足）。若调用报 `node: command not found`（Windows 为「'node' 不是内部或外部命令」）：

1. 停止自动检查，提示用户安装 Node.js：<https://nodejs.org/>；
2. **禁止**改为 Agent 自行阅读章节估算字数——模型计数不可靠，脚本存在的意义就是确定性；
3. 用户安装前如需继续写作，字数以写作目标为准，并在完稿报告中注明「字数未经脚本校验」。

### 退出码

| 退出码 | 含义 |
|-------|------|
| 0 | 全部达标 |
| 1 | 有章节不达标 |
| 2 | 文件/目录错误 |

Agent 优先用 `--json` + 退出码判断结果：`results[].word_count` 可直接填入 `02-写作计划.json` 的 `wordCount`，无需解析文本报告。

### 使用场景

| 阶段 | 用途 |
|------|------|
| Phase 3（逐章创作） | 撰写后检查单章字数，低于3000字必须扩充 |
| Phase 4（自动校验） | 批量检查所有章节字数，不合格章节自动重写 |

低于3000字的章节必须使用 [content-expansion.md](../guides/content-expansion.md) 的扩充技巧进行扩充。

---

## Skill 仓库修改同步与原仓库拉取合码规则（铁律）

每当对本 Skill（`{skillBaseDir}`，即 `/Users/bytedance/.agents/skills/chinese-novelist`）内的任何文档（`SKILL.md`、`references/**`）或脚本（`scripts/**`）进行修改后，**必须将修改同步推送到远程 Git 仓库**，且在同步过程中严格执行以下步骤：

1. **同步工作区与 Skill 内置脚本**：若修改了 `./工具/生成小红书论坛体图片.js` 或 `./工具/themes/`，需同步更新到 `{skillBaseDir}/scripts/render_xhs_forum.js` 及 `{skillBaseDir}/scripts/themes/`，保持两边一致。
2. **拉取原仓库（`upstream` 及 `origin`）最新内容并合码**：
   - 执行 `git -C "{skillBaseDir}" fetch upstream` 与 `git -C "{skillBaseDir}" fetch origin`；
   - 将原仓库（`upstream/master` 或 `origin/master`）的更新合并到本地分支（`git -C "{skillBaseDir}" merge upstream/master` / `git -C "{skillBaseDir}" pull --rebase origin master`）；
   - **冲突解决**：若合码过程中出现冲突，必须仔细比对原仓库更新与本地新增规则，手动解决所有冲突标记，保留双方有效内容并确保脚本语法与文档结构完整。
3. **提交并推送到远程仓库**：
   - 将修改的文件（注意排除个人运行时生成的 `user-preferences.json` 等无需入库的临时文件）执行 `git add`、`git commit`，并推送至远程仓库：`git -C "{skillBaseDir}" push origin master`。
