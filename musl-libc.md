# musl libc

## 概要

musl libcは、Kimigayo OSの**標準Cライブラリ**として採用されている軽量・高速・セキュアな実装です。glibcと比較して圧倒的に小さく（1/10以下）、コード品質が高く、POSIX標準に準拠しています。

## Kimigayo OSでの役割

```
┌─────────────────────────────────────────┐
│         ユーザーアプリケーション          │
├─────────────────────────────────────────┤
│    パッケージマネージャ (isn)            │
├─────────────────────────────────────────┤
│    コアユーティリティ (BusyBox)          │
├─────────────────────────────────────────┤
│    Initシステム (OpenRC)                 │
├─────────────────────────────────────────┤
│    Cライブラリ (musl libc) ← ここ        │
├─────────────────────────────────────────┤
│    Linuxカーネル (強化版)                │
└─────────────────────────────────────────┘
```

musl libcは以下の機能を提供します：
- C標準ライブラリ関数（stdio, stdlib, string, math など）
- POSIX APIの実装（pthread, socket, signal など）
- システムコールラッパー
- 動的リンカー（ld-musl-x86_64.so.1）

## 主な特徴

### 1. 軽量性

| 項目 | musl | glibc | 比率 |
|-----|------|-------|------|
| **ライブラリサイズ** | ~600KB | ~6MB | 1/10 |
| **ヘッダーファイル** | シンプル | 複雑 | - |
| **依存関係** | 最小限 | 多数 | - |

### 2. パフォーマンス

- **malloc/free**: シンプルで予測可能なアロケータ
- **pthread**: 軽量なスレッド実装
- **文字列処理**: 最適化されたアセンブリ実装（アーキテクチャ依存）

ベンチマーク例：
```
malloc/free: musl vs glibc
- Small allocations: musl 20% faster
- Large allocations: comparable
- Memory footprint: musl 50% smaller
```

### 3. セキュリティ

musl libcは**セキュアバイデフォルト**設計：

- **バッファオーバーフロー対策**: FORTIFY_SOURCE対応
- **整数オーバーフロー**: サイズチェックの徹底
- **フォーマット文字列**: 厳格な検証
- **DNS/ネットワーク**: セキュアなリゾルバ実装

### 4. POSIX準拠

musl libcは厳格なPOSIX標準準拠を目指しています：

- **ISO C99/C11**: 完全実装
- **POSIX 2008**: ほぼ完全実装
- **拡張機能**: GNU拡張の一部をサポート（互換性のため）

## ビルドプロセス

### 1. ダウンロード

```bash
# scripts/download-musl.sh
MUSL_VERSION="1.2.4"

# 公式サイトからダウンロード
wget https://musl.libc.org/releases/musl-${MUSL_VERSION}.tar.gz

# SHA-256チェックサム検証
expected_sha256="7a35eae33d5372a7c0da1188de798726f68825513b7ae3ebe97aaaa52114f039"
```

### 2. 設定

```bash
# build-musl.shより抜粋
cd musl-${MUSL_VERSION}

# アーキテクチャごとの設定
case "$ARCH" in
    x86_64)
        TARGET="x86_64-linux-musl"
        ;;
    arm64)
        TARGET="aarch64-linux-musl"
        ;;
esac

# configure実行
./configure \
    --prefix=${INSTALL_DIR} \
    --target=${TARGET} \
    --enable-optimize \
    --enable-debug=no
```

主な設定オプション：
- `--prefix`: インストール先ディレクトリ
- `--target`: ターゲットアーキテクチャ
- `--enable-optimize`: 最適化を有効化
- `--enable-debug`: デバッグ機能（本番では無効化）

### 3. コンパイル

```bash
# セキュリティ強化フラグ
export CFLAGS="-Os -fPIE -fstack-protector-strong -D_FORTIFY_SOURCE=2"
export LDFLAGS="-Wl,-z,relro,-z,now"

# ビルド（並列）
make -j$(nproc)

# インストール
make install
```

### 4. 検証

```bash
# インストール確認
ls ${INSTALL_DIR}/lib/libc.so
ls ${INSTALL_DIR}/include/stdio.h

# バージョン確認
${INSTALL_DIR}/lib/ld-musl-x86_64.so.1 --version

# テストプログラムでの検証
cat > test.c << 'EOF'
#include <stdio.h>
int main() {
    printf("Hello from musl!\n");
    return 0;
}
EOF

gcc -static -o test test.c -L${INSTALL_DIR}/lib -I${INSTALL_DIR}/include
./test
```

## セキュリティ強化

Kimigayo OSのmusl libcビルドには、以下のセキュリティ機能が組み込まれています：

### コンパイル時の強化

```bash
# PIE (Position Independent Executable)
CFLAGS+="-fPIE"
LDFLAGS+="-pie"

# Stack Protector (Strong)
CFLAGS+="-fstack-protector-strong"

# FORTIFY_SOURCE (Level 2)
CFLAGS+="-D_FORTIFY_SOURCE=2"

# RELRO (Full RELRO)
LDFLAGS+="-Wl,-z,relro,-z,now"
```

### 実行時の保護

- **ASLR**: ライブラリのロード位置をランダム化
- **Stack Canary**: スタックオーバーフロー検出
- **NX Bit**: スタック実行防止

## アーキテクチャサポート

### サポート状況

| アーキテクチャ | 状態 | 最適化 |
|--------------|------|--------|
| **x86_64** | ✅ 完全サポート | SSE/AVX |
| **ARM64** | ✅ 完全サポート | NEON |
| **RISC-V** | 📋 計画中 | - |

### アーキテクチャ固有の最適化

#### x86_64
```bash
# SSE/AVX命令を使用した最適化
CFLAGS+="-march=x86-64 -mtune=generic"
```

muslの最適化されたアセンブリ実装：
- `memcpy`: SSE2最適化
- `memset`: SSE2最適化
- `strcmp`: SSE4.2最適化（利用可能な場合）

#### ARM64
```bash
# NEON命令を使用した最適化
CFLAGS+="-march=armv8-a -mtune=cortex-a53"
```

## glibcとの互換性

### 互換性のある機能

musl libcはほとんどのglibcアプリケーションと互換性があります：

- **標準C関数**: 100%互換
- **POSIX関数**: 99%互換
- **GNU拡張**: 主要なものはサポート

### 互換性のない機能

以下の機能はサポートされていません：

| 機能 | glibc | musl | 代替手段 |
|-----|-------|------|---------|
| **libnss** | ✅ | ❌ | 独自のネームサービス実装 |
| **libresolv** | ✅ | ❌ | 内蔵DNSリゾルバ |
| **GNU拡張（一部）** | ✅ | ❌ | POSIX標準関数を使用 |

### 移植ガイド

glibcアプリケーションをmuslで動かす場合：

```c
// glibc固有の機能を回避
#ifdef __GLIBC__
    // glibc用のコード
#else
    // POSIX標準のコード（musl互換）
#endif

// GNU拡張を避ける
// NG: #define _GNU_SOURCE
// OK: #define _POSIX_C_SOURCE 200809L
```

## 静的リンクと動的リンク

### 静的リンク（推奨）

Kimigayo OSでは、ほとんどのバイナリを**静的リンク**でビルドします：

```bash
# 静的リンクの例
gcc -static -o app app.c

# サイズ確認
ls -lh app
# -rwxr-xr-x 1 user user 1.2M Dec 19 10:00 app
```

メリット：
- 依存関係なし（libc.soが不要）
- コンテナに最適
- 起動が高速

デメリット：
- バイナリサイズが大きい
- ライブラリ更新時に再ビルド必要

### 動的リンク

一部のアプリケーションでは動的リンクも使用可能：

```bash
# 動的リンクの例
gcc -o app app.c

# 依存関係確認
ldd app
# ld-musl-x86_64.so.1 => /lib/ld-musl-x86_64.so.1
```

## パフォーマンスチューニング

### malloc設定

muslのmallocは環境変数でチューニング可能：

```bash
# mmap threshold（大きなメモリはmmapを使用）
export MALLOC_MMAP_THRESHOLD_=131072  # 128KB

# trim threshold（未使用メモリをシステムに返す閾値）
export MALLOC_TRIM_THRESHOLD_=262144  # 256KB
```

### スレッド設定

```bash
# スレッドスタックサイズ
ulimit -s 2048  # 2MB（デフォルト8MB）

# スレッド数制限
ulimit -u 4096
```

## トラブルシューティング

### ビルドエラー

**問題**: `configure: error: no compiler found`

**解決策**:
```bash
# gccのインストール
apk add gcc musl-dev make

# 環境変数確認
which gcc
gcc --version
```

**問題**: `undefined reference to __stack_chk_fail`

**解決策**:
```bash
# libssp（Stack Smashing Protector）のインストール
apk add libssp

# または、stack-protectorを無効化（非推奨）
CFLAGS+="-fno-stack-protector"
```

### 実行時エラー

**問題**: `libc.so: cannot open shared object file`

**解決策**:
```bash
# 動的リンカーのパスを確認
export LD_LIBRARY_PATH=${MUSL_INSTALL_DIR}/lib:$LD_LIBRARY_PATH

# または静的リンクを使用
gcc -static -o app app.c
```

**問題**: `segmentation fault`

**解決策**:
```bash
# デバッグビルド
CFLAGS+="-g -O0" make

# gdbでデバッグ
gdb ./app
(gdb) run
(gdb) backtrace
```

## テスト

### 統合テスト

Kimigayo OSでは、muslの統合テストを実施：

```bash
# scripts/test-musl-integration.sh
make test-musl

# テスト項目
- malloc/free basic operations
- pthread basic operations
- file I/O operations
- string operations
- network socket operations
```

### ベンチマーク

```bash
# パフォーマンステスト
pytest tests/property/test_musl_performance.py -v

# 期待値
- malloc throughput: > 100MB/s
- pthread create/join: < 10μs
- file read: > 1GB/s
```

## 最適化戦略

### サイズ最適化

```bash
# 最小サイズビルド
CFLAGS="-Os -ffunction-sections -fdata-sections"
LDFLAGS="-Wl,--gc-sections"

# stripping
strip --strip-all libc.so
```

結果：
- libc.a: ~600KB → ~400KB
- libc.so: ~700KB → ~500KB

### 速度最適化

```bash
# 最大速度ビルド
CFLAGS="-O3 -march=native -flto"
LDFLAGS="-flto"

# PGO (Profile-Guided Optimization)
CFLAGS+="-fprofile-generate"
# ...プロファイル収集...
CFLAGS+="-fprofile-use"
```

## 関連リンク

- [musl libc公式サイト](https://musl.libc.org/)
- [musl wiki](https://wiki.musl-libc.org/)
- [Kimigayo OS: BusyBox](BusyBox.md)
- [Kimigayo OS: カーネル](Kernel.md)
- [Kimigayo OS: クロスコンパイル](Cross-Compilation.md)
- [Kimigayo OS: セキュリティ](Security.md)

## 更新履歴

- **2025-12-19**: 初版作成、ビルド手順とセキュリティ強化の詳細を記載
