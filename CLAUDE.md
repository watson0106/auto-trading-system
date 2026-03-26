# 自動売買システム

## Terminal Environment
- Platform: Windows 11 (Git Bash)
- Agent Teams: in-process モード（tmux不要）

---

## 作業ルーティン

### セッション開始時（自動）
- 必ずgit pullで最新状態を反映してから作業を開始する

### セッション終了時（自動）
- 作業で生まれた重要なルールをCLAUDE.mdに追記する
- git add . && git commit -m "update CLAUDE.md [日付]" && git push を実行する

### 新規プロジェクト開始時（自動）
- CLAUDE.mdを作成する
- GitHubリポジトリに接続されているか確認する
- 接続されていない場合はGitHubへの接続を行う
