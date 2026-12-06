# 研究ノート
<!--脚注を追加するといい-->

## 基本情報

- 氏名：上野朱香
- 学籍番号：4018
- 日付：2026.11.26
- 記録開始：9:00
- 記録終了：12:50
- 作業時間：230分

---

## 本日の目標

- [GitHubのプロジェクト](https://github.com/ostadabbas/SLP-Dataset-and-Code)について、データセットとプロジェクトのWhatとHowをまとめる。
- キャリアデザインで学修した技術をもとに、すべての拘束条件を書き出す。

---

## 実施内容

### 09:00 - 11:30

内容：データセットのWhat、Howをまとめる。

得られた結果：下記に示す。

#### SLP-Dataset-and-Code(データセット)

##### What:どんなデータセットなのか(データセット名、元、データ数、センサ、ラベル)

- 4種類のモダリティ[^1]
  - RGB：通常のカラー画像
  - LWIR：長波長赤外線(サーモグラフィ)
  - Depth：深度画像
  - PM(Pressuer Map)：ベッドに敷いた圧力センサマットの分布図(体圧分布)

- 3段階の布団の条件[^2]
    - 布団なし(uncover)
    - 薄い掛布団(cover1)
    - 厚い掛布団(cover2)
- 収録環境[^3]
    - danaLab：一般家庭の寝室を模した環境
    - simLab：実際の病院の病室を模した環境
[^1]:見出し「SLP datasets」2行目(モダリティ)
[^2]:見出し「SLP datasets」4行目
[^3]:見出し「To use」Othe optionsのコード

- リポジトリに含まれるコードと機能[^4]
    - `eg_SLP_interface.ipynb`：データローダのチュートリアル
    - `eg_vis_SLP.ipynb`：可視化チュートリアル。LWIR・Depth・体圧(PM)の対応関係をJupyter上で確認可能。
    - `main.py/opt.py`：2D姿勢推定モデルの学習・テスト実行用メインスクリプトとオプション設定。
    - Model Zoo(学習済みモデル)[^5]：Stacked Hourglass、HRNet(HRpose)、Simple Baselines(RESpose)などの6種類の代表的な姿勢推定モデルについて、単一モダリティ及びマルチモーダルの事前学習済み重みが公開されている。
[^4]:見出し「SLP datasets」by providing the code examples
[^5]:見出し「SLP Model Zoo」

##### How:どう利用するか(フロー、処理、データ数)
- データセットの規模と構成[^6]
    - 総サンプル数：14715サンプル
        - danaLab：13770サンプル(102名×45ポーズ×3布団条件)
        90名(12150サンプル)、学習用
        12名(1620サンプル)、評価用
        - simLab：945サンプル(7名×45ポーズ×3布団条件)
    - 正解ラベル：人体の主要14関節(頭部、首、左右の肩、肘、手首、腰、膝、足首)の2D座標
[^6]:外付けSSD、SLPフォルダ内README.md </br>
    「In-bed Multi-modal Human Dataset」3、4行目「Pose Definition」

- データセットを用いて学習する際のフロー[^7]
[^7]:README.md
    見出し「Setup」「To use」内コード、「File structure」内コード
```
[1. データ取得・配置] 
  └─ ACLabからデータ本体をDLし、opt.py の ds_fd にパスを設定
        ↓
[2. 実験条件の定義（config / コマンドライン引数）]
  ├─ 使用モダリティの選択（例: --mod_src PM LWIR depth）
  ├─ 布団条件の指定（例: --cov_li uncover cover1 cover2）
  └─ ベースラインモデルの選択（HRNet, Stacked Hourglass, RESpose など）
        ↓
[3. 学習（Training on danaLab Train）]
  └─ 2D関節座標から生成した「ガウシアンヒートマップ（14チャネル）」を正解として、MSE損失等で学習
        ↓
[4. 推論・定量評価（Testing on danaLab Test & simLab）]
  ├─ 出力ヒートマップのピーク位置から14関節の予測座標を復元
  └─ 評価指標 PCKh@0.5（頭部のサイズを基準とした関節位置の正解率）を算出
        ↓
[5. 結果の分析・可視化]
  └─ result/ 内のJSON/NPYファイルや vis/ の骨格重畳画像で、布団あり（cover2）での精度低下や失敗ケースを分析
```

##### cuda、ubuntu、GPUのバージョンを調べる
- PC名：Win10
- GPU：NVIDIA GeForce RTX 5060 Ti
- Cuda：Version 13.3

問題点：特になし

---

### 11:30 - 12:40

内容：プロジェクトのWhat、Howをまとめる。

得られた結果：下記に示す。
#### SLP(Simultaneously-Collected Multimodal Lying Pose)
##### プロジェクトのWhat
- 目的：視覚に頼りすぎないマルチモーダルな寝姿勢推定基盤を構築する[^8]。
[^8]:SLP Dataset for Multimodal In-Bed Pose Estimation：3段落目
    https://ostadabbas.sites.northeastern.edu/slp-dataset-for-multimodal-in-bed-pose-estimation-3/

- データセットの構成・規模[^9]</br>
[^9]:SLP Dataset for Multimodal In-Bed Pose EstimationSLP</br>
    見出し「SLP Dataset Description」</br>
    https://ostadabbas.sites.northeastern.edu/slp-dataset-for-multimodal-in-bed-pose-estimation-3/

| サブセット名 | 収録環境 | 被験者数 | ポーズ数 | 布団条件 | サンプル数 | 用途 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| danaLab | 一般家庭の寝室を模したラボ環境 | 102名 | 45ポーズ | 3種類 | 13,770 (Train: 90名 / Test: 12名) | モデルの学習および標準評価 |
| simLab | 実際の病院の病室環境 | 7名 | 45ポーズ | 3種類 | 945 (Testのみ) | 未知の臨床環境への汎化性能評価 |

- 4つのモダリティ[^10]
    - RGBカメラ(可視光画像)
    - LWIRカメラ(サーモグラフィ)
    - Depthカメラ(深度センサ)
    - PM(体圧分布センサマット)
[^10]:README.md内「SLP datasets」

- アノテーション(ラベル)の仕様
    - 2D骨格キーポイント：ほかの一般的な姿勢推定データセットと互換性のある14関節の(x,y)座標がラベル付けされている。
    - 布団なしの画像でつけた正確な2D間接ラベルを、キャリブレーション済みの変換行列を使ってほかのモダリティ・ほかの布団条件へ自動マッピング。

#### プロジェクトのHow
##### プロジェクトの全体フロー[^11]
[^11]:README.md内「Setup」「To use」「File structure」
1. データの取得と環境セットアップ：GitHubリポジトリをクローンし、`opt.py`の`ds_fd`にデータセットのルートディレクトリを指定する。
1. タスクの設計と引数指定：研究テーマに合わせ、コマンドライン引数で入力するセンサ、布団の条件を絞る。
- 例　センサ：体圧とサーモグラフィ、布団：3種
    `---mod src PM LWIR --cov_li uncover cover1 cover`
1. ベースラインモデルの学習・推論実行：設定ファイルを指定して実行。
    例：`python main.py --modelConf config/HRpose.conf`
2. 出力結果の解析・独自モデルの組み込み：推論結果(関節の予測座標`.npy`/`.json`)と評価スコア(`PCKh@0.5`)が出力される。

##### データ処理パイプライン
1. 空間アライメント(座標系の統一)[^12]：ホモグラフィ行列を使い、すべての画像・体圧データと14関節の正解座標を共通の2D座標系に幾何変換して重ね合わせる。
1. モダリティ別の前処理とテンソル化[^13]
    - 画像データ：センサの計測レンジに合わせて外れ値をクリッピングし、画素値を`[0,1]`に正規化したうえで`256×256`ピクセルにリサイズする。
    - 圧力マップ：`192×84`の圧力数値配列を2次元のグレースケール画像として扱い、ほかのモダリティと同じ解像度に引き伸ばして正規化する。
    - データ拡張：学習時のみ、全モダリティと正解関節座標に対して全く同じランダム回転・スケール変換・左右反転を同期して適用する。
1. マルチモーダル入力の構築[^14]：選択されたモダリティをチャネル方向に結合し、1つの入力テンソルを作る。
1. ヒートマップ回帰と座標復元[^15]
    - 学習時：正解の14関節座標`(x,y)`を中心とした2次元ガウス分布を生成し、ネットワークの出力との平均二乗誤差で学習する。
    - 推論時：ネットワークが出力した14枚のヒートマップそれぞれから最も値が高いピクセルとその周辺勾配を計算し、元の画像スケール上の14関節座標`(x,y)`に復元して制度を算出する。

[^12]:data/SLP_RD.py,utils/utils_ds.py
[^13]:data/SLP_RD.py,utils/imutils.py,utils/transform.py
[^14]:data/SLP_RD.py,core/function.py
[^15]:data/SLP_RD.py,core/inference.py,core/evaluate.py

問題点：特になし

---

## GitHub作業履歴

特になし

---

## 調査・学習内容

### テーマ

用語の調査

### 調査結果

- モダリティ[^16]：何かが存在したり、経験されたりするための手段・方法・様式。
- マルチモーダル[^17]：テキスト、画像、音声、動画、センサデータなどの複数の異なる種類のデータを統合して処理する手法や技術を指す。
[^16]:https://blog.asial.co.jp/4514/
[^17]:https://ainow.jp/multi-modal/

### 参考文献

- [モダリティ](https://blog.asial.co.jp/4514/)
- [マルチモーダル](https://ainow.jp/multi-modal/)

---

## 発生した問題

特になし

---

## 打ち合わせ記録

特になし

---

## 気付き・考察

特になし

---

## 明日の予定

優先度高

1.Pythonの学習

---

## 指導教員への質問

特になし

---

## 自己評価

<!--
研究の進捗を自己評価する。
-->

達成度：100%

理由：課題をもとに、生成AIとSLPデータセットを用いてデータセットとプロジェクトについて、WhatとHowをまとめることができたため。

今後の改善点：特になし。

---