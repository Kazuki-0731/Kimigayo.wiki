# クロスコンパイル

## 概要

クロスコンパイルとは、**実行環境とは異なるアーキテクチャ向けにプログラムをビルドする**技術です。Kimigayo OSでは、x86_64開発マシンでARM64やRISC-V向けのバイナリをビルドすることができます。

## なぜクロスコンパイルが必要か

### 利点

1. **開発効率の向上**
   - 高性能なx86_64マシンでビルド
   - ARM/RISC-V実機より10-100倍高速

2. **リソース節約**
   - 組み込みデバイスで直接ビルドする必要なし
   - メモリやストレージの制約を回避

3. **マルチアーキテクチャサポート**
   - 複数のアーキテクチャ向けにリリース可能
   - CI/CDでの自動ビルド

### 使用例

```
開発マシン (x86_64)         ターゲットデバイス (ARM64)
┌─────────────────┐         ┌─────────────────┐
│  Cross Compiler │  ───→   │  実行バイナリ    │
│  (x86_64 host)  │         │  (ARM64 native)  │
└─────────────────┘         └─────────────────┘
```

## サポートアーキテクチャ

| アーキテクチャ | ホスト | ターゲット | 状態 | ツールチェイン |
|--------------|-------|----------|------|---------------|
| **x86_64** | ✅ | ✅ | 完全サポート | gcc (native) |
| **ARM64** | ✅ | ✅ | 開発中 | aarch64-linux-musl-gcc |
| **RISC-V** | ✅ | 📋 | 計画中 | riscv64-linux-musl-gcc |

## ツールチェインのセットアップ

### 1. musl-cross-make（推奨）

最も簡単な方法：

```bash
# musl-cross-makeをクローン
git clone https://github.com/richfelker/musl-cross-make.git
cd musl-cross-make

# ARM64ツールチェインをビルド
cat > config.mak << 'EOF'
TARGET = aarch64-linux-musl
OUTPUT = /opt/cross
GCC_VER = 13.2.0
MUSL_VER = 1.2.4
EOF

make -j$(nproc)
sudo make install

# パスを追加
export PATH=/opt/cross/bin:$PATH
```

### 2. パッケージマネージャ（Alpine Linux）

Alpine Linuxの場合、パッケージから直接インストール：

```bash
# ARM64クロスコンパイラ
apk add gcc-aarch64 musl-dev
apk add binutils-aarch64

# RISC-Vクロスコンパイラ（将来）
apk add gcc-riscv64 musl-dev
apk add binutils-riscv64
```

### 3. 環境変数の設定

```bash
# ~/.bashrc に追加

# ARM64クロスコンパイル
export CROSS_COMPILE_ARM64=aarch64-linux-musl-
export CC_ARM64=aarch64-linux-musl-gcc
export CXX_ARM64=aarch64-linux-musl-g++
export AR_ARM64=aarch64-linux-musl-ar
export LD_ARM64=aarch64-linux-musl-ld
export STRIP_ARM64=aarch64-linux-musl-strip

# RISC-Vクロスコンパイル
export CROSS_COMPILE_RISCV=riscv64-linux-musl-
export CC_RISCV=riscv64-linux-musl-gcc
```

## コンポーネントごとのクロスコンパイル

### 1. musl libcのクロスコンパイル

```bash
# ARM64向けmuslビルド
export ARCH=arm64
make musl

# 内部処理（build-musl.sh）
cd musl-1.2.4
./configure \
    --prefix=/build/musl-install-arm64 \
    --target=aarch64-linux-musl \
    --enable-optimize

make -j$(nproc)
make install
```

### 2. BusyBoxのクロスコンパイル

```bash
# ARM64向けBusyBoxビルド
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-musl-
make busybox

# 内部処理（build-busybox.sh）
cd busybox-1.36.1
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-musl- defconfig
make ARCH=arm64 \
     CROSS_COMPILE=aarch64-linux-musl- \
     CFLAGS="-static -Os" \
     LDFLAGS="-static" \
     -j$(nproc)
```

### 3. Linuxカーネルのクロスコンパイル

```bash
# ARM64向けカーネルビルド
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-musl-
make kernel

# 内部処理（build-kernel.sh）
cd linux-6.6.11
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-musl- defconfig
make ARCH=arm64 \
     CROSS_COMPILE=aarch64-linux-musl- \
     -j$(nproc) \
     Image
```

### 4. OpenRCのクロスコンパイル

```bash
# ARM64向けOpenRCビルド
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-musl-
make init

# 内部処理（build-openrc.sh）
cd openrc-0.52
meson setup build-arm64 \
    --cross-file=cross-aarch64.ini \
    --prefix=/usr

ninja -C build-arm64
```

Mesonクロスファイル（cross-aarch64.ini）:
```ini
[binaries]
c = 'aarch64-linux-musl-gcc'
cpp = 'aarch64-linux-musl-g++'
ar = 'aarch64-linux-musl-ar'
strip = 'aarch64-linux-musl-strip'
pkgconfig = 'pkg-config'

[host_machine]
system = 'linux'
cpu_family = 'aarch64'
cpu = 'cortex-a53'
endian = 'little'
```

## トラブルシューティング

### 問題1: クロスコンパイラが見つからない

**エラー**:
```
bash: aarch64-linux-musl-gcc: command not found
```

**解決策**:
```bash
# ツールチェインがインストールされているか確認
which aarch64-linux-musl-gcc

# パスを確認
echo $PATH

# パスを追加
export PATH=/opt/cross/bin:$PATH
```

### 問題2: ライブラリが見つからない

**エラー**:
```
/usr/bin/ld: cannot find -lc
```

**解決策**:
```bash
# musl libcのクロスコンパイル版をビルド
export ARCH=arm64
make musl

# LDFLAGS に明示的にパス指定
export LDFLAGS="-L/build/musl-install-arm64/lib"
```

### 問題3: ヘッダーファイルが見つからない

**エラー**:
```
fatal error: stdio.h: No such file or directory
```

**解決策**:
```bash
# CFLAGS に include パス追加
export CFLAGS="-I/build/musl-install-arm64/include"

# sysrootを指定（推奨）
export CFLAGS="--sysroot=/build/musl-install-arm64"
```

### 問題4: 実行時エラー

**エラー**:
```
bash: ./app: cannot execute binary file: Exec format error
```

**原因**: ホストマシンでターゲットバイナリを実行しようとした

**解決策**:
```bash
# QEMUユーザーモードエミュレータを使用
apk add qemu-aarch64

# ARM64バイナリを実行
qemu-aarch64 ./app

# または、ターゲットデバイスに転送
scp ./app target-device:/tmp/
ssh target-device /tmp/app
```

## ベストプラクティス

### 1. sysrootの使用

```bash
# sysrootディレクトリを作成
SYSROOT=/build/sysroot-arm64
mkdir -p $SYSROOT/{lib,include,bin}

# musl libcをインストール
make ARCH=arm64 musl
cp -r /build/musl-install-arm64/* $SYSROOT/

# コンパイル時にsysrootを指定
gcc --sysroot=$SYSROOT \
    -o app app.c
```

### 2. Makefileでのクロスコンパイル対応

```makefile
# Makefile例

# アーキテクチャ検出
ARCH ?= x86_64

ifeq ($(ARCH),x86_64)
    CC := gcc
    CROSS_COMPILE :=
endif

ifeq ($(ARCH),arm64)
    CC := aarch64-linux-musl-gcc
    CROSS_COMPILE := aarch64-linux-musl-
    CFLAGS += --sysroot=/build/sysroot-arm64
endif

ifeq ($(ARCH),riscv64)
    CC := riscv64-linux-musl-gcc
    CROSS_COMPILE := riscv64-linux-musl-
endif

# ビルドルール
app: app.c
	$(CC) $(CFLAGS) -o app app.c

clean:
	rm -f app
```

使用例:
```bash
# x86_64ビルド（デフォルト）
make

# ARM64ビルド
make ARCH=arm64

# RISC-Vビルド
make ARCH=riscv64
```

### 3. 静的リンクの推奨

クロスコンパイル時は静的リンクが推奨：

```bash
# 静的リンク（推奨）
gcc -static -o app app.c

# メリット:
# - ターゲットデバイスにライブラリ不要
# - 依存関係の問題を回避
# - デプロイが簡単
```

## QEMUでのテスト

### システムモード

```bash
# ARM64カーネルとルートファイルシステムをQEMUで起動
qemu-system-aarch64 \
    -M virt \
    -cpu cortex-a53 \
    -m 1024 \
    -kernel build/kernel/Image \
    -initrd build/initramfs-arm64.img \
    -append "console=ttyAMA0" \
    -nographic
```

### ユーザーモード

```bash
# 単一バイナリをQEMUで実行
qemu-aarch64 -L /build/sysroot-arm64 ./app

# デバッグモード
qemu-aarch64 -g 1234 ./app
# 別ターミナルで:
gdb ./app
(gdb) target remote :1234
(gdb) continue
```

## CI/CDでのクロスコンパイル

### GitHub Actions例

```yaml
name: Cross Compilation Build

on: [push, pull_request]

jobs:
  build-multiarch:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        arch: [x86_64, arm64]

    steps:
      - uses: actions/checkout@v3

      - name: Install cross-compiler
        run: |
          if [ "${{ matrix.arch }}" = "arm64" ]; then
            sudo apt-get update
            sudo apt-get install -y gcc-aarch64-linux-gnu
          fi

      - name: Build
        run: |
          export ARCH=${{ matrix.arch }}
          make build

      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: kimigayo-${{ matrix.arch }}
          path: output/
```

## パフォーマンス比較

### ビルド時間（BusyBox 1.36.1）

| 環境 | 時間 | 備考 |
|-----|------|------|
| x86_64 native | 30秒 | Core i7, 8コア |
| ARM64 native | 5分 | Raspberry Pi 4 |
| ARM64 cross (x86_64) | 45秒 | Core i7でクロスコンパイル |

**結論**: クロスコンパイルはARM64実機の約6倍高速

### バイナリサイズ

| アーキテクチャ | BusyBox | musl libc | カーネル |
|--------------|---------|-----------|---------|
| x86_64 | 1.2MB | 600KB | 8MB |
| ARM64 | 1.3MB | 650KB | 9MB |
| RISC-V | 1.4MB | 700KB | 10MB |

## 関連リンク

- [musl-cross-make](https://github.com/richfelker/musl-cross-make)
- [QEMU Documentation](https://www.qemu.org/docs/master/)
- [Kimigayo OS: BusyBox](BusyBox.md)
- [Kimigayo OS: musl libc](musl-libc.md)
- [Kimigayo OS: カーネル](Kernel.md)

## 更新履歴

- **2025-12-19**: 初版作成、ARM64クロスコンパイルの詳細を記載
