# ビルドシステムの仕組み

Kimigayo OSのビルドシステムにおける重要な技術概念と仕組みを解説します。

## 目次

- [シェル → コンパイラ → Cコードのエスケープ処理](#シェル--コンパイラ--cコードのエスケープ処理)
- [Makefileの変数展開](#makefileの変数展開)
- [環境変数とビルド設定](#環境変数とビルド設定)
- [静的リンクと動的リンク](#静的リンクと動的リンク)
- [クロスコンパイルの仕組み](#クロスコンパイルの仕組み)

---

## シェル → コンパイラ → Cコードのエスケープ処理

ビルドスクリプトでCマクロに文字列リテラルを渡す際、複数段階のエスケープ処理が必要になります。

### 問題：文字列リテラルをCマクロとして渡す

OpenRCのビルドで、ブランド名を定義する際の例：

```c
// _usage.c
printf(" (%s)", BRANDING);
```

このコードで `BRANDING` を `"Kimigayo"` という文字列リテラルとして定義したい場合。

### エスケープの流れ

#### ❌ 誤った方法

```bash
export CFLAGS="-DBRANDING=Kimigayo"
```

これだと、Cコンパイラは以下のように解釈します：

```c
#define BRANDING Kimigayo  // 変数名として解釈される！
```

結果：`error: 'Kimigayo' undeclared (first use in this function)`

#### ✅ 正しい方法

```bash
export CFLAGS="-DBRANDING='\"Kimigayo\"'"
```

**エスケープの段階的処理：**

1. **シェルレベル** (Bash)
   - `'\"Kimigayo\"'` → シングルクォートで囲むことで、バックスラッシュとダブルクォートをそのまま保持
   - 出力: `\"Kimigayo\"`

2. **コンパイラレベル** (GCC)
   - `-DBRANDING=\"Kimigayo\"`
   - バックスラッシュエスケープを解釈
   - 出力: `#define BRANDING "Kimigayo"`

3. **Cコードレベル**
   - `printf(" (%s)", BRANDING);`
   - マクロ展開
   - 最終: `printf(" (%s)", "Kimigayo");`

### エスケープのバリエーション

#### パターン1: シングルクォート + エスケープ

```bash
CFLAGS='-DBRANDING="Kimigayo"'
# シェルがダブルクォートをそのまま保持
```

#### パターン2: ダブルクォート + バックスラッシュ

```bash
CFLAGS="-DBRANDING=\"Kimigayo\""
# シェルがバックスラッシュを解釈してダブルクォートを出力
```

#### パターン3: 複雑な文字列

```bash
CFLAGS='-DVERSION="v1.0.0-beta"'
CFLAGS='-DMESSAGE="Hello, World!"'
CFLAGS='-DPATH="/usr/local/bin"'
```

### 実践例：OpenRCビルドスクリプト

```bash
# scripts/build-openrc.sh

# ❌ 動作しない
export CFLAGS="-Os -DBRANDING=Kimigayo OS"
# → スペースでコマンドが分割される、文字列リテラルでない

# ❌ 動作しない
export CFLAGS="-Os -DBRANDING=\"Kimigayo OS\""
# → シェルがバックスラッシュを消費し、スペースで分割される

# ✅ 正しい（スペースなし）
export CFLAGS="-Os -DBRANDING='\"Kimigayo\"'"

# ✅ 正しい（スペースあり、さらにエスケープ）
export CFLAGS="-Os -DBRANDING='\"Kimigayo OS\"'"
```

---

## Makefileの変数展開

Makefileには複数の変数展開方法があり、タイミングと動作が異なります。

### 変数の種類

#### 再帰展開変数 (`=`)

```makefile
CC = gcc
CFLAGS = -O2 -Wall

# 使用時に展開される（遅延評価）
all:
	$(CC) $(CFLAGS) main.c
```

**使用シチュエーション：**

1. **後から変更される可能性がある変数を参照する場合**
   ```makefile
   # CFLAGSは後から追加される可能性がある
   CFLAGS = -O2
   ALL_FLAGS = $(CFLAGS) -Wall

   # 後でCFLAGSに追加
   CFLAGS += -DDEBUG

   # ALL_FLAGSは使用時に展開されるため、-DDEBUGも含まれる
   # 結果: ALL_FLAGS = -O2 -DDEBUG -Wall
   ```

2. **条件分岐で値が変わる変数**
   ```makefile
   ARCH = x86_64

   # ARCHの値に応じてCCが決まる（遅延評価が必要）
   ifeq ($(ARCH),arm64)
       CC = aarch64-linux-gnu-gcc
   else
       CC = gcc
   endif

   # CCはターゲット実行時に正しい値に展開される
   build:
   	$(CC) main.c
   ```

3. **再帰的な定義**
   ```makefile
   # パスを段階的に構築
   INSTALL_DIR = /usr/local
   BIN_DIR = $(INSTALL_DIR)/bin
   LIB_DIR = $(INSTALL_DIR)/lib

   # INSTALL_DIRを変更すれば全体に反映される
   ```

#### 即時展開変数 (`:=`)

```makefile
CC := gcc
CFLAGS := -O2 -Wall

# 定義時に即座に展開される
COMPILE := $(CC) $(CFLAGS)
```

**使用シチュエーション：**

1. **シェルコマンドの実行結果をキャッシュする場合**
   ```makefile
   # ビルド時刻を1回だけ取得（パフォーマンス向上）
   BUILD_DATE := $(shell date -u +"%Y-%m-%dT%H:%M:%SZ")
   GIT_COMMIT := $(shell git rev-parse --short HEAD)

   # 再帰展開だと毎回シェルコマンドが実行されて遅い
   # BUILD_DATE = $(shell date ...)  # ❌ 使用のたびに実行される
   ```

2. **変数の値を固定したい場合**
   ```makefile
   # 現在のCFLAGSの値をスナップショット
   BASE_CFLAGS := $(CFLAGS)

   # CFLAGSに追加
   CFLAGS += -DDEBUG

   # BASE_CFLAGSは元の値のまま（-DDEBUGを含まない）
   ```

3. **無限ループを避ける場合**
   ```makefile
   # ❌ 再帰展開だと無限ループ
   # PATH = $(PATH):/usr/local/bin  # 危険！

   # ✅ 即時展開なら安全
   PATH := $(PATH):/usr/local/bin
   ```

4. **複雑な計算結果を1回だけ実行**
   ```makefile
   # ファイル一覧を1回だけ取得
   SRC_FILES := $(shell find src -name "*.c")
   OBJ_FILES := $(SRC_FILES:.c=.o)

   # 再帰展開だとターゲットごとにfindが実行されて非効率
   ```

#### 追加代入 (`+=`)

```makefile
CFLAGS = -O2
CFLAGS += -Wall
CFLAGS += -DDEBUG

# 結果: CFLAGS = -O2 -Wall -DDEBUG
```

### 条件付き変数 (`?=`)

```makefile
# 未定義の場合のみ設定
CC ?= gcc
ARCH ?= x86_64

# 環境変数が優先される
# $ make ARCH=arm64
```

### Kimigayo OSでの実例

```makefile
# Makefile

# デフォルト値（オーバーライド可能）
ARCH ?= x86_64
BUILD_DIR ?= ./build
IMAGE_TYPE ?= minimal

# 即時展開（パフォーマンス向上）
BUILD_DATE := $(shell date -u +"%Y-%m-%dT%H:%M:%SZ")
GIT_COMMIT := $(shell git rev-parse --short HEAD)

# 条件分岐
ifeq ($(ARCH),x86_64)
    CC = gcc
    TARGET = x86_64-linux-musl
else ifeq ($(ARCH),arm64)
    CC = aarch64-linux-musl-gcc
    TARGET = aarch64-linux-musl
endif

# 環境変数のエクスポート
export CC
export ARCH
```

---

## 環境変数とビルド設定

### 環境変数の優先順位

1. **コマンドライン引数**（最優先）
   ```bash
   make ARCH=arm64 build
   ```

2. **Makefile内の設定**
   ```makefile
   ARCH := x86_64
   ```

3. **シェル環境変数**
   ```bash
   export ARCH=x86_64
   make build
   ```

### CFLAGSの累積設定

```bash
# scripts/build-musl.sh

# 基本的な最適化
export CFLAGS="-Os -fomit-frame-pointer"

# セキュリティ強化を追加
export CFLAGS="$CFLAGS -fstack-protector-strong"
export CFLAGS="$CFLAGS -D_FORTIFY_SOURCE=2"

# アーキテクチャ固有の設定
if [ "$ARCH" = "x86_64" ]; then
    export CFLAGS="$CFLAGS -march=x86-64"
fi

# 最終的なCFLAGS
# -Os -fomit-frame-pointer -fstack-protector-strong -D_FORTIFY_SOURCE=2 -march=x86-64
```

### LDFLAGSの設定

```bash
# リンカフラグの設定
export LDFLAGS="-Wl,-z,relro"          # RELROの有効化
export LDFLAGS="$LDFLAGS -Wl,-z,now"   # 即時バインディング
export LDFLAGS="$LDFLAGS -static"      # 静的リンク

# パスの指定
export LDFLAGS="$LDFLAGS -L${MUSL_INSTALL_DIR}/lib"
```

---

## 静的リンクと動的リンク

### 静的リンク

**特徴：**
- すべてのライブラリをバイナリに含める
- 依存関係なし、単一ファイルで動作
- ファイルサイズが大きい

```bash
# 静的リンク
gcc -static -o program main.c

# BusyBoxの静的リンク（Kimigayo OS）
export LDFLAGS="-static"
make CONFIG_STATIC=y
```

**利点：**
- ✅ ライブラリの互換性問題なし
- ✅ コンテナイメージに最適
- ✅ デプロイが簡単

**欠点：**
- ❌ バイナリサイズが大きい
- ❌ セキュリティパッチが困難

### 動的リンク

**特徴：**
- 実行時にライブラリをロード
- 複数プログラムでライブラリを共有
- ファイルサイズが小さい

```bash
# 動的リンク（デフォルト）
gcc -o program main.c

# musl libcを動的リンク
gcc -o program main.c -lc
```

**利点：**
- ✅ バイナリサイズが小さい
- ✅ ライブラリの更新が容易

**欠点：**
- ❌ ライブラリの依存関係管理が必要
- ❌ 実行時にライブラリが必要

### Kimigayo OSの選択：静的リンク

**理由：**

1. **最小イメージサイズ**
   - musl libc + BusyBoxの静的リンクで5MB以下を実現

2. **依存関係の排除**
   - コンテナに必要なファイルが最小限

3. **セキュリティ**
   - 攻撃対象領域の最小化
   - ライブラリの置き換え攻撃を防止

```bash
# BusyBoxの静的ビルド設定
CONFIG_STATIC=y
CONFIG_STATIC_LIBGCC=y

# musl libcとの静的リンク
export CC="musl-gcc"
export LDFLAGS="-static"
```

---

## クロスコンパイルの仕組み

詳細は [[Cross-Compilation]] ページを参照してください。

### 基本概念

- **ホスト**: ビルドを実行するマシン（例: x86_64 Linux）
- **ターゲット**: 生成されたバイナリが動作するマシン（例: ARM64）
- **ビルド**: コンパイラ自体がビルドされたマシン

### ツールチェーンの構成

```bash
# x86_64ホストでARM64ターゲットのビルド
export CC=aarch64-linux-musl-gcc
export AR=aarch64-linux-musl-ar
export RANLIB=aarch64-linux-musl-ranlib
export STRIP=aarch64-linux-musl-strip

# ターゲットの指定
./configure --host=x86_64-linux-gnu --target=aarch64-linux-musl
```

---

## まとめ

### ビルドシステムのベストプラクティス

1. **エスケープ処理**
   - シェル → コンパイラ → Cコードの段階を理解する
   - シングルクォートで囲んでバックスラッシュエスケープを使用

2. **Makefile変数**
   - `?=` でデフォルト値を設定し、オーバーライド可能に
   - `:=` で即時展開、パフォーマンス向上

3. **環境変数**
   - CFLAGSとLDFLAGSを段階的に構築
   - セキュリティフラグを忘れずに追加

4. **リンク方式**
   - コンテナイメージには静的リンクを優先
   - サイズとセキュリティのトレードオフを考慮

5. **クロスコンパイル**
   - ツールチェーンを正しく設定
   - ホストとターゲットを明確に区別

---

## 関連ページ

- [[Cross-Compilation]] - クロスコンパイル環境の詳細
- [[musl-libc]] - musl libcの統合とビルド
- [[BusyBox]] - BusyBoxの設定とビルド
- [[Security]] - セキュリティ強化フラグの詳細
