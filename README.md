📝 配置步骤（三步完成）

第一步：创建 Workflow 文件
在你选定的“控制仓库”中，创建 .github/workflows/fork-sync.yml，写入以下内容：

yaml
name: Fork Sync

on:
  workflow_dispatch:
    inputs:
      github_account:
        description: "Override: sync only this account"
        required: false
        default: ""
  schedule:
    - cron: '0 0 * * *'   # 每天 UTC 00:00 运行一次

jobs:
  sync-forks:
    uses: LoveDoLove/Github-Forks-Sync-Manager/.github/workflows/github-forks-sync.yml@main
    with:
      accounts: ${{ inputs.github_account || vars.FORK_SYNC_ACCOUNTS }}
    secrets:
      GH_PAT: ${{ secrets.GH_PAT }}

这个工作流做了两件事：每天定时触发，以及支持手动运行并临时覆盖账号。

第二步：设置 Repository Variables
进入控制仓库的 Settings → Secrets and variables → Actions → Variables，点击 “New repository variable”：

Name：FORK_SYNC_ACCOUNTS

Value：你的用户名（多个账号用英文逗号分隔，例如 your-personal-account,your-org）

第三步：设置 Repository Secrets
在同一页面的 Secrets 标签下，点击 “New repository secret”：

Name：GH_PAT

Secret：粘贴你准备的 Personal Access Token

配置完成后，提交并推送 workflow 文件。工作流会在下一个 UTC 00:00 自动运行。

▶️ 运行方式
定时运行：默认每天 UTC 00:00 执行一次，无需干预。

手动运行（可覆盖账号）：进入控制仓库的 Actions 标签，选择 “Fork Sync”，点击 “Run workflow”。此时会出现一个输入框，你可以：

填入某个账号名：只同步该账号下的 fork；

留空：使用 FORK_SYNC_ACCOUNTS 中配置的全部账号。

⚠️ 冲突处理
当某个 fork 无法通过 merge-upstream 快速前进（例如存在无法自动合并的本地修改）时，API 会返回 409 冲突。此时该仓库不会被静默跳过，而是会在输出中被标记为 [CONF]，提醒你需要手动处理该仓库的合并冲突。

目前的 Roadmap 中提到了未来会加入“冲突时 Slack/邮件通知”和“dry-run 预览模式”，但尚未实现。

💻 本地运行（可选）
你也可以在本地直接运行其 Python 脚本，便于调试或按需触发：

bash
export GH_TOKEN=ghp_你的token
export FORK_SYNC_ACCOUNTS=org1,org2
python scripts/github_forks_sync.py

🔍 常见问题排查
现象	可能原因与处理
工作流运行但不同步任何仓库	检查 FORK_SYNC_ACCOUNTS 变量值是否正确（无多余空格）；确认 PAT 有权限访问这些账号下的仓库
某个仓库一直显示 [CONF]	该 fork 有无法自动合并的本地提交，需手动进入该仓库解决冲突后，下次运行才会恢复同步
PAT 权限不足报错	确认 PAT 同时具备 repo 和 workflow 权限；如果是组织账号，还需确认 PAT 的 SSO 授权（如适用）
想先测试而不实际推送	目前无内置 dry-run 模式，可先在手动运行时只填入一个测试账号，观察行为后再扩大范围

💎 总结
整个配置的核心就是一个 workflow 文件 + 一个变量 + 一个密钥。它把“逐个 fork 配置工作流”的重复劳动，集中到了一个控制仓库中，适合你“在 GitHub 里自动同步所有 fork”的目标。如果后续需要更精细的控制（如按分支过滤、冲突通知），可以关注该项目的 Roadmap 或 open issues。
