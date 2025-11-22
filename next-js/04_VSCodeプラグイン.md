## Next.js 開発でおすすめの VSCode 拡張機能

- [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) (**推奨**) : HTML, CSS, JavaScript などのフロント開発周りの言語対応のフォーマッターです。自動的にインデントや改行, 適切な空白を入れてくれます。
- [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) (**推奨**) : Tailwind CSS を利用する際にサジェストが利用できるようになります。
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) (**推奨**) : JavaScript/TypeScript のリンターです。コードの品質を保つために利用します。
- [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) : ファイルアイコンを追加します。フロント開発ではいろんな拡張子のファイルを扱うからあると便利かも。

Prettier では上書き保存の際に自動的にフォーマッティングを行うように設定すると便利です。

1. ワーキングフォルダ直下に`.vscode/settings.json`を作成
2. 作成したフォルダ内に以下の内容を記述

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```
