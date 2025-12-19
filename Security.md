# セキュリティ

## 概要

Kimigayo OSは、**セキュアバイデフォルト（Secure by Default）**の設計思想に基づき、多層防御（Defense in Depth）アプローチでシステム全体を保護します。コンパイル時、実行時、ネットワーク、パッケージ管理など、あらゆるレイヤーでセキュリティ対策を実施しています。

## セキュリティアーキテクチャ

```
┌─────────────────────────────────────────────┐
│         アプリケーション層                    │
│         - Seccomp-BPF                       │
│         - Namespace isolation               │
│         - Capability制限                    │
├─────────────────────────────────────────────┤
│         パッケージ層                         │
│         - Ed25519署名検証                    │
│         - SHA-256ハッシュ検証                │
│         - 依存関係検証                       │
├─────────────────────────────────────────────┤
│         ネットワーク層                       │
│         - iptables/nftables                 │
│         - SSH強化設定                       │
│         - TLS/SSL                          │
├─────────────────────────────────────────────┤
│         システム層                           │
│         - OpenRC (最小権限)                  │
│         - ファイルシステム暗号化              │
│         - アクセス制御（DAC）                │
├─────────────────────────────────────────────┤
│         カーネル層                           │
│         - ASLR, DEP, PIE                    │
│         - Seccomp, Namespace, Cgroups       │
│         - カーネルパラメータ強化              │
├─────────────────────────────────────────────┤
│         コンパイル層                         │
│         - PIE, Stack Protector              │
│         - FORTIFY_SOURCE, RELRO             │
│         - 静的解析                          │
└─────────────────────────────────────────────┘
```

## コンパイル時のセキュリティ

### 1. Position Independent Executable (PIE)

```bash
# すべてのバイナリをPIEとしてビルド
CFLAGS+="-fPIE"
LDFLAGS+="-pie"
```

**効果**:
- ASLR（アドレス空間配置のランダム化）を有効化
- コード実行攻撃の難易度を大幅に向上
- メモリ破壊攻撃からの保護

### 2. Stack Smashing Protection

```bash
# スタックカナリアによるバッファオーバーフロー検出
CFLAGS+="-fstack-protector-strong"
```

**効果**:
- スタックバッファオーバーフローを実行時に検出
- 関数のreturnアドレス改ざんを防止
- すべての関数（-strong）またはバッファを持つ関数で有効

### 3. FORTIFY_SOURCE

```bash
# バッファオーバーフローのコンパイル時・実行時チェック
CFLAGS+="-D_FORTIFY_SOURCE=2"
```

**効果**:
- strcpy, memcpy等の危険な関数を安全版に置換
- バッファサイズを実行時にチェック
- Level 2: より厳格なチェック

### 4. RELRO (Relocation Read-Only)

```bash
# GOT (Global Offset Table) を読み取り専用化
LDFLAGS+="-Wl,-z,relro,-z,now"
```

**効果**:
- GOT overwrite攻撃を防止
- 動的リンカーによる書き込みを起動時のみに制限
- Full RELRO (-z,now): 遅延バインディングを無効化

### 5. ビルド設定まとめ

```bash
# Kimigayo OSの標準セキュリティフラグ
SECURITY_CFLAGS="\
    -fPIE \
    -fstack-protector-strong \
    -D_FORTIFY_SOURCE=2 \
    -ffunction-sections \
    -fdata-sections"

SECURITY_LDFLAGS="\
    -Wl,-z,relro \
    -Wl,-z,now \
    -Wl,--gc-sections \
    -pie"

# 全コンポーネントで適用
export CFLAGS="$SECURITY_CFLAGS"
export LDFLAGS="$SECURITY_LDFLAGS"
```

## 実行時のセキュリティ

### 1. ASLR (Address Space Layout Randomization)

```bash
# ASLRの最大強度（2）を設定
echo 2 > /proc/sys/kernel/randomize_va_space

# または /etc/sysctl.conf に追加
kernel.randomize_va_space = 2
```

**レベル**:
- 0: 無効
- 1: スタック、mmap、VDSOのランダム化
- 2: ヒープも含めたフルランダム化（推奨）

### 2. DEP (Data Execution Prevention) / NX Bit

```bash
# カーネルで自動的に有効化（x86_64）
# 明示的に確認:
cat /proc/cpuinfo | grep nx
# flags: ... nx ...
```

**効果**:
- データ領域（スタック、ヒープ）でのコード実行を防止
- コードインジェクション攻撃を無効化

### 3. Seccomp-BPF

システムコールフィルタリング：

```c
// Seccomp使用例
#include <seccomp.h>

scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_KILL);

// 許可するシステムコールのみホワイトリスト
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit), 0);

// フィルタをロード
seccomp_load(ctx);
```

**効果**:
- 攻撃者が使用できるシステムコールを制限
- 権限昇格攻撃を防止

### 4. Namespace Isolation（コンテナ）

```bash
# 各種namespaceの分離
unshare --mount --uts --ipc --net --pid --fork --user /bin/sh

# または、Dockerで自動的に適用
docker run --security-opt=no-new-privileges kimigayo-os
```

**Namespace種類**:
- **PID**: プロセスIDの分離
- **NET**: ネットワークスタックの分離
- **MNT**: ファイルシステムマウントの分離
- **UTS**: ホスト名の分離
- **IPC**: プロセス間通信の分離
- **USER**: ユーザーIDの分離

## カーネルセキュリティ

### 1. カーネル強化設定

```bash
# /etc/sysctl.conf

# カーネル情報の保護
kernel.dmesg_restrict = 1              # dmesgへの非root制限
kernel.kptr_restrict = 2               # カーネルポインタ隠蔽
kernel.yama.ptrace_scope = 1           # ptraceの制限
kernel.kexec_load_disabled = 1         # kexecの無効化
kernel.unprivileged_bpf_disabled = 1   # 非特権BPFの無効化

# ASLR強化
kernel.randomize_va_space = 2

# コアダンプ制限
fs.suid_dumpable = 0
kernel.core_uses_pid = 1
kernel.core_pattern = |/bin/false

# ファイルシステム保護
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.protected_fifos = 2
fs.protected_regular = 2
```

### 2. ネットワークセキュリティ

```bash
# /etc/sysctl.conf

# IPv4保護
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.log_martians = 1

# IPv6保護
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0
net.ipv6.conf.all.forwarding = 0
```

### 3. カーネル設定（ビルド時）

```bash
# src/kernel/config/standard-x86_64.config

# セキュリティ機能
CONFIG_SECURITY=y
CONFIG_SECURITYFS=y
CONFIG_SECURITY_NETWORK=y

# Seccomp
CONFIG_SECCOMP=y
CONFIG_SECCOMP_FILTER=y

# Namespace
CONFIG_NAMESPACES=y
CONFIG_UTS_NS=y
CONFIG_IPC_NS=y
CONFIG_USER_NS=y
CONFIG_PID_NS=y
CONFIG_NET_NS=y

# Cgroups
CONFIG_CGROUPS=y
CONFIG_CGROUP_FREEZER=y
CONFIG_CGROUP_DEVICE=y
CONFIG_CPUSETS=y
CONFIG_MEMCG=y

# Hardening
CONFIG_RANDOMIZE_BASE=y
CONFIG_RANDOMIZE_MEMORY=y
CONFIG_STACKPROTECTOR=y
CONFIG_STACKPROTECTOR_STRONG=y
CONFIG_PAGE_TABLE_ISOLATION=y
CONFIG_HARDENED_USERCOPY=y

# モジュール署名
CONFIG_MODULE_SIG=y
CONFIG_MODULE_SIG_FORCE=y
CONFIG_MODULE_SIG_SHA256=y
```

## パッケージセキュリティ

### 1. Ed25519署名検証

Kimigayo OSは、現代的な**Ed25519署名**をパッケージ検証に使用します：

```bash
# パッケージインストール時の検証フロー
isn install package-name

# 1. Ed25519署名の検証
ed25519_verify(package.sig, package.tar.gz, public_key)

# 2. SHA-256ハッシュの検証
sha256sum -c package.sha256

# 3. 依存関係の検証
isn resolve-deps package-name
```

**Ed25519の利点**:
- 🚀 **高速**: RSAより署名生成・検証が10倍以上高速
- 💾 **軽量**: 署名64バイト、公開鍵32バイト
- 🔒 **高セキュリティ**: 128ビットセキュリティレベル
- ⚡ **決定論的**: ランダム性不要で実装が簡潔

### 2. パッケージ検証プロセス

```python
# isn/verifier.py の擬似コード

def verify_package(package_file, signature_file):
    # 1. Ed25519署名検証
    public_key = load_trusted_key()
    signature = read_file(signature_file)
    data = read_file(package_file)

    if not ed25519.verify(signature, data, public_key):
        raise SecurityError("Invalid signature")

    # 2. ハッシュ検証
    expected_hash = package_metadata["sha256"]
    actual_hash = sha256(data)

    if expected_hash != actual_hash:
        raise SecurityError("Hash mismatch")

    # 3. 依存関係検証
    for dep in package_metadata["dependencies"]:
        verify_dependency(dep)

    return True
```

### 3. 信頼チェーン

```
┌─────────────────────────────────────┐
│  Root CA（開発チーム）                │
│  - Ed25519 Master Key               │
│  - オフライン管理                    │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│  Package Signing Key                │
│  - Ed25519 Signing Key              │
│  - CI/CDで使用                       │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│  Individual Packages                │
│  - package.tar.gz                   │
│  - package.sig (Ed25519署名)         │
│  - package.sha256                   │
└─────────────────────────────────────┘
```

## ネットワークセキュリティ

### 1. ファイアウォール（iptables）

```bash
# 基本的なファイアウォール設定
#!/bin/sh

# デフォルトポリシー: DROP
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# ループバックを許可
iptables -A INPUT -i lo -j ACCEPT

# 確立済み接続を許可
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# SSH（ポート22）を許可
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -j ACCEPT

# HTTP/HTTPS（ポート80/443）を許可
iptables -A INPUT -p tcp --dport 80 -m state --state NEW -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -m state --state NEW -j ACCEPT

# ICMP（ping）を制限
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s -j ACCEPT

# ログ記録
iptables -A INPUT -j LOG --log-prefix "iptables-dropped: "
```

### 2. SSH強化

```bash
# /etc/ssh/sshd_config

# プロトコル2のみ
Protocol 2

# rootログイン禁止
PermitRootLogin no

# パスワード認証無効化（公開鍵のみ）
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM no

# 公開鍵認証のみ許可
PubkeyAuthentication yes

# 空パスワード禁止
PermitEmptyPasswords no

# X11フォワーディング無効
X11Forwarding no

# TCPキープアライブ
TCPKeepAlive yes
ClientAliveInterval 300
ClientAliveCountMax 2

# ログレベル
LogLevel VERBOSE

# ログイン試行制限
MaxAuthTries 3
MaxSessions 2

# 許可ユーザーの制限
AllowUsers deploy admin

# 強力な暗号化アルゴリズム
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org
```

### 3. TLS/SSL設定

```nginx
# Nginx SSL設定例

ssl_protocols TLSv1.3 TLSv1.2;
ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers on;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_stapling on;
ssl_stapling_verify on;

# HSTS (HTTP Strict Transport Security)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

## セキュリティレベル

Kimigayo OSは3段階のセキュリティレベルを提供：

### Level 1: 標準（デフォルト）

- 基本的なセキュリティ機能を有効化
- 一般的なサーバー・コンテナ用途に適合

### Level 2: 強化

```bash
# セキュリティ強化モードでビルド
export SECURITY_HARDENING=full
make build
```

追加機能:
- すべてのカーネル強化オプション
- Seccomp-BPFによるシステムコール制限
- 厳格なファイアウォールルール

### Level 3: 最大（パラノイド）

```bash
# 最大セキュリティモード
export SECURITY_HARDENING=paranoid
make build
```

追加機能:
- すべてのネットワークサービスをデフォルトで無効化
- 監査ログの完全記録
- IDS/IPS（侵入検知・防止システム）統合

## 監査とログ

### 1. システムログ

```bash
# OpenRCのログ設定
rc-update add syslog default

# ログファイル
/var/log/messages       # 一般ログ
/var/log/secure         # 認証ログ
/var/log/kern.log       # カーネルログ
```

### 2. 監査ログ

```bash
# auditdの有効化（将来実装予定）
rc-update add auditd default

# 監査ルール
auditctl -w /etc/passwd -p wa -k passwd_changes
auditctl -w /etc/shadow -p wa -k shadow_changes
auditctl -w /var/log -p wa -k log_changes
```

## インシデント対応

### 1. 侵害の検出

```bash
# システムの整合性チェック
isn verify --all

# ファイルシステムのチェック
find / -perm -4000 -type f  # SUID binaries
find / -perm -2000 -type f  # SGID binaries
```

### 2. 緊急対応

```bash
# ネットワークの即座遮断
iptables -P INPUT DROP
iptables -P OUTPUT DROP

# すべてのサービス停止
rc-service --list | xargs -n1 rc-service stop

# ログの保存
tar czf /backup/logs-$(date +%Y%m%d).tar.gz /var/log
```

## 関連リンク

- [Kimigayo OS: カーネル](Kernel.md)
- [Kimigayo OS: musl libc](musl-libc.md)
- [Kimigayo OS: BusyBox](BusyBox.md)
- [セキュリティポリシー](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/security/SECURITY_POLICY.md)
- [脆弱性報告](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/security/VULNERABILITY_REPORTING.md)

## 更新履歴

- **2025-12-19**: 初版作成、多層防御とEd25519署名検証の詳細を記載
