# 模型价格变更报告 · 2026-12-14

## 价格 / 参数变动

- **gpt-5.6-sol（别名 gpt-5.6）** (`gpt-5.6-sol`)
  - 上下文 1,050,000 → 922,000（-12%）
- **gpt-5.6-terra** (`gpt-5.6-terra`)
  - 输入 $2.5 → $2（-20%）
  - 缓存输入 $0.25 → $0.2（-20%）
  - 输出 $15 → $12（-20%）
  - 上下文 1,050,000 → 922,000（-12%）
- **gpt-5.6-luna** (`gpt-5.6-luna`)
  - 输入 $1 → $0.2（-80%）
  - 缓存输入 $0.1 → $0.02（-80%）
  - 输出 $6 → $1.2（-80%）
  - 上下文 1,050,000 → 922,000（-12%）
- **gpt-5.4-mini** (`gpt-5.4-mini`)
  - 上下文 1,050,000 → 272,000（-74%）
- **gpt-5.4-nano** (`gpt-5.4-nano`)
  - 上下文 1,050,000 → 272,000（-74%）
- **Gemini 3.6 Flash** (`gemini/gemini-3.6-flash`)
  - 输入 $1.5 → $0.75（-50%）
  - 缓存输入 $0.15 → $0.075（-50%）
  - 输出 $7.5 → $3.75（-50%）
- **Claude Opus 4.1** (`claude-opus-4-1`)
  - 输入 $15 → —
  - 缓存输入 $1.5 → —
  - 输出 $75 → —
  - 上下文 200,000 → —
- **Claude Opus 4** (`claude-opus-4-20250514`)
  - 输入 $15 → —
  - 缓存输入 $1.5 → —
  - 输出 $75 → —
  - 上下文 200,000 → —
- **Claude Sonnet 4** (`claude-sonnet-4-20250514`)
  - 输入 $3 → —
  - 缓存输入 $0.3 → —
  - 输出 $15 → —
  - 上下文 1,000,000 → —
- **deepseek-v4-flash** (`deepseek-v4-flash`)
  - 输入 $0.14 → $0.3（+114%）
  - 缓存输入 $0.0028 → $0.006（+114%）
  - 输出 $0.28 → $1.2（+329%）
- **deepseek-v4-pro** (`deepseek-v4-pro`)
  - 输入 $0.435 → $1.32（+203%）
  - 缓存输入 $0.003625 → $0.044（+1114%）
  - 输出 $0.87 → $3.96（+355%）
- **grok-4.20-0309-reasoning** (`xai/grok-4.20-0309-reasoning`)
  - 输入 $2 → $1.25（-38%）
  - 输出 $6 → $2.5（-58%）
  - 上下文 2,000,000 → 1,000,000（-50%）
- **grok-4.20-0309-non-reasoning** (`xai/grok-4.20-beta-0309-non-reasoning`)
  - 输入 $2 → $1.25（-38%）
  - 输出 $6 → $2.5（-58%）
  - 上下文 2,000,000 → 1,000,000（-50%）
- **grok-4.20-multi-agent-0309** (`xai/grok-4.20-multi-agent-beta-0309`)
  - 输入 $2 → $1.25（-38%）
  - 输出 $6 → $2.5（-58%）
  - 上下文 2,000,000 → 1,000,000（-50%）

## 价格源出现未纳管的新模型

以下型号在源里有价，但 `config/models.yaml` 没登记，所以**不在表格里**。确认要收录就把对应行粘进 models.yaml：

- **claude-fable-5-1**：输入 $10 / 缓存 $0.25 / 输出 $50 / 上下文 1,000,000

  ```yaml
        - {key: claude-fable-5-1, primary: true, status: 待定}    # 源报 input $10 / cached $0.25 / output $50
  ```
- **claude-fable-5-2**：输入 $8 / 缓存 $0.2 / 输出 $40 / 上下文 1,000,000

  ```yaml
        - {key: claude-fable-5-2, primary: true, status: 待定}    # 源报 input $8 / cached $0.2 / output $40
  ```
- **claude-haiku-5-5**：输入 $0.1 / 缓存 $0.01 / 输出 $0.5 / 上下文 1,000,000

  ```yaml
        - {key: claude-haiku-5-5, primary: true, status: 待定}    # 源报 input $0.1 / cached $0.01 / output $0.5
  ```
- **claude-mythos**：输入 $10 / 缓存 $1 / 输出 $50 / 上下文 1,000,000

  ```yaml
        - {key: claude-mythos-preview, primary: true, status: 待定}    # 源报 input $10 / cached $1 / output $50
  ```
- **claude-mythos-5-1**：输入 $10 / 缓存 $0.25 / 输出 $50 / 上下文 1,000,000

  ```yaml
        - {key: claude-mythos-5-1, primary: true, status: 待定}    # 源报 input $10 / cached $0.25 / output $50
  ```
- **claude-mythos-5-2**：输入 $8 / 缓存 $0.2 / 输出 $40 / 上下文 1,000,000

  ```yaml
        - {key: claude-mythos-5-2, primary: true, status: 待定}    # 源报 input $8 / cached $0.2 / output $40
  ```
- **claude-opus-5-5**：输入 $4 / 缓存 $0.2 / 输出 $20 / 上下文 1,000,000

  ```yaml
        - {key: claude-opus-5-5, primary: true, status: 待定}    # 源报 input $4 / cached $0.2 / output $20
  ```
- **claude-sonnet-5-5**：输入 $2 / 缓存 $0.1 / 输出 $10 / 上下文 1,000,000

  ```yaml
        - {key: claude-sonnet-5-5, primary: true, status: 待定}    # 源报 input $2 / cached $0.1 / output $10
  ```
- **deepseek-flash**（同族还有 deepseek/deepseek-flash）：输入 $0.3 / 缓存 $0.006 / 输出 $1.2 / 上下文 1,000,000

  ```yaml
        - {key: deepseek-flash, primary: true, status: 待定}    # 源报 input $0.3 / cached $0.006 / output $1.2
  ```
- **gemini-3.7-flash**：输入 $0.75 / 缓存 $0.075 / 输出 $3.75 / 上下文 1,048,576

  ```yaml
        - {key: gemini/gemini-3.7-flash, primary: true, status: 待定}    # 源报 input $0.75 / cached $0.075 / output $3.75
  ```
- **gemini-3.8-flash**：输入 $0.75 / 缓存 $0.075 / 输出 $3.75 / 上下文 1,048,576

  ```yaml
        - {key: gemini/gemini-3.8-flash, primary: true, status: 待定}    # 源报 input $0.75 / cached $0.075 / output $3.75
  ```
- **gemini-4-argon**：输入 $4 / 缓存 $0.2 / 输出 $20 / 上下文 1,048,576

  ```yaml
        - {key: gemini/gemini-4-argon, primary: true, status: 待定}    # 源报 input $4 / cached $0.2 / output $20
  ```
- **gemini-4-carbon**：输入 $4 / 缓存 $0.2 / 输出 $20 / 上下文 1,048,576

  ```yaml
        - {key: gemini/gemini-4-carbon, primary: true, status: 待定}    # 源报 input $4 / cached $0.2 / output $20
  ```
- **gemini-4-hydrogen**：输入 $1.5 / 缓存 $0.075 / 输出 $7.5 / 上下文 1,048,576

  ```yaml
        - {key: gemini/gemini-4-hydrogen, primary: true, status: 待定}    # 源报 input $1.5 / cached $0.075 / output $7.5
  ```
- **gemini-4-neon**：输入 $3 / 缓存 $0.15 / 输出 $15 / 上下文 1,048,576

  ```yaml
        - {key: gemini/gemini-4-neon, primary: true, status: 待定}    # 源报 input $3 / cached $0.15 / output $15
  ```
- **genie-4**：输入 $1.5 / 缓存 — / 输出 $9 / 上下文 1,048,576

  ```yaml
        - {key: gemini/genie-4, primary: true, status: 待定}    # 源报 input $1.5 / cached — / output $9
  ```
- **gpt-5.5-cyber**（同族还有 gpt-5.5-cyber-preview）：输入 $12.5 / 缓存 $1.25 / 输出 $75 / 上下文 —

  ```yaml
        - {key: gpt-5.5-cyber, primary: true, status: 待定}    # 源报 input $12.5 / cached $1.25 / output $75
  ```
- **gpt-5.6-cyber**：输入 $12.5 / 缓存 $1.25 / 输出 $75 / 上下文 272,000

  ```yaml
        - {key: gpt-5.6-cyber, primary: true, status: 待定}    # 源报 input $12.5 / cached $1.25 / output $75
  ```
- **gpt-6-astra**：输入 $10 / 缓存 $1 / 输出 $50 / 上下文 922,000

  ```yaml
        - {key: gpt-6-astra, primary: true, status: 待定}    # 源报 input $10 / cached $1 / output $50
  ```
- **gpt-6-astra-healthcare**：输入 $10 / 缓存 $1 / 输出 $50 / 上下文 922,000

  ```yaml
        - {key: gpt-6-astra-healthcare, primary: true, status: 待定}    # 源报 input $10 / cached $1 / output $50
  ```
- **gpt-6-astra-law**：输入 $10 / 缓存 $1 / 输出 $50 / 上下文 922,000

  ```yaml
        - {key: gpt-6-astra-law, primary: true, status: 待定}    # 源报 input $10 / cached $1 / output $50
  ```
- **gpt-6-cyber**：输入 $20 / 缓存 $2 / 输出 $100 / 上下文 922,000

  ```yaml
        - {key: gpt-6-cyber, primary: true, status: 待定}    # 源报 input $20 / cached $2 / output $100
  ```
- **gpt-6-luna**：输入 $0.1 / 缓存 $0.01 / 输出 $0.5 / 上下文 922,000

  ```yaml
        - {key: gpt-6-luna, primary: true, status: 待定}    # 源报 input $0.1 / cached $0.01 / output $0.5
  ```
- **gpt-6-rosalind**：输入 $10 / 缓存 $1 / 输出 $50 / 上下文 922,000

  ```yaml
        - {key: gpt-6-rosalind, primary: true, status: 待定}    # 源报 input $10 / cached $1 / output $50
  ```
- **gpt-6-sol**：输入 $2 / 缓存 $0.2 / 输出 $10 / 上下文 922,000

  ```yaml
        - {key: gpt-6-sol, primary: true, status: 待定}    # 源报 input $2 / cached $0.2 / output $10
  ```
- **gpt-6.1-sol**：输入 $2 / 缓存 $0.1 / 输出 $10 / 上下文 922,000

  ```yaml
        - {key: gpt-6.1-sol, primary: true, status: 待定}    # 源报 input $2 / cached $0.1 / output $10
  ```
- **gpt-6.1-sol-healthcare**：输入 $2 / 缓存 $0.1 / 输出 $10 / 上下文 922,000

  ```yaml
        - {key: gpt-6.1-sol-healthcare, primary: true, status: 待定}    # 源报 input $2 / cached $0.1 / output $10
  ```
- **gpt-6.1-terra**：输入 $1 / 缓存 $0.05 / 输出 $5 / 上下文 922,000

  ```yaml
        - {key: gpt-6.1-terra, primary: true, status: 待定}    # 源报 input $1 / cached $0.05 / output $5
  ```
- **gpt-6.2-astra**：输入 $8 / 缓存 $0.4 / 输出 $40 / 上下文 922,000

  ```yaml
        - {key: gpt-6.2-astra, primary: true, status: 待定}    # 源报 input $8 / cached $0.4 / output $40
  ```
- **gpt-6.2-astra-healthcare**：输入 $8 / 缓存 $0.4 / 输出 $40 / 上下文 922,000

  ```yaml
        - {key: gpt-6.2-astra-healthcare, primary: true, status: 待定}    # 源报 input $8 / cached $0.4 / output $40
  ```
- **gpt-6.2-astra-law**：输入 $8 / 缓存 $0.4 / 输出 $40 / 上下文 922,000

  ```yaml
        - {key: gpt-6.2-astra-law, primary: true, status: 待定}    # 源报 input $8 / cached $0.4 / output $40
  ```
- **gpt-6.2-sol**：输入 $2 / 缓存 $0.1 / 输出 $10 / 上下文 922,000

  ```yaml
        - {key: gpt-6.2-sol, primary: true, status: 待定}    # 源报 input $2 / cached $0.1 / output $10
  ```
- **gpt-6.2-sol-healthcare**：输入 $2 / 缓存 $0.1 / 输出 $10 / 上下文 922,000

  ```yaml
        - {key: gpt-6.2-sol-healthcare, primary: true, status: 待定}    # 源报 input $2 / cached $0.1 / output $10
  ```
- **gpt-6.3-astra**：输入 $8 / 缓存 $0.4 / 输出 $40 / 上下文 922,000

  ```yaml
        - {key: gpt-6.3-astra, primary: true, status: 待定}    # 源报 input $8 / cached $0.4 / output $40
  ```
- **gpt-rosalind-discovery**：输入 $5 / 缓存 $0.5 / 输出 $25 / 上下文 —

  ```yaml
        - {key: gpt-rosalind-discovery, primary: true, status: 待定}    # 源报 input $5 / cached $0.5 / output $25
  ```
- **gpt-rosalind-research**：输入 $5 / 缓存 $0.5 / 输出 $25 / 上下文 —

  ```yaml
        - {key: gpt-rosalind-research, primary: true, status: 待定}    # 源报 input $5 / cached $0.5 / output $25
  ```
- **grok-4.20**（同族还有 xai/grok-4.20-0309, xai/grok-4.20-beta, xai/grok-4.20-beta-0309）：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-experimental**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-experimental-beta-0304, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-experimental-0304-non-reasoning**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-experimental-beta-0304-non-reasoning, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-experimental-0304-reasoning**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-experimental-beta-0304-reasoning, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-latest-non-reasoning**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-beta-latest-non-reasoning, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-latest-reasoning**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-beta-latest-reasoning, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-multi-agent-experimental**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-multi-agent-experimental-beta-0304, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-non-reasoning**（同族还有 xai/grok-4.20-non-reasoning）：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-beta-non-reasoning, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-non-reasoning-gv2**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-non-reasoning-gv2, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-reasoning**（同族还有 xai/grok-4.20-reasoning）：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-beta-reasoning, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.20-reasoning-gv2**：输入 $1.25 / 缓存 $0.2 / 输出 $2.5 / 上下文 1,000,000

  ```yaml
        - {key: xai/grok-4.20-reasoning-gv2, primary: true, status: 待定}    # 源报 input $1.25 / cached $0.2 / output $2.5
  ```
- **grok-4.6**：输入 $2 / 缓存 $0.5 / 输出 $6 / 上下文 500,000

  ```yaml
        - {key: xai/grok-4.6, primary: true, status: 待定}    # 源报 input $2 / cached $0.5 / output $6
  ```
- **grok-4.7**：输入 $2 / 缓存 $0.5 / 输出 $6 / 上下文 500,000

  ```yaml
        - {key: xai/grok-4.7, primary: true, status: 待定}    # 源报 input $2 / cached $0.5 / output $6
  ```

## 未纳管条目从价格源消失

这些本来就不在表格里，只是顺手告诉你源那边删了：

- `claude-3-7-sonnet-20250219`
- `claude-3-haiku-20240307`
- `claude-3-opus-20240229`
- `gemini/gemini-2.0-flash-001`
- `gemini/gemini-2.0-flash-lite`
- `gemini/gemini-2.0-flash-lite-001`
- `xai/grok-2`
- `xai/grok-2-1212`
- `xai/grok-3-fast-beta`
- `xai/grok-3-mini`
- `xai/grok-3-mini-beta`
- `xai/grok-3-mini-fast`
- `xai/grok-3-mini-fast-beta`
- `xai/grok-4-1-fast`
- `xai/grok-4-1-fast-non-reasoning`
- `xai/grok-4-fast-non-reasoning`
- `xai/grok-4-fast-reasoning`
- `xai/grok-beta`

## ⚠ 已过下线日期，仍留在表格里

你在 `status` 里标的日期已经到了，调用大概已经报错。确认后把这几行从 `models.yaml` 挪进 `retired.yaml`：

- **gpt-4.1-nano** (`gpt-4.1-nano`)：2026-10-23，已过 52 天
- **o4-mini** (`o4-mini`)：2026-10-23，已过 52 天
- **o3-mini** (`o3-mini`)：2026-10-23，已过 52 天
- **o1** (`o1`)：2026-10-23，已过 52 天
- **o1-pro** (`o1-pro`)：2026-10-23，已过 52 天
- **gpt-4-turbo** (`gpt-4-turbo`)：2026-10-23，已过 52 天
- **gpt-4** (`gpt-4`)：2026-10-23，已过 52 天
- **gpt-3.5-turbo** (`gpt-3.5-turbo`)：2026-10-23，已过 52 天
- **gpt-5** (`gpt-5`)：2026-12-11，已过 3 天
- **gpt-5-mini** (`gpt-5-mini`)：2026-12-11，已过 3 天
- **gpt-5-nano** (`gpt-5-nano`)：2026-12-11，已过 3 天
- **gpt-5-pro** (`gpt-5-pro`)：2026-12-11，已过 3 天
- **o3** (`o3`)：2026-12-11，已过 3 天
- **o3-pro** (`o3-pro`)：2026-12-11，已过 3 天

价格源标了下线日期、但你的 `status` 里没写——两边对不上，得你判断谁对：

- **Claude Haiku 3.5** (`vertex_ai/claude-3-5-haiku`)：源说 2026-07-05 下线（已过 162 天），你标的是「仅 Bedrock / Google Cloud」
- **deepseek-v4-flash** (`deepseek-v4-flash`)：源说 2026-09-10 下线（已过 95 天），你标的是「现役主力」
- **grok-build-0.1** (`xai/grok-build-0.1`)：源说 2026-11-19 下线（已过 25 天），你标的是「现役（编程）」
- **Claude Sonnet 4.5** (`claude-sonnet-4-5`)：源说 2026-11-30 下线（已过 14 天），你标的是「可调用」
- **Gemini 2.5 Pro** (`gemini/gemini-2.5-pro`)：源说 2026-12-01 下线（已过 13 天），你标的是「可调用（老一代）」
- **Gemini 2.5 Flash** (`gemini/gemini-2.5-flash`)：源说 2026-12-01 下线（已过 13 天），你标的是「可调用（老一代）」

两种处理方式：源是对的 → 挪进 `retired.yaml`；源是错的（它对下线日期覆盖得不全，也会写错）→ 在那行加 `expired_ok: true` 永久静音。

## 下线倒计时（60 天内）

- **gpt-4.1** (`gpt-4.1`)：2027-01-14，还有 31 天（据源）
- **gpt-4.1-mini** (`gpt-4.1-mini`)：2027-01-14，还有 31 天（据源）
- **gpt-4o** (`gpt-4o`)：2027-01-14，还有 31 天（据源）
- **gpt-4o-mini** (`gpt-4o-mini`)：2027-01-14，还有 31 天（据源）
- **Claude Opus 4.5** (`claude-opus-4-5`)：2027-01-22，还有 39 天（据源）

## 价格源新标注了下线日期

- `gpt-5.4-nano`：2027-04-01
- `gpt-5.3-codex`：2027-04-01
- `gpt-5.1`：2027-04-01
- `gpt-4.1`：2027-01-14
- `gpt-4.1-mini`：2027-01-14
- `gpt-4o`：2027-01-14
- `gpt-4o-mini`：2027-01-14
- `gpt-4.1-nano`：2026-10-23
- `o4-mini`：2026-10-23
- `o3-mini`：2026-10-23
- `o1`：2026-10-23
- `o1-pro`：2026-10-23
- `gpt-4-turbo`：2026-10-23
- `gpt-4`：2026-10-23
- `gpt-3.5-turbo`：2026-10-23
- `gpt-5`：2026-12-11
- `gpt-5-mini`：2026-12-11
- `gpt-5-nano`：2026-12-11
- `gpt-5-pro`：2026-12-11
- `o3`：2026-12-11
- `o3-pro`：2026-12-11
- `gemini/gemini-3.1-flash-lite`：2027-05-07
- `gemini/gemini-2.5-pro`：2026-12-01
- `gemini/gemini-2.5-flash`：2026-12-01
- `claude-opus-4-5`：2027-01-22
- `claude-sonnet-4-5`：2026-11-30
- `vertex_ai/claude-3-5-haiku`：2026-07-05
- `deepseek-v4-flash`：2026-09-10
- `xai/grok-build-0.1`：2026-11-19

## 主源改了口径（表格数字未变）

这些字段你在 models.yaml 里锁定过，所以表格不受影响。但主源那边的值动了——如果它已经跟官网一致，覆盖就可以撤掉了：

- **grok-4.5** (`xai/grok-4.5`)
  - 源报缓存输入 $0.5 → $0.3

## 校验源（OpenRouter）改价了

主源还没动。可能是官网真改价了、OpenRouter 先反映出来，也可能只是它自己在打折——值得核对一眼官网：

- **gpt-5.6-terra** (`gpt-5.6-terra`)
  - 输入 $1.25 → $2
  - 缓存输入 $0.125 → $0.2
  - 输出 $7.5 → $12
- **gpt-5.6-luna** (`gpt-5.6-luna`)
  - 输入 $0.5 → $0.2
  - 缓存输入 $0.05 → $0.02
  - 输出 $3 → $1.2
- **gpt-4.1-nano** (`gpt-4.1-nano`)
  - 缓存输入 $0.025 → $0.03
- **gpt-5-mini** (`gpt-5-mini`)
  - 缓存输入 $0.025 → $0.03
- **gpt-5-nano** (`gpt-5-nano`)
  - 缓存输入 $0.005 → $0.01
- **Gemini 3.6 Flash** (`gemini/gemini-3.6-flash`)
  - 输入 $1.5 → $0.75
  - 缓存输入 $0.15 → $0.075
  - 输出 $7.5 → $3.75
- **deepseek-v4-flash** (`deepseek-v4-flash`)
  - 输入 $0.14 → $0.09
  - 缓存输入 $0.028 → $0.018
  - 输出 $0.28 → $0.18
- **deepseek-v4-pro** (`deepseek-v4-pro`)
  - 输入 $0.435 → $0.77585
  - 缓存输入 $0.003625 → $0.2
  - 输出 $0.87 → $1.5863

## 官方页面内容有变动

价格源不一定同步了，建议点开看一眼有没有新的下线公告或分档规则：

- https://developers.openai.com/api/docs/pricing
- https://developers.openai.com/api/docs/deprecations
- https://ai.google.dev/gemini-api/docs/pricing
- https://platform.claude.com/docs/en/about-claude/pricing
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://api-docs.deepseek.com/quick_start/pricing
- https://docs.x.ai/developers/pricing

## 需要人工判断

- ⚠ `claude-opus-4-1` 在价格源中查不到——可能已被移除或改名，需人工确认
- ⚠ `claude-opus-4-20250514` 在价格源中查不到——可能已被移除或改名，需人工确认
- ⚠ `claude-sonnet-4-20250514` 在价格源中查不到——可能已被移除或改名，需人工确认

## 仅供参考（持续状态，无需处理）

- ℹ `vertex_ai/claude-3-5-haiku` 的 input：配置里锁定为 0.8，价格源报 1.0（已按配置输出，如源已修正请更新 models.yaml）
- ℹ `vertex_ai/claude-3-5-haiku` 的 output：配置里锁定为 4.0，价格源报 5.0（已按配置输出，如源已修正请更新 models.yaml）
- ℹ `deepseek-v4-flash` 的 input 两源不一致：主源 0.3 vs OpenRouter 0.09，建议核对官网
- ℹ `deepseek-v4-flash` 的 output 两源不一致：主源 1.2 vs OpenRouter 0.18，建议核对官网
- ℹ `deepseek-v4-pro` 的 input 两源不一致：主源 1.32 vs OpenRouter 0.77585，建议核对官网
- ℹ `deepseek-v4-pro` 的 output 两源不一致：主源 3.96 vs OpenRouter 1.5863，建议核对官网

---
确认无误后，把新的 `data/baseline.json` 和 xlsx 合入即可；
如果发现价格源报错，请改 `config/models.yaml` 里对应模型的覆盖值。