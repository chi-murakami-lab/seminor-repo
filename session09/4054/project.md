# SLP-Dataset-and-CodeのWHAT／HOW

## 1. WHAT：何をするプログラムか

SLP-Dataset-and-Codeは、ベッド上で横たわる人の姿勢を画像から推定するためのデータセットと実行コードである。主な目的は、暗所や布団による遮蔽がある状況で、人体の関節位置を推定する2次元人体姿勢推定の研究・検証を行うことである。公式READMEでは、機械学習への利用、センサ間の対応関係の可視化、2次元人体姿勢推定の実行例が紹介されており、`main.py` は2次元人体姿勢推定を実行するプログラムとして説明されている[1]。

SLPデータセットは、RGB、長波長赤外線（LWIR／IR）、深度画像、圧力マップ（PM）を同時に取得したマルチモーダルデータである。また、掛け物なし（uncover）、薄い掛け物（cover1）、厚い掛け物（cover2）の条件が用意されている[1][2]。研究論文では、合計109名の参加者からデータを収集したと報告されている[2]。リポジトリの実装では、danaLabを102名、simLabを7名として扱っている[3]。姿勢推定用の正解ラベルとして、足首、膝、股関節、手首、肘、肩、胸部、頭部など14個の関節点が定義されている[3]。

このリポジトリには複数の姿勢推定モデルが用意されている[1]。今回実行した構成ではHRposeを使用し、IR画像を入力として14関節の位置をヒートマップで推定する。推定されたヒートマップから関節座標を求め、元画像上の位置に戻して評価する[3][5][6]。

なお、SLPの研究論文で説明されるPHPT（Physical Hyper-parameter Tuning）は、暗所や掛け物による遮蔽がある条件で、正解となる関節ラベルを生成するための手法である[2]。これはデータセット作成時のラベル生成に関する手法であり、今回実行した`main.py`によるHRposeの学習処理そのものとは区別する。

## 2. HOW：どのような仕組みで実現するか

処理は、データ読み込み、入力画像と教師データの前処理、ニューラルネットワークによる推定、学習、検証・評価の順に進む[3][4][5]。

### 2.1 データの読み込みと分割

`data/SLP_RD.py`の`SLP_RD`が、データセットの情報や関節ラベルなどを読み込む。danaLabは102名分であり、コードでは先頭90名を学習用、残り12名をテスト用として分割する[3]。また、使用するモダリティや掛け物条件に応じて、対象データを選択する[1][3]。

### 2.2 入力画像と正解ラベルの前処理

`data/SLP_FD.py`の`SLP_FD`が、画像と関節座標をモデルに渡す形式へ変換する[4]。今回の設定ではIR画像を選択し、入力画像を256×256画素のパッチに変換した。学習時には拡大縮小、回転、左右反転、色の調整、人工的な遮蔽などのデータ拡張を行い、検証時にはランダムな拡張を行わない[4]。

次に、14関節の正解座標を64×64画素のヒートマップに変換する。関節が存在する位置が高い値になるように表現し、入力パッチの範囲内に関節があるかを示す重みも作成する。この重みは学習時の損失計算に利用される[4][5]。

### 2.3 HRposeによる関節位置の推定

`model/HRpose.py`の`get_pose_net`がHRposeモデルを生成する[6]。今回の設定では、入力チャネル数はIR画像の1、出力チャネル数は正解ラベルの14関節である[3][5][6]。モデルの構造設定には`config/SLP_HRP/w32_256x256_adam_lr1e-3.yaml`がコード内で指定されている[6]。

HRposeの基礎となるHRNetは、高解像度の特徴表現をネットワーク全体で維持しながら、解像度の異なる複数の特徴マップを並列に処理し、繰り返し情報を融合する構造である[7]。高解像度の情報を保持することで、関節位置のような細かな空間情報を扱うことを目指している[7]。

### 2.4 学習

`main.py`では、前処理済み画像をモデルへ入力し、予測したヒートマップと正解ヒートマップを比較する[5]。損失関数には関節の重みを考慮する`JointsMSELoss`を使用し、最適化手法にはAdamを使用する[5]。損失を逆伝播してモデルの重みを更新する処理を、学習データのバッチごとに繰り返す[5]。

### 2.5 検証と評価

検証時には、検証データをモデルへ入力して関節位置を推定する。左右反転テストが有効な場合は、元画像と左右反転画像の両方を推定し、反転側の出力を元の向きに戻して平均する[5]。その後、ヒートマップ上の座標を元画像の座標へ戻し、正解座標との正規化距離を計算する[5]。

評価にはPCK（Percentage of Correct Keypoints）を用いる。これは、正解関節から所定の距離以内に予測できた関節の割合を表す指標である。実装では正規化距離のしきい値を変えながらPCKを算出し、予測座標や評価値をJSON形式で保存する[5]。

## 3. 今回の実行で確認した内容

今回の動作確認では、次の条件で実行した。

| 項目 | 設定 |
|---|---|
| データセット | danaLab |
| 入力モダリティ | IR |
| 掛け物条件 | uncover |
| モデル | HRpose |
| 入力画像 | 256×256画素 |
| 出力ヒートマップ | 64×64画素、14関節 |
| バッチサイズ | 1 |
| 学習 | 1エポック内の1バッチ |
| 検証 | 1バッチ |

実行ログでは、danaLabの102名分の初期化、HRposeモデルの生成、学習1バッチ、検証1バッチ、最終テストが完了した。また、チェックポイント、最終モデル、ログ、評価結果JSONが`results/`に保存され、コンテナ終了後もWSL側から確認できた。これらは今回の実行ログと保存ファイルに基づく確認結果であり、研究論文の実験結果ではない。

今回の実行は、プログラムの一連の処理が動作することを確かめるための最小テストである。学習データ全体を使った訓練ではなく、PCKやAccuracyが0.0となった結果からモデルの性能を評価することはできない。

## 4. まとめ

SLP-Dataset-and-Codeは、複数種類の画像と関節ラベルを利用して、ベッド上の人物の2次元姿勢を推定するためのプログラムである[1][2]。今回の構成では、IR画像を前処理してHRposeへ入力し、14関節のヒートマップを予測する。学習時は正解ヒートマップとの誤差を用いてモデルを更新し、検証時は推定した関節位置と正解位置を比較してPCKなどで評価する[3][4][5][6]。今回のDocker実行により、データ読み込みから学習・検証・結果保存までの一連の処理が動作することを確認した。

## 参考文献

[1] Ostadabbas Lab, “SLP-Dataset-and-Code,” GitHub README. データセットの概要、利用例、モダリティ・掛け物条件、実行方法、利用可能なモデルを参照。  
https://github.com/ostadabbas/SLP-Dataset-and-Code/blob/master/README.md

[2] S. Liu, X. Huang, N. Fu, C. Li, Z. Su, and S. Ostadabbas, “Simultaneously-Collected Multimodal Lying Pose Dataset: Enabling In-Bed Human Pose Monitoring,” *IEEE Transactions on Pattern Analysis and Machine Intelligence*, vol. 45, no. 1, pp. 1106–1118, 2023. DOI: 10.1109/TPAMI.2022.3155712. データセットの目的、109名の参加者、マルチモーダルデータ、PHPTによる正解ラベル生成を参照。  
https://pubmed.ncbi.nlm.nih.gov/35239476/

[3] Ostadabbas Lab, `data/SLP_RD.py`. 被験者数、danaLabの学習・テスト分割、14関節の定義、データセット情報の読み込み処理を参照。  
https://github.com/ostadabbas/SLP-Dataset-and-Code/blob/master/data/SLP_RD.py

[4] Ostadabbas Lab, `data/SLP_FD.py`. 画像パッチの生成、学習時のデータ拡張、関節座標からヒートマップと関節重みを生成する処理を参照。  
https://github.com/ostadabbas/SLP-Dataset-and-Code/blob/master/data/SLP_FD.py

[5] Ostadabbas Lab, `main.py`. DataLoader、損失関数、Adamによる学習、左右反転テスト、PCKの計算、チェックポイントとJSON結果の保存処理を参照。  
https://github.com/ostadabbas/SLP-Dataset-and-Code/blob/master/main.py

[6] Ostadabbas Lab, `model/HRpose.py`. `get_pose_net`によるモデル生成、HRposeの設定ファイル指定を参照。  
https://github.com/ostadabbas/SLP-Dataset-and-Code/blob/master/model/HRpose.py

[7] K. Sun, B. Xiao, D. Liu, and J. Wang, “Deep High-Resolution Representation Learning for Human Pose Estimation,” *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*, 2019. HRNetの高解像度表現と複数解像度の特徴融合を参照。  
https://arxiv.org/abs/1902.09212

