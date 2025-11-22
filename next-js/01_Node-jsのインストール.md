# Node.js のインストール

Node.js を直接インストールしても良いですが、今回はバージョン管理ができる nvm を使ってインストールします。
nvm を使うことで、 複数バージョンの Node.js をインストールして使い分けるときに便利です。

nvm をインストールし、nvm で Node.js をインストールします。

### Node.js

> JavaScript をブラウザ上ではなく OS 上で実行するための実行環境。開発ツールやパッケージが必要になる web アプリ開発では Node.js が必須。

### nvm(Node Version Manager)

> Node.js をインストール・管理するためのツール。Node.js をインストールしたり、バージョンを切り替えて複数のバージョンの Node.js を使い分けたりすることができる。

## nvm のインストール

### Windows(Scoop)の場合

Scoop のインストール方法は[こちら](../package-manager/02_scoop.md)を参照。

```powershell
scoop install nvm
```

### macOS の場合

```bash
brew install nvm
```

### Linux(apt)の場合

```bash
sudo apt update
sudo apt install nvm
```

この時点で Node.js はインストールされていません。
あくまで、**Node.js をインストール・管理するためのツール(nvm)をインストールした**だけです。

## Node.js のインストール

今回は LTS バージョン(長期サポート版)をインストールします。

特に理由がなければ LTS バージョンを利用することをおすすめします。

```bash
nvm install --lts
nvm use --lts
```

## 動作確認

以下のコマンドでインストールされた Node.js のバージョンが表示されれば成功です。

```bash
node -v
```
