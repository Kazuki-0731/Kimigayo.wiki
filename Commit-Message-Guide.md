# コミットメッセージガイド

このページでは、Kimigayo OSプロジェクトにおけるコミットメッセージの書き方について詳しく説明します。

## 📋 目次

- [概要](#概要)
- [基本フォーマット](#基本フォーマット)
- [コミットタイプ一覧](#コミットタイプ一覧)
- [実践例](#実践例)
- [CHANGELOG自動生成](#changelog自動生成)
- [よくある質問](#よくある質問)
- [ツールとテンプレート](#ツールとテンプレート)

## 概要

Kimigayo OSでは**Conventional Commits**形式と**絵文字プレフィックス**を組み合わせた統一されたコミットメッセージ規約を採用しています。

### なぜ統一が必要？

- ✅ **CHANGELOG.mdの自動生成**: `make changelog`で自動的にリリースノートを作成
- ✅ **変更履歴の追跡**: 機能追加、バグ修正、セキュリティ修正を明確に分類
- ✅ **レビューの効率化**: コミットの目的が一目でわかる
- ✅ **セマンティックバージョニング**: 変更の種類に応じて適切なバージョンアップを判断

## 基本フォーマット

```
<絵文字> <タイプ>: <概要>

<詳細説明（省略可）>

<フッター（省略可）>
```

### 例

```
✨ feat: パッケージマネージャの依存関係解決機能を追加

- Dependency Graphアルゴリズムを実装
- 循環依存の検出機能を追加
- 要件4.2に対応するプロパティテストを追加

Resolves #42
```

## コミットタイプ一覧

| 絵文字 | タイプ | 説明 | CHANGELOGセクション | 使用例 |
|:------:|--------|------|---------------------|--------|
| ✨ | `feat:` | 新機能の追加 | **Added** | 新しいパッケージマネージャコマンド |
| 🐛 | `fix:` | バグ修正 | **Fixed** | メモリリーク、クラッシュ修正 |
| ♻️ | `refactor:` | リファクタリング | **Changed** | コード構造の改善 |
| 🔒 | `security:` | セキュリティ修正 | **Security** | 脆弱性修正、セキュリティ強化 |
| 📝 | `docs:` | ドキュメント更新 | **Documentation** | README、ガイド、コメント |
| 🏗️ | `build:` | ビルドシステム変更 | **Build/CI** | Makefile、依存関係 |
| 👷 | `ci:` | CI/CD変更 | **Build/CI** | GitHub Actions、テスト自動化 |
| ✅ | `test:` | テスト追加・修正 | _(含まれない)_ | 単体テスト、統合テスト |
| 🚀 | `perf:` | パフォーマンス改善 | **Changed** | 速度向上、最適化 |
| 🎨 | `style:` | コードスタイル変更 | _(含まれない)_ | フォーマット、インデント |
| 🔧 | `chore:` | 雑務・メンテナンス | _(含まれない)_ | バージョンアップ、設定変更 |
| 🔖 | `release:` | バージョンリリース | _(含まれない)_ | タグ作成、リリース準備 |
| 🎉 | `init:` | 初回コミット | _(含まれない)_ | プロジェクト開始 |
| 🌐 | `i18n:` | 国際化・翻訳 | **Documentation** | 多言語対応 |
| ⚡ | `breaking:` | 破壊的変更 | **Changed** | API変更、互換性なし |

### 重要なポイント

> ⚠️ **コミットメッセージの先頭**に絵文字またはタイプキーワードがない場合、CHANGELOG.mdに反映されません！

## 実践例

### ✨ 新機能追加 (feat)

新しい機能やコマンドを追加した場合:

```bash
git commit -m "✨ feat: パッケージ検索コマンド 'isn search' を実装

- 正規表現による検索機能
- パッケージ名、説明、タグでの検索
- 検索結果のページネーション対応

Resolves #42"
```

**CHANGELOG.mdでの表示:**
```markdown
### Added
- パッケージ検索コマンド 'isn search' を実装
```

---

### 🐛 バグ修正 (fix)

バグやエラーを修正した場合:

```bash
git commit -m "🐛 fix: rootfs構築時のシンボリックリンクエラーを修正

scripts/build-rootfs.sh:234で相対パスの解決に失敗していた。
絶対パスに変換してからシンボリックリンクを作成するように変更。

Before: ln -s ../lib/libc.so /usr/lib/libc.so
After:  ln -s /lib/libc.so /usr/lib/libc.so

Fixes #128"
```

**CHANGELOG.mdでの表示:**
```markdown
### Fixed
- rootfs構築時のシンボリックリンクエラーを修正
```

---

### 🔒 セキュリティ修正 (security)

脆弱性やセキュリティ問題を修正した場合:

```bash
git commit -m "🔒 security: パッケージ検証時のパストラバーサル脆弱性を修正

CVE-2024-XXXXX: ユーザー入力のパス処理で '../' を含むパスを
正しく検証していなかった問題を修正。

変更内容:
- realpath()による正規化を追加
- chroot環境外へのアクセスを防止
- セキュリティテストケースを追加

CVSS Score: 7.5 (High)
Reported by: @security-researcher"
```

**CHANGELOG.mdでの表示:**
```markdown
### Security
- パッケージ検証時のパストラバーサル脆弱性を修正
```

---

### 📝 ドキュメント (docs)

ドキュメントを追加・更新した場合:

```bash
git commit -m "📝 docs: インストールガイドにトラブルシューティングセクションを追加

よくある質問と解決方法を追加:
- Docker権限エラーの対処法
- ビルド失敗時のログ確認方法
- メモリ不足エラーの解決策
- ディスク容量不足への対応"
```

**CHANGELOG.mdでの表示:**
```markdown
### Documentation
- インストールガイドにトラブルシューティングセクションを追加
```

---

### 🏗️ ビルドシステム (build)

Makefile、ビルドスクリプト、依存関係を変更した場合:

```bash
git commit -m "🏗️ build: マルチアーキテクチャビルド対応

- Docker Buildxを導入
- x86_64とarm64のクロスビルドをサポート
- QEMUエミュレーション設定を追加
- ビルドキャッシュ最適化

これによりARM64環境でもビルド可能になる。"
```

**CHANGELOG.mdでの表示:**
```markdown
### Build/CI
- マルチアーキテクチャビルド対応
```

---

### 👷 CI/CD (ci)

GitHub Actions、テスト自動化を変更した場合:

```bash
git commit -m "👷 ci: セキュリティスキャンワークフローを追加

- Trivyによる脆弱性スキャン (SARIF形式)
- ShellCheckによるシェルスクリプト静的解析
- 週次スケジュールスキャン (毎週日曜 00:00 UTC)
- GitHub Security tabへの結果アップロード"
```

**CHANGELOG.mdでの表示:**
```markdown
### Build/CI
- セキュリティスキャンワークフローを追加
```

---

### ♻️ リファクタリング (refactor)

機能は変えずにコード構造を改善した場合:

```bash
git commit -m "♻️ refactor: パッケージマネージャのエラーハンドリングを統一

- 各関数の戻り値をerrno準拠に統一
- エラーメッセージのフォーマットを標準化
- ログレベル (ERROR/WARN/INFO/DEBUG) を明確化

機能的な変更はなし。"
```

---

### 🚀 パフォーマンス改善 (perf)

処理速度やメモリ使用量を最適化した場合:

```bash
git commit -m "🚀 perf: パッケージインデックスの読み込みを高速化

- 線形探索からハッシュテーブルに変更
- O(n) → O(1) の検索速度に改善
- メモリ使用量は5MB増加するが許容範囲内

ベンチマーク結果:
- Before: 1000パッケージで2.3秒
- After:  1000パッケージで0.1秒 (23倍高速化)"
```

## CHANGELOG自動生成

### 生成方法

```bash
# プロジェクトルートで実行
make changelog
```

または直接スクリプトを実行:

```bash
bash scripts/generate-changelog.sh
```

### 生成される構造

```markdown
# Changelog

All notable changes to Kimigayo OS will be documented in this file.

## [Unreleased] - 2025-12-22

### Added
- 新機能A
- 新機能B

### Fixed
- バグ修正C

## [0.2.0] - 2025-12-21

### Added
- 機能X
- 機能Y

### Security
- 脆弱性Z修正

## [0.1.0] - 2025-12-15

...
```

### 仕組み

1. **git tagの取得**: `git tag --sort=-version:refname`
2. **タグ間のコミット抽出**: `git log v0.1.0..v0.2.0`
3. **フィルタリング**: 正規表現でコミットメッセージの先頭をチェック
4. **分類**: タイプに応じてセクションに振り分け

#### フィルタリングの実装

`scripts/generate-changelog.sh`での検出ロジック:

```bash
# Added セクション
git log --grep="^feat" --grep="^✨"

# Fixed セクション
git log --grep="^fix" --grep="^🐛"

# Security セクション
git log --grep="^security" --grep="^🔒"

# Documentation セクション
git log --grep="^docs" --grep="^📝"

# Build/CI セクション
git log --grep="^build" --grep="^ci" --grep="^🏗️" --grep="^👷"
```

**重要:** `^`は行頭を意味するため、先頭に配置されていないとマッチしません。

## よくある質問

### Q1: 絵文字とタイプキーワードの両方が必要ですか？

**A:** いいえ、どちらか一方でOKです。ただし、**両方使うことを推奨**します:

```bash
# ✅ OK: 絵文字のみ
git commit -m "✨ パッケージ検索機能を追加"

# ✅ OK: タイプキーワードのみ
git commit -m "feat: パッケージ検索機能を追加"

# 🌟 推奨: 両方
git commit -m "✨ feat: パッケージ検索機能を追加"
```

---

### Q2: 複数の変更を1つのコミットにまとめて良いですか？

**A:** いいえ、**1コミット1目的**を原則としてください:

```bash
# ❌ 悪い例
git commit -m "✨ 新機能追加とバグ修正とドキュメント更新"

# ✅ 良い例
git commit -m "✨ feat: パッケージ検索機能を追加"
git commit -m "🐛 fix: メモリリークを修正"
git commit -m "📝 docs: READMEを更新"
```

---

### Q3: 日本語と英語のどちらで書くべきですか？

**A:** **日本語を推奨**します（プロジェクトの主言語が日本語のため）。

ただし、グローバルなコントリビューターが参加している場合は英語も可です。重要なのは**プロジェクト内で一貫性を保つこと**です。

---

### Q4: コミットメッセージを間違えた場合は？

**A:** 最新のコミットであれば`git commit --amend`で修正できます:

```bash
# コミットメッセージを修正
git commit --amend -m "✨ feat: 正しいメッセージ"
```

⚠️ **注意:** すでにpushした場合は修正しないでください（履歴の改変になります）。

---

### Q5: Issue番号はどう書けば良いですか？

**A:** フッター部分に以下のキーワードを使用します:

```bash
# Issueをクローズする場合
Resolves #42
Fixes #128
Closes #99

# 関連するIssueを参照する場合
Related to #42
See also #128

# 複数のIssueに対応
Resolves #42, #43, #44
```

---

### Q6: Breaking Change (破壊的変更) はどう書けば良いですか？

**A:** フッターに`BREAKING CHANGE:`を追加します:

```bash
git commit -m "⚡ feat: パッケージマネージャAPIを刷新

BREAKING CHANGE: isn_install()のシグネチャが変更されました。
第2引数にオプションフラグを追加。

移行方法:
  Before: isn_install(package_name)
  After:  isn_install(package_name, ISN_DEFAULT)"
```

---

### Q7: WIP (Work In Progress) のコミットはどうすれば良いですか？

**A:** 開発中のコミットには`WIP:`プレフィックスを追加できますが、**PR前に必ずsquashまたはrebaseで整理**してください:

```bash
# 開発中
git commit -m "WIP: パッケージ検索機能の実装中"

# PR前に整理
git rebase -i HEAD~3  # 最新3コミットを整理
# squashしてから適切なメッセージに書き換え
git commit -m "✨ feat: パッケージ検索機能を追加"
```

---

### Q8: 空白行やインデントの修正だけでもコミットすべきですか？

**A:** 機能的な変更と**分けて**コミットしてください:

```bash
# 🎨 style: コードスタイル修正のみ
git commit -m "🎨 style: インデントを4スペースに統一"

# ✨ feat: 機能追加
git commit -m "✨ feat: パッケージ検索機能を追加"
```

## ツールとテンプレート

### Git コミットメッセージテンプレート

`.gitmessage`ファイルを作成:

```bash
cat > .gitmessage <<'EOF'
# <絵文字> <タイプ>: <概要（50文字以内）>
#
# <詳細説明（72文字で折り返し）>
#
# Resolves: #<issue番号>
#
# ────────────────────────────────────────────────────
# タイプ一覧:
#   ✨ feat:     新機能
#   🐛 fix:      バグ修正
#   🔒 security: セキュリティ
#   📝 docs:     ドキュメント
#   🏗️ build:    ビルド
#   👷 ci:       CI/CD
#   ♻️ refactor: リファクタリング
#   🚀 perf:     パフォーマンス
#   ✅ test:     テスト
#   🎨 style:    スタイル
#   🔧 chore:    雑務
# ────────────────────────────────────────────────────
EOF
```

プロジェクト全体に適用:

```bash
git config commit.template .gitmessage
```

### エディタで絵文字入力

**VS Code:**
- Extension: [Emoji](https://marketplace.visualstudio.com/items?itemName=Perkovec.emoji)
- `:sparkles:` → ✨ に自動変換

**Vim:**
- Plugin: [vim-emoji](https://github.com/junegunn/vim-emoji)

**コマンドライン:**

```bash
# macOS
Ctrl + Cmd + Space で絵文字ピッカー

# Linux (GNOME)
Ctrl + . で絵文字ピッカー
```

### Commitlint（将来的に導入予定）

コミットメッセージを自動検証:

```bash
# 検証ルール
- 先頭に絵文字またはタイプキーワード
- 概要は72文字以内
- 本文は各行100文字以内
```

## まとめ

### ✅ チェックリスト

コミット前に以下を確認してください:

- [ ] コミットメッセージの**先頭**に絵文字またはタイプキーワードがある
- [ ] **1コミット1目的**になっている
- [ ] 概要はわかりやすく簡潔（何をしたか）
- [ ] 詳細が必要な場合は本文に記載（なぜそうしたか）
- [ ] 関連するIssue番号を参照している
- [ ] WIPやデバッグ用のコミットを残していない

### 🔗 関連リンク

- [CONTRIBUTING.md](https://github.com/Kazuki-0731/Kimigayo/blob/main/CONTRIBUTING.md)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [Semantic Versioning](https://semver.org/)
- [Gitmoji](https://gitmoji.dev/)

---

**このガイドに従うことで、CHANGELOG.mdが自動生成され、プロジェクトの変更履歴が明確になります。貢献に感謝します！🙏**
