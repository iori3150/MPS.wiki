**目次**
- [1. はじめに](#1-はじめに)
- [2. 事前準備](#2-事前準備)
  - [2.1. サブモジュールとコンパイラ](#21-サブモジュールとコンパイラ)
  - [2.2. Make](#22-Make)
- [3. ビルド](#3-ビルド)
- [4. 実行](#4-実行)
- [5. Makefileの中身](#5-Makefileの中身)

# 1. はじめに
[コマンドラインビルド](https://github.com/iori3150/MPS/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3%E3%83%93%E3%83%AB%E3%83%89)ではコマンドラインによるビルド方法をご紹介しましたが、これには次の2つの問題点があります。
- ソースファイルやインクルードディレクトリが増えた際にコマンドを追加するのが面倒
- 毎回すべてのソースファイルをコンパイルする必要はなく、変更があったもののみコンパイルした方が効率的

このページではMakeを使ってこれらの問題を解決する方法を解決しビルドプロセスを簡略化する方法を紹介します。

# 2. 事前準備
## 2.1. サブモジュールとコンパイラ
[コマンドラインビルド](https://github.com/iori3150/MPS/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3%E3%83%93%E3%83%AB%E3%83%89#1%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99)で説明したのと同じようにサブモジュールとコンパイラの準備が必要です。
まだの方はそちらからご覧ください。

## 2.2. Make
Makeがインストールされているかどうかは`make --version`で確認できます。

Windowsの方向けに[Makeのインストール方法をまとめた記事](https://qiita.com/Sego-don/items/ca5d96935f464f3ad46c)を書いていますので、WindowsでMakeがインストールされていない方はこちらをご覧ください。

Mac/Linuxの方は付属のパッケージマネージャを使えば簡単にインストールできるはずです。

# 3. ビルド
makeは`Makefile`という設定ファイルに従ってビルドコマンドを生成してくれるソフトウェアです。
基本的には[コマンドラインビルド](https://github.com/iori3150/MPS/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3%E3%83%93%E3%83%AB%E3%83%89)で紹介したコマンドをそのまま生成するだけなんですが、
- 指定したソースディレクトリに含まれる`cpp`ファイルを全てコンパイルするように設定してあるので、ソースファイルが増えても`Makefile`を変更する必要がない
- 自動的に前回のビルドからアップデートがあったファイルのみをコンパイルしてくれる

という2つの機能があるのでビルドが速くて楽になります。

`Makefile`はこのレポジトリに作成済みです。
中身は次のようになっています。
```Makefile
CXX = clang++
CXXFLAGS = -std=c++20 -I submodules/eigen -I submodules/csv-parser/single_include -I submodules/fkYAML/single_include -I submodules/spdlog/include
CXXFLAGS_OPENMP = -fopenmp
LDFLAGS = -fopenmp

# build mode: release (default) or debug
MODE ?= release
ifeq ($(MODE),debug)
  CXXFLAGS += -g -O0
else
  CXXFLAGS += -O2
endif

SRCDIR = src
BUILDDIR = build
BUILDMODEDIR = $(BUILDDIR)/$(MODE)
TARGET = $(BUILDMODEDIR)/main.exe
SOURCES = $(wildcard $(SRCDIR)/*.cpp) # Source files to compile
OBJECTS = $(patsubst $(SRCDIR)/%.cpp,$(BUILDMODEDIR)/%.o,$(SOURCES)) # Object files to link

# ----- 以下省略 -----
```
ほとんどは設定どおりで動くはずですが、一番最初の`CXX`の部分のみはご自身の使っているコンパイラに合わせてください。

あとは
```bash
make
```
と打ち込めばビルドできます。

# 4. 実行
付属の`Makefile`では`build/release`フォルダに生成物を作成するようにしています。
従って、実行時には次のコマンドを入力してください。
```bash
./build/release/main.exe
```

# 5. Makefileの中身
最後にMakefileの中身を詳しく説明します。
[Makefileの全体像](https://github.com/iori3150/MPS/blob/main/Makefile)と比較しながらご覧ください。

**コンパイラとフラグの設定**
```Makefile
CXX = clang++
CXXFLAGS = -std=c++20 -I submodules/eigen -I submodules/csv-parser/single_include -I submodules/fkYAML/single_include -I submodules/spdlog/include
CXXFLAGS_OPENMP = -fopenmp
LDFLAGS = -fopenmp
```
- `CXX`: 使用するコンパイラを指定します
- `CXXFLAGS`: コンパイル時のフラグです
- `CXXFLAGS_OPENMP`: OpenMP用のフラグです。`mps.cpp`のみにOpenMP用のフラグを付けるため他のフラグとは別の変数として定義しています
- `LDFLAGS` リンク時のフラグです

**ビルドモードの設定**
```Makefile
MODE ?= release
ifeq ($(MODE),debug)
  CXXFLAGS += -g -O0
else
  CXXFLAGS += -O2
endif
```
- `MODE`: ビルドモードを設定します。デフォルトは`release`ですが、makeの実行時に`make MODE=debug`とするとデバッグモードに変更できます。
- デバッグモードの場合、デバッグ情報を含むフラグ`-g`と最適化を行わないフラグ`-O0`を追加します。リリースモードの場合は最適化フラグ`-O2`を追加します。

**ディレクトリとターゲットの設定**
```Makefile
SRCDIR = src
BUILDDIR = build
BUILDMODEDIR = $(BUILDDIR)/$(MODE)
TARGET = $(BUILDMODEDIR)/main.exe
SOURCES = $(wildcard $(SRCDIR)/*.cpp)
OBJECTS = $(patsubst $(SRCDIR)/%.cpp,$(BUILDMODEDIR)/%.o,$(SOURCES))
```
- `SRCDIR`: ソースファイルが存在するディレクトリ
- `BUILDDIR`: ビルド成果物が格納される`release`ディレクトリか`debug`ディレクトリを配置するディレクトリ
- `BUILDMODEDIR`: `build/release`などの実際にビルド成果物が格納されるディレクトリ
- `TARGET` 生成される実行ファイルのパス
- `SOURCES`: ソースファイルのリスト。ワイルドカードによってソースディレクトリ内の`cpp`ファイルを全て取得しています。
- `OBJECTS`: ソースフィルに対応するオブジェクトファイルのリストを生成しています。`$(patsubst ...)`はMakefileの文字列置換を行うための関数です。

**デフォルトターゲット**
```Makefile
all: $(TARGET)
```
Makefileは次のようにターゲット、依存関係、コマンドで構成されます。
これら一式をルールと呼びます。
```Makefile
ターゲット: 依存関係
  コマンド
```
`all: $(TARGET)`は一番上に書かれたターゲットであり、これをデフォルトターゲットと呼びます。
`make`コマンドが実行されるとまずこのデフォルトターゲットが呼び出されます。

`all: $(TARGET)`はターゲットファイル（例えば`build/release/main.exe`）を依存関係に指定しているので、makeはまずこのファイルが最新かどうかを確認します。
最新であればその次の行のコマンドを実行するのですが、ここではコマンドは与えられていないのでそこでmakeの動作は終了します。

ターゲットファイルが最新ではない場合にはmakeは`$(TARGET)'をターゲットとするルール（つまり次に紹介するリンクのこと）を探し、これを実行します。

**実行ファイルの生成（リンク）**
```Makefile
$(TARGET): $(OBJECTS)
  $(CXX) $(LDFLAGS) $(OBJECTS) -o $@
```
こちらは実行ファイルを生成するためのリンクをするルールです。

依存関係にオブジェクトファイル一式が指定されているので、makeはまず全てのオブジェクトファイルが最新か確認します。
これらが最新でない場合には次に紹介する`$(OBJECTS)'をターゲットとするコンパイルに移ります。

オブジェクトファイル一式が最新であることが確認できると、リンクコマンドを生成します。
`$@`というのはMakefileの自動変数の一種で、そのルールのターゲットの名前を表しています。
従って、`$(CXX) $(LDFLAGS) $(OBJECTS) -o $@`というのは例えば次のようなコマンドを生成します。
```bash
clang++ -fopenmp [オブジェクトファイル一式] -o build/release/main.exe
```

**オブジェクトファイルの生成（コンパイル）**
```Makefile
$(BUILDMODEDIR)/%.o: $(SRCDIR)/%.cpp
　# Mac or Linux
  @if [ "$(shell uname)" = "Darwin" ] || [ "$(shell uname)" = "Linux" ]; then \
    mkdir -p $(BUILDMODEDIR); \

  # Windows Command Prompt
  elif [ -n "$(ComSpec)" ]; then \ 
    if not exist "$(BUILDMODEDIR)" mkdir "$(BUILDMODEDIR)"; \

  # Windows PowerShell
  else \
    powershell -Command "if (!(Test-Path '$(BUILDMODEDIR)')) { New-Item -ItemType Directory -Path '$(BUILDMODEDIR)' }"; \
  fi

ifeq ($(notdir $<),mps.cpp)
  $(CXX) $(CXXFLAGS) $(CXXFLAGS_OPENMP) -c $< -o $@
else
  $(CXX) $(CXXFLAGS) -c $< -o $@
endif
```
ソースファイルをコンパイルしてオブジェクトファイルを生成するためのルールです。

最初に`$(BUILDMODEDIR)`（`build/relase`または`build/debug`）が存在しない場合にはこのディレクトリを作成するコマンドを生成します。
ディレクトリを作るコマンドは実行環境（Mac/Linux/Windowsのコマンドプロンプト/WindowsのPowerShell）によって変わってきますので条件分岐によって実行環境に応じたコマンドを実行しています。

次にコンパイルのコマンドを生成していますが、ここで出てくる自動変数の`$<`は今実行している依存ファイルの名前を表します。
例えば`main.cpp`をコンパイルしているなら`$<`には`main.cpp`が入るわけです。
if文による条件分岐で、コンパイル対象が`mps.cpp`なら`CXXFLAGS_OPENMP`として最初に定義したOpenMPのフラグを付けたコンパイルを、コンパイル対象が`mps.cpp`以外ならOpenMPのフラグを付けないコンパイルを実行しています。

このように実行ファイルを確認->なければオブジェクトファイル一式を確認->なければ必要なオブジェクトファイルを生成するというプロセスでビルドしています。

**クリーンターゲット**
```Makefile
clean:
  # Mac or Linux
  @if [ "$(shell uname)" = "Darwin" ] || [ "$(shell uname)" = "Linux" ]; then \
  rm -rf $(BUILDDIR); \

  # Windows Command Prompt
  elif [ -n "$(ComSpec)" ]; then \
    if exist "$(BUILDDIR)" rmdir /s /q "$(BUILDDIR)"; \

  # Windows PowerShell
  else \
    powershell -Command "if (Test-Path '$(BUILDDIR)') { Remove-Item -Recurse -Force '$(BUILDDIR)/*' }"; \
  fi
```
ビルド成果物を削除するためのルールです。これが呼び出されると`build`ディレクトリ内のファイルを全て削除します。

これは最初に定義したルールではないのでデフォルトでは呼び出されず、`make clean`と打ち込むことで実行されます。