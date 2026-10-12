# x86_64 Build Fix (GCC 15 対応)

> **当時の記録です（更新していません）。** 書かれている版・パッチ・手順は当時のもので、現在とは違います
> （カーネルは 6.18 系になり、この修正用のパッチは 2026-10-09 に不要になって削除、`-Wno-error` も外しました。
> BusyBox は v3.0.2 から動的リンクです）。現在の手順は
> [ビルドガイド](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/developer/BUILD_GUIDE.md) と
> [docs/troubleshooting/](https://github.com/Kazuki-0731/Kimigayo/tree/main/docs/troubleshooting) を見てください。


## 目次
1. [概要](#概要)
2. [背景と課題](#背景と課題)
3. [主な修正内容](#主な修正内容)
4. [技術的詳細](#技術的詳細)
5. [カーネルパッチの詳細](#カーネルパッチの詳細)
6. [トラブルシューティング](#トラブルシューティング)
7. [ベストプラクティス](#ベストプラクティス)
8. [参考資料](#参考資料)
9. [まとめ](#まとめ)

---

## 概要

Alpine Linux 3.23 (GCC 15.2.0) での x86_64 カーネル・BusyBox ビルドを可能にするための修正です。

**PR**: [#33 - x86 CI/CD ビルドの修正](https://github.com/Kazuki-0731/Kimigayo/pull/33)

**主な問題**:
- GCC 15 のデフォルト C 標準が C23 に変更され、`bool`、`true`、`false` がキーワード化
- Spectre/Meltdown 対策 (retpoline) が x86 realmode で利用不可
- BusyBox の `static-pie` リンク形式が検証スクリプトで認識されない

**影響範囲**:
- Linux kernel 6.6.11 (x86 realmode、EFI stub、圧縮ブートローダー)
- BusyBox 1.36.1
- CI/CD パイプライン

---

## 背景と課題

### Alpine Linux 3.23 の変更点

2024年12月3日にリリースされた Alpine Linux 3.23 では、**GCC 15.2.0** が採用されました。これにより以下の重大な変更が発生：

#### 1. C23 がデフォルト標準

```c
// GCC 14 以前: コンパイル成功
typedef _Bool bool;
enum { false = 0, true = 1 };

// GCC 15 (C23): エラー発生
// error: 'bool' cannot be defined via 'typedef'
// error: cannot use keyword 'false' as enumeration constant
```

**影響を受けるコード**:
- `include/linux/types.h`: `typedef _Bool bool;`
- `include/linux/stddef.h`: `enum { false = 0, true = 1 };`

#### 2. Spectre/Meltdown 対策の強化

GCC 15 では retpoline がデフォルトで有効化：

```
ld: arch/x86/realmode/rm/trampoline_64.o: in function `verify_cpu':
(.text+0x187): undefined reference to `__x86_return_thunk'
```

**根本原因**:
- x86 realmode は 16 ビットモードで動作
- `__x86_return_thunk` 関数のランタイムサポートがない
- retpoline は間接分岐を thunk 関数呼び出しに変換するため、realmode では使用不可

#### 3. セキュリティ機能の有効化

以下の機能が realmode で非対応：
- **スタック保護** (`-fstack-protector`): `__stack_chk_fail_local` が未定義
- **Intel CET** (`-fcf-protection`): Control-flow Enforcement Technology が realmode で利用不可
- **FPU/SIMD**: `-mno-80387 -mno-mmx -mno-sse -mno-sse2` が必要

#### 4. static-pie リンク形式

GCC 15 では静的リンクが `static-pie linked` として出力：

```bash
$ file busybox
busybox: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV),
         static-pie linked, BuildID[sha1]=..., with debug_info, not stripped
```

従来の検証コード：
```bash
# GCC 14 以前: "statically linked" と出力されていた
if file busybox | grep -q "statically linked"; then
    # OK
fi
# GCC 15: "static-pie linked" となり、検証失敗
```

---

## 主な修正内容

### 1. C 標準の明示的指定

#### カーネル全体の CFLAGS

`scripts/build-kernel.sh` で全コンパイル単位に GNU11 を指定：

```bash
# KCFLAGS: カーネルコード用
KCFLAGS="-std=gnu11 -Wno-error"

# HOSTCFLAGS: ホストツール (scripts/ など) 用
HOSTCFLAGS="-std=gnu11 -Wno-error"
```

#### x86 realmode 専用フラグ

x86_64 ビルド時のみ設定（ARM64 には realmode がないため除外）：

```bash
# scripts/build-kernel.sh (319-326行目)
if [ "$ARCH" = "arm64" ]; then
    # ARM64: REALMODE_CFLAGS なし
    make ARCH="$KERNEL_ARCH" LLVM=1 KCFLAGS="..." HOSTCFLAGS="..." "$MAKE_TARGET"
else
    # x86_64: realmode 用フラグを設定
    make ARCH="$KERNEL_ARCH" \
         KCFLAGS="-std=gnu11 -Wno-error" \
         HOSTCFLAGS="-std=gnu11 -Wno-error" \
         REALMODE_CFLAGS="-std=gnu11 -Wno-error -m16 \
                          -fno-stack-protector -fno-pie \
                          -fcf-protection=none \
                          -mno-80387 -mno-mmx -mno-sse -mno-sse2" \
         "$MAKE_TARGET"
fi
```

**各フラグの意味**:
- `-m16`: 16 ビットコード生成
- `-fno-stack-protector`: スタック保護無効化（`__stack_chk_fail_local` が realmode で未定義）
- `-fno-pie`: Position Independent Executable 無効化
- `-fcf-protection=none`: Intel CET 無効化
- `-mno-80387 -mno-mmx -mno-sse -mno-sse2`: FPU/SIMD 命令無効化

### 2. カーネルパッチの追加

#### a) realmode retpoline 除外パッチ

**ファイル**: `src/kernel/patches/0002-disable-retpoline-realmode.patch`

**対象**: `arch/x86/realmode/rm/Makefile`

**内容**:
```diff
--- a/arch/x86/realmode/rm/Makefile
+++ b/arch/x86/realmode/rm/Makefile
@@ -78,3 +78,13 @@
 KBUILD_CFLAGS	+= -fno-asynchronous-unwind-tables
 GCOV_PROFILE := n
 UBSAN_SANITIZE := n
+
+# GCC 15 compatibility: Remove retpoline and return thunk flags for realmode
+# Realmode code runs in 16-bit mode without runtime support for these mitigations
+KBUILD_CFLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(KBUILD_CFLAGS))
+KBUILD_CFLAGS := $(filter-out -fno-jump-tables,$(KBUILD_CFLAGS))
+KBUILD_CFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_CFLAGS))
+KBUILD_CFLAGS := $(filter-out $(RETPOLINE_VDSO_CFLAGS),$(KBUILD_CFLAGS))
+KBUILD_AFLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(KBUILD_AFLAGS))
+KBUILD_AFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_AFLAGS))
+
```

**除外されるフラグ**:
- `-mindirect-branch=thunk-extern`: 間接分岐を外部 thunk 関数に変換
- `-mfunction-return=thunk-extern`: 関数リターンを外部 thunk 関数に変換
- `-fno-jump-tables`: ジャンプテーブル無効化
- `$(RETPOLINE_CFLAGS)`: カーネルの retpoline フラグ変数
- `$(RETPOLINE_VDSO_CFLAGS)`: VDSO 用 retpoline フラグ

#### b) EFI stub GNU11 パッチ

**ファイル**: `src/kernel/patches/0003-efi-stub-std-gnu11.patch`

**対象**: `drivers/firmware/efi/libstub/Makefile`

**エラー例**:
```
./include/linux/stddef.h:11:9: error: cannot use keyword 'false' as enumeration constant
./include/linux/types.h:35:33: error: 'bool' cannot be defined via 'typedef'
```

**パッチ内容**:
```diff
--- a/drivers/firmware/efi/libstub/Makefile
+++ b/drivers/firmware/efi/libstub/Makefile
@@ -11,7 +11,8 @@ cflags-$(CONFIG_X86)		+= -m$(BITS) -D__KERNEL__ \
 				   -fPIC -fno-strict-aliasing -mno-red-zone \
 				   -mno-mmx -mno-sse -fshort-wchar \
 				   -Wno-pointer-sign \
-				   $(call cc-disable-warning, address-of-packed-member) \
+				   -std=gnu11 \
+				   $(call cc-disable-warning, address-of-packed-member) \
 				   $(call cc-disable-warning, gnu) \
 				   -fno-asynchronous-unwind-tables \
 				   $(CLANG_FLAGS)
```

#### c) x86 圧縮ブート GNU11 パッチ

**ファイル**: `src/kernel/patches/0004-x86-boot-compressed-std-gnu11.patch`

**対象**: `arch/x86/boot/compressed/Makefile`

**エラー例**:
```
arch/x86/boot/compressed/string.c: error: cannot use keyword 'false' as enumeration constant
arch/x86/boot/compressed/cmdline.c: error: 'bool' cannot be defined via 'typedef'
```

**パッチ内容**:
```diff
--- a/arch/x86/boot/compressed/Makefile
+++ b/arch/x86/boot/compressed/Makefile
@@ -50,6 +50,7 @@ KBUILD_CFLAGS := -m$(BITS) -O2 $(CLANG_FLAGS)
 KBUILD_CFLAGS += -fno-strict-aliasing -fPIE
 KBUILD_CFLAGS += -Wundef
 KBUILD_CFLAGS += -DDISABLE_BRANCH_PROFILING
+KBUILD_CFLAGS += -std=gnu11
 cflags-$(CONFIG_X86_32) := -march=i386
 cflags-$(CONFIG_X86_64) := -mcmodel=small -mno-red-zone
 KBUILD_CFLAGS += $(cflags-y)
```

### 3. CONFIG_RETPOLINE の無効化

カーネル設定で retpoline を無効化：

```bash
# scripts/build-kernel.sh (210-215行目)
if [ "$ARCH" = "x86_64" ]; then
    scripts/config --disable RETPOLINE
    log_info "Retpoline disabled for GCC 15 compatibility"
fi
```

**理由**:
- realmode コードで `__x86_return_thunk` が未定義
- カーネル全体で retpoline を無効化することで根本的に解決

**セキュリティへの影響**:
- Spectre v2 対策が無効化される
- コンテナ OS として使用する場合、ホスト側の保護機構に依存

### 4. BusyBox 静的リンク検証の修正

`static-pie linked` を認識するように修正：

```bash
# scripts/build-busybox.sh (262-270行目)
# 修正前
if file busybox | grep -q "statically linked"; then
    log_success "BusyBox is statically linked"
fi

# 修正後
if file busybox | grep -qE "(statically linked|static-pie linked)"; then
    log_success "BusyBox is statically linked"
fi
```

**static-pie とは**:
- Position Independent Executable (PIE) の静的リンク版
- ASLR (Address Space Layout Randomization) に対応
- セキュリティ向上のため GCC 15 で採用

---

## 技術的詳細

### x86 realmode とは

x86 realmode は、x86 アーキテクチャの **16 ビット動作モード** です。

#### 特徴

1. **メモリアドレッシング**
   - セグメント + オフセット方式
   - 最大 1 MB (2^20 バイト) のメモリアクセス
   - リニアアドレス = セグメント × 16 + オフセット

2. **命令セット**
   - 8086/8088 互換の 16 ビット命令
   - FPU/SIMD 命令は使用不可
   - 32 ビット/64 ビット命令は使用不可（保護モード後のみ）

3. **ブートプロセスでの役割**
   ```
   BIOS 起動
     ↓
   realmode (16ビット)  ← ここでカーネルの初期化コードが実行
     ↓
   保護モード (32ビット)
     ↓
   ロングモード (64ビット)
   ```

#### realmode のコード例

```asm
# arch/x86/realmode/rm/trampoline_64.S

# 16ビットコードセクション
    .code16

verify_cpu:
    # CPU が 64 ビットをサポートしているか確認
    pushfl
    popl    %eax
    movl    %eax, %edx
    xorl    $0x00200000, %eax
    pushl   %eax
    popfl
    pushfl
    popl    %eax
    xorl    %edx, %eax
    # ...
    # GCC 15 では、ここに retpoline の __x86_return_thunk が
    # 挿入されるが、realmode には存在しないためリンクエラー
```

#### realmode で使えない機能

| 機能 | 理由 |
|------|------|
| retpoline (`__x86_return_thunk`) | ランタイムサポートがない |
| スタック保護 (`__stack_chk_fail_local`) | ランタイムライブラリがない |
| Intel CET | ハードウェア機能が無効 |
| FPU/SIMD | CR0 レジスタで無効化されている |
| PIE (Position Independent Executable) | リロケーション機能がない |

#### ARM64 との違い

| 項目 | x86_64 | ARM64 |
|------|--------|-------|
| ブート方式 | BIOS → realmode → 保護モード | UEFI → 64ビット直接起動 |
| realmode | 必要 | **不要** |
| REALMODE_CFLAGS | 必要 | **不要** |

**重要**: ARM64 には realmode が存在しないため、`REALMODE_CFLAGS` を設定してはいけません。

### GCC 15 の主な変更点

#### 1. デフォルト C 標準の変更

| GCC バージョン | デフォルト標準 | bool/true/false |
|---------------|---------------|-----------------|
| GCC 14 以前 | gnu17 (C17 + GNU 拡張) | typedef/enum で定義可能 |
| GCC 15 | **gnu23 (C23 + GNU 拡張)** | **キーワード（予約語）** |

#### 2. C23 の新機能

```c
// C23 での bool の扱い
// #include <stdbool.h> が不要になった

// C17 まで
#include <stdbool.h>  // bool, true, false を定義
typedef int my_bool;   // OK

// C23
// bool は組み込みキーワード
typedef int bool;      // エラー: bool は再定義不可
enum { false = 0 };    // エラー: false は予約語
```

#### 3. セキュリティ機能の強化

```bash
# GCC 14 以前
$ gcc -v 2>&1 | grep "configure"
--disable-default-pie

# GCC 15
$ gcc -v 2>&1 | grep "configure"
--enable-default-pie           # PIE がデフォルトで有効
--enable-link-mutex            # リンク時の保護強化
```

### retpoline とは

**Retpoline** (Return Trampoline) は、Spectre v2 脆弱性対策のための技術です。

#### Spectre v2 脆弱性

```c
// 脆弱なコード例
void vulnerable_function(unsigned long index) {
    if (index < array_size) {
        // 分岐予測により、index >= array_size でも
        // 投機的実行で以下のコードが実行される可能性
        unsigned char value = array[index];

        // サイドチャネル攻撃で value の値を推測可能
        dummy_array[value * 4096];
    }
}
```

#### retpoline の動作

**通常の間接呼び出し**:
```asm
# 間接呼び出し (脆弱)
jmp *%rax              # CPU は分岐予測を使用 → Spectre v2 の対象
```

**retpoline を使用**:
```asm
# retpoline (安全)
call __x86_return_thunk
# ...
__x86_return_thunk:
    pause              # 投機的実行を停止
    lfence             # メモリフェンス
    ret                # 分岐予測を使わずリターン
```

#### realmode で使えない理由

```
ld: arch/x86/realmode/rm/trampoline_64.o: in function `verify_cpu':
(.text+0x187): undefined reference to `__x86_return_thunk'
```

**原因**:
1. `__x86_return_thunk` は **カーネル本体** (`arch/x86/lib/retpoline.S`) で定義
2. realmode コードは **独立したバイナリ** (`arch/x86/realmode/rm/realmode.bin`)
3. realmode 実行時はカーネル本体がロードされていない
4. → `__x86_return_thunk` にアクセス不可

**解決策**:
- realmode から retpoline フラグを除外（パッチ 0002）
- CONFIG_RETPOLINE を無効化

### static-pie リンク形式

#### PIE (Position Independent Executable) とは

**通常の実行ファイル**:
```
0x400000: プログラム開始アドレス (固定)
    ↓
攻撃者がアドレスを予測しやすい
```

**PIE 実行ファイル**:
```
0x7f8a2b000000: プログラム開始アドレス (実行ごとにランダム化)
    ↓
ASLR により攻撃が困難
```

#### static vs static-pie

| リンク方式 | ASLR 対応 | 動的リンク | セキュリティ |
|-----------|----------|-----------|-------------|
| static | ✗ | ✗ | 低 |
| dynamic | ✓ | ✓ | 中 |
| **static-pie** | **✓** | **✗** | **高** |

**BusyBox での採用理由**:
- 静的リンクで依存ライブラリ不要
- ASLR でセキュリティ向上
- GCC 15 でデフォルト化

#### 検出方法

```bash
# file コマンド
$ file busybox
# GCC 14: "statically linked"
# GCC 15: "static-pie linked"

# ldd コマンド（どちらも静的リンク）
$ ldd busybox
# not a dynamic executable

# readelf コマンド
$ readelf -h busybox | grep Type
# GCC 14: Type: EXEC (Executable file)
# GCC 15: Type: DYN (Position-Independent Executable file)
```

---

## カーネルパッチの詳細

### パッチ適用の流れ

```bash
# scripts/apply-kernel-patches.sh が自動実行

1. カーネルソースのダウンロード
   ↓
2. パッチファイルの検索 (src/kernel/patches/*.patch)
   ↓
3. パッチの適用 (patch -p1 < パッチファイル)
   ↓
4. 適用済みマーカーの作成 (.kimigayo-patches-applied)
```

### パッチ 0002: realmode retpoline 除外

#### 適用対象ファイル

```bash
arch/x86/realmode/rm/Makefile
```

#### パッチ適用前の状態

```makefile
# arch/x86/realmode/rm/Makefile (Linux 6.6.11)

KBUILD_CFLAGS := $(REALMODE_CFLAGS) -D_SETUP -D_WAKEUP \
                   -I$(srctree)/arch/x86/boot
KBUILD_AFLAGS := $(KBUILD_CFLAGS) -D__ASSEMBLY__
KBUILD_CFLAGS += -fno-asynchronous-unwind-tables

# この時点で、親 Makefile から retpoline フラグが継承されている:
# - -mindirect-branch=thunk-extern
# - -mfunction-return=thunk-extern
# - $(RETPOLINE_CFLAGS)

GCOV_PROFILE := n
UBSAN_SANITIZE := n
```

#### パッチ適用後の状態

```makefile
KBUILD_CFLAGS := $(REALMODE_CFLAGS) -D_SETUP -D_WAKEUP \
                   -I$(srctree)/arch/x86/boot
KBUILD_AFLAGS := $(KBUILD_CFLAGS) -D__ASSEMBLY__
KBUILD_CFLAGS += -fno-asynchronous-unwind-tables

# GCC 15 compatibility: Remove retpoline and return thunk flags for realmode
# Realmode code runs in 16-bit mode without runtime support for these mitigations
KBUILD_CFLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(KBUILD_CFLAGS))
KBUILD_CFLAGS := $(filter-out -fno-jump-tables,$(KBUILD_CFLAGS))
KBUILD_CFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_CFLAGS))
KBUILD_CFLAGS := $(filter-out $(RETPOLINE_VDSO_CFLAGS),$(KBUILD_CFLAGS))
KBUILD_AFLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(KBUILD_AFLAGS))
KBUILD_AFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_AFLAGS))

GCOV_PROFILE := n
UBSAN_SANITIZE := n
```

#### filter-out の動作

```makefile
# 例: retpoline フラグの除外
ORIGINAL_FLAGS := -std=gnu11 -mindirect-branch=thunk-extern -mno-mmx -mfunction-return=thunk-extern

# パターンマッチで除外
FILTERED_FLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(ORIGINAL_FLAGS))

# 結果
FILTERED_FLAGS = -std=gnu11 -mno-mmx
```

### パッチ 0003: EFI stub GNU11

#### EFI stub とは

**EFI stub** は、UEFI ファームウェアから直接起動可能なカーネル形式です。

```
UEFI ファームウェア
    ↓
EFI stub (drivers/firmware/efi/libstub/)
    ↓
カーネル本体の展開と起動
```

#### 適用対象ファイル

```bash
drivers/firmware/efi/libstub/Makefile
```

#### パッチの詳細

```diff
--- a/drivers/firmware/efi/libstub/Makefile
+++ b/drivers/firmware/efi/libstub/Makefile
@@ -11,7 +11,8 @@ cflags-$(CONFIG_X86) += -m$(BITS) -D__KERNEL__ \
                            -fPIC -fno-strict-aliasing -mno-red-zone \
                            -mno-mmx -mno-sse -fshort-wchar \
                            -Wno-pointer-sign \
-                           $(call cc-disable-warning, address-of-packed-member) \
+                           -std=gnu11 \  # ← 追加
+                           $(call cc-disable-warning, address-of-packed-member) \
                            $(call cc-disable-warning, gnu) \
                            -fno-asynchronous-unwind-tables \
                            $(CLANG_FLAGS)
```

#### なぜ EFI stub だけ独自の CFLAGS を持つのか

```makefile
# 通常のカーネルコード
KBUILD_CFLAGS = -Wall -Wundef -Werror=strict-prototypes ...

# EFI stub (x86)
cflags-$(CONFIG_X86) := -m$(BITS) -D__KERNEL__ \
                         -fPIC -fno-strict-aliasing ...

# ARM64 は KBUILD_CFLAGS を再利用
cflags-y := $(KBUILD_CFLAGS)
cflags-$(CONFIG_ARM64) += -fpie ...
```

**理由**:
- x86 の EFI stub は特殊な要件がある（PIC、red-zone 無効化など）
- ARM64 は通常のカーネル CFLAGS で十分

### パッチ 0004: x86 圧縮ブート GNU11

#### 圧縮ブートローダーとは

```
ブートプロセス:
    realmode コード (16ビット)
        ↓
    圧縮ブートローダー (32/64ビット) ← ここ
        ↓
    展開されたカーネル (64ビット)
```

**役割**:
1. カーネルイメージの展開 (gzip/xz など)
2. 初期メモリマップの設定
3. 保護モード/ロングモードへの移行

#### 適用対象ファイル

```bash
arch/x86/boot/compressed/Makefile
```

#### パッチの詳細

```diff
--- a/arch/x86/boot/compressed/Makefile
+++ b/arch/x86/boot/compressed/Makefile
@@ -50,6 +50,7 @@ KBUILD_CFLAGS := -m$(BITS) -O2 $(CLANG_FLAGS)
 KBUILD_CFLAGS += -fno-strict-aliasing -fPIE
 KBUILD_CFLAGS += -Wundef
 KBUILD_CFLAGS += -DDISABLE_BRANCH_PROFILING
+KBUILD_CFLAGS += -std=gnu11  # ← 追加
 cflags-$(CONFIG_X86_32) := -march=i386
 cflags-$(CONFIG_X86_64) := -mcmodel=small -mno-red-zone
 KBUILD_CFLAGS += $(cflags-y)
```

#### 影響を受けるファイル

```bash
arch/x86/boot/compressed/
├── string.c          # 文字列操作関数
├── cmdline.c         # カーネルコマンドライン解析
├── efi.c             # EFI サポート
├── misc.c            # 展開処理
└── ...
```

すべて `include/linux/types.h` と `include/linux/stddef.h` をインクルードするため、C23 エラーの影響を受けます。

---

## トラブルシューティング

### 問題 1: `__x86_return_thunk` 未定義エラー

#### エラーメッセージ

```
ld: arch/x86/realmode/rm/trampoline_64.o: in function `verify_cpu':
(.text+0x187): undefined reference to `__x86_return_thunk'
ld: (.text+0x18e): undefined reference to `__x86_return_thunk'
```

#### 原因

1. カーネルで `CONFIG_RETPOLINE=y` が有効
2. GCC が realmode コードにも retpoline コードを挿入
3. realmode バイナリには `__x86_return_thunk` が含まれていない

#### 解決策

**方法 1**: パッチ 0002 を適用（推奨）

```bash
# パッチが正しく適用されているか確認
cd /build/kimigayo/build/kernel-src/linux-6.6.11
grep "filter-out.*RETPOLINE" arch/x86/realmode/rm/Makefile

# 出力例
KBUILD_CFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_CFLAGS))
```

**方法 2**: CONFIG_RETPOLINE を無効化

```bash
# scripts/build-kernel.sh の apply_security_hardening() で実行
scripts/config --disable RETPOLINE
```

**方法 3**: 両方を実施（最も確実）

現在の実装では両方を実施しています。

#### 検証方法

```bash
# realmode バイナリに __x86_return_thunk が含まれていないことを確認
nm arch/x86/realmode/rm/realmode.elf | grep return_thunk
# 何も出力されなければ OK
```

### 問題 2: C23 キーワードエラー

#### エラーメッセージ

```
./include/linux/stddef.h:11:9: error: cannot use keyword 'false' as enumeration constant
   11 |         false   = 0,
      |         ^~~~~
./include/linux/types.h:35:33: error: 'bool' cannot be defined via 'typedef'
   35 | typedef _Bool                   bool;
      |                                 ^~~~
```

#### 原因

GCC 15 のデフォルト C 標準が C23 になり、`bool`、`true`、`false` がキーワード化されました。

#### 影響範囲の確認

```bash
# エラーが発生しているファイルを特定
grep -r "error: cannot use keyword 'false'" build/logs/kernel-build.log | \
    sed 's/:.*//' | sort -u

# 出力例
drivers/firmware/efi/libstub/efi-stub-helper.c
arch/x86/boot/compressed/string.c
arch/x86/boot/compressed/cmdline.c
```

#### 解決策

**エラー箇所ごとにパッチを適用**:

| エラー発生場所 | パッチ | 対象 Makefile |
|---------------|--------|--------------|
| EFI stub | 0003 | `drivers/firmware/efi/libstub/Makefile` |
| 圧縮ブート | 0004 | `arch/x86/boot/compressed/Makefile` |
| realmode | REALMODE_CFLAGS | `scripts/build-kernel.sh` |

**全体的な対策**:

```bash
# scripts/build-kernel.sh で全体に適用
KCFLAGS="-std=gnu11 -Wno-error"
HOSTCFLAGS="-std=gnu11 -Wno-error"
```

#### 検証方法

```bash
# ビルドログで C23 エラーがないことを確認
grep "error: cannot use keyword" build/logs/kernel-build.log
# 何も出力されなければ OK

grep "error: 'bool' cannot be defined" build/logs/kernel-build.log
# 何も出力されなければ OK
```

### 問題 3: BusyBox "not statically linked" エラー

#### エラーメッセージ

```
[ERROR] BusyBox is not statically linked!
busybox: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV),
         static-pie linked, BuildID[sha1]=..., with debug_info, not stripped
```

#### 原因

GCC 15 では `static-pie linked` として出力されるが、検証スクリプトが `statically linked` のみを認識していた。

#### 解決策

`scripts/build-busybox.sh` の検証コードを修正：

```bash
# 修正前
if file busybox | grep -q "statically linked"; then

# 修正後
if file busybox | grep -qE "(statically linked|static-pie linked)"; then
```

#### 検証方法

```bash
# BusyBox が本当に静的リンクされているか確認
ldd busybox
# 出力: "not a dynamic executable" → OK

# シンボルテーブルの確認
nm busybox | grep -E "(GLIBC|NEEDED)"
# 何も出力されなければ OK（外部ライブラリ依存なし）

# ELF ヘッダーの確認
readelf -d busybox
# 出力: "There is no dynamic section in this file." → OK
```

### 問題 4: ARM64 ビルドで realmode エラー

#### エラーメッセージ

```
error: unrecognized command line option '-m16'
```

#### 原因

ARM64 ビルドに x86 の `REALMODE_CFLAGS` が渡されている。

ARM64 には realmode が存在しないため、`-m16` などの x86 固有フラグは不要。

#### 解決策

`scripts/build-kernel.sh` でアーキテクチャごとに分離：

```bash
# ARM64: REALMODE_CFLAGS なし
if [ "$ARCH" = "arm64" ]; then
    make ARCH="$KERNEL_ARCH" LLVM=1 \
         KCFLAGS="-std=gnu11 -Wno-error" \
         HOSTCFLAGS="-std=gnu11 -Wno-error" \
         "$MAKE_TARGET"
else
    # x86_64: REALMODE_CFLAGS を設定
    make ARCH="$KERNEL_ARCH" \
         KCFLAGS="-std=gnu11 -Wno-error" \
         HOSTCFLAGS="-std=gnu11 -Wno-error" \
         REALMODE_CFLAGS="..." \
         "$MAKE_TARGET"
fi
```

#### 検証方法

```bash
# ARM64 ビルドログで -m16 が使われていないことを確認
grep "\-m16" build/logs/kernel-build.log
# 何も出力されなければ OK
```

### 問題 5: パッチ適用失敗

#### エラーメッセージ

```
[PATCH] Applying patch: 0002-disable-retpoline-realmode.patch
1 out of 1 hunk FAILED
[WARN] Patch already applied or not applicable: 0002-disable-retpoline-realmode.patch
```

#### 原因

1. パッチのコンテキスト行が一致しない
2. パッチのフォーマットが正しくない
3. すでに手動で適用済み

#### 解決策

**手動でパッチ内容を確認**:

```bash
# パッチファイルの内容を表示
cat src/kernel/patches/0002-disable-retpoline-realmode.patch

# 対象ファイルの該当行を確認
cd build/kernel-src/linux-6.6.11
sed -n '75,82p' arch/x86/realmode/rm/Makefile
```

**dry-run でテスト**:

```bash
cd build/kernel-src/linux-6.6.11
patch -p1 --dry-run < /path/to/0002-disable-retpoline-realmode.patch

# 成功: "patching file ..."
# 失敗: "Hunk #1 FAILED"
```

**手動適用**:

```bash
# パッチの内容を手動で追加
cd build/kernel-src/linux-6.6.11
cat >> arch/x86/realmode/rm/Makefile << 'EOF'

# GCC 15 compatibility: Remove retpoline and return thunk flags for realmode
KBUILD_CFLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(KBUILD_CFLAGS))
KBUILD_CFLAGS := $(filter-out -fno-jump-tables,$(KBUILD_CFLAGS))
KBUILD_CFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_CFLAGS))
KBUILD_CFLAGS := $(filter-out $(RETPOLINE_VDSO_CFLAGS),$(KBUILD_CFLAGS))
KBUILD_AFLAGS := $(filter-out -mindirect-branch=% -mfunction-return=%,$(KBUILD_AFLAGS))
KBUILD_AFLAGS := $(filter-out $(RETPOLINE_CFLAGS),$(KBUILD_AFLAGS))

EOF
```

---

## ベストプラクティス

### 1. アーキテクチャ固有の設定を分離

**良い例**:
```bash
if [ "$ARCH" = "arm64" ]; then
    # ARM64 専用設定
    make LLVM=1 ...
elif [ "$ARCH" = "x86_64" ]; then
    # x86_64 専用設定
    make REALMODE_CFLAGS="..." ...
fi
```

**悪い例**:
```bash
# すべてのアーキテクチャに同じフラグを渡す
make REALMODE_CFLAGS="-m16 ..." ...  # ARM64 でエラー
```

### 2. C 標準を明示的に指定

**良い例**:
```bash
# 常に C 標準を明示
KCFLAGS="-std=gnu11 -Wno-error"
```

**悪い例**:
```bash
# GCC のデフォルトに依存（GCC 15 では C23 になる）
KCFLAGS="-Wno-error"
```

### 3. セキュリティ機能の無効化は最小限に

**現在の実装**:
```bash
# realmode のみ retpoline を無効化
# カーネル全体では CONFIG_RETPOLINE を無効化
```

**理想的な実装**:
```bash
# realmode のみ無効化、カーネル本体は有効を維持
# → 現状の GCC 15 + kernel 6.6.11 では困難
```

### 4. パッチは最小限の変更にする

**良い例**:
```diff
+KBUILD_CFLAGS += -std=gnu11
```

**悪い例**:
```diff
-KBUILD_CFLAGS := -m$(BITS) -O2
+KBUILD_CFLAGS := -std=gnu11 -m$(BITS) -O2
# 既存の設定を全部書き直す（メンテナンス困難）
```

### 5. ビルドログを詳細に確認

**推奨**:
```bash
# ビルドログを保存して後で確認
make ... 2>&1 | tee build.log

# エラーパターンを検索
grep -E "error:|warning:" build.log
```

### 6. CI/CD で複数アーキテクチャをテスト

**現在の CI 設定**:
```yaml
# .github/workflows/ci.yml
strategy:
  matrix:
    arch: [x86_64, arm64]
    variant: [minimal, standard]
```

すべての組み合わせでビルドを検証することで、アーキテクチャ固有の問題を早期発見。

---

## 参考資料

### 公式ドキュメント

1. **GCC 15 Changes**
   - https://gcc.gnu.org/gcc-15/changes.html
   - C23 デフォルト化、セキュリティ機能の強化

2. **Linux Kernel Documentation**
   - https://docs.kernel.org/admin-guide/efi-stub.html
   - EFI stub の仕組み

3. **C23 Standard (N3096)**
   - https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3096.pdf
   - `bool`、`true`、`false` のキーワード化

### コミュニティリソース

1. **Microsoft WSL Issue #12971**
   - https://github.com/microsoft/WSL/discussions/12971
   - GCC 15 で kernel 6.6.y のビルド失敗の報告

2. **Nathan Chancellor のパッチ**
   - https://lore.kernel.org/all/20250121-x86-use-std-consistently-gcc-15-v1-1-8ab0acf645cb@kernel.org/
   - x86 boot compressed で `-std=gnu11` を使用

3. **Fedora Kernel Patches**
   - https://www.mail-archive.com/kernel@lists.fedoraproject.org/msg18267.html
   - EFI libstub の `-std=gnu11` パッチ

### Alpine Linux リソース

1. **Alpine Linux 3.23 Release Notes**
   - リリース日: 2024-12-03
   - GCC 15.2.0 採用

2. **Alpine Linux Package: gcc**
   - https://pkgs.alpinelinux.org/packages?name=gcc&branch=v3.23
   - GCC 15.2.0-r2

### Spectre/Meltdown リソース

1. **Spectre & Meltdown**
   - https://spectreattack.com/
   - 脆弱性の概要

2. **Retpoline: A Branch Target Injection Mitigation**
   - https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/retpoline-branch-target-injection-mitigation.html
   - retpoline の技術詳細

### 関連 PR

1. **PR#19: ARM64 Build Fix**
   - https://github.com/Kazuki-0731/Kimigayo/pull/19
   - ARM64 の GCC 15 対応

2. **PR#33: x86_64 Build Fix**
   - https://github.com/Kazuki-0731/Kimigayo/pull/33
   - 本ドキュメントの対象

---

## まとめ

### 修正の全体像

```
GCC 15 (Alpine 3.23)
    ↓
┌─────────────────────────────────────┐
│ 問題                                │
├─────────────────────────────────────┤
│ 1. C23 デフォルト                   │
│    → bool/true/false がキーワード   │
│ 2. retpoline 強化                   │
│    → __x86_return_thunk 未定義     │
│ 3. static-pie リンク                │
│    → 検証スクリプトが認識せず       │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ 解決策                              │
├─────────────────────────────────────┤
│ スクリプト修正:                     │
│ • KCFLAGS/HOSTCFLAGS に -std=gnu11  │
│ • x86_64 のみ REALMODE_CFLAGS 設定  │
│ • CONFIG_RETPOLINE 無効化           │
│ • static-pie 認識                   │
│                                     │
│ カーネルパッチ:                     │
│ • 0002: realmode retpoline 除外     │
│ • 0003: EFI stub -std=gnu11         │
│ • 0004: 圧縮ブート -std=gnu11       │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ 結果                                │
├─────────────────────────────────────┤
│ ✅ x86_64 カーネルビルド成功        │
│ ✅ BusyBox ビルド成功               │
│ ✅ CI/CD パイプライン正常化         │
└─────────────────────────────────────┘
```

### 主要な学び

1. **C 標準の重要性**
   - GCC のデフォルトに依存せず、明示的に指定する
   - `-std=gnu11` で一貫性を保つ

2. **アーキテクチャの違い**
   - x86_64 には realmode がある
   - ARM64 には realmode がない
   - フラグを正しく分離する

3. **セキュリティと互換性のバランス**
   - retpoline は重要なセキュリティ機能
   - realmode では使用不可という制約
   - 適切なトレードオフが必要

4. **パッチの作成**
   - 最小限の変更にする
   - コンテキスト行を正確に合わせる
   - unified diff 形式を使用

5. **CI/CD の重要性**
   - 複数アーキテクチャでテスト
   - ビルドログを詳細に確認
   - 早期に問題を検出

### 次のステップ

1. **セキュリティの強化**
   - カーネル 6.7+ へのアップグレード（retpoline 対応改善）
   - realmode のみ retpoline 無効化、カーネル本体は有効化

2. **パッチの上流化**
   - Linux kernel メーリングリストへの提案
   - GCC 15 対応の標準化

3. **ドキュメントの充実**
   - トラブルシューティングの追加
   - ベストプラクティスの共有

4. **自動化の改善**
   - パッチ適用の自動検証
   - CI/CD パイプラインの高速化

---

**最終更新**: 2026-01-01
**対象バージョン**: Alpine Linux 3.23, GCC 15.2.0, Linux 6.6.11
**関連 PR**: [#33](https://github.com/Kazuki-0731/Kimigayo/pull/33)
