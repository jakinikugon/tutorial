# Homebrew

Homebrew は macOS で最も広く使われているパッケージマネージャーです。

## インストール方法

Mac の Terminal を開き、以下のコマンドを実行すればインストールできます。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

※ 実行中にパスワード入力が求められる場合があります。

インストール後、次のコマンドで確認します。

```bash
brew --version
```

バージョンが表示されれば成功です。

## 基本的な使い方

### パッケージのインストール

```bash
brew install <パッケージ名>
```

例：

```bash
brew install git
```

### GUI アプリのインストール（cask）

```bash
brew install --cask <アプリ名>
```

例：

```bash
brew install --cask google-chrome
brew install --cask visual-studio-code
```

### インストール済みパッケージの一覧

```bash
brew list
```

### 更新（アップデート）

Homebrew 自体とすべてのパッケージを更新するには：

```bash
brew update
brew upgrade
```

### アンインストール

```bash
brew uninstall <パッケージ名>
```

例：

```bash
brew uninstall git
```

GUI アプリの場合は：

```bash
brew uninstall --cask <アプリ名>
```

## トラブルシューティング

### インストール後に「brew command not found」と表示される

パスが通っていない場合があります。
次を `.zshrc` か `.bash_profile` に追記してください。

```bash
# Intel Mac
export PATH="/usr/local/bin:$PATH"

# Apple Silicon（M1/M2/M3）
export PATH="/opt/homebrew/bin:$PATH"
```
