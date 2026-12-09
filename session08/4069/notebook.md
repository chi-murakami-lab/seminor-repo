# 研究ノート

## 基本情報

- 氏名:田村徹心
- 学籍番号：4069
- 日付：12/3
- 記録開始：9:00
- 記録終了：12:00
- 作業時間：3時間

---

## 本日の目標

<!--
今日達成したい内容を書く。
定量的に書くこと。
悪い例：
・論文を読む

良い例：
・論文Aの3章まで読む
・実験を5回実行する
・エラー原因を特定する
-->

- GitHubのブランチに作業ファイルを配置する
- 実行環境の構築
- テストの実施

---

## 実施内容

<!--
時系列で記録する。
実施した作業を具体的に書く。
-->

### 09:00 - 10:30

内容：GitHubのブランチに作業ファイルを配置する

得られた結果：GitHubのブランチに作業ファイルを配置する

問題点：session08/4069内に作業ファイルを配置するはずが、"session08/4069"のブランチを作成してしまった

---

### 10:30 - 11:30

内容：実行環境の構築

得られた結果：実行環境

問題点：`main.py --help` 実行時に `ModuleNotFoundError: No module named 'plotly'` が発生した

---

## GitHub作業履歴

<!--
コミットIDやPRを記録する。
-->

### Commit

- 1d36e18 : SLPデータセットの追加、.gitignoreの追加、Dockerfileの追加、docker-compose.ymlの追加

### Pull Request

- なし

---

## 調査・学習内容

<!--
調査した内容をまとめる。
コピペではなく自分の言葉で記載する。
-->

### テーマ

- GitHubのブランチの削除方法
- NumPy 2.0 以降での np.float 等の削除による互換性

### 調査結果

#### GitHubのブランチの削除方法<sup>[1]</sup>

1.  GitHub 上部メニューから Code > main を選択
2. View all branches をクリック
3. 「Your branches」から不要なブランチの 🗑️ を押す

#### NumPy 2.0 以降での np.float 等の削除による互換性
- NumPy 2.0 以降では `np.float` / `np.int` / `np.bool` のエイリアスが削除されており、組み込み型（`float` 等）へ置き換える必要がある<sup>[2]</sup>。

### 参考文献

- [1] https://izanami.dev/post/ee11a042-393d-4b69-926c-b311d79dace9
    - GitHub（リモート）で削除
- [2] https://numpy.org/devdocs/release/1.20.0-notes.html#deprecations
    - deprecations

---

## 発生した問題

<!--
研究では問題発見も成果。
必ず記録すること。
-->

### 問題1

現象：session08/4069内に作業ファイルを配置するはずが、session08/4069のブランチを作成してしまった

再現条件： `git checkout -b session08/4069` を実行し、サブディレクトリ内の .git を削除せず `git add .` した状態で、認証設定未完了の環境から `git push` を実行した場合

原因（推測可）：クローンしたリポジトリ内の .git フォルダが残っていること、GitHub におけるパスワード認証方式の不一致

対応：`gh auth login` でブラウザ認証を完了し、`git checkout 4069` と `git merge origin/main` で正しいブランチ構成へ切り替えた上で、`SLP-Dataset-and-Code/.git` を削除してから再コミット・プッシュした

結果：4069ブランチ上の `session08/4069/SLP-Dataset-and-Code` にファイルが正常に格納され、プッシュに成功した。また、seminor-repo内の"session08/4069"ブランチが削除された


### 問題2

現象：`main.py --help` 実行時に `ModuleNotFoundError: No module named 'plotly'` が発生した

再現条件：Dockerfileでビルドしたコンテナ内で main.py を実行した場合

原因（推測可）：設定読み込み用の周辺ライブラリが未インストールだったため

対応：`grep -rhE "^(import|from) " SLP-Dataset-and-Code/` で全ソースコードのインポート文を抽出し、`plotly`、`pandas`、`seaborn`、`imageio`、`pillow`、`dominate`、`configargparse`、`beautifulsoup4`、`requests` を Dockerfile に追記して `docker compose build` で再ビルドした

結果：`main.py --help` がエラーなく出力された


---

## 打ち合わせ記録

<!--
教員や共同研究者との議論内容を書く。
-->

### 日時

なし

### 議論内容

- なし

### 指摘事項

- なし

### 次回までの課題

- なし

---

## 気付き・考察

<!--
ここが最も重要。

何が起きたかではなく
なぜそうなったかを書く。

仮説でもよい。
-->

### 気付き

- なし

### 考察

- なし

---

## 明日の予定

<!--
次回着手する内容を書く。
-->

優先度高

1.なし

---

## 指導教員への質問

<!--
次回ミーティングで聞きたい内容を書く。
-->

1.なし

---

## 自己評価

<!--
研究の進捗を自己評価する。
-->

達成度：60%

理由：環境の構築までは実施できたが、テストの実施まではできなかったため

今後の改善点：全体で実施する内容をあらかじめ確認しておく

---