# 框架维护手册（MAINTENANCE）

本手册说明如何维护 **Agent-Project-Framework 框架仓库本身**。使用本框架创建的项目，请按项目内的 `01-Governance/protocols/` 执行。

## 1. 哪些文件随模板复制，哪些不复制

| 类别 | 内容 | 是否复制到新项目 | 是否列入 `MANIFEST.md` |
| --- | --- | --- | --- |
| 模板内容 | `01-Governance/`、`02-Implementation/`、`AGENTS.md`、`README.md`、`MANIFEST.md`、`框架整体运作图.png` | 是 | 是 |
| 仓库自用文档 | `docs/`（本手册、FEATURES、MAINTENANCE_LOG、releases/）、`CHANGELOG.md`、`.git/` | 否 | 否 |

> `01-Governance/changes/changelog/` 保留给**使用框架的项目**记录自己的产品更新；框架自身的更新说明不要放进去，避免被复制到每个新项目。

## 2. 每种文档写在哪

| 要写的内容 | 文件 | 规则 |
| --- | --- | --- |
| 框架现在有什么功能、入口在哪 | `docs/FEATURES.md` | 原地更新，不写历史 |
| 这一版改了什么、为什么 | `docs/releases/vX.Y.Z.md` + `CHANGELOG.md` 顶部加一条 | 发版时新增，不改旧条目 |
| 某天改了什么、遇到什么问题、下一步 | `docs/MAINTENANCE_LOG.md` | 追加式，只写事实、文件路径、提交号、待办 |
| 怎么改、怎么自检、怎么发版 | `docs/MAINTENANCE.md`（本文件） | 流程变化时更新 |
| 项目说明与当前版本号 | `README.md` | 原地改，永远描述“现在” |

## 3. 每次改框架的步骤（SOP）

1. 改内容。
2. 功能有变化 → 更新 `docs/FEATURES.md`。
3. 需要发版 → 新建 `docs/releases/vX.Y.Z.md`，并在 `CHANGELOG.md` 顶部加一条。
4. 更新 `README.md` 的版本号；新增/删除/移动了模板文件 → 更新 `MANIFEST.md` 的文件数量和清单。
5. 运行第 5 节自检。
6. 提交 Git；发版则打 tag；**确认后再推送**（第 4 节命令）。
7. 在 `docs/MAINTENANCE_LOG.md` 写一行记录。

### 版本号怎么定

- 只改错别字、整理目录、补文档：修订号 +1（如 v2.3.2 → v2.3.3），框架内容不变。
- 新增或修改规则、协议、模板结构：次版本号 +1（如 v2.3.x → v2.4.0）。
- 目录结构不兼容、旧项目无法直接合并：主版本号 +1（v3.0.0）。

## 4. 发版 / 推送命令（PowerShell）

本机 Git 不在系统 PATH 里，直接输入 `git` 会提示找不到命令，所以下面用 Git 的完整路径。也可以先执行一次 `setx PATH "$env:PATH;D:\Program Files (x86)\Git\cmd"` 然后重开终端，之后就能直接敲 `git`。

```powershell
$git  = 'D:\Program Files (x86)\Git\cmd\git.exe'
$repo = 'E:\Own projects\DSH多Agent协作开发模式方案\Agent-Project-Framework-v2.3'

# 1) 看状态与改了哪些文件
& $git -C $repo status --short

# 2) 提交
& $git -C $repo add -A
& $git -C $repo commit -m "docs: v2.3.3 更新说明与维护文档"

# 3) 发版才需要：打标签（轻量标签）
& $git -C $repo tag v2.3.3

# 4) 推送（main 和标签都推）
& $git -C $repo push origin main --tags
```

## 5. 发版前自检清单

- [ ] `README.md` 顶部版本号与 `CHANGELOG.md` 最新一条一致。
- [ ] 新版本有 `docs/releases/vX.Y.Z.md`，且 `CHANGELOG.md` 有对应条目和链接。
- [ ] `docs/FEATURES.md` 是否需要更新（功能是否新增/改名/入口变化）。
- [ ] `MANIFEST.md` 中的文件数量与实际模板文件数一致（可在仓库根目录执行：`(Get-ChildItem 01-Governance,02-Implementation -Recurse -File -Force | Measure-Object).Count + 3`，再加图片数；最稳妥的办法是用第 6 节脚本核对清单）。
- [ ] `git status` 干净，无误提交的临时文件。
- [ ] 推送后打开 GitHub 确认 README 版本号和最新提交。

## 6. 核对 MANIFEST 的脚本

```powershell
$repo = 'E:\Own projects\DSH多Agent协作开发模式方案\Agent-Project-Framework-v2.3'
$actual = Get-ChildItem -LiteralPath $repo -Recurse -File -Force |
  Where-Object { $_.FullName -notmatch '\\\.git\\' } |
  ForEach-Object { $_.FullName.Substring($repo.Length + 1) -replace '\\', '/' } |
  Where-Object { $_ -notmatch '^docs/' -and $_ -ne 'CHANGELOG.md' }
$listed = (Get-Content -LiteralPath "$repo\MANIFEST.md") |
  Where-Object { $_ -match '^- `' } |
  ForEach-Object { if ($_ -match '`([^`]+)`') { $Matches[1] } }
"实际模板文件数: $($actual.Count) / MANIFEST 列出: $($listed.Count)"
Compare-Object $listed $actual
```