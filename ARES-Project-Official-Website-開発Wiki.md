## 使用技術

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [emotion](https://emotion.sh/docs/introduction)

## Branchルール

Git Flowに沿った運用とする。

- `main`:  メインブランチ。基本的に`develop`ブランチからのマージのみ。
- `develop`: 開発用ブランチ。ここから作業ブランチを切る。
- `feature/{issue番号}_{任意の説明}`: 各issueに紐づいた作業ブランチ。例)`feature/24_create-news-page`


## スタイリング
- 基本的にTailwind CSSを用いる。
- 複雑なスタイル指定をしたい場合、Tailwindで書くと見通しが悪くなると判断した場合はemotionを用いる。

### フォントサイズ
- セクション見出し `36px(4xl)`
- 小見出し `24px(2xl)`
- 本文 `16px(base)`

### フォントファミリー
#### 基本
- 日本語: `Zen Kaku Gothic Antique`
- 英語: `JetBrains Mono`

#### メインビジュアルのタイトル
- `Roboto`