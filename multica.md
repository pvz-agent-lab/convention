# 项目如何用 Multica 跟踪任务

以下为 **PvZ Agent Lab**（`pvz-agent-lab`）的项目协作约定（非 Multica 平台强制规则）。按此约定，一个工作区（Workspace）只承载一个大项目，名称体现其范围。`pvz-agent-lab` 工作区统筹整个组织的事务，包括各仓库的开发和非代码工作。

**进度只在 Multica 工单中更新**（单号如 `PVZ-5`、`PVZ-18`）。[设计文档](https://github.com/pvz-agent-lab/design)记录系统行为、设计理由和[验收标准](https://github.com/pvz-agent-lab/design/blob/main/acceptance.md)。工单引用这些依据，记录本次范围、负责人和验收结果。

- **内部需求**只在 Multica 建单。草稿先不指派，范围和验收条件定稿后再派工。换人时在原单留下改动链接、验证结果和下一步。
- **外部反馈**留在 GitHub。维护者给开放的 Issue 打上 `multica` 标签后才转入 Multica 跟踪。自动导入启用前，按原帖链接和数字 ID 查重，缺单再手工建单，描述中单列一行 `GitHub-Issue-ID: <数字 ID>`。验收后由维护者按授权回复并关闭原帖。
- **交付与验收**由执行人汇总证据。跨仓拆单原则见下文；共单交付时，各仓 PR 标题带同一单号，未自动关联时在单内补链接，首次合并前关闭该单的 PR 自动完成。默认由指定的人类验收人核对证据后关单。人类负责人可在工单中明确授权指定 Agent 按下述模式验收或关单。

## 工单规模与报告位置

长期目标放在 Project。每张工单只解决一个能独立验收的问题，开工前写清完成条件和范围外事项。例如把“持续完善无头核心”拆到“实现类型 42 到期处理，从指定输入连续通过第 39 步”，另有首差则单独排期。

- 默认只设主单和子单两层，每个主单每批最多启动 3 个直属子单。能在本单自测的工作不另拆验收单。超出默认规模前，由主单负责人说明原因并确认范围。
- 连续两轮没有推进验收指标、排除新原因或交付可用修复时，停止重复尝试和扩单。一次说明卡点、已排除项和需要的决定，交主单负责人调整范围、补充输入或结束本轮。

| 位置 | 写什么 | 如何维护 |
| --- | --- | --- |
| 工单正文 | 当前目标、范围、验收依据和分工、最新基线、阻塞与下一步 | 默认不超过 1,500 字。更新对应段落，保留来源、授权和有效约束。旧阶段移到评论或附件，不逐轮追加 |
| 子单或独立工单的评论 | 本轮结论、版本、实测结果、未测项和证据入口 | 每次交付默认一条，控制在 150 字以内。验收人只补充判定或具体退回原因 |
| 同条评论的附件 | 按需附完整报告、复现步骤、脱敏日志和结构化结果 | 标明版本与输入。可复用的回归测试随代码入库 |
| 主单 | 集成结论、影响下一步的差异和子单链接 | 不搬运子单报告。接手时先读当前正文，需要时再查历史证据 |

## 子单交付与验收

执行人先自测。建单时只选一种验收模式，写明谁判定、谁关单。未明确授权 Agent 验收时，由指定人类验收人判定。验收授权不自动包含关单、合并或发布权限。

| 模式 | 适用情形 | 交付动作 |
| --- | --- | --- |
| 自测 | 判据明确且可自动验证 | 执行人报告自测结果。获授权且通过后直接关单，无需 @ 主单负责人 |
| 主单验收 | 需要集成判断 | 转入 `in_review`，在子单交付评论中 @ 主单负责人一次，指出要核对的结果 |
| 独立验收 | 高风险改动或需要独立复现 | 转入 `in_review`，只通知指定验收人。默认独立复核一轮，失败退回原执行人，修复后由原验收人复查失败项，不再派生验收任务 |

没有关单权限时，交付后保留 `in_review` 并告知指定关单人。该状态不会结束阶段。全部子单关闭后，平台通常会唤醒主单负责人汇总，无需逐单再发通知。

不发开工、收到、例行进度或致谢评论。除交付和验收外，仅在确需决策或解除阻塞时评论。需要对方行动才 @，已有指派或自动唤醒负责同一动作时不重复触发。不要在主单再发一份。

交付示例：

> 修复对象计时，版本 `abc1234`，回归 12/12 通过，跨版本未测。复现见附件。请核对联合构建结果。

## 并行工作区模型（Project `ws` - Repo `pkg`）

项目采用类 ROS 2 `ws - pkgs` 的层次组织，以解除根目录 `local_directory (in_place)` 互斥锁导致的任务串行排队：

- **Workspace（`pvz-agent-lab`）**：统筹整个组织的事务、成员与 Agent 资源。
- **Project = `ws`**：Project 不等同于单个 Git 仓库，而是按推进目标或跨仓组合声明的工作区定义，通过挂载 1 个或多个 `github_repo` 资源声明所含 `pkg` 列表（需要时通过 `--ref` 钉定默认基准分支）。总 Project `pvz-agent-lab` 当前挂载以下 6 个 `github_repo`（`AsmVsZombies`、`design`、`fe-liangyi`、`pvz-api`、`pvz-events`、`pvz-knowledge`）作为默认总工作区。
- **Repo = `pkg`**：各子仓各自独立版本化、互不嵌套。
- **Task `workdir` = 独立 `ws/` 沙箱**：不绑定非 Git 根目录的 `local_directory (in_place)`；daemon 为每个任务自动分配独立空目录并并发放行。Agent 在任务内按需执行 `multica repo checkout <url>`，将目标仓库拉入当前目录同名子目录与独立分支（底层复用本机 daemon 共享裸仓缓存创建独立 worktree），兼顾单任务多仓联调与多任务并发隔离。

## 模式选型与按需建 Project

- **默认模式（`github_repo` 独立沙箱）**：日常开发、文档、联调与并发实验一律使用 `github_repo` 模式。
- **补充模式（单仓 `local_directory` + `worktree`）**：仅当某纯单仓任务强依赖直接接续本机未提交改动时，才单独建立单仓 Project，绑定该子仓 Git 路径的 `local_directory` 并开启 `--execution-mode worktree`。**禁止**对非 Git 根目录开启 `worktree`，也**禁止**在单 daemon 下给同一 Project 拼接多个 `local_directory`。
- **Agent 按需建 Project**：经人类确认或授权后，允许 Agent 通过 `multica project create` / `multica project resource add` 按推进目标创建专用单仓或多仓 Project。命名直接体现目标或联调组合（如 `pvz-api-v0.5`、`api-liangyi-sync`）。

## 跨仓拆单准则

按**能否独立验证与独立合入**决定是否拆子单，而非按仓库数量一刀切：

- **松耦合 / 前后接力**：拆为子单并可用 `--stage` 排序；若子单走各自单仓 `worktree` Project，建单时需显式指定 `--project`。
- **强耦合 / 必须共同联调**：共用一张跨仓工单，各仓 PR 标题带同一单号，并在首个 PR 合入前关闭该单 PR 自动完成（`--pr-auto-complete off`）；所有证据齐全后由验收人统一关单。

## 本机非 Git 资产、Docker 镜像与平台凭据边界

- **宿主机 Docker 镜像**：Docker 镜像（如 `pvz-worker-wine:0.4.0-rc.1`）由宿主机 Docker daemon 全局共享，独立沙箱内可直接调用。未经明确指示不清理已有镜像。
- **共享只读资产（环境变量注入，文件脱敏）**：
  - 仓库文档、脚本、工单与 PR 中**禁止硬编码个人用户名或本机绝对路径**（如 `C:\Users\<user>\...`、`/mnt/c/Users/<user>/...`），统一通过环境变量引用本机未入库只读资产：
    - `GAME_ZIP`：自备原版英文 1.0.0.1051 游戏包只读路径（WSL/Linux 路径，供 Docker/WSL 脚本与容器调用；Windows 原生脚本按需使用 `GAME_ZIP_WIN`）；
    - `PVZ_SAMPLE_DIR`：封存实录样例只读目录（含 `recovery.pvz` 与 `hammer.pvz`；若同沙箱已并列检出 `pvz-api` 与 `pvz-events`，`pvz-events` 默认也可直接读取 `../pvz-api/tests/fixtures/trajectory`）；
    - `PVZ_ARCHIVE_DIR`（可选）：本机历史归档只读目录（仅作只读核查，**严禁在沙箱任务中原地修改**）。
  - 真实路径仅保存在本机未入库的环境文件 `~/.config/pvz-agent-lab/env.sh` 中（LF 换行，可用 `PVZ_ENV_FILE` 覆写，不入库；也可直接配置为用户级环境变量）：

    ```bash
    # ~/.config/pvz-agent-lab/env.sh（本机维护，不入库，LF 换行）
    export GAME_ZIP="/path/to/Plants_vs._Zombies_1.0.0.1051_EN.zip"
    export GAME_ZIP_WIN="D:/path/to/Plants_vs._Zombies_1.0.0.1051_EN.zip" # Windows 宿主机按需填写
    export PVZ_SAMPLE_DIR="/path/to/pvz-samples"
    export PVZ_ARCHIVE_DIR="/path/to/pvz-archive" # 可选，只读归档
    ```

    - **WSL / Bash / Git Bash 加载**：
      `[ -f "${PVZ_ENV_FILE:-$HOME/.config/pvz-agent-lab/env.sh}" ] && source "${PVZ_ENV_FILE:-$HOME/.config/pvz-agent-lab/env.sh}"`
    - **Windows PowerShell 加载**（按纯键值数据解析，不执行 `.ps1` 脚本，默认 `Restricted` 策略下亦可直接生效）：
      `$f = if ($env:PVZ_ENV_FILE) { $env:PVZ_ENV_FILE } else { "$HOME\.config\pvz-agent-lab\env.sh" }; if (Test-Path $f) { Get-Content -Encoding UTF8 $f | Where-Object { $_ -match '^\s*(?:export\s+)?([A-Za-z_][A-Za-z0-9_]*)="([^"]*)"' } | ForEach-Object { Set-Item "Env:$($Matches[1])" $Matches[2] } }`
- **平台权限与 GitHub 凭据边界**：Workspace 级仓库注册（`multica repo add`）及 GitHub App 授权由人类管理员在 Multica 设置页或宿主机终端执行（不需要进入 Docker 或 WSL）。若 Workspace GitHub App 尚未覆盖目标仓库，`MULTICA_GH_PATH` 会自动回退至本机 `gh` 凭据，执行人须在工单回复中注明；补齐 App 授权后切换回 Managed Bot Git 身份与 PR 自动关联。

## Agent 开工自检清单（拉仓与环境配置）

任意 Agent 在新任务独立沙箱中启动时，按以下顺序完成拉仓与环境就绪检查：

1. **按需拉取目标仓库**：在任务根目录执行 `multica repo checkout <url>`（多仓联调时在同一 `workdir` 并列检出多个仓库；例如同时检出 `pvz-api` 与 `pvz-events` 时，`pvz-events` 可直接读取同沙箱 `../pvz-api/tests/fixtures/trajectory`）。确认当前目录为任务沙箱，切勿进入或修改历史归档目录。
2. **加载本机未入库环境文件**：凡任务涉及游戏包、封存实录样例或 WSL Docker 调用，先按上节命令加载 `~/.config/pvz-agent-lab/env.sh`（支持 `PVZ_ENV_FILE` 覆写）。
3. **核验只读资产可达性**：加载后验证本次任务所需变量非空且目标可读（例如 WSL 执行 `test -f "$GAME_ZIP"` / `test -f "$PVZ_SAMPLE_DIR/recovery.pvz"`，PowerShell 执行 `Test-Path $env:GAME_ZIP_WIN`）。若换机部署尚未创建环境文件或路径失效，按上节模板提示人类补建或通过 `PVZ_ENV_FILE` 传入，**不得猜测路径，也不得将展开后的真实路径写入仓库、脚本、日志或 PR**。
4. **保持 Managed Git 身份与红线**：保留 Multica 注入的 Managed Bot Git 身份与 `MULTICA_GH_PATH` 代理，**不要**手动执行 `git config user.name/user.email`；未经明确指示不推送未确认分支、不发布、不清理宿主机 Docker 镜像、不原地修改 `$PVZ_ARCHIVE_DIR`。

## 工单模板

```text
目标与完成条件：
来源：
范围（涉及仓库及不做事项）：
已定事项：
待定事项：
验收条件或依据：
验收模式（自测 / 主单验收 / 独立验收）：
验收人、关单人及授权依据：
当前基线、阻塞与下一步：
```
