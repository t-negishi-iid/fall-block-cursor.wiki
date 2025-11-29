2.0でWeb GUIゲームを作るテスト。

## 技術スタック

- ランタイム: React
- ビルド：Vite
- 言語: TypeScript
- 状態管理: Zustand
- スタイル: Tailwind CSS、Shadcn/ui
- アニメーション:  Framer Motion
- データベース: SQLite （将来はTursor）
- テスト:Vitest
- デプロイ: GitHub Pages

### なぜこのスタックなのか？（Vibe Coding的視点）

1. TypeScript は「AIのための共通言語」
Cursor（AI）に指示を出す際、JavaScriptだと「変数の型」をAIが推測しなければならず、ハルシネーション（嘘コード）やバグの原因になります。 TypeScriptで型定義（type Board = number[][] など）を先に書かせると、AIはそのルールに従って完璧なロジックを書き続けます。「後で育てたい」ならTSは必須です。

2. React + Tailwind は「UI構築」が爆速
テトリス自体は画面の一部です。スコア表示、ネクストブロック、設定画面、ゲームオーバー画面……これらをPhaser（Canvas）で作るのは苦行ですが、Reactなら一瞬です。 CursorはReactコンポーネントの分割・修正が世界一得意なので、開発スピードが段違いです。

3. Zustand は「ロジックの分離」に最適
「徐々にリッチにする」ために最も重要なのが**「ゲームの頭脳（ロジック）」と「見た目（ビュー）」を分けること**です。 Reduxほど複雑ではなく、React標準のContextより高速な Zustand を使うことで、以下のような切り替えが可能になります。

## フォルダ構成

```jsx
/src
  /components
    Board.tsx       // 盤面描画（View）
    Cell.tsx        // 個別のブロック描画
    Controls.tsx    // 操作ボタン（スマホ用など）
    ScoreBoard.tsx  // スコア・レベル表示
    NextPiece.tsx   // 次のブロック表示

  /hooks
    useGameLoop.ts  // requestAnimationFrameを使ったループ処理

  /store
    gameStore.ts    // Zustandストア（状態管理の全て）

  /types
    game.ts         // 型定義（Board, Tetromino, GameStateなど）

  /utils
    pieces.ts       // 【変更】テトリミノの形状・色定義
    collision.ts    // 当たり判定・回転補正ロジック
```

## 型と定数の定義

src/types/game.ts

AIに「盤面はどういうデータ構造か」を教えます。

```jsx
// src/types/game.ts

export type Block = {
  color: string; // Tailwindのクラス名 (例: 'bg-red-500') または HEX
  isSolid: boolean; // 固定されているかどうか
};

// 0は空、それ以外はBlockオブジェクト（または簡略化して文字列/数値）
export type Grid = (Block | null)[][];

export type PieceType = 'I' | 'O' | 'T' | 'S' | 'Z' | 'J' | 'L';

export type Tetromino = {
  type: PieceType;
  shape: number[][]; // 0と1で表現する回転パターンの行列
  color: string;
};

export type Position = {
  x: number;
  y: number;
};
```

src/utils/pieces.ts

AIにテトリスの「形」を教えます。

```jsx
// src/utils/pieces.ts
import { Tetromino, PieceType } from '../types/game';

export const PIECES: Record<PieceType, Tetromino> = {
  I: {
    type: 'I',
    shape: [
      [0, 0, 0, 0],
      [1, 1, 1, 1],
      [0, 0, 0, 0],
      [0, 0, 0, 0],
    ],
    color: 'bg-cyan-500', // Tailwind class
  },
  // ... 他の形状 (O, T, S, Z, J, L) もAIに生成させる
};
```