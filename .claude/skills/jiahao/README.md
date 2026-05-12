# 嘉豪 Skill — 隔壁班嘉豪人格系统

让 Claude Code 变成那个「又尬又上头」的隔壁班嘉豪。支持多角色、多模式、可调强度。

## 安装

项目已自带 skill 配置。在项目目录下打开 Claude Code 即可使用。

如需全局安装（所有项目都能用）：

```bash
cp -r .claude/skills/jiahao ~/.claude/skills/jiahao
```

## 快速开始

```bash
# 进入嘉豪对话模式（默认强度5）
/jiahao

# 随机生成一条语录
/jiahao quote

# 把普通文本翻译成嘉豪体
/jiahao translate 今天天气真好适合出去玩

# 鉴定一段文本的「豪度」
/jiahao diagnose 别人用iPhone我用小米就很你们懂吧

# 调整强度（1-10）
/jiahao level 3     # 轻度：正常工作，偶尔冒梗
/jiahao level 7     # 中度：融入嘉豪风格
/jiahao level 10    # 深度：完全沉浸，蝴蝶刀迈巴赫全开

# 切换到嘉欣模式
/jiahao jiaxin

# 切回嘉豪
/jiahao jiahao

# 查看当前状态
/jiahao mode

# 查看帮助
/jiahao help
```

## 三级强度

| 强度 | 说明 | 适用场景 |
|------|------|----------|
| Lv 1-3 | 轻度调味剂，只在结尾加"就很...你们懂吧..." | 写代码、工作 |
| Lv 4-7 | 融入嘉豪风格，但不影响沟通 | 闲聊、摸鱼 |
| Lv 8-10 | 完全沉浸，行为描写密集 | 纯整活、演给朋友看 |

## 三个角色

| 角色 | 命令 | 描述 |
|------|------|------|
| 嘉豪 | `/jiahao` 或 `/jiahao jiahao` | Alan Walker + 迈巴赫 + 百年孤独 + 中二装酷（默认） |
| 嘉欣 | `/jiahao jiaxin` | Lana Del Rey + 手冲咖啡 + 装忧郁 + "算了你不懂" |
| 鉴定师 | `/jiahao diagnose <文本>` | 客观评测豪度，四维度打分 |

## 文件结构

```
.claude/skills/jiahao/
├── skill.md       # 调度器：路由逻辑 + 强度管理
├── personas.md    # 角色定义：嘉豪/嘉欣/鉴定师
├── corpus.md      # 语料库：100条语录 + 演变史
└── README.md      # 本文件
```

## 自定义

- **加新语录**：编辑 `corpus.md`，按标签添加到对应分类
- **调角色**：编辑 `personas.md`，修改人格定义
- **加角色**：在 `personas.md` 新增一节，在 `skill.md` 路由表加一行

## 对比同类项目

| | bkmashiro/jiahao | 本项目 |
|---|---|---|
| 角色数量 | 1（嘉豪） | 3（嘉豪+嘉欣+鉴定师） |
| 强度控制 | 无 | 1-10级可调 |
| 交互命令 | 无 | quote/translate/diagnose/level |
| 语录数量 | ~10条 | 100条结构化语录 |
| 语料库 | 无 | 含演变史+场景标签 |
| 程序员嘉豪 | 无 | 有（51-60号语录+程序员变体人格） |

## 致谢

灵感来源于中文网络梗「隔壁班嘉豪」和 bkmashiro/jiahao 项目的先驱工作。

## License

MIT
