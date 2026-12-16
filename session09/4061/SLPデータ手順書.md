# 研究ノート

## 基本情報

- 氏名：鈴木　祥悟
- 学籍番号：4061
- 日付：2026/12/010(Thu.)
- 記録開始：19:00 p.m.
- 記録終了：23:00 p.m.
- 作業時間：3h

---

## 本日の目標

- SLP-Dataset-and-Codeの手順書を作成する

---

## SLP-Dataset-and-Code手順書

### 実行環境・システム構成

　本実験は、ホストマシーンWindows 11上のWSL2（Ubuntu）およびDockfile内で実施する。

| 項目 | 仕様・設定値 |
| :--- | :--- |
| ホスト OS | Windows 11 + WSL2 (Ubuntu) |
| GPU / ドライバ | NVIDIA GeForce RTX 5060 Ti (Blackwell アーキテクチャ / `sm_120`, CUDA 13.3 ドライバ) |
| Docker コンテナ名 | `slp_4061_session08` |
| PyTorch ベースイメージ | `pytorch/pytorch:2.7.0-cuda12.8-cudnn9-runtime`（PyTorch 2.7.0 / CUDA 12.8 ビルド） |
| 共有メモリ設定 | `shm_size: '8gb'`（PyTorch `DataLoader` のマルチプロセス読み込み時のメモリ不足防止） |
| 作業ディレクトリ | `~/workspace/seminor-repo/session08/4061`（GitHub `seminar-repo` / `4061` ブランチ） |
| データセット配置 | ホスト外付けSSD `D:\SLP` → WSL2 `/mnt/d/SLP` → コンテナ内 `/workspace/datasets` |
| 対象モデル / 入力 | `HRpose`（HRNet-W32 ベース） / `IR`（赤外線画像） |

---

### 環境構築用定義ファイル（Dockerfile / docker-compose.yml）

　今回使用した`Dockerfile`と`docker-compose.yml`を以下に示す。

`Dockerfile`
```dockerfile
# RTX 5060 Ti (Blackwell / sm_120) 対応の PyTorch (CUDA 12.8 ビルド) ベースイメージ
FROM pytorch/pytorch:2.7.0-cuda12.8-cudnn9-runtime

ENV DEBIAN_FRONTEND=noninteractive
WORKDIR /workspace

# OpenCV等の動作に必要なシステムパッケージ
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# SLP-Dataset-and-Code に必要な Python パッケージ（不足分の plotly, dominate, pillow を含む）
RUN pip install --no-cache-dir \
    numpy \
    scipy \
    opencv-python-headless \
    matplotlib \
    pillow \
    plotly \
    dominate \
    tqdm \
    yacs \
    pyyaml
```

**docker-compose.yml**
```yml
services:
  slp:
    build: .
    container_name: slp_4061_session08
    working_dir: /workspace
    tty: true
    stdin_open: true
    # GPU (NVIDIA GeForce RTX 5060 Ti) の割り当て
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    # コード・出力ディレクトリと外付けSSD (/mnt/d/SLP) のマウント
    volumes:
      - .:/workspace
      - /mnt/d/SLP:/workspace/datasets
    # 学習時の共有メモリ不足 (DataLoader の num_workers) を防ぐ設定
    shm_size: '8gb'
```

---

### 実施手順
1. コンテナ起動・リポジトリ準備
- データセットのマウント確認（WSL2側）  
　外付けSSD（D:\SLP）がWSL上の/mnt/d/SLPとして認識されていることを確認する。  
実行コマンド：`ls -la /mnt/d/SLP`  
期待される出力：  
`drwxrwxrwx 1 user user ... danaLab`  
`drwxrwxrwx 1 user user ... simLab`  
＊danalab（102名分）とsimlab（7名分）のディレクトリが存在することを確認する。
- Dockerイメージのビルドとコンテナ起動  
　作業用ディレクトリに上記のDockerfileとdocker-compose.ymlを配置した状態でコンテナをビルド・起動し、コンテナ内に入る。  
実行コマンド：  
`cd ~/workspace/seminor-repo/session08/4061`  
`docker compose up -d --build`  
`docker exec -it slp_4061_session08 bash`  
コンテナ内での環境確認コマンド：  
`nvidia-smi`  
`python -c "import torch; print('PyTorch:', torch.__version__, 'CUDA available:', torch.cuda.is_available(), 'Arch:', torch.cuda.get_arch_list())"`  
出力結果（確認ポイント）：

    - nvidia-smi にて NVIDIA GeForce RTX 5060 Ti および CUDA Version: 13.3 が表示されること。
    - PyTorch から PyTorch: 2.7.0+cu128、CUDA available: True、および sm_120 が認識されていること。
    - docker-compose.yml の volumes: - .:/workspace により、ホスト側の作業ディレクトリとコンテナ内の /workspace が同期されていること。

- 本家コードの取得とパス設定（config/env_local.conf）  
実行コマンド：  
`git clone [https://github.com/ostadabbas/SLP-Dataset-and-Code.git](https://github.com/ostadabbas/SLP-Dataset-and-Code.git)`  
`cd SLP-Dataset-and-Code`  
　次に、データセット読み込み先（/workspace/datasets）と学習結果出力先（/workspace/output）をコンテナ内のパスに合わせるため、config/env_local.conf を編集する。  
編集ファイル：  
`SLP_DATASET_DIR=/workspace/datasets`
`SLP_OUT_DIR=/workspace/output`  

2. 発生したエラーと原因・対処法  
　本家リポジトリ（2020〜2022年時点の実装）を最新の Python / NumPy / PyTorch 2.7.0 環境で実行した際、以下の4件の互換性エラーが発生した。再現時は以下の修正を適用すること（パッケージ不足については Dockerfile に反映済み）。  
- エラー1：NumPyの廃止された型エイリアスによるAttributeError  
　発生タイミング→データセット読み込み・前処理実行時  
`AttributeError: module 'numpy' has no attribute 'int' (または 'float', 'bool')`  

    - 原因：NumPy1.24以降でnp.int、np.float、np.boolなどの型エイリアスが完全に廃止されたため。
    - 対処法：対象コード内の該当箇所を Python 標準型または明示的な NumPy 型へ置換した。
        - np.int → int（または np.int64）
        - np.float → float（または np.float64）
        - np.bool → bool  

- エラー2：不足パッケージによるModuleNotFoundError  
　発生タイミング→学習・評価スクリプト起動時  
`ModuleNotFoundError: No module named 'plotly' (および 'dominate', 'PIL')`  

    - 原因：可視化・HTMLレポート生成・画像処理に必要なライブラリが PyTorch ベースイメージの初期環境にインストールされていなかったため。
    - 対処法：コンテナ内で pip install plotly dominate pillow を実行して解消し、再現性確保のため Dockerfile の RUN pip install にも追記した。

- エラー3：PyTorch2.6以降のtorch.load仕様変更によるUnpicklingError  
　発生タイミング→`main_test.py`実行時（学習済みチェックポイントのロード時）  
`_pickle.UnpicklingError: Weights only load failed. ... WeightsUnpickler error: Unsupported global ...`

    - 原因：PyTorch 2.6 以降（本環境は PyTorch 2.7.0）、torch.load() のデフォルト引数が weights_only=False から weights_only=True に変更され、NumPy 配列や辞書構造を含む従来のチェックポイントファイルが読み込めなくなったため。
    - 対処法：対処法: モデルロード箇所の torch.load() に weights_only=False を明示的に指定した。  
修正前  
`checkpoint = torch.load(model_path)`  
修正後  
`checkpoint = torch.load(model_path, weights_only=False)`

- エラー4：データセットパス不一致によるFileNotFoundError  
　発生タイミング→SLP_RDクラスによる画像・アノテーション読み込み時
`FileNotFoundError: [Errno 2] No such file or directory: '.../danaLab/...'`

    - 原因：初期状態の config/env_local.conf に開発者ローカル環境のパスが記載されていたため。
    - 対処法：SLP_DATASET_DIR=/workspace/datasets および SLP_OUT_DIR=/workspace/output へ修正して解消した。

3. 学習・評価の実行手順と結果
- danalabを用いた学習の実行（実験名：exp2）  
　一般家庭環境のdanaLab（102名、布団なし uncover・薄手 cover1・厚手 cover2 の3条件）を用い、赤外線画像（IR）入力で HRpose を 15 エポック学習する。  
実行コマンド：  
`python main_train.py \`  
  `--mod IR \`  
  `--model HRpose \`  
  `--batch_size 32 \`  
  `--end_epoch 15 \`  
  `--exp_id exp2`  
実行結果：  

    - バッチサイズ 32 にて 15エポック の学習が正常に完了した（docker-compose.yml の shm_size: '8gb' により DataLoader も安定動作）。
    - 学習済み重みおよびログは以下に保存された（ホスト側の ./output/SLP_IR_u12_HRpose_exp2/ にも同期）。
        - 出力ディレクトリ: /workspace/output/SLP_IR_u12_HRpose_exp2/
        - 評価に使用した重みファイル: checkpoint_15.pth（15エポック終了時点モデル）
- 未知環境simlabに対するテスト評価の実行  
　学習済みモデル（epoch 15）を用い、学習データに含まれない模擬病院環境 simLab（全7名）に対して推論および PCKh@0.5 精度評価を実行する。  
実行コマンド：  
`python main_test.py \`  
  `--mod IR \`  
  `--model HRpose \`  
  `--exp_id exp2 \`  
  `--test_epoch 15`  
＊実行した正確なコマンド履歴は作業ログ`pass.txt`に記録済み。

4. 最終評価結果（simlab全7名/PCKh@0.5）  
　15エポック学習済みモデル（exp2）を未知の模擬病院環境 simLab（全7名）に適用した結果、全体平均で PCKh@0.5 = 90.3% を達成した。

**全体および部位別スコア一覧**

| 評価対象（関節部位） | PCKh@0.5 (%) | 考察・傾向 |
| :--- | :---: | :--- |
| 全体平均（Mean） | 90.3% | 未知環境（simLab）かつ被覆条件下でも 90% 超の汎化精度を達成 |
| Thorax（胸部） | 99.5% | 体幹中心部は熱分布が安定しており最も高精度 |
| L_Hip（左股関節） | 95.9% | 体幹に近く布団越しでも熱源が捉えやすい |
| R_Hip（右股関節） | 94.9% | 同上（左股関節と同等の高精度） |
| Head（頭部） | 94.0% | 布団から露出しているケースが多く高精度 |
| R_Shoulder（右肩） | 93.0% | 上半身基幹部として安定した検出精度 |
| L_Shoulder（左肩） | 92.3% | 同上 |
| R_Knee（右膝） | 91.6% | 下肢関節ながら 90% 超の精度を維持 |
| L_Knee（左膝） | 89.0% | 右膝とほぼ同水準 |
| R_Elbow（右肘） | 88.9% | 四肢中間関節として一定の精度を確保 |
| R_Ankle（右足首） | 88.4% | 末端に近いが臥位姿勢では比較的安定 |
| L_Elbow（左肘） | 86.0% | 腕の屈曲・布団の重なりにより体幹よりやや低下 |
| L_Ankle（左足首） | 85.1% | 布団の端部・折り返しの影響を受けやすい |
| R_Wrist（右手首） | 83.7% | 自由度が高く体幹や布団と重なりやすいため相対的に難度が高い |
| L_Wrist（左手首） | 82.3% | 同上（全14関節中で最も誤差が生じやすい部位） |

- 結果のまとめ  
　表からdanalabのみで学習したIRモデルであっても、環境・照明・ベッド構造が異なるsimlabに対して平均90.3%の高い汎化性能を示した。

---

***本研究ノートのSLP-Dataset-and-Code手順書は、生成AI（Gemini）から必要事項を整理して内容をまとめたものになる。***

---

