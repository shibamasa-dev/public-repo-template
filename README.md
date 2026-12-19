# public-repo-template

public リポジトリの雛形（セキュリティの CI/CD 込み）。想定言語は Swift・TypeScript・Python。

## 入っているもの

| ファイル | 役割 |
|---|---|
| `.github/workflows/secret-scan.yml` | gitleaks。PR と main への push で秘密情報を検出して落とす（履歴全体を走査） |
| `.github/workflows/dependency-review.yml` | PR で、既知の脆弱性（moderate 以上）がある依存の追加を落とす |
| `.github/workflows/codeql.yml` | CodeQL。Swift / JS・TS / Python / Actions のうちファイルがある言語だけ走る（週1回の定期実行も） |
| `.github/dependabot.yml` | github-actions・swift・npm・pip を週次で更新 |
| `SECURITY.md` / `LICENSE`(MIT) / `.gitignore` / PR テンプレート | 公開に必要な最低限 |

Action はすべてコミット SHA で固定している。更新は Dependabot の PR で行う。

## このテンプレートから新しいリポを作る手順

1. GitHub で **Use this template** からリポを作る（最初は private のまま）。
2. Settings > Code security で次を有効にする: Dependency graph / Dependabot alerts / Dependabot security updates / Secret scanning / Push protection。private リポで Code scanning（CodeQL）と dependency review を使うには GitHub Advanced Security が要る（public にすると無料）。
3. Settings > Rules（または Branches）で `main` を保護する: PR 必須・直接 push 禁止・force push 禁止・必須チェックに `gitleaks`・`dependency-review`・`analyze`（CodeQL）を指定。
4. `LICENSE` の著作者名、`SECURITY.md` の連絡手段（private vulnerability reporting を有効にする: Settings > Code security）を確認する。
5. 接続先・パスワード・トークンなど個人の情報をコミットしていないことを確かめてから public に切り替える。

## 注意

- gitleaks-action は、リポが organization 配下だと `GITLEAKS_LICENSE`（Secrets）が必要。個人アカウントのリポは不要。
- Swift の CodeQL は macOS runner で動く（実行時間の課金が重い）。
