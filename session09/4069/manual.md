# 手順書

## 概要

本手順書は、実環境就寝時データセット SLP（Simultaneously-Collected Multimodal Lying Pose Dataset / `danaLab`）と高解像度姿勢推定モデル HRpose（HRNetベース） を用い、赤外線（IR）画像単体からの2次元骨格推定（14関節）を実行するための一連の手順をまとめたものである。

---

## 目次

- 環境
- 実行手順



---

## 環境

- ホストOS：Windows 11 + WSL2（Ubuntu 24.04）

- GPU：NVIDIA GeForce RTX 5060 Ti

---

## 実行手順

### 1. 事前準備・環境構築

#### 1.1 外付けSSDのマウント

SLPデータセットがダウンロードされた外付けSSDがPCに接続されているかを確認する。なにも表示されない場合は手動マウントを行う。以下のコマンドはEドライブの場合であり、自身の環境に合わせてコマンドを変更する。

```bash
#確認
ls /mnt/e/SLP

#手動マウント
sudo mkdir -p /mnt/f
sudo mount -t drvfs E: /mnt/e

#再度確認
ls /mnt/e/SLP
```

#### 1.2 リポジトリのクローンとディレクトリ構築

研究室のリポジトリをクローンし、指定のブランチとディレクトリを作成する。学生番号については自身のものに変更する。

```bash
# 1. リポジトリのクローン（適当な作業ディレクトリで実行）
git clone https://github.com/chi-murakami-lab/seminor-repo.git
cd seminor-repo

# 2. 作業用ブランチの作成と切り替え
git checkout 4069

# 3. 作業ディレクトリの作成と移動
mkdir -p session08/4069
cd session08/4069
```
SLPデータセットのリポジトリをクローンする。
```bash
git clone https://github.com/ostadabbas/SLP-Dataset-and-Code.git
```

#### 1.3 実行環境の構築
RTX 5060 Ti を動かすため、CUDA 12.8 以降対応の PyTorch 公式イメージをベースにし、Dockerfileを作成する。また、GPUの割り当てや、SSD（/mnt/e/SLP）のマウント設定をコードとしてGitに残すため、`docker-compose.yml` を作成する。

`docker-compose.yml` に以下の設定が反映されていることを確認する。

- GPU割り当て： `deploy.resources.reservations.devices` にて `driver: nvidia`、`capabilities: [gpu]` を指定
- 共有メモリ： DataLoaderのメモリ不足を防ぐため `shm_size: '8gb'` を指定
- ボリュームマウント
  - `./SLP-Dataset-and-Code:/workspace/SLP`（ソースコードおよび学習結果出力先の同期）
  - `/mnt/e/SLP:/data/SLP:ro`（大容量データセットの読み取り専用マウント）
- 権限設定： コンテナ生成ファイルの所有権が `root` になるのを防ぐため `user: "1000:1000"` を指定

設定が正しく読み込まれているか、以下のコマンドで展開結果とコンテナ内からのGPU・データ認識を検証する。

```bash
# docker-compose.yml の構成確認
docker compose config

# コンテナ内からGPUが認識されるか確認
docker compose run --rm slp-app nvidia-smi

# コンテナ内からデータセットが参照できるか確認
docker compose run --rm slp-app ls /data/SLP/danaLab
```

#### 1.4 PyTorch / NumPy 互換性パッチの適用確認

新しい PyTorch（2.6以降）および NumPy 2.x 環境で発生するエラーを防ぐため、`SLP-Dataset-and-Code` 内の以下の修正が適用済みであることを確認する。

---

### 2. モデルの学習

#### 2.1 学習コマンドの実行

赤外線（IR）画像のみを入力モダリティ（`--mod_src IR`）とし、バッチサイズ32で学習を開始する。デフォルトでは `--end_epoch 100` が設定されている。

```bash
cd ~/workspace/seminor-repo/session08/4069

docker compose run --rm slp-app python main.py \
  --ds_fd /data \
  --SLP_set danaLab \
  --mod_src IR \
  --batch_size_pGPU 32 \
  --end_epoch 100
```

主な実行オプションの意味は以下の通りである。
* `--ds_fd /data`: データセットのルートディレクトリ
* `--SLP_set danaLab`: 実験室環境データセット（102名）の指定
* `--mod_src IR`: 入力モダリティに赤外線画像を指定
* `--batch_size_pGPU 32`: GPUあたりのミニバッチサイズ（Optimizer: Adam, 初期学習率 `lr=0.001`）
* `--end_epoch 100`: 最大エポック数

#### 2.2 学習の進捗確認

学習中は1エポックごとに検証（Test）が自動実行され、`PCKh@0.5` のスコアがログ出力されるとともに、ベストモデル（`model_best.pth`）と最新チェックポイント（`checkpoint.pth`）が自動保存される（`save_step: 1`）。


#### 2.3 保存された重みファイルと学習ログの確認

停止後、出力ディレクトリ `SLP-Dataset-and-Code/output/SLP_IR_u12_HRpose_ts1/` に重みファイルとログが正常に保存されていることを確認する。

```bash
# モデル重みファイルの確認
ls -lh SLP-Dataset-and-Code/output/SLP_IR_u12_HRpose_ts1/model_dump/

# 学習ログ末尾（例：Epoch 30 評価結果）の確認
tail -n 30 SLP-Dataset-and-Code/output/SLP_IR_u12_HRpose_ts1/log/train_logs.txt
```

---

### 3. テスト推論と可視化

通常の学習ループ内の評価では可視化画像（骨格描画画像）が出力されないため、保存された学習済みモデルを用いてテスト専用モードを実行し、最終評価スコアの算出と可視化画像の生成を行う。

#### 3.1 テスト評価・可視化コマンドの実行

`--if_test` および `--if_finalTest y` フラグを付与して `main.py` を実行する。

```bash
cd ~/workspace/seminor-repo/session08/4069

docker compose run --rm slp-app python main.py \
  --ds_fd /data \
  --SLP_set danaLab \
  --mod_src IR \
  --if_test \
  --if_finalTest y
```

処理の流れは以下の通りである。
1. `=> loaded checkpoint '.../checkpoint.pth' (epoch 31)` により学習済み重みがロードされる。
2. `----run final test----` が開始され、テスト用バッチサイズ `60` で全27イテレーション（未知の被験者データ計1,620枚）の推論が実行される。
3. 完了後、各関節および全体の `PCKh@0.5` スコアが表示され、可視化画像が保存される。


#### 3.2 骨格描画画像の確認

推論結果の骨格が描画された画像は `vis/test/SLP_danaLab/2d-IR/` に保存される。WSL2上から Windows のエクスプローラーで直接開く場合は、`wslpath -w` を併用してパスを変換する。

```bash
# 生成されたディレクトリと画像一覧の確認
ls -la SLP-Dataset-and-Code/output/SLP_IR_u12_HRpose_ts1/vis/test/SLP_danaLab/2d-IR/

# Windowsエクスプローラーで可視化画像フォルダを開く
explorer.exe "$(wslpath -w SLP-Dataset-and-Code/output/SLP_IR_u12_HRpose_ts1/vis/test/SLP_danaLab/2d-IR)"
```

* 画像ファイル名（`0.jpg`, `60.jpg`, `120.jpg` ... `1560.jpg`）はテストデータセット内のサンプルインデックス（バッチサイズ60間隔）に対応しており、番号が進むにつれて被験者・カバー条件（`uncover` → `cover1` → `cover2`）・ポーズが切り替わる。

---
