# react-custom-hooks

React のカスタムフックを学ぶために作成した TypeScript の学習用アプリです。
[JSONPlaceholder](https://jsonplaceholder.typicode.com/) の API からユーザー一覧を取得し、カード形式で表示します。

現在はデータ取得の処理（読み込み中・エラーの状態管理を含む）を `App.tsx` の中に書いており、カスタムフックとして切り出す前の土台になっています。

## 機能

- 「データ取得」ボタンで `GET /users` を呼び出し、ユーザー一覧を表示
- 取得中は「Loading...」を表示
- 取得に失敗したときはエラーメッセージを表示
- API のレスポンスを画面表示用の形（名前・メール・住所）に変換してからカードに渡す

## 学んだこと

- axios のジェネリクス（`axios.get<Array<User>>`）でレスポンスに型を付ける方法
- API の型（`types/api/user.ts`）と画面表示用の型（`types/userProfile.ts`）を分ける設計
- `loading` / `error` の state を使った読み込み中・エラー表示の出し分け
- `then` / `catch` / `finally` による非同期処理の後片付け

## 使用技術

- React 18
- TypeScript
- axios
- Create React App（react-scripts）
- CodeSandbox で作成

## 構成

```
src/
├── App.tsx                 データ取得と一覧表示
├── components/UserCard.tsx ユーザー情報のカード
└── types/
    ├── api/user.ts         API レスポンスの型
    └── userProfile.ts      画面表示用の型
```

## 使い方

```bash
npm install
npm start
```

ブラウザで `http://localhost:3000/` を開きます。