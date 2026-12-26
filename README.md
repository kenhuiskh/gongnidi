# 港呢啲 gongnidi

將 AI 寫嘅廣東話，改到似香港人平時講嘢。

> An agent skill that rewrites stiff, AI-sounding Cantonese into natural spoken Hong Kong Cantonese, without changing the meaning.

標準得一個：**讀出聲，香港人會唔會咁講？**

| 改之前 | 改之後 |
|---|---|
| 我抄送你 | 我 cc 埋你 |
| 守住 release | 睇實個 release |

- 唔改原意，數字、人名、條件照舊
- 本身順嘅句子唔郁，唔會夾硬加俚語
- 故事旁白、角色對白、介面文字、AI prompt 都用得

## 安裝

### 一個指令裝晒

要有 Node.js：

```sh
npx skills add kenhuiskh/gongnidi -g
```

跟住揀你用開嘅工具。想直接指定都得：

```sh
npx skills add kenhuiskh/gongnidi -g -y -a claude-code codex antigravity-cli opencode
```

Oh My Pi 唔喺個名單度，請用下面嘅方法裝。

### 用 git 裝

**Claude Code**

```sh
git clone https://github.com/kenhuiskh/gongnidi.git ~/.claude/skills/gongnidi
```

**Codex、Antigravity CLI（agy）、OpenCode、Oh My Pi（omp）、Pi、Cursor、GitHub Copilot**

呢幾個都會讀 `~/.agents/skills`，裝一次就夠：

```sh
git clone https://github.com/kenhuiskh/gongnidi.git ~/.agents/skills/gongnidi
```

**其他工具**：支援 `SKILL.md` 嘅，就 clone 去佢個 skills 資料夾，資料夾名要叫 `gongnidi`。

淨係想喺一個 project 用，就將 `~/` 換做 project 嘅資料夾。裝完見唔到，就重開個工具。

### 更新

用 `npx` 裝嘅：

```sh
npx skills update gongnidi -g
```

用 git 裝嘅，喺個 skill 資料夾行 `git pull`。

## 點用

直接講就得：

```text
呢段廣東話太似 AI，幫我改順佢：……
```

想指明用呢個 skill：

| 工具 | 指令 |
|---|---|
| Claude Code、Antigravity CLI | `/gongnidi` |
| Codex | `$gongnidi` |
| Oh My Pi、Pi | `/skill:gongnidi` |
| 其他 | 喺 prompt 講「用 gongnidi」 |

呢個 skill 淨係處理口語。想改香港書面語（的、是、沒有），就用 [humanizer-zh-hk](https://github.com/kenhuiskh/humanizer-zh-hk)。

完整規則喺 [SKILL.md](SKILL.md)。

## 授權

[MIT](LICENSE)
