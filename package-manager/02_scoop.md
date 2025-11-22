# Scoop

Scoop は Windows 向けのパッケージマネージャーで、開発環境の構築をシンプルにしてくれるツールです。

## 特徴

- **開発者向けツールが豊富**
  Node.js、Python、Git など、開発でよく使う CLI ツールが多数用意されています。

- **管理者権限が不要**
  基本的にユーザーのホームディレクトリ (`~/scoop`) にインストールされるため、レジストリを汚さず安全です。企業 PC などでも導入しやすい点がメリットです。

- **軽量でシンプル**
  コマンド体系が直感的で、ソフトウェアの追加・更新が行いやすい設計になっています。

## インストール方法

Scoop をインストールするには、まず PowerShell を開いて次のコマンドを実行します。

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

正常にインストールされたか確認するには以下を実行します。

```powershell
scoop --version
```

バージョンが表示されれば成功です。

## バケット (Bucket)

Scoop では、パッケージがカテゴリごとに「バケット」としてまとめられています。

- **main**
  デフォルトで追加される基本バケット。よく使う CLI ツールが揃っています。

- **extras**
  GUI アプリケーションが多いバケット。Chrome や VSCode なども存在します。

- **versions**
  特定バージョンのパッケージを扱うバケット。Python 旧版などを入れたい時に使います。

- **java**
  Java 関連のパッケージがまとめられたバケット。

基本的に main バケットだけで問題ありませんが、必要なパッケージが見つからない時は追加します。

例：Python 3.10 をインストールしたい場合（versions バケットが必要）

```powershell
scoop bucket add versions
scoop install python310
```

## 基本的な使い方

### バケットの追加

```powershell
scoop bucket add <バケット名>
```

例：

```powershell
scoop bucket add extras
scoop bucket add versions
```

### パッケージのインストール

```powershell
scoop install <パッケージ名>
```

例：

```powershell
scoop install git
```

### インストール済みパッケージの一覧

```powershell
scoop list
```

### パッケージのアップデート

定期的に以下を実行することで、すべてのパッケージが最新になります。

```powershell
scoop update
```

特定のパッケージだけ更新したい場合は：

```powershell
scoop update <パッケージ名>
```

### パッケージのアンインストール

```powershell
scoop uninstall <パッケージ名>
```

例：

```powershell
scoop uninstall git
```
