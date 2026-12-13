# ランキングの基準のページ（GitHub Pages）

ワールドの看板から開く、来た人向けのページです。`index.html` 1 つだけで動きます（外のファイル・フォントは読みません）。日本語と英語は、ブラウザの言語で切り替わります。URL の後ろに `?lang=ja`・`?lang=en` を付けると、言語を決めて開けます。

中身は監督が作ります（元：`Tools/LapSim/theory.py` の結果、報告書 `Logs/LapSim/report/`）。カート・コースを変えて理論値が変わったら、監督が作り直します。

## 置き方（ユーザーの操作）

1. GitHub で、**公開（Public）** のリポジトリを作ります。名前は URL に入ります（例：`chill-cart` → `https://<ユーザー名>.github.io/chill-cart/`）。
2. リポジトリに `index.html` を上げます（「Add file」>「Upload files」）。
3. リポジトリの Settings > Pages で、Source を「Deploy from a branch」、Branch を `main`・`/ (root)` にして Save します。
4. 1〜2 分後に、Settings > Pages の上に出る URL を開いて、ページが出ることを確かめます。
5. その URL を Claude に伝えます（看板の QR コードと文字に入れます）。

直すときは、`index.html` を上げ直すだけです（URL は変わりません）。
