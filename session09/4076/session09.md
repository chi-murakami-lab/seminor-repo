# 研究ノート

## 基本情報

- 氏名：七海直斗
- 学籍番号：4076
- 日付：12/10
- 記録開始：13:00
- 記録終了：15:00
- 作業時間：3:00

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
- 内容をまとめる
- 手順書を書く

---

## 実施内容

<!--
時系列で記録する。
実施した作業を具体的に書く。
-->

### 09:00 - 12:00

内容：プロジェクトの内容をまとめる

得られた結果：

## what
- 布団を被って寝ている人の姿勢を、赤外線（IR）画像から推定するAIモデルの学習と精度テストを、SLPプロジェクトのプログラムを使って実際に動作させた。
    - 対象データ

        - 実験室で撮影された102名分のデータ（danaLab）のうち、薄い布団を掛けた状態（cover1）の赤外線画像（IR）を使用した。

    - 使用したAIモデル
        - 高解像度を保ったまま人間の関節位置を予測するネットワーク「HRpose」を使用した。

    - 学習とテスト評価の結果
        - 学習（Epoch 0）を実行し、学習が進むにつれて誤差（Loss）が 0.00199 から 0.00145 へ減少、精度（Accuracy）が 0.026 から 0.132 へ上昇することを確認した。その後、14箇所の関節（足首・膝・腰・肩・肘・手首・胸・頭）の推定精度をテストし、全体スコア 10.2 を算出した。
## how
- Windows 11（WSL2）上の DockerコンテナにGPU（RTX 2080 Ti）を認識させ、データ読み込みと不足していたライブラリを整備した上で、デバッグモードで実行した。
     - GPU環境の有効化とデータパスの接続
        - Docker起動時に --gpus all とコマンドを入力し、 RTX 2080 Ti を有効化した。また、プログラムが求めるフォルダ階層（/SLP/danaLab/...）に合わせるため、コンテナ内にショートカットを作成し、外付けSSD内のデータセットを正しく読み込めるようにした。

    - 不足ライブラリの追加インストール
        - 画像処理やグラフ描画などに必要なシステムライブラリ（libgl1-mesa-glx 等）と、Pythonパッケージ（plotly, scikit-image, opencv-python, configargparse, dominate 等）を一括でインストールした。
    
    - プログラムの実行と結果の保存
        - --ds_fd /tmp/datasets --SLP_set danaLab --cov_li cover1 --ifb_debug を指定して main.py を実行し、出力を session09.txt に記録した。Epoch 0 の完了後、学習済みモデルが output/SLP_IR_1_HRpose_ts1/model_dump に保存されたことを確認した。

## 手順書
- 動作環境と前提条件
    - OS / 仮想環境: Windows 11 + WSL2 + Docker
    - ハードウェア: NVIDIA GeForce RTX 2080 Ti
    - 使用Dockerイメージ: pytorch/pytorch:1.8.1-cuda11.1-cudnn8-devel
    - ディレクトリ構成
        - ソースコード: ~/workspace/seminor-repo/session08/4076/SLP-Dataset-and-Code

        - データセット: /mnt/f/SLP
- Dockerコンテナの起動
    - Ubuntuのターミナル上で、以下のコマンドでコンテナを起動する。

         sudo docker run --gpus all -it --rm --shm-size=8g \
     -v ~/workspace/seminor-repo/session08/4076/SLP-Dataset-and-Code:/workspace/SLP \
     -v /mnt/f/SLP:/workspace/SLP/dataset \
     -w /workspace/SLP \
     pytorch/pytorch:1.8.1-cuda11.1-cudnn8-devel /bin/bash

    - 起動後確認のコマンドとして、nvidia-smiと打ち、NVIDIA GeForce RTX 2080 Ti のステータス表が表示されたら成功である。

- ライブラリとPythonパッケージのインストール

    - 初期状態のコンテナには OpenCV 描画用のシステムライブラリやプロジェクト固有の Python パッケージが含まれていないため、以下のコマンドで一括でインストールする。


        
            rm -f /etc/apt/sources.list.d/cuda.list /etc/apt/sources.list.d/nvidia-ml.list

            apt-get update && apt-get install -y libgl1-mesa-glxlibglib2.0-0

            pip install --no-cache-dir \
            opencv-python==4.5.5.64 \
            scipy==1.7.3 \
            matplotlib==3.5.3 \
            yacs==0.1.8 \
            tqdm==4.64.1 \
            tensorboardX==2.5.1 \
            numpy==1.21.6 \
            scikit-image==0.19.3 \
            plotly==5.18.0 \
            configargparse==1.5.5 \
            dominate==2.7.0

    - 最後に Processing triggers for libc-bin ... が出力される。
    - pip installは最後に Successfully installed ... と表示されて完了する。

- データセットパスの設定
    - プログラム（opt.py 123行目・data/SLP_RD.py 75行目）では、--ds_fd で指定したディレクトリの直下に SLP/danaLab/... という階層を要求される。マウントした /workspace/SLP/dataset の直下にはすでに danaLab が存在するため、以下のコマンドで一時ディレクトリ /tmp/datasets/SLP にシンボリックリンク<sup>[1]</sup>を作成して階層を合わせる。

       mkdir -p /tmp/datasets

        ln -s /workspace/SLP/dataset /tmp/datasets/SLP

- 学習の実行
    - 以下のコマンドでdanaLab データセット・薄い布団条件（cover1）・赤外線画像（IR）を対象にデバッグ実行し、実行ログを session09.txt に記録する。

    python main.py --ds_fd /tmp/datasets --SLP_set danaLab --cov_li cover1 --ifb_debug 2>&1 | tee -a session09.txt

    - 実行結果は以下のようになる。これはHRposeモデルの1エポック目（Epoch 0）の学習終盤からテスト評価までの推移を示している。学習の進行に伴い損失（Loss）が 0.00146 から 0.00145 へ減少し、精度（Accuracy）が 0.098 から 0.132 へ上昇した。エポック終了後に実施したテスト評価（Test）では、頭部サイズ基準の関節検出率の全体平均（total）が 10.2% となった。部位別に見ると、学習初期段階では体幹に近い胸部（Thorax: 59.3%）や肩（17.2%〜24.6%）の推定が進み、末端の足首（0.0%）などは未学習に近い状態であることが確認できる。

    

[92m12-10 01:27:07[0m Epoch: [0][50/68]	Time 9.990s (10.364s)	Speed 6.0 samples/s	Data 0.000s (0.028s)	Loss 0.00146 (0.00334)	Accuracy 0.098 (0.041)

[92m12-10 01:28:49[0m Epoch: [0][60/68]	Time 11.180s (10.347s)	Speed 5.4 samples/s	Data 0.000s (0.024s)	Loss 0.00145 (0.00303)	Accuracy 0.132 (0.054)

[92m12-10 01:30:06[0m Test: [0/9]	Time 2.130 (2.130)	Loss 0.0014 (0.0014)	Accuracy 0.154 (0.154)

[92m12-10 01:30:12[0m              R_Ankle    R_Knee     R_Hip     L_Hip    L_Knee   L_Ankle   R_Wrist   R_ElbowR_ShoulderL_Shoulder   L_Elbow   L_Wrist    Thorax      Head     total

[92m12-10 01:30:12[0m    pckh0.5       0.0       1.5       8.5      10.4       0.9       0.0       4.8       0.6      17.2      24.6       1.1       5.0      59.3       9.3      10.2

- 実験の停止と出力ファイルの確認
    - コンテナ内で Ctrl + C を押して停止し、exit でコンテナを抜ける。
    - lsで出力を保存したファイルを探し、確認する。


問題点：実行回数が少ない

---

## 調査・学習内容

<!--
調査した内容をまとめる。
コピペではなく自分の言葉で記載する。
-->

### テーマ

- シンボリックリンク

### 調査結果

- シンボリックとは、OSのファイルシステムの機能の一つで、特定のファイルやディレクトリを指し示す別のファイルを作成し、それを通じて本体を参照できるようにする仕組み。

### 参考文献

- https://e-words.jp/w/%E3%82%B7%E3%83%B3%E3%83%9C%E3%83%AA%E3%83%83%E3%82%AF%E3%83%AA%E3%83%B3%E3%82%AF.html

---

## 発生した問題

<!--
研究では問題発見も成果。
必ず記録すること。
-->

### 問題1

現象：機械学習の実行回数が少ない

再現条件：NVIDIA GeForce RTX 2080 Tiを使い学習する

原因（推測可）：GPUのバージョンが低いことだと考える

対応：100回学習するとなると20時間かかるので2回ほど学習した

結果：最後の推定を出力することができなかった

---
### 次回までの課題

- なし
- 
- 

---

## 気付き・考察

<!--
ここが最も重要。

何が起きたかではなく
なぜそうなったかを書く。

仮説でもよい。
-->

### 気付き

- GPUのバージョンが周りに比べて低いと気づいた

### 考察

- GPUのバージョンが低いと効率が悪くなるため機械学習に影響を及ぼすと考えられる。

---

## 明日の予定

<!--
次回着手する内容を書く。
-->

優先度高

1.paiza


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

達成度：100%

理由：プロジェクトを動かし、内容を理解することが出来た

今後の改善点：なし

---