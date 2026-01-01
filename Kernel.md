# Linuxカーネル

## 概要

Kimigayo OSは、**セキュリティ強化されたLinuxカーネル**を基盤としています。標準のLinuxカーネルに対して、セキュリティパッチの適用、強化設定の有効化、不要な機能の削除を行い、軽量かつ安全なカーネルを実現しています。

## Kimigayo OSでの役割

```
┌─────────────────────────────────────────┐
│         ユーザーアプリケーション          │
├─────────────────────────────────────────┤
│    コアユーティリティ (BusyBox)          │
├─────────────────────────────────────────┤
│    Initシステム (OpenRC)                 │
├─────────────────────────────────────────┤
│    Cライブラリ (musl libc)               │
├─────────────────────────────────────────┤
│    Linuxカーネル (強化版) ← ここ         │
├─────────────────────────────────────────┤
│    ハードウェア                          │
└─────────────────────────────────────────┘
```

カーネルは以下の機能を提供します：
- プロセス管理とスケジューリング
- メモリ管理（仮想メモリ、ページング）
- ファイルシステム（ext4, btrfs, tmpfs等）
- ネットワークスタック（TCP/IP, netfilter）
- デバイスドライバ
- セキュリティ機能（ASLR, DEP, Seccomp等）

## 採用バージョン

| カーネルバージョン | LTS | セキュリティサポート | 採用理由 |
|------------------|-----|-------------------|---------|
| **6.6.11** | ✅ Yes | 2026年12月まで | 安定性とセキュリティのバランス |

LTS（Long Term Support）カーネルを採用することで：
- 長期的なセキュリティアップデート
- 安定性の高い運用
- バックポートされたバグ修正

## セキュリティ強化

### 1. コンパイル時の強化

Kimigayo OSのカーネルは、以下のセキュリティオプションを有効化してビルドされます：

```bash
# カーネル設定オプション (.config)

# ASLR (Address Space Layout Randomization)
CONFIG_RANDOMIZE_BASE=y
CONFIG_RANDOMIZE_MEMORY=y

# Stack Protector
CONFIG_STACKPROTECTOR=y
CONFIG_STACKPROTECTOR_STRONG=y

# Page Table Isolation (Meltdown対策)
CONFIG_PAGE_TABLE_ISOLATION=y

# Kernel Address Sanitizer
CONFIG_KASAN=y  # デバッグビルドのみ

# Control Flow Integrity
CONFIG_CFI_CLANG=y  # Clang使用時

# Hardened usercopy
CONFIG_HARDENED_USERCOPY=y

# Module signing
CONFIG_MODULE_SIG=y
CONFIG_MODULE_SIG_FORCE=y
CONFIG_MODULE_SIG_SHA256=y
```

### 2. 実行時の保護

```bash
# カーネルパラメータ（/etc/sysctl.conf）

# ASLR最大強度
kernel.randomize_va_space = 2

# dmesg制限（非rootユーザーからカーネルログを隠す）
kernel.dmesg_restrict = 1

# カーネルポインタ制限
kernel.kptr_restrict = 2

# ptrace制限（デバッガアタッチ防止）
kernel.yama.ptrace_scope = 1

# kexec無効化（カーネル再起動攻撃防止）
kernel.kexec_load_disabled = 1
```

### 3. セキュリティパッチ

```bash
# src/kernel/patches/
0001-security-hardening.patch  # セキュリティ強化パッチ
0002-disable-retpoline-realmode.patch  # x86_64 GCC 15互換性パッチ
0003-efi-stub-std-gnu11.patch  # x86_64 GCC 15互換性パッチ
0004-x86-boot-compressed-std-gnu11.patch  # x86_64 GCC 15互換性パッチ
```

将来的に追加予定のパッチ：
- Grsecurity/PaXの一部機能
- 追加のASLR強化
- カーネル自己保護機能

## ビルドプロセス

### 1. ダウンロード

```bash
# scripts/download-kernel.sh
KERNEL_VERSION="6.6.11"

# kernel.orgからダウンロード
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-${KERNEL_VERSION}.tar.xz

# PGP署名検証
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-${KERNEL_VERSION}.tar.sign
xz -cd linux-${KERNEL_VERSION}.tar.xz | gpg --verify linux-${KERNEL_VERSION}.tar.sign -
```

### 2. パッチ適用

```bash
# scripts/apply-kernel-patches.sh
cd linux-${KERNEL_VERSION}

# セキュリティパッチの適用
for patch in ${PROJECT_ROOT}/src/kernel/patches/*.patch; do
    patch -p1 < "$patch"
done
```

### 3. 設定

Kimigayo OSは3つのカーネル設定を提供：

#### Minimal設定（コンテナ向け）

```bash
# src/kernel/config/minimal-x86_64.config
CONFIG_EMBEDDED=y
CONFIG_MODULES=n  # モジュール無効（静的ビルド）

# 最小限のドライバのみ
CONFIG_BLK_DEV=y
CONFIG_NET=y
CONFIG_UNIX=y
CONFIG_INET=y

# サイズ: ~5MB
```

#### Standard設定（サーバー向け）

```bash
# src/kernel/config/standard-x86_64.config
CONFIG_MODULES=y

# 一般的なファイルシステム
CONFIG_EXT4_FS=y
CONFIG_XFS_FS=y
CONFIG_BTRFS_FS=y

# ネットワーク機能
CONFIG_NETFILTER=y
CONFIG_IP_NF_IPTABLES=y
CONFIG_IP_VS=y

# サイズ: ~15MB
```

#### Extended設定（フル機能）

```bash
# src/kernel/config/extended-x86_64.config
# 全機能有効
CONFIG_MODULES=y
CONFIG_VIRTUALIZATION=y
CONFIG_KVM=y
CONFIG_DOCKER=y

# デバッグ機能
CONFIG_DEBUG_KERNEL=y
CONFIG_KGDB=y

# サイズ: ~30MB
```

### 4. ビルド

```bash
# scripts/build-kernel.sh

# アーキテクチャ設定
export ARCH=x86_64
export CROSS_COMPILE=""  # ネイティブビルドの場合

# 設定適用
cp src/kernel/config/standard-x86_64.config .config
make olddefconfig

# ビルド（並列）
make -j$(nproc) bzImage
make -j$(nproc) modules

# インストール
make INSTALL_PATH=${OUTPUT_DIR} install
make INSTALL_MOD_PATH=${OUTPUT_DIR} modules_install
```

ビルド成果物：
- `bzImage`: 圧縮されたカーネルイメージ
- `System.map`: シンボルテーブル
- `modules/`: カーネルモジュール

## カーネル設定の詳細

### セキュリティ関連設定

```bash
# セキュリティフレームワーク
CONFIG_SECURITY=y
CONFIG_SECURITYFS=y

# Seccomp (システムコールフィルタリング)
CONFIG_SECCOMP=y
CONFIG_SECCOMP_FILTER=y

# Namespace (コンテナ分離)
CONFIG_NAMESPACES=y
CONFIG_UTS_NS=y
CONFIG_IPC_NS=y
CONFIG_USER_NS=y
CONFIG_PID_NS=y
CONFIG_NET_NS=y

# Cgroups (リソース制限)
CONFIG_CGROUPS=y
CONFIG_CGROUP_FREEZER=y
CONFIG_CGROUP_DEVICE=y
CONFIG_CPUSETS=y
CONFIG_CGROUP_CPUACCT=y
CONFIG_MEMCG=y
```

### ネットワーク設定

```bash
# ネットワークスタック
CONFIG_NET=y
CONFIG_INET=y
CONFIG_IPV6=y

# Netfilter (ファイアウォール)
CONFIG_NETFILTER=y
CONFIG_NETFILTER_ADVANCED=y
CONFIG_NF_CONNTRACK=y
CONFIG_NETFILTER_XT_TARGET_LOG=y

# iptables
CONFIG_IP_NF_IPTABLES=y
CONFIG_IP_NF_FILTER=y
CONFIG_IP_NF_NAT=y
CONFIG_IP_NF_MANGLE=y

# IP Virtual Server (ロードバランシング)
CONFIG_IP_VS=y
CONFIG_IP_VS_RR=y
CONFIG_IP_VS_WRR=y
```

### ファイルシステム設定

```bash
# 一般的なファイルシステム
CONFIG_EXT4_FS=y
CONFIG_EXT4_FS_SECURITY=y
CONFIG_XFS_FS=y
CONFIG_BTRFS_FS=y

# 仮想ファイルシステム
CONFIG_PROC_FS=y
CONFIG_SYSFS=y
CONFIG_TMPFS=y
CONFIG_DEVTMPFS=y

# ネットワークファイルシステム
CONFIG_NFS_FS=y
CONFIG_NFSD=y
CONFIG_CIFS=y
```

## パフォーマンスチューニング

### カーネルパラメータ

```bash
# /etc/sysctl.conf

# TCP/IPスタック最適化
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.ipv4.tcp_congestion_control = bbr

# ファイルシステムキャッシュ
vm.dirty_ratio = 10
vm.dirty_background_ratio = 5
vm.swappiness = 10

# ファイルディスクリプタ
fs.file-max = 1048576
```

### CPU Governor

```bash
# パフォーマンス優先
echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# 省電力優先
echo powersave > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# 適応的
echo schedutil > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

## クロスコンパイル

### ARM64向けビルド

```bash
# クロスコンパイラのインストール
apk add gcc-aarch64 binutils-aarch64

# 環境設定
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-musl-

# ビルド
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-musl- defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-musl- -j$(nproc)
```

### RISC-V向けビルド（計画中）

```bash
export ARCH=riscv
export CROSS_COMPILE=riscv64-linux-musl-

make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- defconfig
make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- -j$(nproc)
```

## トラブルシューティング

### ビルドエラー

**問題**: `bc: command not found`

**解決策**:
```bash
# 必要なツールのインストール
apk add bc flex bison elfutils-dev openssl-dev
```

**問題**: `BTF: .tmp_vmlinux.btf: pahole (pahole) is not available`

**解決策**:
```bash
# BTFを無効化（軽量化）
echo "CONFIG_DEBUG_INFO_BTF=n" >> .config
```

### 起動エラー

**問題**: `Kernel panic - not syncing: VFS: Unable to mount root fs`

**解決策**:
```bash
# initramfsの作成
mkinitramfs -o initramfs.img

# ブートローダーに追加
# GRUB: initrd /boot/initramfs.img
```

**問題**: `Cannot load kernel modules`

**解決策**:
```bash
# モジュールパスの確認
depmod -a

# モジュールの手動ロード
modprobe <module_name>
```

## カーネルアップデート

### アップデート手順

```bash
# 1. 新しいカーネルのダウンロード
KERNEL_VERSION=6.6.12
scripts/download-kernel.sh

# 2. ビルド
make kernel

# 3. インストール
cp build/kernel/arch/x86/boot/bzImage /boot/vmlinuz-6.6.12
cp build/kernel/System.map /boot/System.map-6.6.12

# 4. ブートローダー更新
grub-mkconfig -o /boot/grub/grub.cfg

# 5. 再起動
reboot
```

### ロールバック

```bash
# GRUBメニューで古いカーネルを選択
# または、デフォルトカーネルを変更
vi /etc/default/grub
GRUB_DEFAULT="1>2"  # 2番目のメニューエントリの3番目
grub-mkconfig -o /boot/grub/grub.cfg
```

## デバッグ

### カーネルログ

```bash
# dmesgでカーネルメッセージを表示
dmesg

# syslogに記録
dmesg -T | tee /var/log/dmesg.log

# リアルタイム監視
dmesg -w
```

### カーネルデバッグ

```bash
# デバッグビルド
make menuconfig
# Kernel hacking → Kernel debugging を有効化

# GDBでデバッグ（QEMU使用）
qemu-system-x86_64 -kernel bzImage -initrd initrd.img -s -S
gdb vmlinux
(gdb) target remote :1234
(gdb) break start_kernel
(gdb) continue
```

## ベンチマーク

### 起動時間

```bash
# systemd-analyzeで測定（OpenRC用の代替ツール開発中）
dmesg | grep "Freeing unused kernel"
# [ 2.345678] Freeing unused kernel memory: 1024K

# 目標: < 3秒（カーネル初期化のみ）
```

### パフォーマンス

```bash
# UnixBench
cd /tmp
git clone https://github.com/kdlucas/byte-unixbench.git
cd byte-unixbench/UnixBench
./Run

# 期待スコア（x86_64）:
# - System Call Overhead: > 1000000 lps
# - Process Creation: > 5000 lps
# - File Copy 4096 bufsize: > 500000 KBps
```

## 関連リンク

- [Linux Kernel公式サイト](https://www.kernel.org/)
- [Linux Kernelドキュメント](https://www.kernel.org/doc/html/latest/)
- [Kimigayo OS: musl libc](musl-libc)
- [Kimigayo OS: BusyBox](BusyBox)
- [Kimigayo OS: セキュリティ](Security)
- [Kimigayo OS: クロスコンパイル](Cross-Compilation)
- [Kimigayo OS: x86_64 Build Fix](x86_64-Build-Fix)

## 更新履歴

- **2025-12-20**: x86_64 GCC 15互換性パッチ情報追加
- **2025-12-19**: 初版作成、カーネルビルドとセキュリティ設定の詳細を記載
