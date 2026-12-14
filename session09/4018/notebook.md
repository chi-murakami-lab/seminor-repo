# 研究ノート

## 基本情報

- 氏名：上野朱香
- 学籍番号：4018
- 日付：2026.12.10
- 記録開始：9:30
- 記録終了：17:00
- 作業時間：約6時間

---

## 本日の目標

- [GitHubのプロジェクト](https://github.com/ostadabbas/SLP-Dataset-and-Code)を動作させる。
- [GitHubのプロジェクト](https://github.com/ostadabbas/SLP-Dataset-and-Code)を動作させるための手順書を作成する。
- [GitHubのプロジェクト](https://github.com/ostadabbas/SLP-Dataset-and-Code)を動作させた内容について、WHATとHOWをまとめる。

---

## 実施内容


### 09:00 - 11:20

内容：前回の進捗をもとに、GitHubのプロジェクトを動作させる。また、使用したプロンプトは前回と同様である。

得られた結果：プロジェクトを動作させるための実行手順を下記に示す。
1. 外付けSSDのマウント確認

```bash
cd ~/projects/SLP-Dataset-and-Code
ls /mnt/d/SLP
```

2. Dockerイメージのビルド [^1]

```bash
sudo docker build --progress=plain -t slp-pose:cuda128 .
```

[^1]:[Docker BuildX build](https://docs.docker.com/reference/cli/docker/buildx/build/)

3. Dockerコンテナの起動 [^2]

```bash
docker run --gpus all -it --rm \
  --shm-size=8g \
  -p 8097:8097 \
  -p 8888:8888 \
  -v $(pwd):/workspace \
  -v /mnt/d/SLP:/datasets/SLP \
  slp-pose:cuda128
```
プロンプトが`root@cb7485934cfa:/workspace#`に変更された。

[^2]:[Docker container run](https://docs.docker.com/reference/cli/docker/container/run/)

問題点：Dockerイメージをビルドしようとしたところ、エラーが発生した。解決手順を[発生した問題：問題1](#問題1)に示す。

---

### 11:20 - 12:00

内容：プロジェクトについて、コンテナ内での動作確認と実行を行う。

得られた結果：プロジェクトを動作させるための実行手順を下記に示す。

1. GPUとデータセットの疎通確認

```bash
python -c "import torch; print(torch.cuda.get_device_name(0))"
ls /datasets/SLP
```

上記を実行したところ、`NVIDIA GeForce RTX 5060 Ti``danaLab simLab`が表示された。

2. 動作テスト[^3]

短時間(2エポック・各10イテレーション)で最後までエラーなく完走するかをテストする。

```bash
python main.py \
  --modelConf config/HRpose.conf \
  --ds_fd /datasets \
  --output_dir ./output \
  --mod_src IR \
  --cov_li uncover cover1 cover2 \
  --batch_size_pGPU 60 \
  --n_thread 8 \
  --if_pinMem \
  --end_epoch 2 \
  --trainIter 10
```

[^3]:GitHubプロジェクト：見出し「To use」

1. 学習の実行[^3]
10エポック・25イテレーションで学習を行った。

```bash
python main.py \
  --modelConf config/HRpose.conf \ #2Dヒトポーズ推定トレーニング
  --ds_fd /datasets \
  --output_dir ./output \
  --mod_src IR \
  --cov_li uncover cover1 cover2 \
  --batch_size_pGPU 60 \
  --n_thread 8 \
  --if_pinMem \
  --start_epoch 0 \
  --end_epoch 10 \
  --trainIter 25
```

#### 結果
上記を実行し出力された、最終的な各関節における精度を次の表に示す。

| 部位 | スコア (`pckh0.5`) |
| :--- | :---: |
| **Head**（頭） | `41.4` |
| **Thorax**（胸部） | `32.0` |
| **L_Hip**（左腰） | `30.4` |
| **R_Hip**（右腰） | `30.3` |
| **R_Elbow**（右肘） | `14.1` |
| **L_Elbow**（左肘） | `13.7` |
| **R_Knee**（右膝） | `11.6` |
| **L_Knee**（左膝） | `11.5` |
| **R_Ankle**（右足首） | `10.0` |
| **L_Ankle**（左足首） | `9.7` |
| **R_Shoulder**（右肩） | `9.3` |
| **L_Shoulder**（左肩） | `9.3` |
| **R_Wrist**（右手首） | `4.9` |
| **L_Wrist**（左手首） | `4.7` |
| **Total（全体平均）** | **`16.6`** |

1. GitHubに進捗を保存[^4]

```bash
cd ~/projects/seminor-repo

git fetch origin
git checkout -b 4018 origin/main 2>/dev/null || git checkout 4018

#保存先ディレクトリを作成
DEST_DIR=~/projects/seminor-repo/session09/4018/結果
mkdir -p $DEST_DIR/{config,logs,results,vis_samples}
EXP_DIR=~/projects/SLP-Dataset-and-Code/output/SLP_IR_u12_HRpose_ts1
```

- root所有になっているoutputの所有権を現在のユーザに変更[^5]

```bash
sudo chown -R $USER:$USER ~/projects/SLP-Dataset-and-Code/output
```

- Dockerfile、設定ファイル、ログ、結果をコピー[^6]

```bash
cp ~/projects/SLP-Dataset-and-Code/Dockerfile $DEST_DIR/
cp ~/projects/SLP-Dataset-and-Code/config/HRpose.conf $DEST_DIR/configs/
cp $EXP_DIR/log/*.txt $DEST_DIR/logs/
cp $EXP_DIR/opts.txt $DEXT_DIR/logs/
cp $EXP_DIR/results/*.json $DEST_DIR/results/
```

- 巨大ファイルが混入していないかの確認[^7]

```bash
find session09 -type f -size +50M
```

- GitHubに保存

```bash
git add session09
git commit -m "結果"
git push -u origin 4018
```

[^4]:[GitHub Training Kit](https://training.github.com/downloads/ja/github-git-cheat-sheet/) </br>

[^5]:[chown](https://manpages.ubuntu.com/manpages/tenacious/man1/chown.1.html) </br>

[^6]:[CP](https://manpages.ubuntu.com/manpages/jammy/man1/cp.1.html) </br>

[^7]:[find](https://linuxlab.jp/2026/07/28/ubuntu-grep-find/#toc14) </br>

問題点：`python main.py ~`を実行したところ、エラーが発生した。解決方法を[発生した問題：問題2](#問題2)に示す。

---

## GitHub作業履歴

### Commit

- 8330940:プロジェクトを動作させた結果の保存

### Pull Request

特になし。

---

## 調査・学習内容

### テーマ

GitHubプロジェクトを動作させた内容について、WHATとHOWをまとめる。

### 調査結果

#### WHAT
「布団・毛布をかぶった状態の人物の赤外線画像から、全身14か所の関節位置を自動推定する深層学習モデル」の学習と精度評価を行う。

- 動かしたシステム・モデル [^8]
    - データセット：SLPの`danaLab`(被験者102名分のポーズデータ)。カバー条件は`uncover``cover1``cover2`の3種すべてを対象としている。
    - モデルアーキテクチャ：HRposeを使用。高解像度表現をネットワーク全体で維持する姿勢推定モデル。
    - 入力：1枚の赤外線(IR)画像
    - 出力：全身14関節それぞれの確率分布と(x,y)座標

[^8]:[SLP Dataset for Multimodal In-Bed Pose Estimation](https://ostadabbas.sites.northeastern.edu/slp-dataset-for-multimodal-in-bed-pose-estimation-3/)：見出し「SLP Dataset Description:」
    GitHubプロジェクト：見出し「SLP Model Zoo」HRpose


- 生成された成果物[^9]
    - 学習済みモデルの重み
    - 学習・評価ログ：損失値の推移及び各関節の推定精度
    - 予測結果データ：テストデータに対する全関節の予測座標値
    - 可視化画像：入力IR画像の上に推定した骨格を描写した確認用画像

[^9]:GitHubプロジェクト：見出し「File structure」

#### HOW

`python main.py`を実行した際の処理を下記に示す。

1. 設定の読み込み[^10]：`--modelConf`で指定した設定ファイル、データセット設定を読み込む。
1. モデル構築[^11]：ネットワーク構造が構築される。
1. データセットとDataLoaderの準備[^12]：`SLP_RD.py``SLP_FD.py`などのデータローダを読み出し、画像の読み込み・データ拡張・正解ヒートマップの生成が行われる。
1. 学習・テストループの実行：`train()``validate()`が実行される。

[^10]:main.py：1～33行目 </br>

[^11]:main.py:315～321行目 </br>

[^12]:main.py：323～332行目 </br>

[^13]:main.py：35～137行目（train関数）、140～300行目（validate関数） </br>

### 参考文献

- [SLP Dataset for Multimodal In-Bed Pose Estimation](https://ostadabbas.sites.northeastern.edu/slp-dataset-for-multimodal-in-bed-pose-estimation-3/)
- [SLP-Dataset-and-Code](https://github.com/ostadabbas/SLP-Dataset-and-Code)

---

## 発生した問題

### 問題1

現象：Dockerイメージのビルドに失敗する。

再現条件：Python3.10に対する各ライブラリの最新版において、バージョン制約、ビルド要件が異なるライブラリをインストールしようとする。

原因（推測可）：前回(2026.12.03)に作成したDockerfileでは、`pip install`で記述したパッケージにおいて、Python3.10に対して最新のライブラリが自動選択されたことで、他のライブラリとのバージョン制約やビルド要件が衝突したため。

対応：Dockerfileを下記の通りに書き直す。
```Dockerfile
FROM nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.10 python3.10-dev python3-pip \
    git libgl1-mesa-glx libglib2.0-0 libsm6 libxext6 libxrender-dev \
    && ln -sf /usr/bin/python3.10 /usr/bin/python \
    && rm -rf /var/lib/apt/lists/*

RUN python -m pip install --no-cache-dir --ignore-installed pip setuptools wheel

RUN python -m pip install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/cu128

RUN python -m pip install --no-cache-dir \
    numpy==1.26.4 \
    scipy==1.11.4 \
    matplotlib==3.8.4 \
    opencv-python-headless==4.9.0.80 \
    scikit-image==0.22.0

RUN python -m pip install --no-cache-dir \
    plotly==5.20.0 \
    jsonpatch==1.33 \
    dominate==2.9.1 \
    tqdm==4.66.4 \
    configargparse==1.7 \
    yacs==0.1.8

RUN python -m pip install --no-cache-dir "setuptools<70" && \
    (python -m pip install --no-cache-dir --no-build-isolation visdom==0.2.4 || true)

WORKDIR /workspace
```

結果：Dockerイメージのビルドに成功した。


### 問題2

現象：`main.py`を実行するとエラーが発生する。

再現条件：NumPy1.24以降のNumPyを用いる際に、データ型を`np.float``np.int`(過去のバージョンにおける記述方法)とすること。

原因：NumPyのバージョンアップデートにより削除されたデータ型の記述方法を用いたため[^14]。

対応：`np.float``np.int`を`float``int`に置換する。また、コマンドはコンテナ内で実行可能。
```bash
# 該当箇所の確認
grep -rnE "np\.(float|int)\b ."

# 一括置換の実行
find . -name "*.py" -exec sed -i 's/\bnp\.float\b/float/g' {} +
finf . -name "*.py" -exec sed -i 's/\bnp\.int\b/int/g' {} +

# 置換結果の確認
grep -rnE "np\.(float|int)\b"
```

結果：`main.py`の実行が可能となった。

[^14]:[NumPy 1.20.0 Release Notes](https://numpy.org/doc/stable/release/1.20.0-notes.html)

---

## 打ち合わせ記録

特になし。

---

## 気付き・考察

### 気付き

- 今回はGitHubプロジェクトを用いて10エポック・25イテレーションという学習回数で学習とテストを行った。その結果が[表](#結果)である。表より、最終的なテストを行った結果、全体の平均精度は16.6であった。この値は、実際の医療分野などで応用するには低い値であるといえる。ここで、この学習回数を完了するのに約1時間ほどの時間を要した。そのため、プロジェクトの説明として用いられていたような、90%といった高い精度を実現するためには、学習回数を十分にとる必要があり、それを実行するには膨大な時間がかかることがわかった。

### 考察

- 特になし。

---

## 明日の予定

特になし。

---

## 指導教員への質問

特になし。

---

## 自己評価

達成度：100%

理由：GitHubプロジェクトを動作させることができたため。また、動作させるための手順書を作成することができたため。

今後の改善点：特になし。

---
