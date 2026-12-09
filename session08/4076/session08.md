# 研究ノート

## 基本情報

- 氏名：七海直斗
- 学籍番号：4076
- 日付：12/03
- 記録開始：13:00
- 記録終了：15:00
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

- プロジェクトを動かす

---

## 実施内容

<!--
時系列で記録する。
実施した作業を具体的に書く。
-->

### 09:00 - 12:00

内容：gitをクローンし，session08で4076のブランチを切る
得られた結果：
## 外付け SSD の確認
- Windows に接続した F: ドライブが Ubuntu から見えるか確認する

ls /mnt/f

- データセットのフォルダ名（例：SLP_Dataset や SLP など）を確認する

sudo mkdir -p /mnt/f

sudo mount -t drvfs F: /mnt/f

ls /mnt/f

## 研究室リポジトリの準備とブランチ作成
- 作業用フォルダを作り、研究室の GitHub リポジトリをクローンして指定のブランチ（session08/4076）を切ります。


mkdir -p ~/workspace && cd ~/workspace


git clone https://github.com/chi-murakami-lab/seminor-repo.git

cd seminor-repo

## gitignore を設定して 4076 ブランチへプッシュする
cd ~/workspace/seminor-repo

- データセットや重みファイルを除外する設定を追加

cat << 'EOF' >> .gitignore

session08/4076/SLP-Dataset-and-Code/data/

session08/4076/SLP-Dataset-and-Code/output/

session08/4076/SLP-Dataset-and-Code/exp/

*.pth

*.pth.tar

*.ckpt

*.h5

*.mat

*.png

*.jpg

__pycache__/

EOF

- 変更をコミットして 4076 ブランチにプッシュ

git add .
git commit -m "Add SLP-Dataset-and-Code in session08/4076"

git push origin 4076

問題点：github上でseminor-repo/tree/4076/session08となるはずがseminor-repo/tree/session08/4076/session08のような構成になった

---

## 発生した問題

<!--
研究では問題発見も成果。
必ず記録すること。
-->

### 問題1

現象：github上でseminor-repo/tree/4076/session08となるはずがseminor-repo/tree/session08/4076/session08のような構成になった


再現条件：不明

原因（推測可）：4076の中にsession08を作ろうとしたがsession08/4076の中にsession08のように作ってしまった

対応：session04に書いてあった方法でやりました

結果：seminor-repo/tree/4076/session08の様に直せた


---

## 気付き・考察

<!--
ここが最も重要。

何が起きたかではなく
なぜそうなったかを書く。

仮説でもよい。
-->

### 気付き

-   AIに送るプロンプトの内容を少しでも誤ると意図しない動作が起きる

### 考察

-   AIに送信するプロンプトの内容や表現が少し異なるだけでも、意図しない動作や結果が発生することがあると分かった。このことから、AIに送信するときは、単に指示を入力するだけでなく、自分の意図が正確に伝わるようにプロンプトを作成することが重要であると考える。

---

## 明日の予定

<!--
次回着手する内容を書く。
-->

優先度高

1.なし

---

## 自己評価

<!--
研究の進捗を自己評価する。
-->

達成度：50%

理由：SLPのデータセットをgithub上に移せたが実行とまではいかなかったから

今後の改善点：実行をできるようにする

---