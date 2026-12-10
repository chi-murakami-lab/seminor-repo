# 研究ノート

## 基本情報

- 氏名：上野朱香
- 学籍番号：4018
- 日付：2026.12.03
- 記録開始：9:00
- 記録終了：12:30
- 作業時間：210分

---

## 本日の目標

- [GitHubのプロジェクト](https://github.com/ostadabbas/SLP-Dataset-and-Code)を動作させる。

---

## 実施内容

### 09:00 - 10:30

内容：GitHubのプロジェクトを動かす。
Geminiに与えたプロンプトは下記の通りである。

```bash
あなたは情報系の研究者です
https://github.com/ostadabbas/SLP-Dataset-and-Code
上記のGitHubプロジェクトについて、プロジェクトの動かし方を示してください
また、外付けSSDよりデータセットSLP（D:\SLP）を参照します
動作させたい環境は下記をベースにしてください
Windows11をホストマシンとしてWSL2でUbuntuを動かす
DockerでCuda、Ubuntu、Pythonを使用する
- GPU：NVIDIA GeForce RTX 5060 Ti
- Cuda：Version 13.3

また、Python、Ubuntuについて、どのようなバージョンで動くかを示してください
なお、インストールされているそれぞれのバージョンは以下の通りです
Python 3.14.4
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 26.04.1 LTS
Release:        26.04
Codename:       resolute
```

```bash
追加情報としてどのように進捗を管理するかを下記に示す
https://github.com/chi-murakami-lab/seminor-repo のリポジトリで作業進捗を保存します
また、seminor-repo/session08/に<学生番号>のディレクトリを作成し、ブランチを切って利用します
```

得られた結果：プロジェクトの学習とテストを行うための実行手順を下記に示す。

1. ブランチ作成と初期セットアップ手順[^1]

[^1]:[git checkout](https://git-scm.com/docs/git-checkout)</br>
    [.gitignore](https://git-scm.com/docs/gitignore)

```bash
cd ~/projects
git clone https://github.com/chi-murakami-lab/seminor-repo.git
cd seminor-repo

#最新のmainブランチから作業ブランチを作成・チェックアウト
git checkout main
git pull origin main
git checkout -b 4018

#作業用ディレクトリの作成
mkdir -p 4018/{config,logs,results,vis_samples}

#重みファイルなどを除外する
nano 4018/.gitignore

*.pth
*.pt
*.npy
__pycache__/
.ipynb_checkpoints/
```

2. 実験用コードの取得とDocker環境構築

```bash
#リポジトリのクローンとコード修正
cd ~/projects
git clone https://github.com/ostadabbas/SLP-Dataset-and-Code.git
cd SLP-Dataset-and-Code

sed -i 's/torch.load(checkpoint_file)/torch.load(checkpoint_file, weights_only=False)/g' main.py
```

3. Dockerfileの作成 [^2]

[^2]:[Dockerfileの書き方](https://qiita.com/nimo1/items/5114bcfa0f780d0205e3)
    インストールが必要なライブラリ：README.md内「dependencies」

```Dockerfile
FROM nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04

ENV DEBIAN_FRONTED=noninteractive

ENV PYTHONUNBUFFERED=1
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.10 python3.10-dev python3-pip \
    git libgl1-mesa-glx libglib2.0-0 libsm6 libxext6 libxrender-dev \
    && ln -sf /usr/bin/python3.10 /usr/bin/python \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --upgrade pip
RUN pip install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/cu128

RUN pip install --no-cache-dir \
    "numpy<2.0" \
    scipy \
    matplotlib \
    opencv-python-headless \
    scikit-image \
    visdom \
    plotly \
    jsonpatch \
    dominate \
    tqdm \
    configargparse \
    yacs \
    jupyter

WORKDIR /workspace
```

問題点：誤ってsession08/4018というディレクトリを作成してしまった。（中身を移行したうえで削除済み）

---

### 10:30 - 11:50

内容：作業内容をGitHubに保存する。

得られた結果：保存手順を下記に示す。

```bash
DEST_DIR=~/projects/seminor-repo/session08/4018

#作成したDockerfileを進捗ディレクトリにコピー
cp ~/projects/SLP-Dataset-and-Code/Dockerfile $DEST_DIR/
```

また、現在の進捗をREADME.mdとしてsession08/4018に記録した。

問題点：SLP-Dataset-and-Codeを`git clone`した際に`seminor-repo/4018`の中に入ってしまい、エラーが発生した。解決手順を[発生した問題:問題1](#発生した問題)に示す。

---

## GitHub作業履歴

### Commit

- 64350e1 : 進捗の保存
- ccf1bfe : session08/4018の内容を4018に移動

---

## 調査・学習内容

特になし。

---

## 発生した問題

### 問題1

現象：進捗をGitに保存しようとした際にエラーが発生した。

再現条件：`seminor-repo/session08/4018`のなかに`git clone`で作成した`SLP-Dataset-and-Code`が入っている。

原因（推測可）：Gitリポジトリの中に別のGitリポジトリが入っていたため。

対応：対処方法を下記に示す。
```
cd ~/projects/seminor-repo
git rm --cached session08/4018/SLP-Dataset-and-Code

mv session08/4018/SLP-Dataset-and-Code ~/projects/SLP-Dataset-and-Code
```

結果：ssh経由でGitHubにpushしようとしたところ、エラーが発生した。解決方法を下記の[問題2](#問題2)に示す。

### 問題2

現象：gitにpushしようとした際にエラーが発生した。

再現条件：push方法に合わない方式でリポジトリをクローンする。

原因：リポジトリを`https://...`でクローンしたうえで、SSH経由でのpushを試みたため。

対応：クローンしたリモートURLをSSH形式に切り替える。

結果：pushを行うことができた。

---

## 打ち合わせ記録

特になし。

---

## 気付き・考察

特になし。

---

## 明日の予定

- 第7回課題内容の修正

---

## 指導教員への質問

特になし。

---

## 自己評価

達成度：30%

理由：プロジェクトを動作させるにあたり、Dockerfileなどの準備を行うことができたため。

今後の改善点：誤ったディレクトリを設定していないかを確認する。

---
