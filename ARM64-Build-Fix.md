# ARM64ビルド修正ガイド

> **当時の記録です（更新していません）。** 書かれている版・パッチ・手順は当時のもので、現在とは違います
> （カーネルは 6.18 系になり、この修正用のパッチは 2026-10-09 に不要になって削除、`-Wno-error` も外しました。
> BusyBox は v3.0.2 から動的リンクです）。現在の手順は
> [ビルドガイド](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/developer/BUILD_GUIDE.md) と
> [docs/troubleshooting/](https://github.com/Kazuki-0731/Kimigayo/tree/main/docs/troubleshooting) を見てください。


このページでは、Kimigayo OSのARM64（aarch64）アーキテクチャビルド修正（PR #19）について解説します。

## 目次

- [概要](#概要)
- [背景と課題](#背景と課題)
- [主な修正内容](#主な修正内容)
- [技術的詳細](#技術的詳細)
- [トラブルシューティング](#トラブルシューティング)

## 概要

ARM64アーキテクチャのCI/CDビルドを修正し、GitHub Actionsの`manual-build.yml`ワークフローが完全に成功するようにしました。

**関連PR**: [#19](https://github.com/Kazuki-0731/Kimigayo/pull/19)

**ビルド結果**: ✅ すべてのコンポーネントのビルドに成功

## 背景と課題

### アーキテクチャ命名の不整合

各ツールが異なるアーキテクチャ命名規則を使用していました:

- **musl/gcc**: `aarch64`
- **Linuxカーネル**: `arm64`
- **BusyBox**: `arm64`
- **ユーザー向け**: `arm64`

### GCCランタイムファイルの問題

ClangでARM64クロスコンパイルを行う際、以下のGCCランタイムファイルが要求されますが、ARM64ターゲット用には存在しませんでした:

- `crtbeginS.o` / `crtendS.o` - C++コンストラクタ/デストラクタサポート
- `crtbeginT.o` / `crtend.o` - 静的リンク用
- `libgcc.a` / `libgcc_eh.a` - GCCランタイムライブラリ

### 廃止されたコンポーネント

isnパッケージマネージャーが廃止されたにもかかわらず、関連するテストコードが残っていました。

## 主な修正内容

### 1. アーキテクチャ変数の統一

**Makefile変更**: `TARGET_ARCH`変数を導入

```makefile
# ユーザー向けインターフェース
TARGET_ARCH ?= x86_64

# 各コンポーネント用の変数
MUSL_ARCH = $(if $(filter arm64,$(TARGET_ARCH)),aarch64,$(TARGET_ARCH))
KERNEL_ARCH = $(TARGET_ARCH)
BUSYBOX_ARCH = $(TARGET_ARCH)
```

**利点**:
- ユーザーは`arm64`を指定するだけ
- 内部で各ツールに応じた命名に自動変換
- `ARCH`環境変数との競合を回避

### 2. ARM64クロスコンパイル環境（Dockerfile）

**Clangベースのツールチェイン構築**:

```dockerfile
# ARM64用のラッパースクリプト
RUN printf '#!/bin/sh\nexec clang --target=aarch64-linux-musl -fuse-ld=lld \
    -L/usr/aarch64-linux-musl/lib \
    -I/usr/aarch64-linux-musl/include "$@"\n' \
    > /usr/bin/aarch64-linux-musl-gcc && \
    chmod +x /usr/bin/aarch64-linux-musl-gcc
```

**ツールチェインの構成**:
- **コンパイラ**: Clang (LLVM)
- **リンカ**: ld.lld (LLVM)
- **binutils**: llvm-ar, llvm-ranlib, llvm-strip等
- **ターゲット**: `aarch64-linux-musl`

### 3. OpenRC ARM64ビルド修正（最重要）

#### 問題の詳細

ClangでARM64向けにリンクする際、以下のエラーが発生:

```
ld.lld: error: cannot open crtbeginS.o: No such file or directory
ld.lld: error: unable to find library -lgcc
```

#### 根本原因

- ClangはデフォルトでGCCスタイルのランタイムファイルを探す
- ARM64クロスコンパイル環境にはこれらのファイルが存在しない
- `-nostdlib`を使うとcompiler-rtも手動指定が必要（存在しない）

#### 解決策: muslのスタートアップファイルを使用

muslビルド時に以下のファイルが生成されます:

| muslファイル | 役割 | GCC相当 |
|-------------|------|---------|
| `crt1.o` | プログラムエントリポイント | - |
| `crti.o` | コンストラクタ初期化 | `crtbeginS.o` |
| `crtn.o` | コンストラクタ終了 | `crtendS.o` |

**実装**: `scripts/build-openrc.sh`

```bash
# muslライブラリディレクトリを検出
MUSL_LIB_DIR="${MUSL_INSTALL_DIR}/usr/lib"

# 動的にラッパースクリプトを生成
cat > "${WRAPPER_SCRIPT}" <<EOF
#!/bin/sh
exec clang --target=aarch64-linux-musl -fuse-ld=lld \\
    -B"${MUSL_LIB_DIR}" \\           # スタートアップファイル検索パス
    -L"${MUSL_LIB_DIR}" \\           # ライブラリ検索パス
    -nostdlib -lc \\                 # 標準libを無効化してmusl libcをリンク
    -I/usr/aarch64-linux-musl/include \\
    "\$@"
EOF
chmod +x "${WRAPPER_SCRIPT}"
```

**フラグの説明**:

- **`-B${MUSL_LIB_DIR}`**: Clangがスタートアップファイル（crt*.o）を検索するディレクトリを指定
- **`-L${MUSL_LIB_DIR}`**: ライブラリ検索パスを追加
- **`-nostdlib`**: システムの標準ライブラリを使用しない
- **`-lc`**: muslのlibcを明示的にリンク

この方法により:
- ✅ GCCのcrt*.oファイルが不要
- ✅ libgccが不要
- ✅ muslだけで完結

### 4. Linuxカーネルビルド修正

ARM64カーネルビルドでLLVMツールチェインを使用:

```makefile
ifeq ($(KERNEL_ARCH),arm64)
    KERNEL_MAKE_FLAGS += LLVM=1 LLVM_IAS=1
endif
```

**フラグの意味**:
- **`LLVM=1`**: LLVMツールチェインを使用
- **`LLVM_IAS=1`**: LLVM統合アセンブラを使用

### 5. 廃止コンポーネントのクリーンアップ

**削除したテストファイル（7ファイル、3190行）**:

```
tests/integration/test_phase2_integration.py
tests/property/test_atomic_operations.py
tests/property/test_dependency_resolution.py
tests/property/test_ed25519_verification.py
tests/property/test_package_builder.py
tests/property/test_package_verification.py
tests/property/test_security_priority.py
```

**理由**:
- Kimigayo OSはdistroless設計思想に移行
- isnパッケージマネージャーは廃止済み
- これらのテストは存在しない`src.pkg`モジュールに依存

## 技術的詳細

### muslのスタートアップファイル

muslのスタートアップファイルは、Cプログラムの実行前に必要な初期化を行います:

1. **crt1.o** (C Runtime 1)
   - プログラムのエントリポイント（`_start`）
   - `main()`関数を呼び出す前の準備
   - コマンドライン引数と環境変数の設定

2. **crti.o** (C Runtime Initialize)
   - グローバルコンストラクタの初期化開始
   - `.init`セクションの先頭部分

3. **crtn.o** (C Runtime fiNalize)
   - グローバルコンストラクタの初期化終了
   - `.init`セクションの終端部分

### Clangの`-B`フラグ

`-B`フラグは、コンパイラがプログラムやライブラリを検索するディレクトリを追加します:

```bash
clang -B/path/to/dir program.c
```

検索される項目:
- スタートアップファイル（crt*.o）
- ライブラリ（lib*.a, lib*.so）
- リンカ（ld）

### クロスコンパイルのターゲット指定

`--target=aarch64-linux-musl`の構成:

- **aarch64**: CPU アーキテクチャ（ARM 64-bit）
- **linux**: オペレーティングシステム
- **musl**: C標準ライブラリ実装

この指定により、Clangは自動的に:
- ARM64用の命令セットを生成
- muslのシステムコール規約を使用
- 適切なABI（Application Binary Interface）を選択

### ビルドフロー

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Dockerイメージビルド (Alpine Linux + LLVM)              │
│    - Clangツールチェイン                                    │
│    - ARM64用ラッパースクリプト                              │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. muslビルド (aarch64)                                     │
│    - crt1.o, crti.o, crtn.o 生成                           │
│    - libc.a (静的ライブラリ)                                │
│    - → build/musl-install-aarch64/usr/lib/                  │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. Linuxカーネルビルド (arm64)                              │
│    - LLVM=1 LLVM_IAS=1                                      │
│    - クロスコンパイル                                        │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. BusyBoxビルド (arm64)                                    │
│    - 静的リンク                                              │
│    - muslを使用                                              │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. OpenRCビルド (aarch64) ★重要                             │
│    - 動的ラッパースクリプト生成                              │
│    - muslのcrt*.oを-Bで指定                                 │
│    - Mesonクロスコンパイル設定                               │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 6. rootfs構築                                                │
│    - 全コンポーネント統合                                    │
│    - tarballパッケージ化                                     │
└─────────────────────────────────────────────────────────────┘
```

## トラブルシューティング

### Q1: `crtbeginS.o`が見つからないエラー

**症状**:
```
ld.lld: error: cannot open crtbeginS.o: No such file or directory
```

**原因**: ClangがGCCのスタートアップファイルを探している

**解決方法**:
1. muslのインストールディレクトリを確認:
   ```bash
   ls build/musl-install-aarch64/usr/lib/crt*.o
   ```

2. `-B`フラグでパスを指定:
   ```bash
   clang -B/path/to/musl/lib -target aarch64-linux-musl ...
   ```

### Q2: `unable to find library -lgcc`エラー

**症状**:
```
ld.lld: error: unable to find library -lgcc
```

**原因**: GCCランタイムライブラリを探している

**解決方法**:
1. `-nostdlib`でシステムライブラリを無効化
2. `-lc`でmuslを明示的にリンク:
   ```bash
   clang -nostdlib -lc ...
   ```

### Q3: アーキテクチャ名の不一致

**症状**: 「arm64用muslが見つからない」等のエラー

**原因**: アーキテクチャ命名規則の違い

**解決方法**:
- Makefile変数を使用:
  - `TARGET_ARCH=arm64` (ユーザー指定)
  - `MUSL_ARCH=aarch64` (自動変換)

### Q4: テストが`src.pkg`モジュールをインポートできない

**症状**:
```
ModuleNotFoundError: No module named 'src.pkg'
```

**原因**: isnパッケージマネージャーは廃止済み

**解決方法**: 該当テストファイルを削除（PR #19で対応済み）

## ベストプラクティス

### 1. アーキテクチャ変数の使用

❌ **悪い例**:
```makefile
# 環境変数ARCHに直接依存
build:
	gcc -arch $(ARCH) ...
```

✅ **良い例**:
```makefile
# 明示的なTARGET_ARCH変数
TARGET_ARCH ?= x86_64
MUSL_ARCH = $(if $(filter arm64,$(TARGET_ARCH)),aarch64,$(TARGET_ARCH))

build:
	gcc -arch $(MUSL_ARCH) ...
```

### 2. クロスコンパイルラッパーの作成

❌ **悪い例**:
```bash
# 毎回長いフラグを指定
clang --target=aarch64-linux-musl -fuse-ld=lld -B... -L... ...
```

✅ **良い例**:
```bash
# ラッパースクリプトで簡潔に
aarch64-linux-musl-gcc program.c
```

### 3. ビルド時パスの動的検出

❌ **悪い例**:
```bash
# ハードコードされたパス
MUSL_LIB="/usr/aarch64-linux-musl/lib"
```

✅ **良い例**:
```bash
# 実際のビルド出力から検出
if [ -d "${MUSL_INSTALL_DIR}/usr/lib" ]; then
    MUSL_LIB_DIR="${MUSL_INSTALL_DIR}/usr/lib"
fi
```

## 参考資料

### 関連ドキュメント

- [musl-libc Wiki](musl-libc.md) - muslビルドの詳細
- [Cross-Compilation Wiki](Cross-Compilation.md) - クロスコンパイルの基礎
- [Build-System Wiki](Build-System.md) - ビルドシステム全体

### 外部リンク

- [musl libc公式サイト](https://musl.libc.org/)
- [LLVM/Clang Documentation](https://clang.llvm.org/docs/)
- [OpenRC GitHub](https://github.com/OpenRC/openrc)
- [Meson Build System](https://mesonbuild.com/)

### コミット履歴

PR #19の主要コミット:

1. `cf4d20d` - OpenRCビルド修正: muslのcrt*.oファイルを使用
2. `3b218dd` - 廃止されたisnパッケージマネージャーのテスト削除
3. `ccc0ba6` - ARM64 OpenRCビルド修正: シンプルなmusl-clangアプローチに変更
4. `776ca91` - ARM64 OpenRCビルド修正: -staticフラグを追加してGCC依存を回避

## まとめ

ARM64ビルドの成功には以下の要素が重要でした:

1. **アーキテクチャ命名の統一**: 各ツールに応じた変換
2. **Clangツールチェイン**: LLVM/LLDによるクロスコンパイル
3. **muslスタートアップファイル**: GCC依存の排除
4. **動的パス解決**: ビルド環境に応じた柔軟な設定
5. **レガシーコード削除**: 廃止されたコンポーネントの整理

これらの修正により、Kimigayo OSはARM64アーキテクチャで完全にビルド可能になりました。

---

**最終更新**: 2025-12-31
**関連PR**: [#19](https://github.com/Kazuki-0731/Kimigayo/pull/19)
