# make-knowledge-cards

将长篇文章转换为 5~8 张知识卡片——每张卡片都是一个独立的知识点，可供学习、复习或分享。

---

## 解决什么问题

读完一篇文章，你只觉得"挺有意思的"。一周后，你已经忘了大半。

**make-knowledge-cards** 强制提炼。它从文本中提取每一个真正重要的观点，为每个观点生成一张独立卡片，包含核心陈述、通俗解释和自测问题——点到为止。不注水、不重复、不编造。最终产物是一套便携的学习资料，所有内容都能在原文中找到出处。

## 主要功能

- **每篇文章 5~8 张独立卡片**——每张卡片只讲一个知识点，可独立阅读
- **质量优于数量**——一篇浅薄的文章只有 2 个实质性观点，就只产出 2 张卡片，不硬凑
- **绝不编造**——卡片上的每一条结论都必须能追溯到原文中的具体句子
- **自动去重**——同一个观点出现三次，只保留一张卡片
- **两种运行方式**——Claude Code 技能（对话式）或 OpenAI API（程序化调用）

## 安装方法

### 方式一：Claude Code（技能）

将 `skills/make-knowledge-cards/` 目录复制到任意 Claude Code 项目中：

```
your-project/
└── skills/
    └── make-knowledge-cards/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

Claude Code 会自动发现 `skills/` 下的 `SKILL.md` 文件，无需额外配置——当你要求制作知识卡片时，技能会自动加载。

### 方式二：OpenAI API（Agent 配置）

无需安装。`agents/openai.yaml` 是一个自包含的配置文件——直接将其中 `system_prompt` 和 `parameters` 复制到 API 调用中即可（见下方使用方法）。

## 使用方法

### Claude Code

在 Claude Code 中打开项目文件夹，然后说：

```
帮我把这篇文章做成知识卡片：[粘贴文章内容]
```

或者指向本地文件：

```
把 "notes/my-article.md" 转为知识卡片
```

同样支持英文触发：

```
Make knowledge cards from this article: [paste text]
```

本技能处理用户粘贴的文本和本地 `.md` / `.txt` 文件。**不支持**抓取 URL、处理 PDF 或导出为 Anki 格式。

### OpenAI API

读取 agent 配置，传入 Chat Completions 接口：

```python
import openai, yaml

with open("skills/make-knowledge-cards/agents/openai.yaml") as f:
    config = yaml.safe_load(f)

response = openai.chat.completions.create(
    model=config["model"]["default"],          # "gpt-4o"
    messages=[
        {"role": "system", "content": config["system_prompt"]},
        {"role": "user", "content": f"## Source Text\n\n{article_text}"},
    ],
    temperature=config["parameters"]["temperature"],   # 0.3
    max_tokens=config["parameters"]["max_tokens"],     # 4096
)

print(response.choices[0].message.content)
```

兼容所有 OpenAI 兼容接口（LiteLLM、vLLM 等）。配置文件中列出的可选模型包括 `gpt-4.1`、`gpt-4.1-mini`、`claude-sonnet-5`、`claude-haiku-4-5`。

## 输入输出示例

### 输入

一段关于"像 Beatrix Potter 那样生活一天"的视频转录（节选）：

> Beatrix Potter 是《彼得兔》系列的作者，也是我最喜欢的历史人物之一。她在伦敦长大，但一直对自然世界着迷，酷爱湖区——她家每年都会去那里度假。后来她搬到了湖区，买下了大量土地，并捐赠给了国家信托基金，让这片土地得以永久保护。
>
> 我无法找到一份精确到每天的起居时间表，但通过阅读她的书信，大致还原了她的一天。（……）
>
> Beatrix Potter 自己写作并绘制插图，她画的水彩画精美绝伦，而且每种动物的解剖结构都准确无误。她一共创作了 23 部动物童话。（……）
>
> 尽管 Beatrix Potter 一直活到 1943 年，但她的大部分作品都写于 1902 年至 1913 年之间——这是她创作最高产的时期。（……）
>
> 她有一个著名的习惯：用写信的方式给孩子们讲故事。（……）她写道："我认为这就是《彼得兔》成功的秘诀——它是写给一个真实孩子的，而不是为了出版而'定制'给她的。"

### 输出

```
## 知识卡片：像 Beatrix Potter 那样生活一天

该文包含 6 个实质性知识点，以下是涵盖最重要内容的 6 张卡片。

### 卡片 1：Beatrix Potter 是土生土长的伦敦人，却成为湖区的守护者

**核心知识**：Beatrix Potter 在伦敦长大，却始终着迷于自然世界；她后来搬到湖区，
大量购置土地并捐给国家信托基金以保护这片土地。

**解释**：童年假期让她对湖区产生了终生的眷恋。后来她用书的版税收入购买地产，
并移交给国家信托基金，使湖区景观得以免于开发。她不仅是一位作家，还是一位
有实质影响力的自然保护主义者。

**自测**：Beatrix Potter 的保护工作超出了写作本身。她为保护湖区采取了什么具体行动？

---

### 卡片 2：我们对她的日常了解主要来自书信

**核心知识**：关于 Beatrix Potter 日常生活的大部分细节来自她的私人信件，
而非公开出版的日记。

**解释**：在爱德华时代，书信是远距离交流的主要方式。一封 1942 年的信中提到
她早餐吃麦片粥。这些信件是我们窥见她私人生活最直接的窗口。

**自测**：我们怎么知道 Beatrix Potter 早餐吃麦片粥，而不是猜测？

---

（……其余 4 张卡片）
```

### 遇到内容浅薄的文章时

如果你输入一篇重复、空洞的文章：

> "早起对身体好。晨练有益健康。早起能让你做更多事……"

输出会如实反映内容质量：

```
## 知识卡片：晨间习惯小贴士

该文仅包含 2 个实质性知识点——其余内容均为重复或缺乏细节的泛泛之谈。
以下是 2 张卡片。

### 卡片 1：清晨提供不受打扰的专注时间
（……）

### 卡片 2：结合晨练和早餐的晨间习惯被广泛推荐
（……）

*说明：原文存在大量重复，且缺乏支撑额外卡片所需的信息深度。
强行凑数量必然导致编造内容。*
```

## 项目结构

```
Firstskill/
├── README.md
└── skills/
    └── make-knowledge-cards/
        ├── SKILL.md              # 技能定义、提取规则、工作流程
        └── agents/
            └── openai.yaml       # OpenAI 兼容的 system prompt 与模型配置
```

| 文件 | 用途 |
|------|------|
| `SKILL.md` | Claude Code 技能的完整指令——5 条提取规则、分步工作流程、质量检查清单 |
| `agents/openai.yaml` | 自包含的 OpenAI API agent 配置——system prompt、推荐模型（`gpt-4o`、`gpt-4.1` 等）、temperature/max_tokens、输入输出 schema |

## 设计原则

以下规则已编码到技能的指令中，每次调用都会生效：

1. **只提取真正重要的**——一个观点只有当它能改变读者的认知时，才值得一张卡片
2. **一卡一点**——不同的观点拆开；同一个观点的不同表述合并
3. **删除重复**——定稿前扫一遍所有候选卡片，保留更强的，丢弃较弱的
4. **绝不编造**——每条结论必须能追溯到原文；不补背景、不填空白、不引入外部知识
5. **不凑数量**——目标 5~8 张，但浅薄的文章只有 2 个观点就只出 2 张

## 局限性

- **不支持网页抓取**——请粘贴文章内容或提供本地 `.md` / `.txt` 文件
- **不支持 PDF**——请先转换为 Markdown 或 TXT
- **不支持 Anki / 闪卡导出**——输出为 Markdown，不是 `.apkg` 文件
- **无图形界面**——仅支持终端（Claude Code）或 API（OpenAI）两种方式

## 许可证

MIT — 详见 [LICENSE](LICENSE)。
