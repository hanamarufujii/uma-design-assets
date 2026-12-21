# S001　部品を選ぶ前に、何のサイトに見えるかを確かめる

[広川万雄「Claudeで何かをデザインする前に見てください（UIライブラリ）」](https://youtu.be/4sI4ptVAIqw)　2026年12月20日公開。12月21日に日本語の自動字幕と概要欄を照合。映像と音声は直接未確認。[解説PDF](https://school.fittmi.com/learn/27?l=384) は登録画面まで。以下は独自の要約と制作への提案。

## 動画の要点

[冒頭](https://youtu.be/4sI4ptVAIqw?t=0) で登場するのは、ソフトウェアを売る会社のように見える焼肉店。整った画面でも、別業種にそのまま置き換えられるなら、店の特長が伝わっていない。

[1:51](https://youtu.be/4sI4ptVAIqw?t=111) からは、日常的な操作を支える部品、特定の仕事を助ける機能、印象をつくる演出の順に紹介する。[3:25](https://youtu.be/4sI4ptVAIqw?t=205) では定番部品の初期設定に頼ると似た印象になるため、案件ごとの色や書体を先に言語化してAIに渡す方法を説明。[11:52](https://youtu.be/4sI4ptVAIqw?t=712) では、演出を重ねたときの読み込み負荷と、各セクションが視線を奪い合う問題を挙げる。

## ウーマでの試し方　[原則 D001](../../GUIDE.md#採用済みの原則)

焼肉店なら、FVで網の上の肉と店の名前が見え、2ndで席の雰囲気や提供の仕方が伝わる構成をまず静止画で試す。ロゴを隠したときにも何の店か分かるか。動きを足した版では、最初の一瞬に料理や見出しが消えていないか。この比較はウーマの提案で、動画の実演内容とは区別する。

## 目的別の早見表

時刻は概要欄の章へのリンク。用途は字幕から整理した候補。全17件のリンク先に到達した。料金、利用条件、保守状況は採用する部品ごとに再確認する。

|動画|参照先|向いている用途|公式コードの確認時点|
|---|---|---|---|
|[2:36](https://youtu.be/4sI4ptVAIqw?t=156)|[shadcn/ui](https://ui.shadcn.com)|基本のボタンやフォームを案件の見た目に整える|[b37b8de](https://github.com/shadcn-ui/ui/commit/b37b8de)|
|[3:38](https://youtu.be/4sI4ptVAIqw?t=218)|[Refero Styles](https://styles.refero.design)|色や書体をAIに渡すための記述例を探す|参照のみ|
|[4:21](https://youtu.be/4sI4ptVAIqw?t=261)|[Base UI](https://base-ui.com)|メニューなどの操作を利用し、見た目を独自に設計する|[5ac0fd2](https://github.com/mui/base-ui/commit/5ac0fd2)|
|[5:40](https://youtu.be/4sI4ptVAIqw?t=340)|[Sonner](https://sonner.emilkowal.ski)|保存結果など連続する通知をまとめる|[5469621](https://github.com/emilkowalski/sonner/commit/5469621)|
|[6:22](https://youtu.be/4sI4ptVAIqw?t=382)|[cmdk](https://github.com/dip/cmdk)|キーボードで候補を検索・選択する|[dd2250e](https://github.com/dip/cmdk/commit/dd2250e)|
|[6:50](https://youtu.be/4sI4ptVAIqw?t=410)|[Base UI Drawer](https://base-ui.com/react/components/drawer)|スマホで下から開く操作パネルを作る|[5ac0fd2](https://github.com/mui/base-ui/commit/5ac0fd2)|
|[7:26](https://youtu.be/4sI4ptVAIqw?t=446)|[NumberFlow](https://number-flow.barvian.me)|価格や指標の変化を桁の動きで伝える|[c5906cf](https://github.com/barvian/number-flow/commit/c5906cf)|
|[7:42](https://youtu.be/4sI4ptVAIqw?t=462)|[BoardUI](https://www.boardui.com)|指標と表を並べるダッシュボードを検討する|[8190cb4](https://github.com/BoardUI/boardui/commit/8190cb4)|
|[8:00](https://youtu.be/4sI4ptVAIqw?t=480)|[affectUI](https://www.affectui.com)|AIの作業内容や承認待ちを示す|[336e91e](https://github.com/flohoeller/affectui/commit/336e91e)|
|[8:30](https://youtu.be/4sI4ptVAIqw?t=510)|[Beautiful UI](https://www.beautifului.dev)|AIの応答や作業を見せる部品を比較する|参照のみ|
|[8:41](https://youtu.be/4sI4ptVAIqw?t=521)|[Animate UI](https://animate-ui.com)|タブやスイッチの状態変化を見せる|[bb02a82](https://github.com/imskyleen/animate-ui/commit/bb02a82)|
|[9:01](https://youtu.be/4sI4ptVAIqw?t=541)|[React Bits](https://reactbits.dev)|見出しや背景を動かす。読み込み負荷を比較する|[283ef43](https://github.com/DavidHDev/react-bits/commit/283ef43)|
|[9:42](https://youtu.be/4sI4ptVAIqw?t=582)|[Magic UI](https://magicui.design)|実績ロゴなどを横に流す|[1b6ac35](https://github.com/magicuidesign/magicui/commit/1b6ac35)|
|[9:56](https://youtu.be/4sI4ptVAIqw?t=596)|[Aceternity UI](https://ui.aceternity.com)|奥行きのあるカードなどを試す|参照のみ|
|[10:21](https://youtu.be/4sI4ptVAIqw?t=621)|[Skiper UI](https://skiper-ui.com)|作品の見せ方を探す。帰属表示条件に注意|参照のみ|
|[10:44](https://youtu.be/4sI4ptVAIqw?t=644)|[Bencho](https://bencho.dev)|長押しなど触れたときの反応を試す|[53e336c](https://github.com/cabralorenzo/bencho/commit/53e336c)|
|[11:15](https://youtu.be/4sI4ptVAIqw?t=675)|[21st.dev](https://21st.dev)|個別の部品を探す。作者と条件を一点ずつ確認|参照のみ|

## Claude Code への引き継ぎ

以下は紹介先の公式リポジトリから選んだ参考実装。動画と同じ版かは未確認。両方ともMIT。再利用時は各フォルダの著作権表示と許諾文を維持する。保存した単体ファイルは動作検証前。

- **A001　2:36 ボタン**　[手元の実装](source/shadcn-ui/button.tsx) ／ [許諾文](source/shadcn-ui/LICENSE.md) ／ [固定版](https://github.com/shadcn-ui/ui/blob/b37b8de86abf8da35698ac8a0249118959330ed6/apps/v4/registry/bases/base/ui/button.tsx)。Button と buttonVariants を参照。React、Base UI、class-variance-authority、案件の cn 関数と cn-button 系スタイルを照合する。主操作の優先度を色と余白で表し、フォーカス表示と日本語の長いラベルを確認する。
- **A002　9:42 ロゴ列**　[手元の実装](source/magicuidesign/marquee.tsx) ／ [許諾文](source/magicuidesign/LICENSE.md) ／ [固定版](https://github.com/magicuidesign/magicui/blob/1b6ac353c02eaff318a263b5a1a8dedd2f2c4b40/apps/www/registry/magicui/marquee.tsx)。React の Marquee、案件の cn 関数と Tailwind のアニメーション定義が必要。静止した一覧を先に用意し、動きを抑える設定でも全項目が読めるようにする。停止操作を設け、複製部分に操作要素を入れない。

まず既存部品で目的を満たせるか調べる。試す場合は一か所だけ変更し、スマホとPCでFV・2ndの比較画像と読み込みの差を返す。改善しなければその部品を元の表示に戻す。全件の一括導入はしない。
