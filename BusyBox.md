# BusyBox

## 概要

BusyBoxは、Kimigayo OSの**コアユーティリティ**として採用されている軽量なUnixツールセットです。300以上のUnixコマンドを単一のバイナリとして提供し、極めて小さなフットプリント（約1-2MB）で動作します。

## Kimigayo OSでの役割

```
┌─────────────────────────────────────────┐
│         ユーザーアプリケーション          │
├─────────────────────────────────────────┤
│    コアユーティリティ (BusyBox) ← ここ   │
├─────────────────────────────────────────┤
│    Initシステム (OpenRC)                 │
├─────────────────────────────────────────┤
│    Cライブラリ (musl libc)               │
├─────────────────────────────────────────┤
│    Linuxカーネル (強化版)                │
├─────────────────────────────────────────┤
│    ハードウェア                          │
└─────────────────────────────────────────┘
```

BusyBoxは以下の機能を提供します：
- 基本的なシェルコマンド（ls, cp, mv, rm, cat, grep など）
- ネットワークツール（wget, ifconfig, route など）
- テキスト処理（sed, awk, cut など）
- システム管理（mount, umount, init など）

## 主な特徴

### 1. 軽量性

- **単一バイナリ**: 300以上のコマンドが1つの実行ファイルに統合
- **サイズ**: 約1-2MB（設定による）
- **メモリ効率**: シンボリックリンクによるコマンド共有で省メモリ

### 2. musl libcとの統合

Kimigayo OSでは、BusyBoxをmusl libcと**静的リンク**してビルドしています：

```bash
# build-busybox.shより抜粋
CC="${CC:-gcc}"
CFLAGS="-static -Os -ffunction-sections -fdata-sections"
LDFLAGS="-static -Wl,--gc-sections"
```

この構成により：
- 外部ライブラリ依存なし
- 単一バイナリで完全動作
- コンテナ環境に最適

### 3. イメージタイプ別設定

Kimigayo OSでは、3つのイメージタイプごとに異なるBusyBox構成を提供します：

| イメージタイプ | サイズ | 含まれる機能 |
|--------------|--------|------------|
| **Minimal** | ~1MB | 最小限のコマンド（ls, cp, cat, sh等）|
| **Standard** | ~1.5MB | 一般的なサーバー用途（+network, text tools）|
| **Extended** | ~2MB | 開発環境向け（+development tools）|

設定ファイルの場所：
- `src/busybox/minimal_config` - Minimal用
- `src/busybox/standard_config` - Standard用
- `src/busybox/extended_config` - Extended用

## ビルドプロセス

### 1. ダウンロード

```bash
# scripts/download-busybox.sh
BUSYBOX_VERSION="1.36.1"

# 複数ミラーからダウンロード（フォールバック対応）
urls=(
    "https://busybox.net/downloads/busybox-1.36.1.tar.bz2"
    "https://www.busybox.net/downloads/busybox-1.36.1.tar.bz2"
    "https://github.com/mirror/busybox/archive/refs/tags/1.36.1.tar.gz"
)

# SHA-256チェックサム検証
expected_sha256="b8cc24c9574d809e7279c3be349795c5d5ceb6fdf19ca709f80cde50e47de314"
```

### 2. 設定

```bash
# アーキテクチャごとの設定
make ARCH=x86_64 defconfig          # 基本設定
make ARCH=x86_64 menuconfig         # カスタマイズ（オプション）

# Kimigayo独自設定を適用
cp src/busybox/${IMAGE_TYPE}_config .config
```

主な設定項目：
- `CONFIG_STATIC=y` - 静的リンク有効化
- `CONFIG_DESKTOP=n` - GNU拡張機能を無効化（サイズ削減）
- `CONFIG_FEATURE_PREFER_APPLETS=y` - BusyBoxアプレット優先
- `CONFIG_FEATURE_SH_STANDALONE=y` - 外部コマンド不要

### 3. コンパイル

```bash
# x86_64の場合
make ARCH=x86_64 \
     CC=gcc \
     CFLAGS="-static -Os -ffunction-sections -fdata-sections" \
     LDFLAGS="-static -Wl,--gc-sections" \
     -j$(nproc)

# クロスコンパイル（ARM64の場合）
make ARCH=arm64 \
     CROSS_COMPILE=aarch64-linux-musl- \
     CC=aarch64-linux-musl-gcc \
     -j$(nproc)
```

### 4. インストール

```bash
make CONFIG_PREFIX=${INSTALL_DIR} install

# シンボリックリンクが自動生成される
# /bin/busybox -> 実体
# /bin/ls -> /bin/busybox
# /bin/cat -> /bin/busybox
# ...
```

## セキュリティ強化

Kimigayo OSのBusyBoxビルドには、以下のセキュリティ機能が組み込まれています：

### コンパイル時の強化

```bash
# PIE (Position Independent Executable)
CFLAGS+="-fPIE"

# Stack Protector
CFLAGS+="-fstack-protector-strong"

# FORTIFY_SOURCE
CFLAGS+="-D_FORTIFY_SOURCE=2"

# RELRO (Relocation Read-Only)
LDFLAGS+="-Wl,-z,relro,-z,now"
```

### 実行時の保護

- **ASLR**: アドレス空間のランダム化
- **DEP**: データ実行防止
- **Seccomp**: システムコールフィルタリング（設定可能）

## アーキテクチャサポート

### サポート状況

| アーキテクチャ | 状態 | クロスコンパイラ |
|--------------|------|----------------|
| **x86_64** | ✅ 完全サポート | gcc (native) |
| **ARM64** | 🚧 開発中 | aarch64-linux-musl-gcc |
| **RISC-V** | 📋 計画中 | riscv64-linux-musl-gcc |

### クロスコンパイル

ARM64向けビルド例：
```bash
# クロスコンパイラのインストール（Alpine Linuxの場合）
apk add gcc-aarch64 musl-dev

# ビルド
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-musl-
make ARCH=$ARCH build
```

## 使用例

### 基本コマンド

```bash
# ファイル操作
busybox ls -la /
busybox cp file1 file2
busybox rm -rf /tmp/*

# テキスト処理
busybox grep "pattern" file.txt
busybox sed 's/old/new/g' file.txt
busybox awk '{print $1}' data.txt

# ネットワーク
busybox wget http://example.com/file
busybox ifconfig eth0 up
busybox route add default gw 192.168.1.1
```

### シェルスクリプト

BusyBoxの`ash`シェルはPOSIX互換で、軽量かつ高速です：

```bash
#!/bin/busybox ash

# 変数
name="Kimigayo OS"
echo "Welcome to $name"

# 条件分岐
if [ -f /etc/os-release ]; then
    . /etc/os-release
    echo "Version: $VERSION"
fi

# ループ
for file in /etc/*.conf; do
    echo "Config: $file"
done
```

## トラブルシューティング

### ダウンロードエラー

**問題**: `Connection timed out` エラー

**解決策**:
- 複数ミラーを順次試行（自動フォールバック実装済み）
- GitHub mirrorからの自動変換機能

```bash
# download-busybox.shは以下のミラーを順次試行
1. busybox.net
2. www.busybox.net
3. github.com/mirror/busybox (自動変換)
```

### ビルドエラー

**問題**: musl libcが見つからない

**解決策**:
```bash
# musl libcを先にビルド
make musl

# 環境変数を確認
echo $MUSL_INSTALL_DIR
ls $MUSL_INSTALL_DIR/lib/libc.a
```

### リンクエラー

**問題**: `undefined reference` エラー

**解決策**:
```bash
# 静的リンクを確認
grep CONFIG_STATIC .config  # =y であることを確認

# muslパスを明示的に指定
export LDFLAGS="-L${MUSL_INSTALL_DIR}/lib"
```

## パフォーマンス最適化

### サイズ最適化

```bash
# function/data sectionsを分離
CFLAGS+="-ffunction-sections -fdata-sections"

# 未使用セクションを削除
LDFLAGS+="-Wl,--gc-sections"

# stripping（デバッグシンボル削除）
strip --strip-all busybox
```

結果：
- Minimal: ~1MB
- Standard: ~1.5MB
- Extended: ~2MB

### 速度最適化

```bash
# LTO (Link Time Optimization)
CFLAGS+="-flto"

# CPU固有最適化（x86_64の場合）
CFLAGS+="-march=x86-64 -mtune=generic"
```

## 関連リンク

- [BusyBox公式サイト](https://busybox.net/)
- [BusyBox GitHub Mirror](https://github.com/mirror/busybox)
- [Kimigayo OS: musl libc](musl-libc)
- [Kimigayo OS: クロスコンパイル](Cross-Compilation)
- [Kimigayo OS: セキュリティ](Security)

## 更新履歴

- **2025-12-19**: GitHubミラー対応追加、ダウンロードフォールバック強化
- **2025-12-15**: 初版作成
