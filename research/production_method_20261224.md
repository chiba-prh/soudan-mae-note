# リールの作り方（音声・映像）と、Claudeで作れるようになった時期（2026-12-24）

## 音声
- ナレーション：**VOICEVOX「青山龍星」ノーマル（話者ID 13）**。PC内で動かす合成音声で、全リール共通。
- 作り方：台本（JSON）の文を1文ずつ VOICEVOX に渡して音声にし、長さを測って並べる。この時刻に字幕とカット割りが自動で合う。
- 話速：1本目は約6.0字/秒、2本目以降は約6.4〜6.55字/秒が目標（句読点を除く）。1回作って測り、合うまで自動で調整する。
- 間：文と文のあいだは2本目が0.15秒、3本目以降は0.12秒。読点の間は半分に縮める。
- 読み間違い対策：作る前に VOICEVOX が返す読み（カナ）を確認し、違うときは読み上げ文だけかなにする（例：開口部→「かいこう部」。字幕は漢字のまま）。
- BGM：既存曲は使わず、Python で合成した自作の音。声が出ているあいだは自動で下がる。
- 仕上げ：ffmpeg で声とBGMを合わせ、音量は -14 LUFS を目安にそろえる。
- **クレジット表記が必要**：キャプションに「VOICEVOX:青山龍星」を必ず入れる。

## 映像
- 図解アニメ：Claude Code が書いた three.js（ブラウザの3D）を、画面なしの Chrome で1コマずつ撮り、ffmpeg で MP4 にする。
- 冒頭約3秒の実写風：Google Flow で生成。Claude 自体は実写風の動画を生成していない。
- Remotion と Claude Motion は使っていない。

## この作り方はいつからできるようになったか
「この日から」という公式の発表はない。仕組みとしては2025年2〜5月ごろから可能で、広まったのは2026年1月、と読んでいる（推定）。

| 時期 | できごと |
|---|---|
| 2024年6月 | [Artifacts 登場](https://www.anthropic.com/news/claude-3-5-sonnet)。チャットの横で HTML や SVG を表示できる |
| 2025-02-24 | [Claude Code 試験公開](https://www.anthropic.com/news/claude-3-7-sonnet)。ファイル作成やコマンド実行まで任せられる |
| 2025-05-22 | [Claude Code 正式版](https://www.anthropic.com/news/claude-4) |
| 2026-01-20 | [Remotion が Agent Skills を発表](https://weel.co.jp/media/tech/remotion/)。指示だけで動画を作る方法として話題に |
| 2026-10-08 | [Claude Motion ベータ公開](https://claude.com/changelog/claude-dashboards-and-motion-beta)（Team・Enterprise） |
| 2026-12-17 | [Claude Motion 正式版](https://claude.com/changelog/claude-motion-is-now-generally-available)（Team・Enterprise） |

- 2025年当時の Claude で今と同じ品質が出せたかは未確認。
