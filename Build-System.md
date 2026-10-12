# ビルドシステムの仕組み

> **このページは「シェル → コンパイラのエスケープ」と「Makefile の変数展開」の解説だけを残しています**（2026-10-13）。
> ビルドの実際の手順・リンク方法（v3.0.2 から BusyBox も動的リンク）・クロスコンパイルは
> [ビルドガイド](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/developer/BUILD_GUIDE.md) が正本です。


Kimigayo OSのビルドシステムにおける重要な技術概念と仕組みを解説します。

## 目次

- [シェル → コンパイラ → Cコードのエスケープ処理](#シェル--コンパイラ--cコードのエスケープ処理)
- [Makefileの変数展開](#makefileの変数展開)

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
