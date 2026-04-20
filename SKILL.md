---
name: apifox-openapi-sync
description: >-
  Sync OpenAPI JSON to Apifox after Spring REST changes. After successful import,
  delete docs/ and scripts/ per team policy (keep .env and this Skill). Step-by-step
  from zero: Apifox token, .env, one import command. No Cursor plugins. Examples
  need not become Apifox test cases.
---

# Apifox：接口完成后同步文档与示例

## 本 Skill 需要你准备什么（Cursor 侧）

- **不必安装任何 Cursor 插件**。本 Skill 在 `.cursor/skills/` 下，打开本仓库即可用。
- **必须准备**：Apifox 账号、本机**能打开终端**（或用手动导入）。
- **团队约定（重要）**：每次完成 **Apifox 导入且确认成功后**，删除仓库中的 **`docs/api/`** 与 **`scripts/`** 目录（见下文「导入成功后的清理」）。因此工作区里**可能暂时没有**这两目录，属正常；下次同步前需**重新生成** OpenAPI 与导入脚本。
- **已有文件**：`.env.example`（模板）、`scripts/apifox_import.py`、`scripts/apifox_import.cmd`（Windows）。

---

## 导入成功后的清理（必做）

在终端已出现 **`✅ 导入完成`**，并在 Apifox 中**确认接口已出现**之后：

1. **删除目录**（在仓库根目录执行，路径按系统调整）。若 `docs/` 下还有**非本流程**的文档，可只删 **`docs/api`** 与整个 **`scripts`**，避免误删其它说明文档。
   - **macOS / Linux（整目录）**：`rm -rf docs scripts`
   - **仅 OpenAPI 子目录**：`rm -rf docs/api scripts`
   - **Windows cmd**：`rmdir /s /q docs` 与 `rmdir /s /q scripts`（或只删 `docs\api`）
   - **Windows PowerShell**：`Remove-Item -Recurse -Force docs, scripts`

2. **不要删除**：根目录 **`.env`**、**`.env.example`**、**`.cursor/skills/`**（含本 Skill）。`.env` 仍用于下次导入。

3. **含义**：OpenAPI 与导入脚本视为**一次性同步介质**；**权威文档在 Apifox**。若需留档，请先在 Apifox 导出或在删除前自行备份。

4. **Agent**：在导入命令成功、用户无异议时，**主动执行上述删除**（或提示用户执行），并说明下次需重新创建 `docs/api/*.json` 与 `scripts/apifox_import.py`（可由 Agent 按本 Skill 再生成）。

---

## 从零开始：一次配好就能跑（按系统只跟一条线）

若本地**没有** `scripts/`（上次已清理）：先让 Agent **按本 Skill 与 Controller 重新生成** `docs/api/*.json` 与 `scripts/apifox_import.py`，再执行导入与清理。

### 第 1 步：确认你在「仓库根目录」

根目录指：**含有 `pom.xml`（或 `.git`）的那一层**。若仍存在 `scripts`，`ls` / `dir` 应能看到；若已删除则无妨。

### 第 2 步：在 Apifox 里拿「令牌」和「项目 ID」

1. 打开 [Apifox](https://apifox.com) 并登录。
2. 进入**目标项目**。
3. **项目设置 → 开放 API** → 创建**访问令牌**并保存。
4. 记录**项目 ID**（URL 或设置中的数字）。

### 第 3 步：在本机创建 `.env`（与 `pom.xml` 同级）

1. 复制 **`.env.example`** 为 **`.env`**（勿命名为 `.env.txt`）。
   ```bash
   cp .env.example .env   # macOS/Linux
   copy .env.example .env # Windows
   ```
2. 填写：
   ```env
   APIFOX_TOKEN=粘贴你的令牌
   APIFOX_PROJECT_ID=粘贴项目数字ID
   ```
3. 保存为 **UTF-8**。

### 第 4 步：执行导入（需已存在 `scripts` 与待导入的 `docs/api/*.json`）

**A. Windows 10 / 11（不装 Python）**

```bat
scripts\apifox_import.cmd docs\api\你的文件.json
```

若脚本不存在，先恢复 `scripts`（见上文「清理」说明）。

**B. macOS / Linux**

```bash
python3 scripts/apifox_import.py docs/api/你的文件.json
```

**C. Linux** 同 B。

### 第 5 步：怎样算成功

终端出现 **`✅ 导入完成`** 与 `counters` 即成功；再到 Apifox 刷新确认。

### 第 6 步：清理

按上文 **「导入成功后的清理」** 删除 **`docs/`** 与 **`scripts/`**。

---

## 常见失败（小白自查）

| 现象 | 处理 |
|------|------|
| 没有 `scripts` 或 `docs/api` | 上次已按约定删除；让 Agent 重新生成 OpenAPI JSON 与导入脚本 |
| 未设置 `APIFOX_TOKEN` / `APIFOX_PROJECT_ID` | 复制 `.env.example` 为 `.env` 并填写 |
| `python3` 不可用（Windows） | 用 `scripts\apifox_import.cmd` 或安装 Python |
| 找不到文件 | 确认当前目录为根目录（含 `pom.xml`），路径是否正确 |
| 不想敲命令 | Apifox **导入 → 上传 OpenAPI 文件**，然后仍可删除本地 `docs/api/` |

---

## 完全不使用命令行（备选）

1. Apifox **导入 → OpenAPI**，选择本地的 `docs/api/*.json`。
2. 确认成功后，若需遵守本 Skill，**删除本地 `docs/`**（及不再需要的 `scripts/`）。

---

## 其它运行方式（有基础再用）

- **Windows CMD（无 Python）**：`scripts\apifox_import.cmd docs\api\你的文件.json`
- **macOS / Linux**：`python3 scripts/apifox_import.py docs/api/你的文件.json`
- 现有脚本：`apifox_import.py`、`apifox_import.cmd`（PowerShell 用户可直接运行 `.py` 或手动调用 API）。

---

## 目标

把 Controller 同步为 Apifox 可调试接口与 **example**；**业务断言测试**在 Apifox 另配。导入后的示例**不必**存为 Apifox「用例」。

## 工作流（Agent 按顺序执行）

1. **生成 OpenAPI JSON**：读取 Controller、Query/Cmd/VO、`Result<T>`，手写 OpenAPI JSON 到 `docs/api/{Controller}-api.json`（参考现有示例格式）。
2. **确认导入脚本存在**：`scripts/apifox_import.py`（macOS/Linux）或 `scripts/apifox_import.cmd`（Windows）。若不存在，按本 Skill 重新创建。
3. **执行导入**：确认 `.env` 已配置，运行导入命令至成功。
4. **清理**：**删除** `docs/api/` 与 `scripts/`（遵守「导入成功后的清理」）。
5. **勿删**：`.env`、`.env.example`、`.cursor/skills/`。

## Apifox 开放 API（易错点）

- 地址：**`https://api.apifox.com/v1/projects/{projectId}/import-openapi`**（**`/v1/`**，非 `/api/v1/`）。

## OpenAPI「示例」与 Apifox

| OpenAPI | Apifox |
|--------|--------|
| `example` | 接口下**示例**，便于调试与文档 |

不必再**保存为用例**才算完成。

## 检查清单

- [ ] 导入成功后再删 `docs`、`scripts`。
- [ ] `Result`：`msg`、成功 `code == 0`。

## 进阶（可选）

- Springdoc 导出合并；CI 注入令牌调用脚本（流水线是否删除 `docs/scripts` 由团队定）。

## Agent 协助小白时的规则

- 默认可能**无** `docs/`、`scripts/`：先**生成**再导入，再**删除**。
- 导入成功后**按约定删除** `docs` 与 `scripts`，并提醒下次需重建。
- **不要**删 `.env`、`.cursor/skills/`。
- **不要求**把示例存为 Apifox「用例」。
- Cursor **无需装插件**。
