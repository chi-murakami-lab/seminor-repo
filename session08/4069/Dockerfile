# RTX 5060 Ti (sm_120) 対応の PyTorch + CUDA 12.8 イメージ
FROM pytorch/pytorch:2.7.0-cuda12.8-cudnn9-runtime

ENV DEBIAN_FRONTEND=noninteractive

# OpenCV等の動作に必要なシステムライブラリをインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# 作業ディレクトリの設定
WORKDIR /workspace/SLP

# SLPのプログラム一式をコンテナ内にコピー
COPY ./SLP-Dataset-and-Code /workspace/SLP

# プロジェクト内の全import文から抽出した必要パッケージをインストール
RUN pip install --no-cache-dir \
    numpy \
    scipy \
    matplotlib \
    opencv-python-headless \
    scikit-image \
    tqdm \
    pyyaml \
    yacs \
    plotly \
    pandas \
    seaborn \
    imageio \
    pillow \
    dominate \
    configargparse \
    beautifulsoup4 \
    requests

# デフォルトの実行コマンド
CMD ["python", "main.py"]
