# X-teacher

**把课程资料讲清楚，而不仅仅是压缩成摘要。**

X-teacher 是面向学生的教学 Agent Skill，默认中文直接讲解，重点关注资料覆盖、知识层次、逐步推演，以及带解析的练习。它也支持先形成可阅读的讲解正文，再整理成打印讲义。

English: A student-focused teaching skill for source-grounded, logically structured explanations, worked examples, exercises with solutions, and printable handouts. The instructions default to Chinese; learners can request another language.

## 它解决什么问题

- **资料漏讲**：逐小节建立“来源 → 讲解位置”映射，区分已讲、合并、略讲与未覆盖。
- **有内容却没有层次**：章首先交代核心问题，再按照概念依赖组织知识，解释相邻主题之间的联系。
- **只给定义与结论**：重要知识用完整例子推演，说明每一步的理由、适用条件和常见误解。
- **转成文档后表达变差**：先完成讲解正文，排版时保留理由、例子、易错点与题解。
- **练习只有答案**：提供选择、判断与推演题，解析解释依据和错误原因。

技能提供教学流程，不保证模型永不遗漏或出错。最终效果仍取决于所用模型、资料可读性与可用工具。

## 使用方式

这是一个技能包，不是独立应用。需要支持 `SKILL.md` 的 AI 助手。

### Codex

将整个仓库放入个人技能目录，目录名使用小写 `x-teacher`。默认目录的安装示例：

macOS / Linux：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/xiaomiehuairen/X-teacher.git ~/.codex/skills/x-teacher
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
git clone https://github.com/xiaomiehuairen/X-teacher.git "$env:USERPROFILE\.codex\skills\x-teacher"
```

如已配置自定义 `CODEX_HOME`，请使用该目录下的 `skills/x-teacher`。目标目录已存在时，先检查已有版本，不要直接覆盖。

在技能可被发现的会话中使用 `$x-teacher`。显示名称为 **X-teacher**，内部标识为 **x-teacher**。

### 其他助手

将技能包放进该助手支持的技能目录，按其安装说明加载。没有技能机制时，也可将 `SKILL.md` 以及当前任务所需的参考文件作为提示材料提供。文件读取、文档生成与渲染能力取决于宿主，不能仅靠粘贴提示词获得。

## 调用示例

**完整章节讲解**

```text
$x-teacher 阅读这份PPT，先核对章节和知识点覆盖，再按清晰层次讲解。
重点算法请逐步推演，不要只给定义和复杂度表。
```

**生成可打印讲义**

```text
$x-teacher 先在聊天中讲解这三章，再将同一正文整理为Word和PDF。
每章配易错选择题、判断题和少量思考题，答案解析单独安排。
附原资料小节与讲义的覆盖对应表。
```

**只回答一个疑点**

```text
$x-teacher 用一个小例子解释为什么Dijkstra要求边权非负。
不用展开整章，也不用先测试我的基础。
```

**保留动手机会**

```text
$x-teacher 为二叉树遍历提供接口、代码框架和测试main。
遍历函数由我补全，暂时不要给参考实现。
```

## 工作流程

1. 核对资料范围：读取实际内容，建立逐小节覆盖清单。
2. 设计教学主线：明确核心问题、知识依赖与章、节、小节层次。
3. 形成完整讲解：问题、含义、例子、理由、边界与关联。
4. 按需加入练习和图示，制作资料时先成文再排版。
5. 检查覆盖、层次、理解、正确性与聊天／文档的一致性。

默认直接讲解，不强制先诊断，不把答对题目设为继续学习的门槛。用户要求简答时遵循长度限制，要求引导问答时再切换模式。

## 文件结构

```text
SKILL.md                              核心教学流程
agents/openai.yaml                    显示名称与调用提示
references/coverage-and-structure.md   覆盖核对与教学层次
references/handout-and-exercises.md    讲义制作、题目与解析
```

文档与PDF输出需要宿主提供相应工具；本包不捆绑转换器，不安装软件，也不会自动创建学习档案或安排提醒。

## 验证与反馈

初始版本已检查元数据、引用路径及安装文件一致性；尚未进行独立教学效果评测。参考文件包含可用于后续检验的场景。

欢迎提交 Issue 或 Pull Request。反馈最好说明课程主题、请求内容、预期讲解方式和具体遗漏或断层；请避免上传无权公开的课件、个人资料或完整私人对话。

## License

[MIT](LICENSE). Copyright (c) 2026 xiaomiehuairen.
