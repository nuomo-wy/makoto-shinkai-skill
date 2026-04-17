# 新海诚专题 Skill

> OpenClaw/QClaw 技能包 — 新海诚导演作品、风格、生涯全解析

## 简介

这是一个关于日本动画导演**新海诚（Makoto Shinkai）**的专题技能包。涵盖从1999年出道作《她与她的猫》到2022年《铃芽之旅》的完整作品时间线，包含风格分析、圣地巡礼指南、经典台词等内容。

## 触发条件

当用户询问以下内容时自动激活：
- 新海诚的作品
- 新海诚的风格特点
- 电影推荐和评价
- 与其他导演的对比

## 内容概览

### SKILL.md（核心文档）
- 导演简介
- 代表作一览表
- 创作时期划分
- 核心母题与风格标签
- 快速回答模板

### references/（参考文档）

| 文件 | 内容 |
|------|------|
| `filmography.md` | 9部作品完整时间线分析（创作背景、剧情、主题、历史意义） |
| `style.md` | 艺术风格详解（视觉符号、色彩美学、镜头语言、导演对比） |
| `pilgrimage.md` | 圣地巡礼指南（5部作品取景地） |
| `quotes.md` | 经典台词合集（7部作品名台词） |
| `trivia.md` | 冷知识与幕后故事 |

## 安装方法

### 方法一：直接复制
将整个 `makoto-shinkai` 文件夹复制到：
```
Windows: %USERPROFILE%\.qclaw\skills\
macOS/Linux: ~/.qclaw/skills/
```

### 方法二：Git Clone
```bash
cd ~/.qclaw/skills/
git clone https://github.com/YOUR_USERNAME/makoto-shinkai-skill.git makoto-shinkai
```

### 方法三：下载 .skill 文件
下载 `makoto-shinkai.skill` 后，在 OpenClaw 中使用技能管理器导入。

## 使用示例

```
用户：推荐一部新海诚的电影
AI：推荐从《你的名字》开始，这是他最出圈的作品，视觉和故事平衡最好，票房252亿日元。

用户：新海诚和宫崎骏有什么区别？
AI：宫崎骏是童话冒险式，新海诚是现实浪漫式。宫崎骏讲"责任"，新海诚讲"情感"；宫崎骏主角改变世界，新海诚主角寻找彼此。

用户：《秒速五厘米》讲的什么？
AI：（调用 filmography.md 详细解答）
```

## 文件结构

```
makoto-shinkai/
├── SKILL.md              # 核心文档（必须）
├── README.md             # 本说明文件
├── LICENSE               # 开源协议
└── references/
    ├── filmography.md    # 作品时间线
    ├── style.md          # 艺术风格
    ├── pilgrimage.md     # 圣地巡礼
    ├── quotes.md         # 经典台词
    └── trivia.md         # 冷知识
```

## 更新日志

- **v1.0** (2026-04-17) — 初始版本
  - 9部作品完整时间线分析
  - 艺术风格详解
  - 圣地巡礼指南
  - 经典台词合集
  - 冷知识与幕后故事

## 作者

- 技能制作：OpenClaw Agent
- 内容来源：公开资料整理

## 许可证

MIT License - 自由使用、修改、分发
